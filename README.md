# Notch

A Mac-style notch for Windows, with a glass bar to match. The notch sits at the top of your screen, shows the time and what's playing, and opens when you click it. One small native app, written in Rust.

![The notch, closed](docs/closed.png)

![The bottom bar with its Start menu and sound mixer open, with example apps](docs/bar.jpg)

![Widgets in the open notch: home, GitHub, Claude limits and screen time, with example data](docs/widgets.png)

## What it does

- **Now playing:** title, artist, cover, progress, and previous / play / next. Works with any app that shows up in Windows' own media controls, such as Spotify or YouTube in a browser.
- **Color that follows the cover** of the current song.
- **Mouse and headset** at a glance, found automatically.
- **Clock and date.**
- **One-minute clips:** saves the last minute of your main screen, even if you weren't "recording".
- **Widgets:** timers, to-dos, calendar, app search, AI limits, GitHub and more, in small tabs.
- **A new bottom bar, if you want it:** floating glass pills in place of the Windows taskbar, with its own Start menu.
- **Sound mixer:** a volume slider and mute button for each app, so you can turn the game down and keep your friends loud.
- **Out of the way in games:** the notch hides in fullscreen games, and clips keep working. You can also keep it on top.

## Download

1. Get `Notch.exe` from the [latest release](https://github.com/jughead-z/notch/releases/latest).
2. Put it in a folder where it can stay, and open it. There is nothing to install.
3. In the setup window, tick what you want, then pick your microphone and headset. Say "notch clip it" to check that it hears you.
4. Right-click the notch and pick **Start with Windows** if you want it every day.

The file isn't signed, so Windows may say "Windows protected your PC". If you trust it, choose **More info**, then **Run anyway**.

To remove it, first disconnect any services you connected (the **X** on their page), which also removes their keys. Then untick **Start with Windows**, choose **Quit Notch**, and delete the file and the folder `%APPDATA%\Notch`.

## Using it

| Do this | To |
|---|---|
| Click the notch, or `Ctrl+Alt+N` | open or close it |
| `Ctrl+Alt+C` | save the last minute as a clip |
| Say **"notch clip it"** | save a clip, hands-free (at most once a minute). Say it on its own, not in the middle of a sentence |
| Right-click the notch | settings, clips folder, start with Windows, quit |

Clips are MP4 files at up to 60 fps, saved in `Videos\Notch Clips`.

## The bottom bar

Right-click the notch and pick **Notch and bar > New bar instead of Windows' one**. It's off until you do.

| Do this | To |
|---|---|
| Click the Start button | see all your apps, or type to search. It also does sums (`48 * 12`) and units (`5 km to miles`) |
| Click the speaker | open the sound mixer: drag a slider, scroll on it, or click an app's icon to mute it |
| Click the small arrow | see the small icons of apps in the background |
| Right-click an app | pin it, move it, or close its windows |
| Right-click an empty spot on the bar | choose whether apps fill the whole screen or stop above the bar, or turn the bar off |

The bar takes the color of your current song. The Windows taskbar comes back when you turn the bar off or quit Notch.

## Widgets

Open the notch and pick a tab. Right-click it and open **Widgets** to hide the ones you don't use.

| Tab | Widgets |
|---|---|
| Home | timer, focus, to-dos, the week, your last clip |
| Time | timer, focus (Pomodoro), stopwatch, countdowns, break reminders, world clocks, week, progress |
| Day | to-dos, notes, calendar, screen time, timeline |
| Tools | app search, screenshot, colour picker, units, currency, recent files, storage, recycle bin, wallpaper |
| AI | Claude plan limits, Claude Code tokens, Codex, DeepSeek, and shortcuts to Cursor, Gemini, Grok, GLM and OpenCode |
| Online | GitHub, Gmail, YouTube, Plausible, DataFast, Dub, and shortcuts to X, Instagram and Search Console |

## Clips and privacy

- **You choose the sound in clips.** *Discord only* records the people you're with, evened out so quiet friends can be heard, and leaves out games, music and other apps. It works with the Discord desktop app. *Everything I hear* records all apps. Switch any time by right-clicking the notch.
- **Your microphone is never recorded.** If the voice trigger is on, the microphone is open so Windows' built-in offline speech engine can listen for the phrase. The sound is not stored or sent anywhere.
- **The last minute lives in memory** and reaches your disk only when you save a clip.
- **Offline until you connect something.** Widgets that use the internet (currency, calendar, GitHub, Gmail, YouTube, DeepSeek, Plausible, DataFast, Dub) are off at first. Each one contacts only its own service, and only while the notch is open on a page that shows it. Your keys are kept in Windows Credential Manager.
- **Widgets keep their data on your PC**, in `%APPDATA%\Notch`. Screen time is off until you turn it on, and stores app names and times only, for a week.
- A small log (`%TEMP%\notch.log`) holds errors, the name of the microphone in use, matches or near misses for the voice phrase, and how loud each clip's sound was. Never other speech.

If you share clips, ask the people in the call first: their voices may be in them.

On first start, Notch asks whether to turn clips and the voice trigger on. Both are off until you tick them, and you can switch them later from the right-click menu. With clips off, neither the screen nor the microphone is used.

## Known limits

- The bottom bar shows on your main screen.
- Memory use is roughly 200 MB while clips are on, mostly the recorded minute and the graphics driver. It's about 60 MB with clips off.
- The voice trigger is strict, so that talk and laughter don't save clips. It can miss you, especially with an accent, with noise, or in the middle of a sentence. If it keeps missing you, right-click the notch and pick **Voice trigger > Relaxed**, which clips by mistake more often.
- Gmail, YouTube, calendar, DeepSeek, Plausible, DataFast and Dub are new, so expect a few rough edges.
- Protected video, such as some streaming services, may be black in clips.
- Join sounds, notifications and streams from Discord are recorded along with the voices.
- *Everything I hear* follows Windows' default outputs. An app set to play somewhere else, other than Discord, is left out.
