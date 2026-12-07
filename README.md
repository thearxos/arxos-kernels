# arxos-kernels

The public history of every ARXOS **kernel** and **ISO image**. This repository
is text only: the kernel patch code and the build config stay private. What you
see here is the release history, the plain-English list of what each build adds,
the SHA-256 of every file, and where to download it. It also holds the automation
that mirrors every release to archive.org.

Binaries are hosted in more than one place so nothing ever disappears:

- **Cloudflare R2** — the current kernel and ISO, for fast downloads.
- **GitHub Releases** — every kernel version (ISOs are too large for Releases).
- **archive.org** — a durable mirror of every kernel and ISO, for the long haul.

_Manifests updated 2026-12-07._

## Kernels

| Flavor | Role | Base | Current |
| --- | --- | --- | --- |
| `linux-arxos` | default daily driver, newest mainline | ArxOS tuned | 7.3.8-1 |
| `linux-arxos-rt` | real-time (RF, SDR, wireless capture) | ArxOS tuned | 7.3.8-1 |
| `linux-arxos-zen` | gaming: huge pages always, NTSYNC built in for Windows games, sched-ext schedulers | ArxOS tuned | 7.3.8-1 |
| `linux-arxos-stable` | retired: the 7.2 stable series reached end of life upstream and gets no more security fixes | ArxOS tuned |  |

## What ARXOS adds

Every ARXOS kernel carries the same set of ARXOS additions on top of the base.
Each one is here for a reason, not for a spec sheet:

- **Live kernel patching.** Security and stability fixes can be applied to the running kernel without a reboot, so the machine stays up to date without downtime.
- **Kernel-level anonymity primitives.** The building blocks the ARXOS privacy tools rely on are compiled in: modern packet filtering, WireGuard, network and user isolation, and encrypted key storage. AnonKit and friends work at the kernel level, not bolted on top.
- **Low-level device access.** Fast, direct device input and output is enabled for the ARXOS device toolkit, including raw USB access and a high-performance I/O path. This is what lets droidB talk to hardware quickly and reliably.
- **Performance base.** ARXOS keeps a tuned performance profile: a responsive desktop scheduler, faster network throughput, a high timer rate, full preemption for low latency, a modern CPU baseline, and better memory behaviour under load. The result is a system that feels quick and stays quick.

## Kernel history

Newest first. Each entry says what changed against the kernel before it.

### linux-arxos-zen 7.3.8-1  (current)

- **Upstream base:** Linux 7.3.8
- **Released:** 2026-12
- **What changed:** Linux 7.3.8, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Gaming: huge pages always, NTSYNC built in, sched-ext. Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-zen-7.3.8-1-x86_64.pkg.tar.zst` (151.8 MB, sha256 `02bc71c64e56...`)
- **Headers:** `linux-arxos-zen-headers-7.3.8-1-x86_64.pkg.tar.zst` (42.8 MB, sha256 `46e1ca6dd4c9...`)

### linux-arxos-rt 7.3.8-1  (current)

- **Upstream base:** Linux 7.3.8
- **Released:** 2026-12
- **What changed:** Linux 7.3.8, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Real-time (PREEMPT_RT). Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-rt-7.3.8-1-x86_64.pkg.tar.zst` (157.5 MB, sha256 `6c4fc9ebc799...`)
- **Headers:** `linux-arxos-rt-headers-7.3.8-1-x86_64.pkg.tar.zst` (44.3 MB, sha256 `b82cdf579233...`)

### linux-arxos 7.3.8-1  (current)

- **Upstream base:** Linux 7.3.8
- **Released:** 2026-12
- **What changed:** Linux 7.3.8, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-7.3.8-1-x86_64.pkg.tar.zst` (151.7 MB, sha256 `f54782cd7538...`)
- **Headers:** `linux-arxos-headers-7.3.8-1-x86_64.pkg.tar.zst` (42.8 MB, sha256 `9ba067390a4f...`)

### linux-arxos-zen 7.3.7-1  (retired)

- **Upstream base:** Linux 7.3.7
- **Released:** 2026-12
- **What changed:** Linux 7.3.7, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Gaming: huge pages always, NTSYNC built in, sched-ext. Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-zen-7.3.7-1-x86_64.pkg.tar.zst` (151.7 MB, sha256 `4ed13fe50976...`)
- **Headers:** `linux-arxos-zen-headers-7.3.7-1-x86_64.pkg.tar.zst` (42.8 MB, sha256 `56d353a607b2...`)
- **Mirror:** archived on archive.org

