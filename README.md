# autotune
# VODKA Auto Config

Утилита для автоматического определения характеристик ПК и генерации оптимальных настроек для **VODKA** (`vodka.exe` / `vodka-launcher.exe`).

## Быстрый старт

1. Запустите **[auto-tune.bat](auto-tune.bat)**.
2. Скрипт пошагово отобразит в консоли процесс диагностики:
   - `[1/5]` **Процессор** — модель, физические ядра и логические потоки;
   - `[2/5]` **ОЗУ** — общий объём оперативной памяти;
   - `[3/5]` **Видеокарта** — модель, производитель (`NVIDIA` / `AMD` / `INTEL`) и точный объём VRAM (через `nvidia-smi`, реестр Windows и WMI);
   - `[4/5]` **Монитор** — разрешение экрана и проверка на Ultrawide;
   - `[5/5]` **Подбор профиля** — расчёт оптимальных параметров под обнаруженное железо.
3. В конце скрипт предложит выбор **`[Y/N]`**:
   - **`Y`** — автоматически найти `vodka-launcher.exe`, заменить рабочие конфиги лаунчера (`settings.ini` и `launcher-config.json` в `%APPDATA%\app.skuza.vodka`) и скопировать `play-auto-optimized.bat` в папку с лаунчером;
   - **`N`** — сохранить сгенерированные файлы только в текущей папке без замены конфигов лаунчера.

## Сгенерированные файлы

После запуска `auto-tune.bat` в этой же папке создаются:

- **`settings.ini`** — настройки графики `[picture]` (`upscaler`, `upscaler_mode`, `frame_generator`, `frame_generation`, `reflex`).
- **`launcher-config.json`** — конфигурация для `vodka-launcher.exe` (`console`, `streamBudget`, `resolution`, `subrenderWorkers`, `rt`, `ultrawide`, `useMfgUnlocker` и т.д.).
- **`play-auto-optimized.bat`** — готовый батник прямого запуска `vodka.exe` с оптимальными переменными окружения `LARP_*` (`LARP_DSTORAGE_WORKERS`, `LARP_DSTORAGE_STAGING_MB`, `LARP_AUDIO_LOCK`, `LARP_HOST_FLOAT` и др.).
- **`hardware-report.txt`** — текстовый отчёт с параметрами железа и выбранными настройками.

## Логика подбора настроек

- **GPU и апскейлер:**
  - `NVIDIA RTX` → `dlss` + `MFG-Unlocker` + `reflex = boost` + аппаратный RT (при достаточном VRAM); на RTX 5070/5080/5090 включается `3x` генерация кадров;
  - `NVIDIA GTX` / `AMD` → `fsr`;
  - `Intel` → `xess`.
- **VRAM и профиль консоли:**
  - `≥ 15 GB` → `series-x`, `stream-budget 6800 MB`, `quality`;
  - `11–14.9 GB` → `series-x`, `stream-budget 5200 MB`, `quality`;
  - `9.5–10.9 GB` → `series-s`, `stream-budget 4400 MB`, `balanced` (`performance` в 1440p/4K);
  - `7.5–9.4 GB` → `series-s`, `stream-budget 3800 MB`, `performance`;
  - `< 7.5 GB` → `series-s`, `stream-budget 2600 MB`, `performance`, без RT и генерации кадров.
- **CPU и ОЗУ:** автоматически масштабируются `subrenderWorkers`, `LARP_DSTORAGE_WORKERS` и `LARP_DSTORAGE_STAGING_MB`.
