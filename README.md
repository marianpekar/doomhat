# Pocket DOOM Handheld

Based on [doomgeneric](https://github.com/ozkl/doomgeneric) by [@ozkl](https://github.com/ozkl).

![doomhat](https://marianpekar.com/uploads/doomhat.gif)

[Longer demo on YouTube](https://www.youtube.com/watch?v=OlOY1phLJtA)

This port is made for playing Doom on the [Waveshare 1.44inch LCD HAT](https://www.waveshare.com/wiki/1.44inch_LCD_HAT). I've built and tested it on a [Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) with a [Waveshare UPS HAT (C)](https://www.waveshare.com/wiki/UPS_HAT_(C)) attached, so I can play Doom wherever I go.

It runs nice and smoothly on that tiny chip, but you might need to use zoom* when playing it, depending on your eyesight. With a fully charged 1000mAh Li-Po battery it lasts from 3 to 4 hours.

*) Moving your head closer to the object observed.

## Setup Guide

1. Get a microSD card (I have a 16 GB one, but a fast one; speed is more important than size here... \*cough\*) and use [rpi-imager](https://www.raspberrypi.com/software/) to flash the OS. At the time of making this, I used Raspberry Pi OS (64-bit) released 2026-10-06. Don't forget to enable SSH and provide credentials for your Wi-Fi (if you forgot them, ask your neighbors, they might know...)
2. If you have both the Waveshare 1.44inch LCD HAT and the Waveshare UPS HAT (C), make a sandwich where these two components are the bread and your Raspberry Pi Zero 2 W is the ham.
3. Gently insert the microSD card, then pull it back out because you tried to insert it the wrong way, flip it and insert it the correct way.
4. You might want to plug in a USB cable to give some juice to the battery on the UPS HAT and prevent a shutdown during the installation process.
5. Connect to your Raspberry Pi via SSH.
6. Enable the SPI interface (for the LCD) and the I2C interface (for reading the battery indicator from the UPS HAT). Also, configure the system to boot into the command line instead of the desktop. This is optional, but booting into the command line significantly speeds up both booting and shutting down, so it's highly recommended:

```shell
sudo raspi-config
# Choose Interface Options -> SPI -> Yes to enable the SPI interface
# Choose Interface Options -> I2C -> Yes to enable the I2C interface
# Choose System Options -> Boot -> Console Text Console
```

7. Enable pull-up resistors on the GPIO pins used by the joystick and buttons:

```shell
sudo vi /boot/firmware/config.txt
# Add the following line:
gpio=6,19,5,26,13,21,20,16=pu
```

8. Save and exit vim.

*If Vim is not your friend:*
   - Press `G` to jump to the end of the file, then `o` to open a new line in insert mode.
   - Type `gpio=6,19,5,26,13,21,20,16=pu`
   - Press `Esc`, type `:wq` and press `Enter` to save and exit.

9. Get and build Linux libraries for manipulating GPIO:

```shell
wget https://github.com/joan2937/lg/archive/master.zip
unzip master.zip
cd lg-master
sudo make install 
```

10. Install the SDL2 libraries used for sound and soundfont for MIDI music:

```shell
sudo apt install libsdl2-dev libsdl2-mixer-dev timgm6mb-soundfont
```

11. Clone this repository:

```shell
cd ..
git clone https://github.com/marianpekar/doomhat
```

12. Run `install.sh` to build the port with `run.sh -b` (build-only flag) and add a systemd service that runs `run.sh` at boot. You can disable it later by running `./install.sh --uninstall`.

```shell
cd doomhat
./install.sh
```

13. Get an IWAD file (e.g. `DOOM.WAD`, the shareware `doom1.wad`, or the free [Freedoom](https://freedoom.github.io/) `freedoom1.wad`) and copy it into the `doomhat` directory as `DOOM.WAD`. If the file is on your computer, run this on your computer, not on the Pi:

```shell
scp DOOM.WAD <user>@<pi-ip>:~/doomhat/DOOM.WAD
```

14. Reboot your Raspberry Pi:

```shell
sudo reboot
```

On a Raspberry Pi Zero 2 W with Raspberry Pi OS (64-bit) 2026-10-06 release, the system and game should boot up in ~30 seconds.

## Sound

The Waveshare 1.44inch LCD HAT has no speaker and the Pi Zero 2 W has no audio jack, so sound goes to Bluetooth headphones (or any other audio output device connected). Pair and trust them once, so they reconnect automatically:

```shell
sudo systemctl enable --now bluetooth

bluetoothctl
# power on
# scan on
# pair <MAC>
# trust <MAC>
# connect <MAC>
```

The soundfont path is passed to SDL via `SDL_SOUNDFONTS`. To use a different soundfont, change `SOUNDFONT` in `run.sh`:

```shell
SOUNDFONT="/usr/share/sounds/sf2/TimGM6mb.sf2"
```

To run DOOM without music, use `./run.sh -- -nomusic`. Similarly, `-nosfx` disables sound effects and `-nosound` disables both (see `I_InitSound` function in `doomgeneric/i_sound.c`).

## Controls

| Input | Primary Action | Secondary Action |
|---|---|---|
| Joystick Up | Move forward | Map zoom in / Screen size up (`=`) |
| Joystick Down | Move backward | Map zoom out / Screen size down (`-`) |
| Joystick Left | Turn left | Strafe left |
| Joystick Right | Turn right | Strafe right |
| Joystick Press | Use / Open doors | Toggle map |
| KEY1 | Fire weapon / Confirm | Previous weapon (`,`) |
| KEY2 | **When held, the secondary action is applied.** | *-* |
| KEY3 | Open menu / Escape | Next weapon (`.`) |

### Shutdown

The *Quit Game* option in the main menu saves settings and powers off the Raspberry Pi. When the green ACT LED stops blinking, you can safely switch off the battery. `install.sh` adds a sudoers rule (`/etc/sudoers.d/doomhat`) that allows the game to run `systemctl poweroff` without a password.

## Project Structure

```txt
.
├── doomgeneric/       copied from github.com/ozkl/doomgeneric and modified (see commits)
├── lib/               underlying hardware interface for the LCD HAT
│   ├── Config/        from files.waveshare.com/upload/f/fa/1.44inch-LCD-HAT-Code.7z
│   └── LCD/
├── port/
│   └── doomgeneric_st7735.c  platform implementation (DG_Init, DG_DrawFrame, etc.), see https://github.com/ozkl/doomgeneric#porting
├── .gitignore
├── /!\ DOOM.WAD        not included, provide your own IWAD
├── install.sh          installs run.sh as a start-up service
├── README.md           you are here
└── run.sh              builds and runs DOOM
```

## 3D-Printed Case

Because it's a bit embarrassing to walk around with a naked tool, I made a 3D-printable case:

- [Raspberry Pi Zero + Waveshare LCD & UPS HAT Case @ MakerWorld](https://makerworld.com/en/models/3750291-raspberry-pi-zero-waveshare-lcd-ups-hat-case#profileId-4315103)