### linux-arxos-rt 7.3.7-1  (retired)

- **Upstream base:** Linux 7.3.7
- **Released:** 2026-12
- **What changed:** Linux 7.3.7, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Real-time (PREEMPT_RT). Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-rt-7.3.7-1-x86_64.pkg.tar.zst` (157.4 MB, sha256 `e132922fe106...`)
- **Headers:** `linux-arxos-rt-headers-7.3.7-1-x86_64.pkg.tar.zst` (44.2 MB, sha256 `41e696f1c0b8...`)
- **Mirror:** archived on archive.org

### linux-arxos 7.3.7-1  (retired)

- **Upstream base:** Linux 7.3.7
- **Released:** 2026-12
- **What changed:** Linux 7.3.7, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-7.3.7-1-x86_64.pkg.tar.zst` (151.7 MB, sha256 `af663aeb91d3...`)
- **Headers:** `linux-arxos-headers-7.3.7-1-x86_64.pkg.tar.zst` (42.7 MB, sha256 `b0a7721972a7...`)
- **Mirror:** archived on archive.org

### linux-arxos-zen 7.3.6-1  (retired)

- **Upstream base:** Linux 7.3.6
- **Released:** 2026-11
- **What changed:** Linux 7.3.6, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Gaming: huge pages always, NTSYNC built in, sched-ext. Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-zen-7.3.6-1-x86_64.pkg.tar.zst` (151.6 MB, sha256 `8207214c35fc...`)
- **Headers:** `linux-arxos-zen-headers-7.3.6-1-x86_64.pkg.tar.zst` (42.8 MB, sha256 `8f5ec70e90d0...`)
- **Mirror:** archived on archive.org

### linux-arxos-rt 7.3.6-1  (retired)

- **Upstream base:** Linux 7.3.6
- **Released:** 2026-11
- **What changed:** Linux 7.3.6, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Real-time (PREEMPT_RT). Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-rt-7.3.6-1-x86_64.pkg.tar.zst` (157.4 MB, sha256 `e2ef874e2844...`)
- **Headers:** `linux-arxos-rt-headers-7.3.6-1-x86_64.pkg.tar.zst` (44.2 MB, sha256 `741e90b0a4a8...`)
- **Mirror:** archived on archive.org

### linux-arxos 7.3.6-1  (retired)

- **Upstream base:** Linux 7.3.6
- **Released:** 2026-11
- **What changed:** Linux 7.3.6, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-7.3.6-1-x86_64.pkg.tar.zst` (151.5 MB, sha256 `7f23474ae8c0...`)
- **Headers:** `linux-arxos-headers-7.3.6-1-x86_64.pkg.tar.zst` (42.7 MB, sha256 `42d704b3d78d...`)
- **Mirror:** archived on archive.org

### linux-arxos-zen 7.3.5-1  (retired)

- **Upstream base:** Linux 7.3.5
- **Released:** 2026-11
- **What changed:** Linux 7.3.5, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Gaming: huge pages always, NTSYNC built in, sched-ext. Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-zen-7.3.5-1-x86_64.pkg.tar.zst` (151.6 MB, sha256 `8beb3dce5880...`)
- **Headers:** `linux-arxos-zen-headers-7.3.5-1-x86_64.pkg.tar.zst` (42.7 MB, sha256 `7ae86ce50514...`)
- **Mirror:** archived on archive.org

### linux-arxos-rt 7.3.5-1  (retired)

- **Upstream base:** Linux 7.3.5
- **Released:** 2026-11
- **What changed:** Linux 7.3.5, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Real-time (PREEMPT_RT). Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-rt-7.3.5-1-x86_64.pkg.tar.zst` (157.3 MB, sha256 `430b71f632c2...`)
- **Headers:** `linux-arxos-rt-headers-7.3.5-1-x86_64.pkg.tar.zst` (44.2 MB, sha256 `75dd6ede0315...`)
- **Mirror:** archived on archive.org

### linux-arxos 7.3.5-1  (retired)

- **Upstream base:** Linux 7.3.5
- **Released:** 2026-11
- **What changed:** Linux 7.3.5, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-7.3.5-1-x86_64.pkg.tar.zst` (151.6 MB, sha256 `3dc847e394fd...`)
- **Headers:** `linux-arxos-headers-7.3.5-1-x86_64.pkg.tar.zst` (42.7 MB, sha256 `659e469ae85b...`)
- **Mirror:** archived on archive.org

