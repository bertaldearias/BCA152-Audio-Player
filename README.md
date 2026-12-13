# BCA152 Audio Player (ESP32, OLED and Buttons)

## Project Overview

An audio player on a classic ESP32 with visual feedback on a 128x64 OLED. It follows the "Project – Audio Player" chapter of *Developing IoT Projects with ESP32* (2nd edition, Packt). Animal sounds (MP3) are stored in the ESP32's flash and played through a MAX98357A I2S amplifier and speaker. Three push buttons control playback and volume.

The book targets the ESP32-S3-Box-Lite (color LCD, touch-free buttons, audio codec). This version keeps the book's four-class design and button logic, and replaces the hardware layer for a plain ESP32 DevKit.

## Features

- Play / pause the current recording (middle button, playlist mode)
- Previous / next recording (left / right button, playlist mode)
- Volume down / up in steps of 10 (left / right button, volume mode)
- Mute / unmute (middle button, volume mode)
- Middle-button double-click switches control between playlist and volume
- All actions have visual feedback on the OLED (animal name, volume bar, Play/Pause label, focus border, inverted key on press)
- Playlist metadata read from `info.json` in flash (Dog, Donkey, Goose, Sheep)
- Extras from the book's "New features" list: volume saved and restored with NVS, and a short beep when the volume changes

## Learning Objectives

- Structure an ESP-IDF application with C++ classes and FreeRTOS queues
- Handle button events (press, release, click, double-click) with an interrupt-free library
- Store files in a SPIFFS partition and read them with standard file I/O
- Decode MP3 and output audio over I2S
- Drive an SSD1306 OLED over I2C
- Use NVS for persistent settings

## System Architecture

```text
              +-----------------------------------+
              |          Application Code         |
              |  app_main + AppUi (screen, flow)  |
              +-----------------+-----------------+
                                |
+-------------------------------+-------------------------------+
|                 AppButton   AppNav   AppAudio                 |
|                     Oled driver   Settings                    |
+--------+----------------------+----------------------+--------+
         |                      |                      |
         |                      |                      |
+--------+--------+    +--------+--------+    +--------+--------+
|      SPIFFS     |    |    MP3 Player   |    |       NVS       |
| info.json + mp3 |    |  helix decoder  |    |  saved settings |
| (flash storage) |    |  volume wrapper |    |     (volume)    |
+--------+--------+    +--------+--------+    +--------+--------+
         |                      |                      |
         |                      |                      |
+--------+----------------------+----------------------+--------+
|                    Hardware (ESP32 DevKit)                    |
|           OLED | 3 buttons | MAX98357A amp + speaker          |
+---------------------------------------------------------------+
```

| Class / file | Responsibility |
|---|---|
| `AppButton` | Creates the three GPIO buttons and posts `eBtnEvent` values to a queue |
| `AppAudio` | Sets up I2S and the audio player, play / pause, volume, mute, beep, posts `eAudioEvent` |
| `AppNav` | Reads `info.json`, keeps the current animal, `next()` / `prev()` |
| `AppUi` | Owns the screen and the application flow. Reacts to button and audio events |
| `Oled.hpp` | Minimal SSD1306 driver with a 5x7 font (replaces LVGL and SquareLine) |
| `Settings.hpp` | Saves and restores settings in NVS |

## FreeRTOS Architecture

```text
              +-----------------------------------+
              |          Application Code         |
              |      AppUi handlers (redraw)      |
              +-----------------+-----------------+
                                |
+-------------------------------+-------------------------------+
|        btn_evt task (prio 3)   audio_evt task (prio 3)        |
|                   Button queue   Audio queue                  |
+--------+----------------------+----------------------+--------+
         |                      |                      |
         |                      |                      |
+--------+--------+    +--------+--------+    +--------+--------+
|   Button timer  |    |   m_ui_access   |    |Audio player task|
|   (iot_button)  |    |      mutex      |    |    priority 1   |
| posts eBtnEvent |    |  locks redraws  |    |posts eAudioEvent|
+--------+--------+    +--------+--------+    +--------+--------+
         |                      |                      |
         |                      |                      |
+--------+----------------------+----------------------+--------+
|                            Hardware                           |
|                        GPIO | I2S | I2C                       |
+---------------------------------------------------------------+
```

## Hardware / Simulated Components

The project was built and tested on real hardware. It was **not** simulated in Wokwi.

