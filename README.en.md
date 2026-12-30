Leer en español: [README.md](README.md)

<div align="center">

<img src="docs/images/diy-muse.jpg" alt="The board assembled on two breadboards, seen from above: the ESP32-S3 module, the screen with the two eyes, the microphone, the amplifier, the speaker and three keys" width="640">

<em>DIY board on a breadboard</em>

# muse-gadget-diy-esp32s3

Unofficial community patch that lets a **board assembled by the author around an ESP32-S3 N16R8** (ST7789 screen, INMP441 microphone, MAX98357A amplifier) run [Muse Gadgets](https://github.com/meta/muse-gadget-sdk), Meta's open-source SDK for connecting your own hardware to Muse.

Video: not recorded yet.

![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)
![Board: DIY ESP32-S3 N16R8](https://img.shields.io/badge/board-DIY%20ESP32--S3%20N16R8-informational)
![ESP-IDF v6.0.3](https://img.shields.io/badge/ESP--IDF-v6.0.3-red)

**Unofficial, and not affiliated with Meta or Muse.**

</div>

> **Not official.** This project is not made, endorsed or supported by Meta or Muse. Names are used only to say what the patch works with.
> **Personal, non-commercial use only**, under the [Gadget SDK Terms](https://gadgets.muse.ai/sdk-terms).

## Contents

- [Quick start](#quick-start)
- [What this is](#what-this-is)
- [Status](#status)
- [Downloads](#downloads)
- [Board wiring](#board-wiring)
- [Before you start: your own token](#before-you-start-your-own-token)
- [What the patch changes](#what-the-patch-changes)
- [Build](#build)
- [Flash the image](#flash-the-image)
  - [Option A: from the browser (esptool-js)](#option-a-from-the-browser-esptool-js)
  - [Option B: from the terminal (esptool)](#option-b-from-the-terminal-esptool)
- [Using it](#using-it)
- [The "Hey Muse" wake word](#the-hey-muse-wake-word)
- [The screen](#the-screen)
- [What the eyes mean](#what-the-eyes-mean)
- [Things to know](#things-to-know)
- [License](#license)

## Quick start

You need your own Muse account and your own SDK token ([details](#before-you-start-your-own-token)).

1. Check that your board has the same electronics and the same pins as the table ([Board wiring](#board-wiring)). If not, change the pins and build it yourself ([What this is](#what-this-is)).
2. Download the firmware files from the **Releases** page of this repository ([Downloads](#downloads)).
3. Flash the board: first install with `muse-gadget-diy-esp32s3-full.bin` at 0x0. This erases the whole flash ([Flash the image](#flash-the-image)).
4. Open [gadgets.muse.ai/install](https://gadgets.muse.ai/install) and use **"Send token to gadget"**. Never press "Connect & install" ([your own token](#before-you-start-your-own-token)).
5. Pair the board from the Muse app ([your own token](#before-you-start-your-own-token)).

## What this is

This repository is a **patch**, not a fork of the SDK. It adds to Meta's Muse Gadget SDK:

- A board profile for a **board assembled by the author**: an ESP32-S3 N16R8 module (16 MB flash, 8 MB octal PSRAM) on a CH343 USB-UART bridge, with a 240×240 ST7789 screen, an INMP441 microphone, a MAX98357A amplifier and three keys (BOOT, Vol+ and Vol-). No touch screen and no battery.
- An **original avatar**: two large eyes in light cyan (`#7df0ff`) with a white catch-light and a soft glow, on a pure black background, drawn with original code (`muse_pixel.c`). It replaces Meta's Jollybot avatar, which is not covered by the Apache license and is not included here.
- Live voice calls turned on (`CONFIG_MUSE_REALTIME_VOICE`, which the SDK marks as experimental).
- Over-the-air updates turned off in this profile.

The patch is a single commit on top of SDK commit `1cece7c328c8d0f56af1fad9901003b60bbe4ba1`. It also applies on the next commit (`b364dcb6`).

**Which board.** This is for **a board assembled by the author**, not for a product you can buy ready-made. The GPIO numbers are the wiring of the author's board ([Board wiring](#board-wiring)). If your build uses other pins, change the `#define` constants in `esp32/components/muse/boards/board_diy_esp32s3.c` and build it yourself ([Build](#build)).

## Status

| Tested on the real board                                            | Not tested                                                                                |
| ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Install from scratch with the single image                          | Microphone quality (gain, and a possible bit offset of the I2S samples) and prolonged use |
| Token, pairing and live voice calls with this install               |                                                                                             |
| Updating only the app (0x20000): it keeps the pairing and the Wi-Fi |                                                                                             |
| Wiring in the pin table                                             |                                                                                             |
| Text replies from Muse                                              |                                                                                             |
| Flashing with esptool-js                                            |                                                                                             |
| Vol+ and Vol- keys (fitted)                                         |                                                                                             |
| Wake word ("Hey Muse"): detection and the call                      |                                                                                             |

Battery level reading: not included, this board has no battery. The wake word is available, as an option off by default ([The "Hey Muse" wake word](#the-hey-muse-wake-word)).

## Downloads

The firmware files are on the **Releases** page of this repository, not in the repository itself. Each release has 4 `.bin` files: with and without the [wake word](#the-hey-muse-wake-word) (off by default in both, even the ones built with it in). Built with ESP-IDF v6.0.3.

| File                                        | What it is for                                              |
| --------------------------------------------- | ------------------------------------------------------------ |
| `muse-gadget-diy-esp32s3-full.bin`            | First install, without the wake word: the whole flash in one file, written at 0x0 |
| `muse-gadget.bin`                             | Updating, without the wake word: only the app, written at 0x20000 |
| `muse-gadget-diy-esp32s3-wakeword-full.bin`   | First install, with the wake word: the whole flash in one file, written at 0x0 |
| `muse-gadget-wakeword.bin`                    | Updating, with the wake word: only the app, written at 0x20000 |
| `SHA256.txt`                                  | Checking the four files above                                |

## Board wiring

These are the pins the firmware uses. They are the author's wiring, verified against their real build.

| Function                                       | Signal                            | GPIO |
| ---------------------------------------------- | --------------------------------- | ---- |
| ST7789 240×240 screen (SPI, mode 3, 40 MHz)    | SDA (MOSI)                        | 8    |
|                                                | SCL (SCLK)                        | 9    |
|                                                | BL (backlight, active high)       | 10   |
|                                                | CS                                | 11   |
|                                                | DC                                | 12   |
|                                                | RST                               | 13   |
| INMP441 microphone (I2S; L/R to ground, left channel) | SCK                        | 42   |
|                                                | WS                                | 40   |
|                                                | SD                                | 41   |
| MAX98357A amplifier (I2S)                      | BCLK                              | 47   |
|                                                | LRC                               | 48   |
|                                                | DIN                               | 21   |
| Keys (each to ground)                          | BOOT (call / voice note)          | 0    |
|                                                | Vol+ (selects)                    | 38   |
|                                                | Vol- (menu, moves down)           | 39   |
| Console (UART0, behind the CH343)              | TX                                | 43   |
|                                                | RX                                | 44   |
| The board's WS2812 LED                         | (unused)                          | 14   |

**Flashing port and console.** The **CH343** USB-UART bridge is the flashing port and also the console (UART0). Flash through that bridge's connector: this firmware does not use the chip's native USB. On Windows, the port shows up under the name CH343 in Device Manager. On the author's board, the CH343 bridge enters download mode by itself (without holding BOOT). If it does not connect on yours, use manual download mode (the "If esptool cannot connect" drop-down in [Option B](#option-b-from-the-terminal-esptool)).

**Power.** Do not power the board from the USB and from the 5 V module at the same time: use one source only. To flash, disconnect the 5 V module and power the board from the USB.

## Before you start: your own token

Requires your own Muse account. Muse is not available in every country.

Every user needs their own SDK token from [gadgets.muse.ai](https://gadgets.muse.ai). It is personal: never share it, never commit it, never paste it in an issue.

The order matters: the token is sent to the board **after** the firmware is flashed.

1. Flash the firmware (see [Flash the image](#flash-the-image)).
2. Open [gadgets.muse.ai/install](https://gadgets.muse.ai/install) in Chrome or Edge on a desktop computer (the SDK's web installer asks for one of them) and use **"Send token to gadget"**.
3. Pair the board from the Muse app. Turn on the community devices option in the app if you don't see the gadget.

- **Never press "Connect & install"** on that page: it flashes Meta's default firmware and overwrites this one.
- If your token is already on the website, you don't need to generate another one: send the same token to the board again after every full erase.

## What the patch changes

<details>
<summary>Files the patch adds and changes</summary>

Three new files:

- `esp32/components/muse/boards/board_diy_esp32s3.c`
- `esp32/devices/sdkconfig.muse-diy-esp32s3`
- `esp32/components/muse/avatar/muse_pixel.c`

Six files from Meta's SDK, with the change notices Apache-2.0 requires:

`Kconfig`, `CMakeLists.txt`, `idf_component.yml`, `board.sh`, `ports.py`, `avatar.py`.

The SDK build uses `muse_pixel.c` instead of its default avatar (Jollybot) whenever that file exists. So **any board with the Muse interface that you build from this tree** gets the eyes, not just this one. To get Jollybot back, delete `esp32/components/muse/avatar/muse_pixel.c` and rebuild.

</details>

## Build

<details>
<summary>Build it yourself (ESP-IDF v6.0.3)</summary>

Needs ESP-IDF v6.0.3.

```
git clone https://github.com/meta/muse-gadget-sdk
cd muse-gadget-sdk
git checkout 1cece7c328c8d0f56af1fad9901003b60bbe4ba1
git am /path/to/ojos-diy-esp32s3.patch
```

Then, from an ESP-IDF v6.0.3 terminal (PowerShell or CMD):

```
cd esp32
idf.py -B build-muse-diy "-DIDF_TARGET=esp32s3" "-DSDKCONFIG=build-muse-diy/sdkconfig" "-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;devices/sdkconfig.muse;devices/sdkconfig.muse-diy-esp32s3" build
```

The build leaves these loose files in `build-muse-diy`: `bootloader/bootloader.bin`, `partition_table/partition-table.bin`, `ota_data_initial.bin` and `muse-gadget.bin` (the app).

For a first install you can join them into a single image to write at 0x0. From inside `build-muse-diy`:

```
python -m esptool --chip esp32s3 merge-bin --flash-mode dio --flash-size 16MB --flash-freq 80m -o muse-gadget-diy-esp32s3-full.bin 0x0 bootloader/bootloader.bin 0x10000 partition_table/partition-table.bin 0x1d000 ota_data_initial.bin 0x20000 muse-gadget.bin
```

The published files already include this image.

</details>

## Flash the image

[Download muse-gadget-diy-esp32s3-full.bin from the latest release](https://github.com/latiddo/muse-gadget-diy-esp32s3/releases/latest).

### Option A: from the browser (esptool-js)

For the first install, with nothing to install. Tested by the author with these images.

1. Open [esptool-js](https://espressif.github.io/esptool-js/) in Chrome (not Safari).
2. Connect only this board, through the CH343 bridge's port, with the 5 V module disconnected.
3. Press **Connect** and pick the board's port.
4. In **Baudrate**, choose **460800**.
5. Tick the **Erase all** checkbox in the Program section, before pressing Program: it erases the flash and writes in the same action. **This deletes your Wi-Fi and your pairing.**
6. In **Flash Address**, enter `0x0`.
7. Choose the file `muse-gadget-diy-esp32s3-full.bin`.
8. Press **Program** and wait for it to finish.
9. Press **Disconnect** and unplug and replug the USB cable so the board starts.

**Close the esptool-js tab before sending the token** from [gadgets.muse.ai/install](https://gadgets.muse.ai/install): while it is open, it may keep the serial port busy.

To check the files against `SHA256.txt` before erasing, see the commands in option B.

### Option B: from the terminal (esptool)

Connect only this board, through the CH343 bridge's port, with the 5 V module disconnected. On the author's board, the CH343 bridge enters download mode by itself (without holding BOOT). If it does not connect on yours, use manual download mode (the drop-down below).

You need esptool: `pip install esptool` (it needs Python 3.10 or newer; see [Espressif's installation guide](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/installation.html)). The commands below were written with esptool 5.7.0.

Run the commands from the folder that holds the file, or use the full path to it.

Before erasing, check the files against `SHA256.txt`.

<details>
<summary>Checksum commands for Linux, macOS and Windows</summary>

Linux:

```
sha256sum -c SHA256.txt
```

macOS:

```
shasum -a 256 -c SHA256.txt
```

Windows (PowerShell):

```
Get-Content SHA256.txt | ForEach-Object { $h,$f = $_ -split ' \*'; if ((Get-FileHash -Algorithm SHA256 $f).Hash -eq $h) { "$f OK" } else { "$f FAILED" } }
```

Windows (CMD): `certutil -hashfile muse-gadget-diy-esp32s3-full.bin SHA256`, and compare the result with that file's line in `SHA256.txt`.

</details>

**First install:** one file, `muse-gadget-diy-esp32s3-full.bin`, written at 0x0. It joins the bootloader, the partition table, the ota data and the app. **This erases the whole flash, so it deletes your Wi-Fi and your pairing.**

```
python -m esptool --chip esp32s3 -p COMx erase-flash
python -m esptool --chip esp32s3 -p COMx -b 460800 --before default-reset --after no-reset write-flash --flash-mode dio --flash-size keep --flash-freq 80m 0x0 muse-gadget-diy-esp32s3-full.bin
```

`erase-flash` restarts the board for an instant with an empty flash. That is normal.

While writing, esptool may print `SHA digest in image updated`. That is normal if this check ends with `Verification successful (digest matched)`:

```
python -m esptool --chip esp32s3 -p COMx -b 460800 --before default-reset --after no-reset verify-flash 0x0 muse-gadget-diy-esp32s3-full.bin
```

**Update:** only the app, `muse-gadget.bin`, at 0x20000. It keeps your Wi-Fi, token and pairing. Do not erase the flash for an update.

```
python -m esptool --chip esp32s3 -p COMx -b 460800 --before default-reset --after no-reset write-flash --flash-mode dio --flash-size keep --flash-freq 80m 0x20000 muse-gadget.bin
```

With `--after no-reset` the board stays stopped when the write ends: press RESET or reconnect the USB cable to start it.

<details>
<summary>If esptool cannot connect</summary>

- Check the port. On Windows, open Device Manager, unplug the board and plug it back in: the COM port that disappears and comes back (the CH343's) is the board's. On Linux, run `ls /dev/tty*` with the board unplugged and again plugged in; on macOS, do the same with `ls /dev/cu.*`. The new entry is the port to use instead of `COMx` ([Espressif's serial connection guide](https://docs.espressif.com/projects/esp-idf/en/v6.0.3/esp32s3/get-started/establish-serial-connection.html)).
- Enter download mode by hand: Espressif's documentation says the ESP32-S3 enters the serial bootloader when GPIO0 is held low on reset. On this board GPIO0 is the BOOT key: hold it down while you reset the board or reconnect its power ([Espressif's boot mode selection guide](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/advanced-topics/boot-mode-selection.html)).

</details>

## Using it

| Action                 | Result                                                                                                                                             |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| One tap on BOOT        | Starts or ends a live voice call (Muse answers out loud)                                                                                          |
| Hold BOOT              | Records a voice note while it's held (a seconds counter goes with it); letting go sends it, and the reply arrives below as text/captions, with no voice |
| Vol-                    | Opens the menu and, with the menu open, moves down                                                                                                |
| Vol+                    | Selects the highlighted option                                                                                                                    |

The menu has, at least, volume, "Reset pairing" and "Close menu". There's no way back: "Close menu" is how you leave it. Volume is only changed from the menu.

While Muse is talking, the microphone is closed (no echo cancellation).

## The "Hey Muse" wake word

Optional: the board works fully without it. It ships **off**, and only turns on from the device itself — there is no remote command to turn it on, so no one can do that from a distance.

**How to use it:** say "Hey Muse" and keep talking **in the same breath**, with no long pause between the word and what you want to say. Listening only starts recording the speech that comes after the word; if it takes too long to arrive, the detection is dropped without sending anything.

**Turning it on:** open the device's menu (Vol- opens it) and pick the wake-word option ("Wake word"). (On boards with a touch screen and the full menu, that same option sits inside Sound: Sound > Wake word.) The serial command `>wake.on` also exists, but it is only a development option for testing over a terminal, not the normal way to turn it on.

**Microphone gain.** The firmware ships with 30 dB of gain by default. If "Hey Muse" isn't detected well, raise it from the device's menu (Settings → microphone gain).

**Building it yourself:** apply the three patches in this order (the board one, then this one) and add the `devices/sdkconfig.muse-wakeword` overlay to the build (with the SDK's `tools/muse/board.sh` that's what its `MUSE_WAKEWORD=1` variable does; without it, add it by hand, as below):

```
git am /path/to/ojos-diy-esp32s3.patch
git am /path/to/ojos-wakeword-llamada.patch
```

```
idf.py -B build-muse-diy-wakeword "-DIDF_TARGET=esp32s3" "-DSDKCONFIG=build-muse-diy-wakeword/sdkconfig" "-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;devices/sdkconfig.muse;devices/sdkconfig.muse-diy-esp32s3;devices/sdkconfig.muse-wakeword" build
```

Licences for what the wake word brings in (ExecuTorch, ESP-NN, TensorFlow Lite Micro's microfrontend and the model) are in [section 8 of THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md#8-the-wake-word-hey-muse-when-built-with-muse_wakeword1).

## The screen

<div align="center">

<img src="docs/images/diy-muse-front.jpg" alt="The board standing up, seen from the front: the screen shows the two eyes half closed and the word Ready at the top" width="640">

<em>DIY board on a breadboard</em>

</div>

## What the eyes mean

The avatar is two eyes on a black background. Their shape, colour and movement show what the board is doing.

![The eyes in nine states: idle, listening, thinking, working, speaking, error, asleep, powering off and happy](docs/images/eyes-states.svg)

The picture freezes each pose at one moment; on the screen the eyes move between poses, blink and look around. The colours are the ones in `muse_pixel.c`: cyan `#7df0ff`, dim teal `#4fa9bd` (asleep and powering off) and red `#ff6b6b`. This board has no software power switch, so the "powering off" pose in the picture does not appear on it.

| State | What you see | When it appears |
|---|---|---|
| Idle | Tall cyan eyes that blink every few seconds. After about 4 seconds in this state the gaze starts to wander. | Nothing is going on, or a live call is ready and waiting for you. |
| Asleep | Two thin, dim lines that drift slightly up and down. | After 45 seconds of idle, and during the first 0.9 seconds of the boot state. |
| Listening | Wider, rounder eyes. The glow and the height follow your voice. | While you hold BOOT to record a voice note, and while a live call is listening to you. |
| Thinking | The eyes look up to one side, then the other, one eye narrower than the other. | After you finish speaking, while Muse prepares its reply. |
| Working | Half-lidded eyes that scan from side to side. | In a live call, when nothing is playing and Muse still has work open. |
| Speaking | Soft squares that bounce and stretch with the voice. | While Muse's reply audio plays. |
| Error | Two red crosses, shaking for the first 0.6 seconds. | For example when the audio does not start (the screen says "Audio didn't start"). |
| Happy | Two cyan arcs (^ ^) that hop. | Briefly, at the end of a voice-note turn, once Muse's reply is done. The SDK's interface also plays it when the screen is tapped; this board has no touch screen. |

## Things to know

- Pairing, Wi-Fi and chat all go through Meta's servers. If the board shows "Can't reach Muse" and the app works, send Muse a message from the app: the virtual machine may have been asleep.
- Logs contain your Wi-Fi name and your VM id. Remove them before posting anywhere.
- Holding the BOOT key for 5 seconds does **not** erase the pairing (checked: it does nothing by itself, since holding BOOT records a voice note). To erase the pairing, open the menu with Vol- and pick "Reset pairing".
- While "community devices" is on in the Muse app, a paired gadget has full access to your Muse agent. Only pair firmware you built or trust.

## License

The code added here is **Apache-2.0** (see [LICENSE](LICENSE)). The SDK is Apache-2.0 too, except Meta's Jollybot avatar, which is not included. The firmware binaries bundle third-party components: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the `licenses/` folder.

No support is offered. Use at your own risk.
