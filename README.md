# Karlskrona Departures (Trafiklab)
**PA1484 - Software Development, Team 25** 

**Members: Mushtaba, Hamse, Zirak, Walid, Mohammed, Majid**

## Introduction
Karlskrona Departures is a small departure board for public transport in Karlskrona.
It runs on an ESP32-T4-S3 (LilyGO) with a touchscreen and shows live departures
from Trafiklab.

**What the system does**

The app shows the next departures from a chosen stop: time, line, destination and
status (on time or delayed). The user can pick a stop and a transport type, and save
these as default settings. 

**What the system solves**

Travellers in Karlskrona want to know quickly when their bus, train or ferry
leaves. With Karlskrona Departures they can pick their stop, choose the type of
transport they want to travel with, and see where each departure is going.
The app also shows if a departure is on time or delayed, so the traveller knows
if they need to hurry or have time to wait.

**Technologies**
- ESP32-T4-S3 (LilyGO)
- Trafiklab API for live departure data
- PlatformIO in Visual Studio Code for building and uploading

**Main functionality**
- Three screens: start screen, departure screen and settings screen
- Live departure table, updated automatically every 60 seconds
- Manual refresh button
- Filter by transport type (All, Bus, Train, Ferry) and choose a stop
- Save and reset default settings
- Wi-Fi and live data status

## Getting started
### Prerequisites
- Visual Studio Code with the PlatformIO IDE extension
- An ESP32-T4-S3 LilyGO board and a USB-C cable
- A Wi-Fi network, not eduroam use instead another network or a phone hotspot

### Installation
1. Download or clone the project from GitHub.
2. Open the project folder in Visual Studio Code.
3. Rename project/secrets_example.py to project/secrets.py.
4. Write your Wi-Fi name and password in secrets.py.

## Building and running
**Upload the program**
1. Connect the board with USB.
2. Upload the project with PlatformIO (the upload/deploy button in VS Code).
3. The board restarts by itself after the upload. If the screen still shows the old program, press **RST** once. Do not press BOOT.

**Startup procedure**
1. The start screen is shown.
2. The board connects to Wi-Fi (waits up to 15 seconds).
3. Saved settings are loaded and the departure table is filled with live data.

**How to use the app**
- **Swipe left or right** to move between the three screens.
- **Start screen:** project name, group, version and members.
- **Departure screen:** the next departures for the chosen stop. Press **Refresh** to update at once. The table also updates every 60 seconds.
- **Settings screen:** choose transport type and stop. Press **Save as default** to save, or **Reset** to go back to the saved settings. The Wi-Fi and live data status is shown in the white box.

