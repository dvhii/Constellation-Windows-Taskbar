<p align="center"><img src="docs/hero.png" alt="Constellation, a living taskbar for Windows"></p>

<p align="center"><b>English</b> · <a href="README.vi.md">Tiếng Việt</a></p>

# Constellation

A living taskbar for Windows 10 and 11. It takes the place of the Windows taskbar, or sits beside it, with moving light behind glass, windows grouped by app, and a small companion who lives on the bar: any of the twelve zodiac animals.

<p align="center"><img src="docs/ho-nay.gif" alt="Hey Tiger walking" width="232"> <img src="docs/chuot-mit.gif" alt="Jackie the Mouse walking" width="232"><br><img src="docs/friends.gif" alt="The twelve characters" width="720"></p>

## What it does

- **Your apps, in groups.** Browsers with their profiles, everyday apps, messaging and AI. Drag to reorder, right-click for the same commands as on the Windows taskbar, hover for live previews.
- **Songs and videos at hand.** Hover the hardware bars to see what plays on YouTube in a browser or on Spotify, and go back, pause or skip.
- **What is going on, at a glance.** Unread counts, downloads, CPU, RAM and GPU with their temperatures, network, sound, battery, and which app is using the microphone.
- **AI limits.** A ring shows how much of a ChatGPT/Codex, Claude or Antigravity plan is left. See [docs/limits.md](docs/limits.md).
- **A companion with a nature of its own.** Hey Tiger rolls about and plays. Jackie the mouse startles easily and loves cheese. Sprout the buffalo carries rice, unhurried. Dreamy the cat stalks your pointer. Cloudy the dragon rides a cloud and breathes fire. Berry the snake looks for clues. Breeze the horse jumps rails. Daisy the goat climbs whatever is stacked. Popcorn the monkey swings from windows. Sunny the rooster crows and rings the hour. Speckles the dog runs after a ball. Avo the pig eats, rolls and naps on an avocado. Pick one, or follow the animal of the year. They all tell you about new messages and can be picked up with the mouse. Click to talk to the assistant you choose in Chrome: Claude Duet, or your personal assistant in ChatGPT (dots).
- **Made for several screens.** Connected displays are found by themselves and shown on a map in Settings; choose what each one shows at the bottom.
- **Two languages,** English and Vietnamese, and a light and a dark look.

## Install

1. Download `Constellation-Setup.exe` from the [Releases page](https://github.com/dvhii/Constellation-Windows-Taskbar/releases/latest).
2. Run it and press **Install**. No administrator rights are needed.

The setup file is not signed with a paid certificate, so Windows may say *“Windows protected your PC”*. Choose **More info → Run anyway** if you trust where you got the file.

To remove it: Windows **Settings → Apps → Installed apps → Constellation → Uninstall**.

**Ctrl+Alt+B** brings the Windows taskbar back at any time. If Constellation ever stops unexpectedly, the Windows taskbar returns by itself.

## Privacy

Constellation has no account, no advertising and no telemetry, and makes no network connections of its own. To draw the bar it reads, on your computer only: window titles, notification counts, which app is using the microphone, the song or video being played (only while the hardware card is open), and, if Claude Code is installed, the end of its latest session record to tell you when it has finished. None of this is stored or sent anywhere. When you talk to a character, it opens the page of the assistant you chose (Claude Duet or ChatGPT) in Chrome, signed in with your own account there, and presses the talk button for you. It needs no API key. Settings and an error log stay in `%LOCALAPPDATA%\Constellation`. Web pages and the official AI command-line tools connect to their own services when you use those features.

## Requirements

Windows 10 (version 1903 or later) or Windows 11, 64-bit. Nothing else has to be installed. The bar uses an estimated 20–30 MB of memory with one screen and about 60 MB with three (as shown in Task Manager), and about 0.3% of the CPU on average, so a computer with 8 GB is plenty; on a slow processor choose **… → Appearance → Still light**. Talking to an assistant needs Google Chrome and an account with that assistant (Claude or ChatGPT; dots need ChatGPT Plus or higher).

## License

Copyright © 2026 Hiệp (DvHi). All rights reserved.

Free to use and to pass on unchanged. Selling, modifying or reusing the program, its source code, its logo or its characters needs written permission. See [LICENSE](LICENSE). Parts by others are listed in [THIRD-PARTY.md](THIRD-PARTY.md).

Constellation is an independent program, not made or endorsed by Microsoft, OpenAI, Anthropic or Google.
