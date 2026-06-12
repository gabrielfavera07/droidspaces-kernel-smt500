# Droidspaces Kernel — Samsung Galaxy Tab A7 (SM-T500)

A custom **LineageOS 23.2** kernel for the **Samsung Galaxy Tab A7 Wi-Fi (SM-T500 · `gta4lwifi` · SoC SM6115 "Bengal" · Adreno 610)** that enables the Linux namespaces required by **[Droidspaces](https://github.com/ravindu644/Droidspaces-OSS)** — **without breaking audio, Wi-Fi, or GPU.**

> TL;DR: stock LineageOS kernel can't run Droidspaces (no `PID_NS`/`IPC_NS`). The naive "just enable the namespaces" rebuild **breaks audio and Wi-Fi**. This kernel keeps everything working by fixing **three subtle ABI struct-layout bugs**. As far as I know, this is the first Droidspaces-complete kernel for this device with audio + Wi-Fi + GPU all alive.

---

## Why this exists

[Droidspaces](https://github.com/ravindu644/Droidspaces-OSS) runs **native Linux containers on Android**. It requires `CONFIG_PID_NS` + `CONFIG_IPC_NS`, which the stock LineageOS kernel ships **disabled**.

You can't just flip them on and rebuild, because the `/vendor` audio (`q6`/`apr`/`bolero`/`wcd`) and Wi-Fi (`qca_cld3`) modules are **prebuilt DLKMs** compiled with Google's internal Clang (`r563880c`) **+ CFI + LTO + MODVERSIONS**. Those CRCs are **unreproducible** with public toolchains, so the modules refuse to load on a freshly built kernel.

The usual workarounds are: match the exact toolchain (impossible — it's internal), or disable `MODVERSIONS` and **lose audio/Wi-Fi**. This kernel does neither.

---

## The interesting part — three ABI bugs

Turning `MODVERSIONS=n` bypasses the CRC check, but it also **silently hides three `struct` layout mismatches** between the prebuilt modules and a differently-built kernel. Each was diagnosed and fixed:

| # | Config | Struct affected | Symptom | Fix |
|---|--------|-----------------|---------|-----|
| **1** | `HAVE_ARCH_PREL32_RELOCATIONS` | `struct kernel_symbol` (8 vs 16 bytes) | `__ksymtab` read with the wrong stride → empty symbol names → `exports duplicate symbol` | Force PREL32 **off** to match the stock 16-byte layout |
| **2** | `SYSVIPC` (pulled in by `IPC_NS`) | `task_struct` (adds `sysvsem`/`sysvshm` **mid-struct**) | `cred` / `comm` / `nsproxy` offsets shift → modules read garbage from `current->...` | Move the SYSVIPC block to the **end** of `task_struct` |
| **3** | `CFI_CLANG` | `struct module` (drops the `cfi_check` field) | non-CFI kernel reads `mod->init` at the **wrong offset** → `module_init()` becomes a **no-op** → no platform driver ever registers → **ADSP never boots, Wi-Fi HAL returns "Status 9"** | Keep `cfi_check` in `struct module` as padding |

Bug #3 is the killer: the modules **load fine** (correct names, no symbol errors) but their `init()` silently does nothing, so audio and Wi-Fi die with no obvious error. It's not in any guide — it's raw `struct`-level kernel debugging.

The patches: `fix_taskstruct.py` (#2), `fix_module_struct.py` (#3), and an inline Kconfig patch for #1 — all in [`.github/workflows/build.yml`](.github/workflows/build.yml).

---

## Result

- ✅ `CONFIG_PID_NS` + `CONFIG_IPC_NS` → **Droidspaces passes every requirement check**
- ✅ Audio — ADSP online, `bengal-qrd-snd-card`, 48 PCM devices
- ✅ Wi-Fi — `wlan0` up
- ✅ GPU — Turnip (Mesa Vulkan ICD `freedreno`, Vulkan 1.3) on the Adreno 610
- ✅ `CONFIG_DEVTMPFS` → Droidspaces "hardware access mode"
- ✅ Identical `vermagic` to stock · **100% reversible** (only `boot` is touched)

---

## Requirements

- Samsung **Galaxy Tab A7 Wi-Fi (SM-T500)** — codename `gta4lwifi`
- **LineageOS 23.2** (Android 16) — see the compatibility note below
- **Magisk** (root) + unlocked bootloader

---

## How to flash

> ⚠️ **Read the disclaimer first. Flashing a kernel can bootloop your tablet.**

The kernel is shipped as `Image.gz` in [**Releases**](../../releases). Recommended method (root + Magisk, preserves your Magisk-patched ramdisk):

```bash
# on the device, as root (su)
MB=/data/adb/magisk/magiskboot

# 1. back up your CURRENT boot (your safety net!)
dd if=/dev/block/by-name/boot of=/sdcard/boot-backup.img

# 2. unpack it, swap in the new kernel, repack
mkdir -p /data/local/tmp/rp && cd /data/local/tmp/rp
cp /sdcard/boot-backup.img boot.img
$MB unpack boot.img
gunzip -c /sdcard/Image.gz > kernel       # the Image.gz from Releases
$MB repack boot.img new-boot.img

# 3. flash
dd if=new-boot.img of=/dev/block/by-name/boot
reboot
```

**To restore:** `dd if=/sdcard/boot-backup.img of=/dev/block/by-name/boot` and reboot.

After booting, verify:
```bash
zcat /proc/config.gz | grep -E 'CONFIG_PID_NS=|CONFIG_IPC_NS='
cat /proc/asound/cards          # should list bengal-qrd-snd-card
```
Then install the Droidspaces app and run **Settings → Check Requirements** — everything should be green.

---

## Build from source

Everything builds on **GitHub Actions** (no local toolchain needed). The workflow:

1. clones `LineageOS/android_kernel_samsung_sm6115` @ `lineage-23.2`, checks out commit `2e673e4df899`
2. clones **proton-clang**
3. applies: vermagic patch, `__cfi_slowpath` stub, the PREL32 Kconfig patch, `fix_taskstruct.py`, `fix_module_struct.py`
4. uses the device's own `/proc/config.gz` as the base config, with `MODVERSIONS` off and `PID_NS`/`IPC_NS`/`SYSVIPC`/`DEVTMPFS` on
5. builds `Image.gz` and pushes it to the `build-output` branch

Fork it, push, grab `Image.gz` from `build-output`.

---

## ⚠️ Disclaimer

This is provided **as-is, with no warranty**. Flashing a custom kernel can **bootloop or soft-brick** your device. **Always back up your current `boot` partition first.** You do this entirely at your own risk. I am not responsible for anything that happens to your tablet.

## Compatibility note

This kernel pairs with the `/vendor` DLKMs of a specific LineageOS build (kernel commit `2e673e4df899`, ~build 20260519). A substantially newer LineageOS build may ship different vendor modules and need a rebuild — fork and rebuild via the workflow if so.

## Credits

- **[Droidspaces](https://github.com/ravindu644/Droidspaces-OSS)** by ravindu644 — the container runtime this enables
- **[LineageOS](https://github.com/LineageOS/android_kernel_samsung_sm6115)** — kernel source
- **[proton-clang](https://github.com/kdrag0n/proton-clang)** by kdrag0n — toolchain
- ABI archaeology + this kernel: **gabrielfavera07**

## License

GPL-2.0 — inherited from the Linux kernel. Full source / build recipe is in this repo (the workflow + patches).
