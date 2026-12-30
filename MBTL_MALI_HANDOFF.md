# Handoff & Continuation Guide — `mbtl-native-mali`

Repository: `https://github.com/voxasss30-dotcom/mbtl-native-mali`  
Target game: **MELTY BLOOD: TYPE LUMINA** (`01001E30126A0000`, v1.4.6, `main` build `9e47b9fa25c29c68a34782283ae10960`)  
Target device: **Infinix Hot 60 Pro+** (MediaTek Helio G200, ARM Mali-G57 MC2, 8 GB RAM, Android 15 / XOS 15.1, no Turnip driver)

## What Is Done
- Cloned `igawa6/peanuts-native` (includes `friends.play-history-key` handling in `engine/peanuts/net/pn_friends.c`) into `voxasss30-dotcom/mbtl-native-mali` without touching `chocolate-doom` or any other repo.
- Added official MBTL profile from `davdxpx/peanuts-kits/kits/01001E30126A0000` into `games/01001E30126A0000/` and Mali-tuned kit into `kits/mbtl-mali/`.
- Tuned `kits/mbtl-mali/profile/runtime.toml` (`push_desc_qcom_old = false`, `sparse_textures = "off"`, `thread_pacing = "balanced"`, `thermal_cap_30fps = false`).
- Added verified `DM_VK_*` presets: `kits/mbtl-mali/env-mali-perf.txt` and `kits/mbtl-mali/env-mali-safe.txt`.
- Added `.github/workflows/mbtl-mali-apk.yml` to build `dev.nxnative.android.mbtlmali` (`-PnxGames=01001E30126A0000 -PnxGenericHost=false -PnxPackEngine=fake`).

## Important Technical Note for Next Steps
- The current CI workflow uses `-PnxPackEngine=fake` so the **launcher + Readiness check + Mali-G57 Vulkan host** APK compiles fast and verifies compatibility on the Infinix Hot 60 Pro+ first.
- To enable full **on-device NSP/XCI/NSZ import & shader packing**, the next stage needs `scripts/ondevice-stage.sh <work dir> zbic` (builds Android Python 3.14, `libdmsh_xlate.so`, `libSPIRV-Tools-shared.so`, `libzbicdec.so`, `libunoodle.so`, etc.) and `-PnxPackStage=<work dir>/stage`.
- On **Mali-G57 MC2**, first run **Readiness check -> Copy report** in the APK and verify:
  1. `ext.VK_EXT_map_memory_placed` / `placed.unadvertised` / `memory.fdAlias`
  2. `textureCompressionBC` (if false, a BCn GPU decode fallback is needed in `vka_tex.c`)
  3. Vulkan API version and driver ID (`VK_DRIVER_ID_ARM_PROPRIETARY`)

## Continuation Prompt for a New AI Conversation
```text
Lanjutkan proyek https://github.com/voxasss30-dotcom/mbtl-native-mali
(JANGAN menyentuh repo chocolate-doom atau repo lain!).

Konteks:
- Target game: Melty Blood: Type Lumina (01001E30126A0000, v1.4.6)
- Target HP: Infinix Hot 60 Pro+ (MediaTek Helio G200, ARM Mali-G57 MC2,
  8 GB RAM, Android 15 / XOS 15.1, tanpa driver Turnip)
- Fondasi: igawa6/peanuts-native + games/01001E30126A0000 + kits/mbtl-mali/
- Preset env: kits/mbtl-mali/env-mali-perf.txt & env-mali-safe.txt
- CI APK: .github/workflows/mbtl-mali-apk.yml

Tugas berikutnya:
1. Cek hasil workflow GitHub Actions MBTL Native Mali APK dan perbaiki jika ada error build.
2. Minta/analisis hasil Readiness check (Copy report) dari Infinix Hot 60 Pro+.
3. Jika Readiness menunjukkan `placed`/`fdAlias` OK dan BCn perlu fallback,
   implementasikan perbaikan yang diperlukan di engine/gfx/vk_android/.
4. Aktifkan on-device packer stage penuh via scripts/ondevice-stage.sh agar
   import NSP/XCI/NSZ + prod.keys + firmware benar-benar berjalan di HP.
```
