# Fork Notes

> This is a personal fork of [asusctl](https://github.com/OpenGamingCollective/asusctl)
> (the `asusctl` / `asusd` / `rog-control-center` stack from the asus-linux.org project).
> It exists to track a bug fix that is pending review upstream.
> **This fork is unofficial.** Use at your own risk.

## What this fork changes

A single fix in `asusd` so that **PPT (CPU TDP) limits actually take effect** on
kernels whose `asus-armoury` driver does **not** expose a `ppt_enabled` firmware
attribute.

- Upstream issue: <https://github.com/OpenGamingCollective/asusctl/issues/149>
- Upstream PR:   <https://github.com/OpenGamingCollective/asusctl/pull/150>
- Fix branch:    [`fix-ppt-tuning-silent-discard`](https://github.com/IoriAkatsuki/asusctl/tree/fix-ppt-tuning-silent-discard)

---

## The bug, in one sentence

On affected kernels, `asusctl armoury set ppt_pl1_spl 65` reports success and
reads back `65` — but the hardware limit is never changed.

## Reproduction

```console
$ cat /sys/class/firmware-attributes/asus-armoury/attributes/ppt_pl1_spl/current_value
140
$ asusctl armoury set ppt_pl1_spl 65        # reports success
$ asusctl armoury get ppt_pl1_spl           # misleadingly shows 65
$ cat /sys/class/firmware-attributes/asus-armoury/attributes/ppt_pl1_spl/current_value
140                                          # <-- unchanged — the write was dropped
```

## Affected setups

- `asusctl` / `asusd` **6.3.8** (and likely earlier).
- Kernel using the mainline **`asus-armoury`** driver (≥ 6.19, or distro
  backports).
- `/sys/class/firmware-attributes/asus-armoury/attributes/` exposes
  `ppt_pl1_spl` and `ppt_pl2_sppt` but **no** `ppt_enabled`.

Verified on: **ROG Strix SCAR 17 G634JZ** (i9-13980HX), kernel 7.1.2.

If your board *does* expose `ppt_enabled`, you are not affected — that attribute
remains the authoritative enable switch.

## Root cause

In `asusd/src/asus_armoury.rs`:

1. **Write side (`set_current_value`, `Ppt` branch).** A PPT value is written to
   sysfs only when the current (AC/battery × profile) `Tuning.enabled` flag is
   `true`. When it is `false`, asusd logs `Tuning is disabled: skipping...` and
   stores the value in config only — the firmware is never touched.

2. **The enable flag has no way to become `true`.** The only thing that flips
   `Tuning.enabled` is the `ppt_enabled` firmware attribute. When the kernel
   does not expose a `ppt_enabled` sysfs node, that attribute is never
   registered, and there is **no other code path** that sets
   `tuning.enabled = true`. So on affected kernels tuning can never be enabled,
   and every PPT write is silently skipped. `/etc/asusd/asusd.ron` shows
   `enabled: false` for all profiles — the smoking gun.

3. **Read side (`current_value`, `Ppt` branch).** The getter returns the
   **cached config value** (or the default) instead of reading sysfs. So `get`
   and the GUI report whatever you last `set`, even though the firmware was
   never changed. This is what makes the bug so hard to notice: every layer
   reports success.

Net effect: on these kernels, **CPU TDP cannot be changed through asusctl /
rog-control-center at all**, and the misleading success feedback sends you
around in circles.

## The fix (2 changes in `asusd/src/asus_armoury.rs`)

- **`set_current_value` (`Ppt`):** on an explicit set, auto-enable the current
  profile's tuning group so the value is actually written to hardware. This is
  the only sensible enable path when `ppt_enabled` is unavailable.

- **`current_value` (`Ppt`):** read the real value from sysfs instead of the
  cached config value, so tools report the true hardware state.

Diff: +14 / −15, one file.

## Build & install

> Replaces your system `asusd`. Back up the original first.

```bash
git clone https://github.com/IoriAkatsuki/asusctl.git
cd asusctl
git checkout fix-ppt-tuning-silent-discard

# Build the daemon. (The GUI is excluded from the build here to avoid pulling
# a git-versioned slint dependency; asusd itself does not depend on it.)
cargo build --release -p asusd

# Back up and install (Fedora example; adjust path/service for other distros)
sudo cp -a /usr/bin/asusd /usr/bin/asusd.orig
sudo cp target/release/asusd /usr/bin/asusd
sudo restorecon /usr/bin/asusd 2>/dev/null || true
sudo systemctl restart asusd
```

Roll back:

```bash
sudo cp /usr/bin/asusd.orig /usr/bin/asusd && sudo systemctl restart asusd
```

> A `dnf upgrade` will overwrite the patched binary. Either re-apply after
> upgrades or `dnf versionlock add asusctl`.

## Verify it works

```bash
$ cat /sys/class/firmware-attributes/asus-armoury/attributes/ppt_pl1_spl/current_value
140
$ asusctl armoury set ppt_pl1_spl 65
$ cat /sys/class/firmware-attributes/asus-armoury/attributes/ppt_pl1_spl/current_value
65                                            # <-- actually applied now
```

Switching profiles now applies per-profile PPT too:

```bash
asusctl profile set Quiet      # e.g. PL1=65, PL2=95
asusctl profile set Balanced   # e.g. PL1=100, PL2=120
```

(configured in `/etc/asusd/asusd.ron` under `ac_profile_tunings` /
`dc_profile_tunings`.)

## Branch layout

| Branch | Purpose |
|---|---|
| `main` | tracks upstream; kept clean for easy syncing |
| `fix-ppt-tuning-silent-discard` | the fix, submitted as upstream PR #150 |
| `fork-notes` | this document only |

## Status

Upstream PR #150 is open and awaiting review. Once merged, this fork can be
deleted in favor of the official release.

## Acknowledgements

All credit for the asusctl project goes to
[Luke Jones](https://github.com/flukejones) and the
[asus-linux.org](https://asus-linux.org) community. This fork only exists to
document and carry a pending one-file fix.