| Component | Detail |
|---|---|
| Board | Classic ESP32 DevKit, 4 MB flash (`board = esp32dev`) |
| Display | 4-pin I2C OLED, 128x64, driven as an SSD1306 at address 0x3C (exact model not confirmed) |
| Buttons | 3 push buttons, internal pull-ups, no external resistors |
| Amplifier | MAX98357A I2S class-D amplifier |
| Speaker | 3 W, 8 ohm |

## Pin Configuration

| Function | ESP32 GPIO |
|---|---|
| OLED SDA | 21 |
| OLED SCL | 22 |
| OLED VCC / GND | 3V3 / GND |
| Left button | 32 (other leg to GND) |
| Middle button | 33 (other leg to GND) |
| Right button | 27 (other leg to GND) |
| Amplifier BCLK | 26 |
| Amplifier LRC | 25 |
| Amplifier DIN | 19 |
| Amplifier VIN / GND | 5V (VIN pin) / GND |
| Amplifier SD, GAIN | not connected |

All grounds are joined. Pins 34-39 were avoided (no pull-ups) as were the boot pins 0, 2, 12 and 15.

## Task Design

| Task | Priority | Stack | Purpose |
|---|---|---|---|
| `app_main` | default | default | Mounts SPIFFS, initializes the classes, then returns |
| `btn_evt` | 3 | 4 KB | Waits on the button queue and calls `AppUi::handleButtonEvent` |
| `audio_evt` | 3 | 4 KB | Waits on the audio queue and calls `AppUi::handleAudioEvent` |
| audio player task | 1 | library default | Reads the MP3, decodes it and writes samples to I2S |
| button timer | n/a | n/a | Scans the buttons and fires callbacks, which only post to the queue |

## Inter-Task Communication

| Channel | Direction | Content |
|---|---|---|
| Button queue (10 items) | button callbacks -> `btn_evt` | `eBtnEvent`: `L_PRESSED`, `L_RELEASED`, `M_CLICK`, `M_DCLICK`, `R_PRESSED`, `R_RELEASED` |
| Audio queue (10 items) | player callback -> `audio_evt` | `eAudioEvent`: `PLAYING`, `STOPPED` |
| `m_ui_access` mutex | `btn_evt`, `audio_evt` | Serializes screen redraws |
| Shared volatile globals | `AppAudio` -> `i2s_write` wrapper | volume, user mute, system mute |

Button callbacks never touch the screen. They only post to the queue, so the callbacks stay short.

## State Machine

```mermaid
stateDiagram-v2
    [*] --> Playlist
    Playlist --> Volume: middle double-click
    Volume --> Playlist: middle double-click

    state Playlist {
        [*] --> Stopped
        Stopped --> Playing: middle click
        Playing --> Paused: middle click
        Paused --> Playing: middle click
        Playing --> Stopped: sound ends
        Stopped --> Stopped: left / right (previous / next animal)
        Playing --> Stopped: left / right (previous / next animal)
    }

    state Volume {
        [*] --> Unmuted
        Unmuted --> Muted: middle click
        Muted --> Unmuted: middle click
        Unmuted --> Unmuted: left / right (volume -10 / +10)
    }
```

## Repository Structure

```
BCA152-Audio-Player/
├── CMakeLists.txt          ESP-IDF project file
├── platformio.ini          PlatformIO config (esp32dev, ESP-IDF 5.3.1)
├── partitions.csv          nvs, phy_init, factory (1500K), storage (SPIFFS, 2M)
├── sdkconfig.defaults      C++ exceptions on, 4 MB flash
├── data/                   Files copied to flash: mp3 sounds and info.json
├── components/
│   ├── chmorgan__esp-audio-player/   MP3 player (patched requirements)
│   ├── chmorgan__esp-libhelix-mp3/   MP3 decoder
│   ├── chmorgan__esp-file-iterator/
│   └── iot_button/                   Button library (patched requirements)
└── src/
    ├── audio_player.cpp    app_main and the i2s_write wrapper (volume / mute)
    ├── AppButton.hpp
    ├── AppAudio.hpp
    ├── AppNav.hpp
    ├── AppUi.hpp
    ├── Oled.hpp
    ├── Settings.hpp
    ├── json.hpp            nlohmann-json
    └── CMakeLists.txt
```

## Getting Started

Requirements:

- Windows with VS Code and the PlatformIO extension
- Git
- The hardware wired as in the pin table
- A USB data cable

```powershell
git clone https://github.com/bertaldearias/BCA152-Audio-Player.git
cd BCA152-Audio-Player
```

Keep the project outside OneDrive. OneDrive locks files in `.pio` and breaks the build.

## Building the Project

