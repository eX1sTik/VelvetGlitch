# Velvet Glitch — VST3 / AU Plugin (JUCE 7.0.12 · Wine & Linux Ready)

Это полноценный C++ / JUCE 7.0.12 проект аудио-плагина **Velvet Glitch** для **Ableton Live** (Windows VST3 с поддержкой **Wine**, нативный **Linux VST3**, macOS VST3/AU, Standalone) со всеми текущими настройками пресета **Neo-Soul Velvet**.

## Почему эта сборка работает на Linux из-под Wine
1. **JUCE 7.0.12 (GDI / Software Renderer)** вместо JUCE 8 Direct2D 1.3 — в Wine не реализован Direct2D 1.3 / DXGI VBlank, из-за чего плагины на JUCE 8 падают или не открываются.
2. **Статическая линковка MSVC Runtime (`/MT`)** — плагин больше не требует установленных `VCRUNTIME140.dll` / `MSVCP140.dll` внутри префикса Wine.
3. **Нативная сборка под Linux (`ubuntu-latest`)** — в GitHub Actions теперь собирается и отдельный артефакт `VelvetGlitch-Linux-VST3` для Linux DAW (Reaper, Bitwig, Ardour и др.).
4. **Исправлена кнопка Bypass** — раньше чекбокс «ACTIVE» был инвертирован (при включении он заглушал эффект).

## Что внутри
- `CMakeLists.txt` — автоматическая загрузка JUCE 7.0.12, статический `/MT` на Windows, сборка VST3 / AU (macOS) / Standalone
- `Source/PluginProcessor.h / .cpp` — DSP-движок: Tape Warble, Liquid Envelope, Stutter Cloud + BPM-синхронизация с Ableton
- `Source/PluginEditor.h / .cpp` — тёмный интерфейс с GDI-совместимой отрисовкой (`setOpaque(true)`)
- `.github/workflows/build-vst3.yml` — автоматическая облачная сборка **Windows VST3**, **macOS VST3/AU** и **Linux VST3**

## Установка
- **Windows:** скопируйте папку `Velvet Glitch.vst3` целиком в `C:\Program Files\Common Files\VST3\`
- **Linux из-под Wine (Ableton в Wine / Bottles):** скопируйте папку `Velvet Glitch.vst3` в `~/.wine/drive_c/Program Files/Common Files/VST3/` (или в `drive_c/Program Files/Common Files/VST3/` вашего префикса Bottles/Lutris), затем нажмите **Rescan** в Ableton.
- **Нативный Linux (Reaper / Bitwig / Ardour):** скопируйте `VelvetGlitch-Linux-VST3` в `~/.vst3/`
- **macOS:** скопируйте в `~/Library/Audio/Plug-Ins/VST3/` (и/или `.component` в `~/Library/Audio/Plug-Ins/Components/`)