### linux-arxos-zen 7.3.4-1  (retired)

- **Upstream base:** Linux 7.3.4
- **Released:** 2026-11
- **What changed:** Linux 7.3.4, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Gaming: huge pages always, NTSYNC built in, sched-ext. Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-zen-7.3.4-1-x86_64.pkg.tar.zst` (151.5 MB, sha256 `5ad66a102314...`)
- **Headers:** `linux-arxos-zen-headers-7.3.4-1-x86_64.pkg.tar.zst` (42.7 MB, sha256 `ab599bf3acbf...`)
- **Mirror:** archived on archive.org

### linux-arxos-rt 7.3.4-1  (retired)

- **Upstream base:** Linux 7.3.4
- **Released:** 2026-11
- **What changed:** Linux 7.3.4, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Real-time (PREEMPT_RT). Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-rt-7.3.4-1-x86_64.pkg.tar.zst` (157.2 MB, sha256 `6f654bf7e6fa...`)
- **Headers:** `linux-arxos-rt-headers-7.3.4-1-x86_64.pkg.tar.zst` (44.2 MB, sha256 `b53bf07ee89c...`)
- **Mirror:** archived on archive.org

### linux-arxos 7.3.4-1  (retired)

- **Upstream base:** Linux 7.3.4
- **Released:** 2026-11
- **What changed:** Linux 7.3.4, built and published by the ARXOS kernel pipeline: hardening gate GREEN and a boot to userspace with taint 0, lockdown in integrity mode and no kernel warning. Same ARXOS patches and settings as the previous release.
- **Kernel:** `linux-arxos-7.3.4-1-x86_64.pkg.tar.zst` (151.5 MB, sha256 `7d526286b2bb...`)
- **Headers:** `linux-arxos-headers-7.3.4-1-x86_64.pkg.tar.zst` (42.7 MB, sha256 `b99c0f53707c...`)
- **Mirror:** archived on archive.org

### linux-arxos-rt 7.3.0-1  (retired)

- **Upstream base:** Linux 7.3.0
- **Released:** 2026-10
- **What changed:** Real-time (PREEMPT_RT + rt-bore) on the newest mainline, Linux 7.3.0, with the full ARXOS hardening and privacy set carried forward: forced-threaded IRQs, 1000 Hz, lockdown, IMA, strict IOMMU, memory zeroing on allocation and free, live patching, and the kernel-level network privacy additions. No LTO (RT and LTO do not mix). Supersedes the 7.2.5 real-time build.
- **Kernel:** `linux-arxos-rt-7.3.0-1-x86_64.pkg.tar.zst` (156.2 MB, sha256 `0edb11eb3aad...`)
- **Headers:** `linux-arxos-rt-headers-7.3.0-1-x86_64.pkg.tar.zst` (44.3 MB, sha256 `200db849a659...`)
- **Mirror:** archived on archive.org

### linux-arxos-stable 7.2.13-1  (retired)

- **Upstream base:** Linux 7.2.13
- **Released:** 2026-10
- **What changed:** New flavor: the newest release of the stable 7.2 series, Linux 7.2.13, with the same tuning as linux-arxos (BORE scheduler, ThinLTO, 1000 Hz, x86-64-v3), the full ARXOS hardening set and the kernel-level network privacy additions. Choose it when you value fewer changes over the newest features.
- **Kernel:** `linux-arxos-stable-7.2.13-1-x86_64.pkg.tar.zst` (161.3 MB, sha256 `a2d0b843c00f...`)
- **Headers:** `linux-arxos-stable-headers-7.2.13-1-x86_64.pkg.tar.zst` (42.4 MB, sha256 `cb7bd50abfca...`)
- **Mirror:** archived on archive.org

### linux-arxos 7.3.0-1  (retired)

