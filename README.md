# Velvet Glitch — VST3 / AU Plugin (JUCE 8)

Это полноценный C++ / JUCE 8 проект аудио-плагина **Velvet Glitch** для **Ableton Live** (VST3, AU, Standalone) со всеми вашими текущими настройками пресета **Polyphia Glitch**.

## Что внутри
- `CMakeLists.txt` — автоматическая загрузка JUCE 8.0.4 и сборка VST3 / AU / Standalone
- `Source/PluginProcessor.h / .cpp` — реальный DSP-движок:
  - **01. Tape Warble** — асимметричная сатурация, тон-фильтр, стерео wow/flutter, винил
  - **02. Liquid Envelope** — опто-компрессор + динамический SVF Low-Pass авто-вау
  - **03. Stutter Cloud** — синхронизация с BPM Ableton (`getPlayHead()`), кольцевой буфер, реверс, октавный шиммер, Freeze и стерео Plate/Room ревербератор
- `Source/PluginEditor.h / .cpp` — темный интерфейс с цветной разметкой каскадов и живым индикатором фильтра
- `.github/workflows/build-vst3.yml` — **автоматическая бесплатная сборка .vst3 в облаке** (Windows + macOS) без установки Visual Studio или Xcode!

## Способ 1: Собрать готовый .vst3 БЕЗ программ (GitHub Actions)
1. Создайте новый пустой репозиторий на [GitHub](https://github.com/new).
2. Загрузите туда все файлы из этого архива (включая скрытую папку `.github`).
3. Откройте вкладку **Actions** → выберите **Build Velvet Glitch VST3 / AU** → нажмите **Run workflow**.
4. Через ~5–7 минут скачайте готовые файлы:
   - `VelvetGlitch-Windows-VST3` (`Velvet Glitch.vst3`)
   - `VelvetGlitch-macOS-VST3-AU` (`Velvet Glitch.vst3` + `Velvet Glitch.component`)

## Способ 2: Локальная сборка
- **Windows** (нужны CMake + Visual Studio Build Tools): запустите `build_windows.bat`
- **macOS** (нужны CMake + Xcode Command Line Tools): выполните `chmod +x build_mac.sh && ./build_mac.sh`

## Установка в Ableton Live
- **Windows:** скопируйте `Velvet Glitch.vst3` в `C:\Program Files\Common Files\VST3\`
- **macOS:** скопируйте в `~/Library/Audio/Plug-Ins/VST3/` (и/или `.component` в `~/Library/Audio/Plug-Ins/Components/`)
- В Ableton откройте **Settings → Plug-Ins → Rescan** — плагин появится в списке VST3.
