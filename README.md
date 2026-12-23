# Notch

A Mac-style notch for Windows. It sits at the top of your screen, shows the time and what's playing, and opens when you click it. One small native app, written in Rust.

![The notch, closed](docs/closed.png)

![The notch, open, with music controls and battery levels](docs/open.png)

## What it does

- **Now playing:** title, artist, cover, progress, and previous / play / next. Works with any app that shows up in Windows' own media controls, such as Spotify or YouTube in a browser.
- **Color that follows the cover** of the current song.
- **Mouse and headset**, found automatically, with battery level where the device shares it and a warning when it gets low.
- **Clock and date.**
- **One-minute clips:** saves the last minute of your main screen, even if you weren't "recording".
- **Works over games:** in fullscreen it stays small and clicks go straight through it. Exclusive fullscreen games may hide it; borderless works best.

## Download

1. Get `Notch.exe` from the [latest release](https://github.com/jughead-z/notch/releases/latest).
2. Put it in a folder where it can stay, and open it. There is nothing to install.
3. In the setup window, tick what you want, then pick your microphone and headset. Say "notch clip it" to check that it hears you.
4. Right-click the notch and pick **Start with Windows** if you want it every day.

The file isn't signed, so Windows may say "Windows protected your PC". If you trust it, choose **More info**, then **Run anyway**.

To remove it, untick **Start with Windows**, choose **Quit Notch**, and delete the file.

## Using it

| Do this | To |
|---|---|
| Click the notch, or `Ctrl+Alt+N` | open or close it |
| `Ctrl+Alt+C` | save the last minute as a clip |
| Say **"notch clip it"** | save a clip, hands-free |
| Right-click the notch | settings, clips folder, start with Windows, quit |

Clips are MP4 files at up to 60 fps, saved in `Videos\Notch Clips`.

## Clips and privacy

- **Clips contain your main screen and Discord's sound only.** Games, music and other apps are not recorded. Discord has to be the desktop app, not the browser version.
- **Your microphone is never recorded.** If the voice trigger is on, the microphone is open so Windows' built-in offline speech engine can listen for the phrase. The sound is not stored or sent anywhere.
- **The last minute lives in memory** and reaches your disk only when you save a clip.
- **No network access.** The app doesn't send anything anywhere.
- A small log (`%TEMP%\notch.log`) holds errors, the name of the microphone in use, and matches or near misses for the voice phrase. Never other speech.

If you share clips, ask the people in the call first: their voices are in them.

On first start, Notch asks whether to turn clips and the voice trigger on. Both are off until you tick them, and you can switch them later from the right-click menu. With clips off, neither the screen nor the microphone is used.

## Requirements

- Windows "N" editions need Microsoft's free Media Feature Pack.
- For the voice trigger: Windows' English (US) speech recognition.

## Mouse and headset detection

Notch looks for a mouse and a headset by itself. There is nothing to set up.

| Device | What you see |
|---|---|
| HyperX Cloud III S Wireless, Attack Shark mice with a 2.4 GHz dongle (`1d57:fa60`) | battery level, tested on real hardware |
| Bluetooth mice and headsets that report their battery to Windows | battery level, not yet tested on real hardware |
| Logitech wireless mice and headsets (HID++ 2.0) | battery level, not yet tested on real hardware |
| Anything else | "Connected" |

A headset counts as connected when it is your default output and Windows knows it's a headset or headphones. Many wireless brands use their own private way of reporting battery, so each needs its own support. If yours only says "Connected", or you own a device from the untested rows, [open an issue](https://github.com/jughead-z/notch/issues) and say which one.

## Known limits

- Memory use is roughly 200 MB while clips are on, mostly the recorded minute and the graphics driver. It's about 60 MB with clips off.
- The voice trigger can miss you or go off by mistake now and then, especially with an accent or noise.
- Protected video, such as some streaming services, may be black in clips.
- Join sounds, notifications and streams from Discord are recorded along with the voices.

## Credits

The battery protocols were documented by the HyperHeadset and Attack-Shark-Battery-KDE projects.