- **Upstream base:** Linux 7.3.0
- **Released:** 2026-10
- **What changed:** Moves the default kernel to the newest mainline, Linux 7.3.0. Keeps the BORE scheduler, ThinLTO, 1000 Hz and the x86-64-v3 baseline with the full ARXOS hardening set (lockdown, IMA, strict IOMMU, memory zeroing on allocation and free, live patching), and adds kernel-level network privacy: link-layer MAC rewrite and filtering, NAT and redirect for the transparent proxy, packet logging for AnonKit, SYN cookies, reverse-path filtering and IPv6 privacy support.
- **Kernel:** `linux-arxos-7.3.0-1-x86_64.pkg.tar.zst` (150.5 MB, sha256 `4c835f09d646...`)
- **Headers:** `linux-arxos-headers-7.3.0-1-x86_64.pkg.tar.zst` (42.8 MB, sha256 `e636c94a433a...`)
- **Mirror:** archived on archive.org

### linux-arxos-rt 7.2.5-1  (retired)

- **Upstream base:** Linux 7.2.5
- **Released:** 2026-09
- **What changed:** Real-time (PREEMPT_RT + BORE) rebased onto Linux 7.2.5 with the full ARXOS hardening set: latest upstream security fixes, forced-threaded IRQs, RCU boost, 1000 Hz, plus lockdown, IMA, IOMMU-strict, init-on-alloc/free and live patching. No LTO (RT and LTO do not mix).
- **Kernel:** `linux-arxos-rt-7.2.5-1-x86_64.pkg.tar.zst` (154.1 MB, sha256 `d8c1898c86aa...`)
- **Headers:** `linux-arxos-rt-headers-7.2.5-1-x86_64.pkg.tar.zst` (43.8 MB, sha256 `028d94e7be6f...`)
- **Mirror:** archived on archive.org

### linux-arxos 7.2.5-1  (retired)

- **Upstream base:** Linux 7.2.5
- **Released:** 2026-09
- **What changed:** Rebased onto Linux 7.2.5 with the full ARXOS performance and hardening set carried forward: latest upstream security fixes, tuned scheduler, full preemption, 1000 Hz, ThinLTO, plus lockdown, IMA, IOMMU-strict, init-on-alloc/free and live patching.
- **Kernel:** `linux-arxos-7.2.5-1-x86_64.pkg.tar.zst` (149.5 MB, sha256 `cb33dd21c5bd...`)
- **Headers:** `linux-arxos-headers-7.2.5-1-x86_64.pkg.tar.zst` (42.4 MB, sha256 `3126622fd8d5...`)
- **Mirror:** archived on archive.org

### linux-arxos-rt 7.2.0-2  (retired)

- **Upstream base:** Linux 7.2.0 (ArxOS realtime build)
- **Released:** 2026-09
- **What changed:** Real-time build (PREEMPT_RT) with the same 7.2.0-2 delta as the default flavor: DEATHSTROKE and hardening (memory wiped on free and alloc, hibernation disabled, IMA measured boot, IOMMU strict, kernel lockdown in integrity mode from early boot, restricted dmesg) plus live kernel patching. Bounded, predictable latency for RF, SDR, and wireless capture.
- **Kernel:** `linux-arxos-rt-7.2.0-2-x86_64.pkg.tar.zst` (154.2 MB, sha256 `4ef820317eae...`)
- **Headers:** `linux-arxos-rt-headers-7.2.0-2-x86_64.pkg.tar.zst` (43.8 MB, sha256 `be815470db79...`)
- **Mirror:** archived on archive.org

### linux-arxos 7.2.0-2  (retired)

- **Upstream base:** Linux 7.2.0 (ArxOS tuned)
- **Released:** 2026-09
- **What changed:** Adds the DEATHSTROKE and hardening delta: memory wiped on free and on alloc, hibernation disabled so no plaintext key lands in swap, IMA measured boot, IOMMU enforced in strict mode, kernel lockdown in integrity mode from early boot, restricted dmesg, and live kernel patching. Rebased on the latest 7.2.0 base with the full ArxOS tune set.
- **Kernel:** `linux-arxos-7.2.0-2-x86_64.pkg.tar.zst` (149.7 MB, sha256 `45bb7e593f20...`)
- **Headers:** `linux-arxos-headers-7.2.0-2-x86_64.pkg.tar.zst` (42.4 MB, sha256 `f4e7deac0d2d...`)
- **Mirror:** archived on archive.org

### linux-arxos-rt 7.2.0-1  (retired)