```powershell
pio run                 # build (first build downloads the toolchain, takes several minutes)
pio run -t uploadfs     # copy data/ (mp3 + info.json) into the SPIFFS partition
pio run -t upload       # flash the firmware
pio device monitor      # serial log, 115200 baud
```

Close the monitor before each upload. If upload hangs on "Connecting...", hold the BOOT button until it starts.

Expected monitor output at start: `SPIFFS: ESP_OK`.

## Running the Wokwi Simulation

Not applicable. The project was built and tested on physical hardware, not simulated in Wokwi. The circuit is described by the Hardware and Pin Configuration tables above.

## Unit Testing

No automated unit tests were written. All behaviour was checked manually on the board, using the test list in Functional Verification.

## Static Code Analysis

`pio check` (cppcheck) was run on the project. It stopped with the error "cppcheck failed to perform check" on this ESP-IDF project and produced no findings, so no static-analysis result is available.

*(Replace this paragraph with the result once the analysis runs.)*

## Functional Verification

Based on the book's test list, run on the real hardware:

| # | Test | Result |
|---|---|---|
| 1 | Middle click plays the dog sound, a second click pauses it | Pass |
| 2 | Label returns to Play when the audio finishes | Pass |
| 3 | Left / right change the animal and the screen updates | Pass |
| 4 | Middle double-click moves the focus to the volume control | Pass |
| 5 | Volume up / down and mute work | Pass |
| 6 | Double-click back, play a sound, the volume applies | Pass |
| 7 | Volume is restored after a reset (NVS) | Pass |
| 8 | Beep when the volume changes | Pass |

Results were reported by the author after testing on the board.


## Engineering Decisions

- **Classic ESP32 instead of the Box-Lite:** the board was swapped during the lab. The book's board support package was removed and replaced by direct GPIO, I2S and SPIFFS setup.
- **Own SSD1306 driver instead of LVGL:** the book's LVGL wrapper targets a color LCD and images. A small custom driver with a 5x7 font is enough for a 128x64 monochrome screen.
- **Focus shown with a border:** the book uses a red color, which a monochrome display cannot show.
- **Software volume:** the MAX98357A has no volume control. The linker option `--wrap=i2s_write` lets `audio_player.cpp` scale the samples before they reach the I2S driver. A quadratic curve is used so the steps sound even. Mute uses the same path.
- **Legacy I2S driver:** the audio player library uses `driver/i2s.h`, which still ships in ESP-IDF 5.3.1.
- **ESP-IDF 5.3.1 pinned (`espressif32@6.9.0`):** ESP-IDF 6.1 broke the book's components and the registry downloader.
- **Book `components/` folder instead of the component registry:** the registry's component manager could not parse newer manifests with the pinned ESP-IDF. Local components were patched (`REQUIRES driver esp_timer`, removal of `esp_adc_cal`) to compile on 5.3.1.
- **Shrunk partitions:** 1500 KB app and 2 MB storage fit a 4 MB flash. The book's 1 MB + 3 MB layout does not.
- **No images:** the book's animal images cannot be shown on the OLED, so `info.json` has no `image` field.
- **C++ exceptions enabled:** required by nlohmann-json.

## Limitations

- No animal images and no graphical UI (monochrome text and shapes only)
- The OLED model is assumed to be an SSD1306 at 0x3C. An SH1106 would show a shifted picture
- Volume is software scaling, so it reduces resolution at low levels
- Beeps are skipped while a sound is playing
- Only MP3 files with 16-bit output are expected by the volume wrapper
- The book's third-party components were patched by hand and rely on deprecated ESP-IDF APIs (legacy I2S and ADC drivers produce warnings)
- Not tested in a simulator, no automated tests, no static analysis

## Future Improvements

- Replace SPIFFS with LittleFS (from the book's list)
- Add two touch sensors for previous / next
- Add an LDR and switch between normal and inverted display by ambient light
- Migrate to the new I2S driver (`i2s_std.h`)
- Add unit tests for `AppNav` and the volume calculation, and run `pio check`
- Add a Wokwi simulation for the buttons and OLED

## References and Acknowledgments

- *Developing IoT Projects with ESP32*, 2nd edition, Packt Publishing, chapter 5 "Project – Audio Player" and its repository
- Espressif ESP-IDF 5.3.1 and `iot_button`
- `chmorgan/esp-audio-player` and `chmorgan/esp-libhelix-mp3`
- `nlohmann/json`
- PlatformIO
- Groupmates who added the NVS save / restore and the volume beep
