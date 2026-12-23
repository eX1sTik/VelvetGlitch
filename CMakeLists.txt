cmake_minimum_required(VERSION 3.22)

# Link MSVC runtime statically (/MT) so Windows VST3 runs under Wine without vcrun2022 DLLs
if(MSVC)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

project(VelvetGlitch VERSION 1.0.0 LANGUAGES CXX C)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

include(FetchContent)
# JUCE 7.0.12 uses stable GDI/Software rendering on Windows (avoids JUCE 8 Direct2D 1.3 / DXGI crashes under Wine)
FetchContent_Declare(
    JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG 7.0.12
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(JUCE)

if(APPLE)
    set(VELVET_FORMATS VST3 AU Standalone)
else()
    set(VELVET_FORMATS VST3 Standalone)
endif()

juce_add_plugin(VelvetGlitch
    COMPANY_NAME "VelvetAudio"
    PLUGIN_MANUFACTURER_CODE VlvA
    PLUGIN_CODE Vg01
    FORMATS ${VELVET_FORMATS}
    PRODUCT_NAME "Velvet Glitch"
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE
    VST3_CATEGORIES Fx Modulation Filter Reverb
    AU_MAIN_TYPE kAudioUnitType_Effect
)

target_sources(VelvetGlitch PRIVATE
    Source/PluginProcessor.h
    Source/PluginProcessor.cpp
    Source/PluginEditor.h
    Source/PluginEditor.cpp
)

target_compile_definitions(VelvetGlitch PUBLIC
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0
)

target_link_libraries(VelvetGlitch PRIVATE
    juce::juce_audio_utils
    juce::juce_dsp
PUBLIC
    juce::juce_recommended_config_flags
    juce::juce_recommended_warning_flags
)