- **Upstream base:** Linux 7.2.0 (ArxOS realtime build)
- **Released:** 2026-08
- **What changed:** Real-time flavor: PREEMPT_RT + BORE. Same ArxOS tuning and the same offensive/defensive tool support as linux-arxos, but with hard real-time preemption (bounded worst-case latency, threaded IRQs) for RF, SDR, and wireless capture where timing must be exact. Trades a little raw throughput for predictable latency; linux-arxos stays the default daily driver.
- **Kernel:** `linux-arxos-rt-7.2.0-1-x86_64.pkg.tar.zst` (147.5 MB, sha256 `f6ce34664c0b...`)
- **Headers:** `linux-arxos-rt-headers-7.2.0-1-x86_64.pkg.tar.zst` (37.5 MB, sha256 `de8cc8546ccf...`)
- **Mirror:** archived on archive.org

### linux-arxos 7.2.0-1  (retired)

- **Upstream base:** Linux 7.2.0
- **Released:** 2026-08
- **What changed:** Rebased onto the newer upstream (Linux 7.2.0). Carries the full ARXOS tune set unchanged: live patching, kernel-level anonymity primitives, low-level device access, and the tuned performance base.
- **Kernel:** `linux-arxos-7.2.0-1-x86_64.pkg.tar.zst` (149.5 MB, sha256 `361410e6973e...`)
- **Headers:** `linux-arxos-headers-7.2.0-1-x86_64.pkg.tar.zst` (37.7 MB, sha256 `40b97f609efe...`)
- **Mirror:** archived on archive.org

### linux-arxos 7.1.3-1  (retired)

- **Upstream base:** Linux 7.1.3
- **Released:** 2026-07
- **What changed:** First kernel of this ARXOS line. Established the ARXOS tune set over the tuned base. Superseded by 7.2.0-1.
- **Kernel:** `linux-arxos-7.1.3-1-x86_64.pkg.tar.zst` (archived; hash restored when re-published)
- **Mirror:** archived on archive.org

## Images (ISOs)

| Edition | Version | Released | Status |
| --- | --- | --- | --- |
| `slim` | 0.0.1 | 2026-09 | retired |

Newest first. ISOs live on R2 (primary) and archive.org (mirror); they are
too large for GitHub Releases.

### ArxOS 0.0.1 (slim)  (retired)

- **Base:** ArxOS tuned
- **Released:** 2026-09
- **What changed:** First public ArxOS release. Slim image: a lean base with the ArxOS toolkit built in; add the security arsenal on demand with arx after install. linux-arxos 7.2.5-1, zram baked in. KNOWN ISSUE (fixed in 0.0.2): the login screen can reject the password set during installation. You do not need to reinstall — set a new password from the boot menu (see arxos.uk/docs#recovery), then run arx update. Retired from the Cloudflare R2 CDN on 2026-11-09 and preserved on archive.org; download it there.
- **Image:** `arxos-0.0.1.iso` (3.93 GB, sha256 `18d87568b4e2...`)
- **Mirror:** archived on archive.org

## Getting a kernel

On ARXOS, use the Control Center Kernels panel, or the command line:

```
arxos-kernel list    linux-arxos      # every version, newest first
arxos-kernel latest  linux-arxos      # the newest version
arxos-kernel install linux-arxos      # install the latest
arxos-kernel install linux-arxos 7.1.3-1   # roll back to a specific version
```

The current kernel downloads from R2; older versions come from the full history.
Every download is checked against the sha256 in this manifest before it installs.

## Mirroring and automation

Every release is copied to archive.org as a durable second home, entirely in the
cloud — nothing depends on a maintainer's connection or upload speed.

- **`tools/mirror-to-archive.py`** downloads each release from its primary source
  (GitHub Releases for kernels, R2 for ISOs), verifies or computes the SHA-256,
  uploads it to a per-release archive.org item, and writes the archive.org URL
  back into the manifest. It is idempotent: anything already mirrored is skipped,
  so re-running only fills the gaps.
- **`.github/workflows/mirror-archive.yml`** runs that script on a GitHub runner
  (manual dispatch or on schedule) using the `IA_ACCESS_KEY` / `IA_SECRET_KEY`
  repository secrets.
- **`cron-worker/`** is a Cloudflare Worker that triggers the workflow on a cron,
  so the mirror stays in sync automatically. See `cron-worker/README.md`.

Publishing a new release updates the manifest, which the mirror then picks up:

- **Kernel:** `update-manifest.py` (run by the kernel publish step).
- **ISO:** upload the image to R2, then `update-isos.py --version X --file arxos-X.iso --changes "..."`.

A live, always-current view of every release is at
**<https://arxos.uk/releases.html>**.

