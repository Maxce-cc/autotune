# VODKA Auto Config

A utility for automatic PC hardware detection and optimal **VODKA** (`vodka.exe` / `vodka-launcher.exe`) configuration generation.

## Quick Start

1. Run **[auto-tune.bat](auto-tune.bat)**.
2. The script displays the full diagnostic process step-by-step in the console:
   - `[1/5]` **CPU** — model, physical cores, and logical threads;
   - `[2/5]` **RAM** — total system memory;
   - `[3/5]` **GPU** — model, vendor (`NVIDIA` / `AMD` / `INTEL`), and exact VRAM (via `nvidia-smi`, Windows Registry, and WMI);
   - `[4/5]` **Display** — primary screen resolution and Ultrawide detection;
   - `[5/5]` **Profile Calculation** — computes optimal settings for the detected hardware.
3. At the end, choose **`[Y/N]`**:
   - **`Y`** — automatically locate `vodka-launcher.exe`, replace the active launcher configs (`settings.ini`, `settings.xml`, and `launcher-config.json` in `%APPDATA%\app.skuza.vodka`), and copy `play-auto-optimized.bat` into the launcher directory;
   - **`N`** — keep the generated files in the current folder without modifying launcher configs.

## Generated Files

Running `auto-tune.bat` creates the following files in the same folder:

- **`settings.ini`** — VODKA `[picture]` settings (`upscaler`, `upscaler_mode`, `frame_generator`, `frame_generation`, `reflex`).
- **`settings.xml`** — in-game graphics and video settings (`LOW` / `MEDIUM` / `HIGH` / `ULTRA` preset, anisotropic filtering, grass & LOD scaling, RT shadows, water reflections, VRS, resolution, and FPS limit).
- **`launcher-config.json`** — configuration for `vodka-launcher.exe` (`console`, `streamBudget`, `resolution`, `subrenderWorkers`, `rt`, `ultrawide`, `useMfgUnlocker`, etc.).
- **`play-auto-optimized.bat`** — ready-to-use direct launch script for `vodka.exe` with tuned `LARP_*` environment variables (`LARP_DSTORAGE_WORKERS`, `LARP_DSTORAGE_STAGING_MB`, `LARP_AUDIO_LOCK`, `LARP_HOST_FLOAT`, etc.).
- **`hardware-report.txt`** — summary report of detected hardware and selected settings.

## Tuning Logic

- **GPU & Upscaler:**
  - `NVIDIA RTX` → `dlss` + `MFG-Unlocker` + `reflex = boost` + hardware RT (when VRAM is sufficient); RTX 5070/5080/5090 enables `3x` Frame Generation;
  - `NVIDIA GTX` / `AMD` → `fsr`;
  - `Intel` → `xess`.
- **VRAM, Console Profile & In-Game Preset:**
  - `≥ 15 GB` → `series-x`, `stream-budget 6800 MB`, `quality`, `ULTRA` preset;
  - `11–14.9 GB` → `series-x`, `stream-budget 5200 MB`, `quality`, `HIGH` preset;
  - `9.5–10.9 GB` → `series-s`, `stream-budget 4400 MB`, `balanced` (`performance` at 1440p/4K), `HIGH` preset;
  - `7.5–9.4 GB` → `series-s`, `stream-budget 3800 MB`, `performance`, `MEDIUM` preset;
  - `< 7.5 GB` → `series-s`, `stream-budget 2600 MB`, `performance`, `LOW` preset (RT and Frame Generation disabled).
- **CPU & RAM:** automatically scales `subrenderWorkers`, `LARP_DSTORAGE_WORKERS`, and `LARP_DSTORAGE_STAGING_MB`.

## Security & Transparency

- **100% plain-text scripts:** there are no compiled `.exe` or `.dll` files in this repository — only readable `.bat` scripts (`auto-tune.bat`, `play-auto-optimized.bat`) and text configs (`.ini`, `.xml`, `.json`).
- **Offline only:** neither `auto-tune.bat` nor `play-auto-optimized.bat` makes any network requests, downloads files, or sends data anywhere.
- **No silent changes:** `auto-tune.bat` only reads hardware info (`Get-CimInstance` / `nvidia-smi`), generates configs in its own folder, and asks `[Y/N]` before copying anything to `%APPDATA%\app.skuza.vodka`. Choosing `N` leaves your launcher untouched so you can inspect the generated files first.

## Benchmarks (Before / After)

> Fill in with your real measurements on the same scene and resolution:

| Test System | Xeon E5-2670 v3 / RTX 3080 / 32 GB / 1080p | same |
| **Avg FPS** | 24 - 30 | 16 - 18 |
| **1% Low FPS** | 9 | 3 |
| **VRAM Usage** | 6 | 8 |

