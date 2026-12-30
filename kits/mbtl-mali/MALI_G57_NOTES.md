# Melty Blood: Type Lumina (`01001E30126A0000`) — Mali-G57 MC2 Guide

**Target device:** Infinix Hot 60 Pro+ (MediaTek Helio G200: 2x Cortex-A76 @ 2.2 GHz + 6x Cortex-A55 @ 2.0 GHz, GPU ARM Mali-G57 MC2, 8 GB RAM, Android 15 / XOS 15.1)

## Bring Your Own Game Files
This repository contains **NO** copyrighted game code, NSP/XCI/NSZ dumps, firmware, or `prod.keys`.
Supply your own legally dumped copy of:
- `MELTY BLOOD: TYPE LUMINA` (`01001E30126A0000`, update **v1.4.6**, `main` build `9e47b9fa25c29c68a34782283ae10960`)
- Your own `prod.keys` and Switch firmware dump

## Key Findings for Mali-G57 MC2
From upstream `app/README.md` ("GPUs other than Adreno (Mali and others)"):
1. **Placed memory maps (`VK_EXT_map_memory_placed`) / `fd_alias`:** Required for the GPU to see guest memory. Without either, games run with audio and a black screen. Run the app's **Readiness check -> Copy report** first on the Infinix Hot 60 Pro+.
2. **BC textures (`textureCompressionBC`):** Mali-G57 typically reports `textureCompressionBC` as unsupported. If MBTL uses BC1-BC7 textures, the Readiness report will flag it immediately; a GPU decode fallback pass would be the next step.
3. **Shaders:** MBTL is very lightweight — **79 shaders total** (38 vertex, 41 pixel, **0 compute**), ~1.5 GB RAM peak on Snapdragon/Turnip at 60 FPS.
4. **Driver:** Do **not** install Turnip drivers on Helio G200 / Mali-G57 MC2 (Turnip is Adreno/Snapdragon only). Always use the system ARM Mali Vulkan driver.

## Testing Workflow on Infinix Hot 60 Pro+
1. Open the app and run **Readiness check**, then tap **Copy report** and save/share it.
2. Import your own `prod.keys`, firmware, and MBTL v1.4.6 dump.
3. Start with `kits/mbtl-mali/env-mali-perf.txt` copied to `Android/data/<package>/files/env.txt`.
4. If you see a black screen or crash, switch to `kits/mbtl-mali/env-mali-safe.txt`.
5. Capture logs with `adb logcat -d > mbtl_logcat.txt` for iterative optimization.
