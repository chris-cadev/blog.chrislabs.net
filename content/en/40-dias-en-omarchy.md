---
title: '40 Days on Omarchy: What Worked and What Hurt'
created: '2026-12-02'
updated: '2026-12-02'
description: Forty days off Windows with Omarchy, what worked and what hurt,
  with dates, commands, and screenshots.
tags:
- omarchy
- linux
- hyprland
- bitacora
slug: 40-dias-en-omarchy
lang: en
lang_group: 40-dias-en-omarchy
---

I installed [Omarchy](https://omarchy.org/) on October 23, 2026. Today is December 2, 40 days later, here's how day-to-day life outside Windows goes.

<!-- Sequel to content/_drafts/2026-09-22-moving-out-windows.md and content/es/volver-a-linux.md, cite without repeating inventory -->

## What Actually Worked

Since day one, diagnosing with AI worked: xdg-desktop-portal-hyprland (the bridge for sharing screen and taking screenshots) crashed and I opened it up with the core dump. From there, AI tools throw Linux commands directly, no translating to [PowerShell](https://learn.microsoft.com/en-us/powershell/). [Opencode](https://opencode.ai) runs without the "unknown hard error" I got on Windows when closing with Ctrl+C.

On October 24 I fixed sleep and logout delays. On October 25 I set the screensaver to 15 min and lock to 17 so it wouldn't pop up mid-movie on [Netflix](https://www.netflix.com/) or while watching videos, and I set up Caps Lock my way: caps for uppercase with double shift alive, and Spanish accents with my usual keys. At first the double shift threw me off, but then I got the idea, same with double alt for switching languages. All of that stayed in the [Hyprland](https://hypr.land/) config.

On October 26 I removed the white screen with lines on login and turned on automatic night light by sunset and sunrise based on my location.

![December calendar opened from the Omarchy top bar](../assets/omarchy-calendario-waybar.png)

Mapping my old setup made progress: I came from [komorebi](https://github.com/LGUG2Z/komorebi) with padding 4 and 7 workspaces, [YASB](https://github.com/amnweb/yasb) on top and about 30 shortcuts in [whkd](https://github.com/LGUG2Z/whkd), all toward Hyprland and [waybar](https://github.com/Alexays/Waybar). On November 1 I cleaned the SUPER+Space launcher: I removed the [Minecraft](https://www.minecraft.net/), [Zen](https://zen-browser.app/) and editor entries I don't use so I wouldn't misclick them. The launcher does cover [PowerToys Run](https://learn.microsoft.com/en-us/windows/powertoys/run) and [Flow Launcher](https://github.com/Flow-Launcher/Flow.Launcher): apps, system, toggles, clipboard, emoji and screenshots in a single menu. Calculator and web search are missing, that's for later along with how to add more stuff to the launcher.

![Omarchy root menu with SUPER+Space: Apps, Learn, Appearance, Trigger, Setup, Install, Remove, Update, About and System](../assets/omarchy-menu-super-espacio.png)

The funniest-slash-most-frustrating thing happened on November 2: I wanted to change the lock screen background and installed a third-party plugin. It locked me out: I'd type the password and it wouldn't let me in, no error or retry warning. I rebooted to get in through the normal login, removed the plugin and asked the AI to change the background. It did, done. It was frustrating because I thought I'd have to reinstall everything, but rebooting and logging in through the login it already ships with was enough. I don't know if the designers planned for that case, but it saved me. I was fixated on everything being plugins and in the end it was just changing which image path it grabs.

Bootstrap scripts ran that same October 23 and saved me the manual setup: shell ended up with [ZSH](https://www.zsh.org/) plus [fzf](https://github.com/junegunn/fzf) and [zoxide](https://github.com/ajeetdsouza/zoxide) ready to work, SSH keys restored with correct permissions and [docker](https://www.docker.com/) stacks brought up with restore without fighting compose by compose.

On November 4 I fixed the [DaVinci Studio](https://www.blackmagicdesign.com/products/davinciresolve) license with folder permissions: it wouldn't validate the key because the license folder and the plugin and download folders had no write permission. I was already writing to support with my purchase info, the model and everything. They said they'd reply, I think they replied like two days later. But before those two days I had already solved it with AI using pure Linux commands: sudo chmod and sudo chown folder by folder (`/opt/resolve/.license` and `~/.local/share/DaVinciResolve`).

[WhatsApp](https://www.whatsapp.com/) audio came back on November 9 and the cause was funny: opening audio in the top bar lets you scroll, but scrolling had turned WhatsApp's volume down without me noticing. I just scrolled there and turned it back up. I was fighting the system because days before I'd moved audio stuff around for dictations and didn't know if it was me.

![Omarchy audio panel with Scarlett Solo USB outputs, inputs and per-app sources like LibreWolf](../assets/omarchy-audio-sources.png)

On November 11 I plugged in the scanner because I needed to scan some papers. I didn't scan them that day, I just left it ready for the following days.

On November 13 I installed [Affinity](https://affinity.serif.com/) and [Stremio](https://www.stremio.com/), that one with AI, no commands. Affinity went via [AppImage](https://appimage.org/) with forum approaches compared against my system, plus DPI scale checked on my monitor and icon to the launcher. Along the way I reused data from a Docker container into another project and connected the watch over Bluetooth.

![Omarchy audio panel with Scarlett Solo USB outputs and system monitor with CPU, memory and processes](../assets/omarchy-audio-monitor.png)

[ShareX](https://getsharex.com/), which I thought I'd miss, wasn't needed: the system ships omasnap, its screenshot manager, with Print to capture and Alt+Print to record.

Scripts that were missing now exist in the repo, 00 through 16: fonts, nvidia, davinci, ares, obs, coop, opendesign and even gaming and librewolf. No longer loose gists.

Screenshots land in ~/Pictures and recordings in ~/, I have to fix that, with date and time in the name.

On October 27 I started creating timers adapted to my routine: my ways of using the computer, my sleep cycles and each day's work. All with AI help, but designed for me. That's how they were born: October 27 nightlight-sync, the night of November 1 the whole review system with briefing, rollups and autocommit, November 16 the dictation archive for the 28th tar, and November 29 the cliamp refresh. What each one does, briefly:

- [`nightlight-sync`](https://gist.github.com/chris-cadev/961306e45d474326df1fd01e42b7741f), daily 10:00: refreshes the [hyprsunset](https://github.com/hyprwm/hyprsunset) schedule based on your location.
- [`review-briefing`](https://gist.github.com/chris-cadev/da78602d6d5d93e073d78502f2719e48), daily 7:55: generates the day's briefing.
- [`rollup-weekly`](https://gist.github.com/chris-cadev/ce4f54b92e394affbf4b37ccef9971d0), Sunday 8:30: sums up the week. [`rollup-weekly-remind`](https://gist.github.com/chris-cadev/5ea929d51fb18163f1c0a015a4772cea) warns on Saturday three times.
- [`rollup-monthly`](https://gist.github.com/chris-cadev/49b5a6cd3c2256cfcc844f6570544be5), day 1 at 10:00: sums up the month. [`rollup-monthly-remind`](https://gist.github.com/chris-cadev/d289e439f27e30126523f6d5d5d98431) checks three times a day whether tomorrow needs it.
- [`rollup-quarterly`](https://gist.github.com/chris-cadev/f12793505783fa6f7717a1fb0cb0bde7), Jan/Apr/Jul/Oct 1 at 13:00: sums up the quarter. Also with [`rollup-quarterly-remind`](https://gist.github.com/chris-cadev/a4e431bfcf2994800b214fce801fa16a).
- [`opencode-autocommit`](https://gist.github.com/chris-cadev/3427f16b1bdbd0c9c7530dc1435c2a6f), 15:00 and 21:00: commits ~/projects only and catches up if it missed the hour.
- [`dictation-archive`](https://gist.github.com/chris-cadev/972972fb975139ced37725b496ca5729), day 28 at 3:00: packs dictations older than 30 days into a tar.
- [`refresh-cliamp-playlists`](https://gist.github.com/chris-cadev/3bd6fd5847525d2949886653d3fa3a92), daily 6:30: quick scan. [`refresh-cliamp-playlists-weekly`](https://gist.github.com/chris-cadev/747efb22dcf3aa004347dab9606aabd6) on Sunday 5:30 does the full one.

## What Still Hurts

App crashes continue: [rustc](https://www.rust-lang.org/), [Ghostty](https://ghostty.org/), [LibreWolf](https://librewolf.net/) several times and [Chromium](https://www.chromium.org/). Yes it's friction I didn't have on Windows, but in the end it helps me understand better the system I use every day. Each crash teaches me where to look: logs, versions and what broke the update. When they crash the little robot window pops up: it tries to solve with AI or gets published to Omarchy for them to fix. That's already outside the scope of using the system and that's fine, but it burns tokens even if the AI is free or subsidized. All those frictions get solved by telling the AI what to read, always with caution, backups and awareness of what the computer does. System prompts already cover not breaking anything serious. The update doesn't fully run for me because of my customs: DaVinci, Affinity, [OBS](https://obsproject.com/) and stuff like that. On a stock system without so much tinkering it has no issues.

DaVinci had two parts: the license was fixed November 4, but dragging and dropping from omafile to the media pool didn't work and for me that's a hard requirement. Moving files with DaVinci's explorer while editing is a pain, so I'll have to open another session or search online for how to solve it. DaVinci already solves it with its explorer, but drag and drop is easier and faster. Also MP4s on the persist mount played with no sound, so I left yt-dlp defaulting to mkv with h264 and flac for editing.

The [GTX 1060](https://www.techpowerup.com/gpu-specs/geforce-gtx-1060-6-gb.c2862) with driver 580 runs with no complaints. For gaming, [Steam](https://store.steampowered.com/) stayed installed and the [Nintendo Switch](https://www.nintendo.com/us/gaming-systems/switch/) with Smash Ultimate covers the little I play. A while ago I installed [GTA San Andreas](https://www.rockstargames.com/games/sanandreas) mods with an opencode session and all pretty good: playable, with mouse details and frozen cinematics, crashes from running outside the system the game was designed for.

## Where I Stand

Installed October 23, today December 2 is 40 days off Windows. At this point it's no longer a test, it's my day-to-day system.

On this system: 12 threads and 6 cores of CPU (Ryzen 5 3600), 31 GB of RAM, 6 GB of video (GTX 1060), 1 TB NVMe for the system and almost 6 TB across all disks.

What's next: knocking down the pains above, extension pruning (I had 181 and there are 187 now) and DaVinci drag and drop. I've already experienced the system, I like it and I'm keeping it at least a year to use Linux for almost everything. With [mc.chrislabs.net](https://mc.chrislabs.net?utm_source=blog&utm_medium=post&utm_campaign=40-dias-en-omarchy) up, time to push projects: side-hustles, itube, the blog and crowsystems.

![Omarchy desktop with tiling: LibreWolf with the blog index, terminal and VS Code open, top bar with Wednesday December 2 date](../assets/omarchy-40-dias-escritorio.png)

Forty days and counting.