## Features
- [x] US1.1: As a user I want to see a starting screen displaying the project name, current program version, group number, and members' names
- [x] US1.2B: As a user I want to see the departure screen showing departure data: departure time, line, destination, and departure status for any destinations in Karlskrona using live data from Trafiklab (https://www.trafiklab.se/sv/api/our-apis/trafiklab-realtime-apis/)
- [x] US2.1: As a user I want to navigate between different screens by sliding a finger over the touchscreen.
- [x] US3.1: As a user I want to access a settings screen
- [ ] US3.2C: As a user, I want to search and select different stops for US1.2B
- [x] US3.3: As a user, I want to select a transport type (bus, train, ferry, and all) using a dropdown
- [x] US3.4: As a user, I want to save my current settings as the default and have them restored when the device restarts.
- [x] US3.5: As a user, I want to reset my current settings to the stored default settings.
- [x] US4.1: As a user, I want the live departure data to update automatically in 60 seconds.
- [ ] US4.2B: As a user, I want to manually refresh the departure data with a button in the settings screen.
- [x] US4.3: As a user, I want to see the current Wi-Fi connection and live data status on the settings screen.
- [ ] US5.1: As a user, I want to access a journey selection screen.
- [ ] US5.2B: As a user, I want to search for and select a starting stop and a final destination stop for US5.3.
- [ ] US5.3B: As a user, I want to see the top matching journey, based on arrival time to the final destination, that shows the departure time for each intermediate stop where I must change transportation

# ESP32-T4-S3-MicroPython-Template

Welcome to the lab using the ESP32-T4-S3 LilyGO!

This repository serves as a foundation for software engineering projects aimed at the ESP32 hardware.
This document will guide you through the setup process and help you prepare to work with your ESP32 hardware.

The supplied firmware already contains MicroPython and LVGL. You write Python;
you do not compile MicroPython, LVGL, or a GUI library.

---

# How to get started

The student workflow works on Windows, Linux, and macOS. The first PlatformIO
setup can take several minutes while tools are installed.

## PlatformIO

1. Install Visual Studio Code
   * Visit [Visual Studio Code's website](https://code.visualstudio.com/download) and download the latest version or use the package manager of your system.
   * Run `Visual Studio Code` and follow the steps.
2. Install the correct extension.
   * Head over to the extensions tab on your left.
   * Search for ["PlatformIO IDE"](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide) and install it.


## Linux: serial port access

Windows and macOS need no extra setup. On Linux the board's serial port is
owned by a system group, so PlatformIO cannot open it until you grant access.
Install the PlatformIO udev rules once:

```bash
curl -fsSL https://raw.githubusercontent.com/platformio/platformio-core/develop/platformio/assets/system/99-platformio-udev.rules \
  | sudo tee /etc/udev/rules.d/99-platformio-udev.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Then unplug and reconnect the board. If the port is still unreadable, add
yourself to the group that owns it (`ls -l /dev/ttyACM0` shows which):
`dialout` on Debian/Ubuntu, `uucp` on Arch.

```bash
sudo usermod -aG dialout $USER   # or uucp
```

Log out and back in for the group change to take effect.

## How to run the program

1. Open the locally cloned repository with Visual Studio Code
    * If the "Do you trust the authors of the files in this folder?" dialog appears, click on "Yes, I trust the authors"
2. Open up the file `project/main.py`
3. Connect your ESP32 to your computer via a USB cable.
4. Open the PlatformIO tab in the left sidebar, expand
   **Project Tasks > t4s3-micropython > Custom**, and run **Deploy complete
   project**. This flashes the MicroPython firmware and your Python files in
   one step, and is what the Upload button runs too.

Once the board has firmware on it, **Flash Python application** is faster for
everyday work: it writes only your `project/` files and leaves the firmware
alone.

![PlatformIO tasks for this project](./assets/screenshot.png)

---

# What to add where

Your code belongs in the `/project` folder. The only place you should add, change, or remove things from is the [**/project**](project/main.py) folder. Changing anything else might break the code and cause a lot of headaches for all involved parties.

## How to connect to Wi-Fi

The T4-S3 has built-in Wi-Fi, but it cannot connect to eduroam. Use another
network or a phone hotspot.

Add or modify the `project/secrets.py` file, then set the SSID
(network name) and password.

```python
WIFI_SSID      = "SSID"
WIFI_PASSWORD  = "PWD"
```

Never commit real credentials to GitHub. `project/secrets.py` is excluded by
the supplied `.gitignore`.

---

# Troubleshooting

## The screen still shows the old interface, and touch does nothing

The board is probably still in upload mode. Tap **RESET/RST once**. 
A retained image on the AMOLED does not mean the application is running.

## Upload cannot connect

1. Stop PlatformIO Monitor with `Ctrl+C`.
2. Disconnect and reconnect the USB cable if the port is locked.
3. Repeat the BOOT/RESET upload-mode sequence.
4. Start Upload again.

On Linux, `Permission denied` on `/dev/ttyACM0` means the udev rules above are
not installed.

## Upload stops at "Stub running... No serial data received"

The board flashes over the ESP32-S3's built-in USB port, where the baud rate is
virtual and cannot be renegotiated. Check that `upload_speed` in
`platformio.ini` is still `115200`; raising it produces exactly this error.

After a failed upload the board may not restart on its own. Press **RESET**
by hand before retrying.

## Upload fails with "Invalid head of packet"

This appears once a Python application is already running on the board: it
prints to the same USB port the uploader needs, and the automatic reset into
upload mode cannot interrupt it. Enter upload mode by hand instead.

1. Hold **BOOT**.
2. Tap **RESET**.
3. Release **BOOT**.
4. Start the upload task immediately.

The board stays in upload mode afterwards, so press **RESET** once when the
upload finishes to start your application.

Close PlatformIO Monitor first if it is running; anything else holding the
serial port causes the same error.

## The screen is black

Open PlatformIO Monitor after resetting. Startup errors are printed at 115200
baud and also stored as `/debug.log` on the device.


## LilyGo tutorial

Visit LilyGO [link](https://github.com/Xinyuan-LilyGO/LilyGo-AMOLED-Series)
