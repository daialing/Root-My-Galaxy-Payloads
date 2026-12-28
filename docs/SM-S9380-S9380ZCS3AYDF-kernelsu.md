# SM-S9380 / S9380ZCS3AYDF — KernelSU v3.3.2 + HMA-OSS DEFEX allow-list

Samsung-patched KernelSU **v3.3.2** (versionCode 32767, manager UAPI 7) for
the Galaxy S25 Ultra China `SM-S9380` (`pa3q`), firmware `S9380ZCS3AYDF`,
kernel `6.6.30-android15-8-2179374-abogkiS9380ZCS3AYDF-4k`.

Built on top of the official KernelSU `v3.3.2` tarball with the Samsung
KDP/RKP/DEFEX port and a **narrow read-only DEFEX allow-list for the
HMA-OSS Zygisk module** (`/data/adb/modules/hma_oss_zygisk/**`).

## Artifacts

| File | Size | SHA-256 |
| --- | ---: | --- |
| `kernelsu/android15-6.6_kernelsu-S9380ZCS3AYDF-kdp.ko` | 5,072,288 | `3bb44ef3cf2dbf6f9fd2d12cc385aac46951ba2e2eaee6504a4b76ed028df52c` |
| `kernelsu/ksud-S9380ZCS3AYDF-kdp` | 6,197,112 | `74ad3f4c00c876705d2b31243055ebc13ef5ff0465056d546512b3cbdd48d626` |

The `ksud` binary embeds the `.ko` above as its `android15-6.6_kernelsu.ko`
asset (late-load). Module vermagic:
`6.6.30-android15-8-2179374-abogkiS9380ZCS3AYDF-4k SMP preempt mod_unload modversions aarch64`.
The kernel module was audited with `check_symbol` against the DDK
`android15-6.6` `vmlinux` (all undefined symbols resolved).

Build flags: `CONFIG_KSU=m CONFIG_KSU_SAMSUNG_KDP=y CONFIG_KSU_SAMSUNG_RKP=y
CONFIG_KSU_SAMSUNG_DEFEX=y CONFIG_KSU_SAMSUNG_NO_PATCH_TEXT=y` with the
`android15-6.6` DDK (clang r510928). `ksud --version` reports `0.0.0 (uapi: 7)`
because the tarball has no git metadata (cosmetic only).

## Patch order (clean KernelSU v3.3.2 tree)

```sh
git apply kernelsu/patches/KernelSU-v3.3.2-samsung-kdp-rkp-defex.patch
git apply kernelsu/patches/KernelSU-v3.3.2-hma-defex.patch
```

1. `KernelSU-v3.3.2-samsung-kdp-rkp-defex.patch` — ports the Samsung
   KDP/RKP/DEFEX support from `KernelSU-v3.2.5-samsung-kdp-rkp-defex.patch`
   to v3.3.2 (`kernel/compat/samsung_{kdp,defex}.c`, `kernel/include/ksu_samsung_kdp.h`,
   `kernel/Kbuild`, `kernel/core/init.c`, `kernel/feature/sucompat.c`,
   `kernel/hook/**`, `kernel/policy/app_profile.c`) and updates `ksud`
   (`userspace/ksud/src/late_load.rs`: `init_event::run_stage("post-fs-data", wait)`
   so `zygiskd` is started by late-load; `userspace/ksud/src/utils.rs`:
   `stage_daemon_from()` / `finish_install()`).
2. `KernelSU-v3.3.2-hma-defex.patch` — the HMA-OSS DEFEX allow-list in
   `kernel/compat/samsung_defex.c` (see below).

## HMA-OSS DEFEX allow-list

The HMA-OSS Zygisk module (`frknkrc44/HMA-OSS`, `oss-179`, loaded by Zygisk
Next `1.5.3`) runs its loader inside `ch_zygote` (zygote64). Before hooking,
it opens:

- `/data/adb/modules/hma_oss_zygisk/packages` with `O_PATH` (`0x204000`), and
- `/data/adb/modules/hma_oss_zygisk/classes.dex` read-only.

Samsung DEFEX `task_defex_enforce` rejects both as "Immutable root violation"
and the loader aborts with `!(fd != -1)`, killing `ch_zygote` (zygote crash
loop). The `task_defex_enforce` kprobe in `samsung_defex.c` therefore clears
the task argument (`regs->regs[0] = 0`) for a read-only access that satisfies
**all** of:

- `task == current` and `current_uid() == 0`
- `current->comm` is `"ch_zygote"`
- `(f_flags & O_ACCMODE) == O_RDONLY` (this includes `O_PATH` opens)
- `d_path()` is `/data/adb/modules/hma_oss_zygisk` itself or below it
  (prefix match with a `/` or NUL boundary)

Nothing else under `/data/adb/modules/` is allowed (not `zygisksu`,
`zygisk_lsposed`, `bindhosts`, `meta-overlayfs`), writes are never allowed,
and the existing KSU-domain bypass is unchanged. Hits are logged with
`pr_info_ratelimited("ksu_samsung_defex: hma ch_zygote path=%s flags=%#x ro=%d")`.

History: v7 allowed only the exact `…/packages` directory; v8 widened to the
`…/packages` prefix; v9 (this branch) widened to the
`/data/adb/modules/hma_oss_zygisk` module directory because the loader also
reads `classes.dex` in the module root.

Device verification (SM-S9380, 2026-12-27, v9): `dmesg` shows
`ksu_samsung_defex: hma ch_zygote path=/data/adb/modules/hma_oss_zygisk/packages flags=0x204000 ro=1`
and **zero** `[DEFEX] Immutable root violation` lines; `zygiskd` reports
`loaded 2 64bit zygisk module(s)` (LSPosed + HMA-OSS) and HMA logs
`HMA service initialized in mode 1` in `system_server` with no `ch_zygote`
aborts. This allow-list is not part of the payload feed
(`support/targets-v3.json`) at this time.
