---
title: 'Moving Out Windows: migration log to Omarchy'
slug: moving-out-windows
tags:
- linux
- omarchy
- windows
- mudanza
- productividad
created: '2026-09-22'
updated: '2026-09-22'
description: Log of migrating from Windows to Omarchy, a distribution of Arch Linux
  created by DHH. Inventory, tools, and lessons learned.
lang: en
lang_group: moving-out-windows
---

I've been using Windows since I was six, basically my whole life. Linux came later, sporadically, when I started university (2015). The four years of my degree were when I used it most, but always as a second system. I had already tried to switch in May 2026, but it didn't happen. This time I built the full inventory before moving anything. Now I've decided to go all in on [Omarchy](https://omarchy.org/), an Arch Linux distribution created by [DHH](https://world.hey.com/dhh). This log documents the process: from the inventory of what I have to the final install and setup.

<!-- PLACEHOLDER: welcome image or Omarchy screenshot -->

## Why I'm leaving Windows

The main reason is speed. PowerShell takes a second to load, sounds like nothing, but those micro-frictions add up when you do digital creative work. Same with [Open Code](https://opencode.ai): on Windows it's slow, and when I close it with Ctrl+C I get an "unknown hard error" and the terminal closes. I don't know if it's a Bun thing, a Node thing, or my PowerShell setup, but it's one more friction I deal with.

VS Code sometimes loads slowly, maybe because of the 181 extensions I have installed. I'll need to run an analysis to see which ones I actually use and which I can remove. Docker integrations could be simpler. And there's something deeper: I feel my operating system determines how digital services track me. Google, Instagram, Facebook, YouTube, Reddit all get data that ends up biasing what they show me, pushing me toward physical products I don't need. With Linux there's less of that. I like the idea of being less of a consumer and more of a creator.

![Four-panel meme about spying: Microsoft says "Wait, I can explain!", Google says "You spy through the whole OS?? I spy only the web", Apple says "Your users know that you're spying?", and Linux says "You guys are spying?"](../assets/os-privacy-meme.jpg)

Omarchy caught my attention because it's Arch without the initial setup pain. DHH designed it to work from first boot, without hiding what's underneath.

There's also gaming. I barely play anymore, and what I play is usually co-op without aggressive anti-cheat. I don't need Windows for that; the games that run for me on Linux plus my Nintendo Switch with Smash are enough. I want to make more time for reading, and part of that reorganization means simplifying my setup.

<!-- PLACEHOLDER: screenshot of the current Windows desktop or comparison -->

## The inventory: what I have before moving

The first step is knowing what's in the boxes. I used `winget list` (~170 entries), the Windows registry, `Get-AppxPackage`, `wsl --list`, `code --list-extensions` (181), `docker ps/images` and `mise ls` to build a complete map.

### System basics

Windows 10 Pro (build 26100) with AtlasOS. WSL2 running Debian + docker-desktop. NVIDIA driver 581.57. Shell: PowerShell 7.6, Windows Terminal, Alacritty. Current tiling is komorebi + whkd + YASB, a custom setup I'll map to Hyprland + waybar on Omarchy.

### Disks

5 physical disks: NVMe Samsung 970 EVO 1TB (system, 258 GB free), Kingston 120GB (backup), WD Blue 1TB (DaVinci Projects, SteamLibrary), WD Black 2TB (lab, anime, one 58 GB mp4), WD Blue 2TB (PARA, Downloads, Videos, voice notes). On Arch I need to mount NTFS via ntfs-3g and confirm UUIDs with `blkid`.

### Dev tools

- **mise**: version manager: bun 1.3.14, deno 2.8.0, go 1.26.5, java 26.0.1, maven 3.9.16, node 26.9.0, python 3.14.5, rust 1.95, neovim 0.12.2. The config is already in `mise-config.toml`
- **Docker**: 22 containers, 8 stacks: job-seeking, crowsystems (app + api), crowsys (api + nginx + copyparty + db), cook-2026, pricehooks, pallet-flow, pc/syncthing, autonomous-opencode. 38 volumes (1.96 GB, 87% reclaimable), images 15 GB + build cache 13 GB
- **VS Code**: 181 extensions categorized: 88 languages (Python+data, JS/TS/web, systems/JVM/mobile, DB), 20 platform (Docker, remote, git), 7 docs, 21 aesthetics, 25 productivity, 14 config, 3 AI. Suggested pruning: 9 themes down to 1 (Catppuccin), remove remote-wsl (useless on Arch), powershellprotools and tfswitcher (Windows-only), duplicate sqlite and mysql
- **SSH**: personal connections I'll migrate as-is

### Projects

32 on Windows (`C:\Users\chris\projects`), 26 repos on WSL (`/home/chris/projects`). Sorted into three tiers: **running** (job-ops, cv-tailoring, blog-chat, opencode-go, crowsystems), **standby** (auto-editor, obsidian-clipper, cook-2026, pricehooks, autonomous-opencode) and **hold** (fleetops, micoach, palets, net.chrislabs/contenedor). The hold ones aren't migrating for now.

### Scripts

There are loose scripts in `~/projects/` not versioned, the most useful is `merge-media.sh` to join files by date. Inside repos, `tech-workspace/apps/` has ~30 bash scripts that do migrate. The Windows `.ps1` files (komorebi, run, obsidian-wsl) stay behind.

### Shortcuts and tiling

komorebi manages windows with padding 4, 7 BSP workspaces, Catppuccin Mocha borders. YASB is the top bar: workspaces, clock, media, systray, volume, CPU, memory. whkd has ~30 shortcuts for apps, windows and system. PowerToys adds Alt+Space (PowerToys Run) and FancyZones. All of that maps to Hyprland/waybar on Omarchy.

### Games

30 games on Steam. 11 are Linux-native (Terraria, Hades, Undertale, SpeedRunners). 7 run platinum with Proton. 8 are gold (to test). Fall Guys and THE FINALS use EAC, matchmaking can fail on Linux. For remote access I use Parsec, but Linux hosting is limited, the alternative is Sunshine + Moonlight.

### Shell and profiles

PowerShell 7 has oh-my-posh, posh-fzf (Ctrl+T files, Alt+C dirs, Ctrl+R history), zoxide, Terminal-Icons. ZSH on WSL is more basic, no fuzzy or autosuggestions, and has broken JAVA_HOME and ANDROID_HOME. On Arch I'll need zsh + fzf + zoxide + oh-my-posh + autosuggestions + syntax-highlighting, everything already has an install script.

### Media and local models

DaVinci Resolve 21 with Studio license, needed for H.264/H.265 on Linux. 121 LUTs. Local models ~10 GB (gemma-4 E2B/E4B). Portable OBS. Calibre with 34 authors. Affinity 3.2.3 (Photo+Designer+Publisher, free). Pake packages 5 webs as apps: WhatsApp, ChatGPT, ExcaliDraw, Netflix, PairDrop. Pake supports Linux, they can be rebuilt with pake-cli.

### Licenses and network

Windows 11 Pro Retail, Office 365 Home Premium (subscription, on Arch use the web). Only virtual printers. Home network with Syncthing syncing folders between devices. 2 Obsidian vaults.

### Real usage (histories)

What I run most: `git` (182 in PowerShell, 1345 in WSL), `docker` (130/294), `opencode` (122/525), `python` (84), `nvim` (39/50), `mise` (29/443). The clear pattern is WSL is already my real work environment, Windows is just the host.

### Configs and dotfiles

Everything is documented in the `move-out-windows` repo: komorebi.json, YASB config + styles, whkdrc, mise config, opencode.jsonc. The Hyprland/waybar mapping is already in `docs/migracion/omarchy-mapping.md`.

## What I want to keep

The checklist is already in the `move-out-windows` repo:

- **Toolchain**: MISE with all versions (bun, deno, go, java, maven, node, python, rust, neovim)
- **SSH**: personal config and keys
- **opencode**: jsonc + plugins + global AGENTS.md
- **Docker**: 8 stacks with compose and `.env` via EnvSitter (except cloudflared with no new token)
- **Repos**: the "running" and "standby" ones. Hold ones stay.
- **Dotfiles**: komorebi/whkd/YASB → Hyprland/waybar mapping, Alacritty + Catppuccin Mocha configs
- **Scripts**: full `tech-workspace/apps/`, `merge-media.sh`, blog-chat and pricehooks scripts
- **Entertainment**: backed-up N64 saves, Steam cloud covered, Ares for emulation, Parsec for remote access (Linux hosting is limited, evaluating Sunshine/Moonlight as alternative)
- **Bootstrap**: 10 install scripts in the repo (mise, opencode, opendesign, ares, nvidia, coop, fonts, davinci-studio, obs-portable, shell) and prompts for opencode to decide each migration

What I need to replace (not ruling out the idea, just the Windows-only implementation): komorebi (window tiling → Hyprland), whkd (keyboard shortcuts → Hyprland binds), YASB (status bar → waybar), PowerToys Run (launcher → rofi/wofi), Flow Launcher (another launcher). I like those tools, but they're Windows-native. The Hyprland/waybar mapping already covers komorebi/whkd/YASB; PowerToys Run and Flow Launcher remain to be seen.

## Archiving before moving: commands for the D drive

Before wiping Windows, I want to compress and move the important stuff to the D drive (WD Blue 2TB). Everything is done from WSL — there I have access to both drives: `/home/chris/projects` and `/mnt/c/Users/chris/projects`.

**General rule:** don't back up what can be regenerated. If it's in `.gitignore`, it doesn't go to drive D. `npm install` rebuilds `node_modules`, `bun run build` rebuilds `dist/`.

### Packing one repo: code + `.git` in a single file

The idea is that unpacking on Omarchy leaves the repo ready with remotes, branches and history. A single `.tar.gz` per repo.

```bash
# From WSL, one repo on either drive
cd /home/chris/projects/blog-chat
tar -czf /mnt/d/backups/blog-chat.tar.gz --exclude-vcs-ignores .

# If the repo is on the Windows C drive
cd /mnt/c/Users/chris/projects/otro-repo
tar -czf /mnt/d/backups/otro-repo.tar.gz --exclude-vcs-ignores .

# On Omarchy, unpack and done
tar -xzf blog-chat.tar.gz -C ~/projects/
# Result: ~/projects/blog-chat/ with .git, remotes, everything
```

`--exclude-vcs-ignores` reads each folder's `.gitignore` and excludes what's listed there (node_modules, dist, build, .venv, etc.). No hardcoding needed.

### Packing all repos in one go

```bash
# Repos on WSL (/home/chris/projects/)
WSL_REPOS="job-ops cv-tailoring blog-chat opencode-go crowsystems"

# Repos on Windows (/mnt/c/Users/chris/projects/)
WIN_REPOS="auto-editor cook-2026 pricehooks"

for repo in $WSL_REPOS; do
  cd /home/chris/projects/$repo
  tar -czf /mnt/d/backups/$repo.tar.gz --exclude-vcs-ignores .
  echo "✓ $repo archivado"
done

for repo in $WIN_REPOS; do
  cd /mnt/c/Users/chris/projects/$repo
  tar -czf /mnt/d/backups/$repo.tar.gz --exclude-vcs-ignores .
  echo "✓ $repo archivado"
done
```

Unpacking on Omarchy:

```bash
mkdir -p ~/projects && cd ~/projects
for f in /mnt/d/backups/*.tar.gz; do tar -xzf "$f"; done
```

### Verifying what got archived

```bash
# See the contents of an archive (without extracting)
tar -tzf /mnt/d/backups/blog-chat.tar.gz | head -20

# Count files
tar -tzf /mnt/d/backups/blog-chat.tar.gz | wc -l

# Verify .git is included
tar -tzf /mnt/d/backups/blog-chat.tar.gz | grep '\.git/' | head -5
```

### Live mirror (uncompressed, updatable)

If instead of a snapshot I want a mirror that updates:

```bash
rsync -avz --delete --exclude-from=.gitignore /home/chris/projects/blog-chat/ /mnt/d/backups/blog-chat/
```

### Toolchain (MISE)

Mise keeps the global config in `~/.config/mise/config.toml`. Each repo can have its own `mise.toml`, but the global one defines the base versions.

```bash
# Backup: copy global config
cp ~/.config/mise/config.toml /mnt/d/backups/mise-global.toml

# Backup: copy each repo's config that has mise.toml
for repo in /home/chris/projects/*/; do
  [ -f "$repo/mise.toml" ] && cp "$repo/mise.toml" /mnt/d/backups/mise-$(basename $repo).toml
  [ -f "$repo/.mise.toml" ] && cp "$repo/.mise.toml" /mnt/d/backups/mise-$(basename $repo).toml
done

# Restore on Omarchy:
# 1. Install mise
curl https://mise.run | sh
# 2. Copy global config
cp mise-global.toml ~/.config/mise/config.toml
# 3. Install all versions
mise install
```

### SSH

A single ED25519 key, different on WSL and Windows. `known_hosts` regenerates on connect, not worth backing up.

```bash
# Backup (from WSL, the key I'll use on Omarchy)
mkdir -p /mnt/d/backups/ssh
cp ~/.ssh/id_ed25519 /mnt/d/backups/ssh/
cp ~/.ssh/id_ed25519.pub /mnt/d/backups/ssh/
cp ~/.ssh/config /mnt/d/backups/ssh/

# Restore on Omarchy
mkdir -p ~/.ssh
cp ~/backups/ssh/id_ed25519 ~/.ssh/
cp ~/backups/ssh/id_ed25519.pub ~/.ssh/
cp ~/backups/ssh/config ~/.ssh/
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub ~/.ssh/config
```

### opencode

The full config lives in `~/.config/opencode/`. There are local plugins, global AGENTS.md, custom commands and skills.

```bash
# Backup: the whole opencode directory, minus node_modules
rsync -av --exclude='node_modules' ~/.config/opencode/ /mnt/d/backups/opencode-config/

# Restore on Omarchy
rsync -av ~/backups/opencode-config/ ~/.config/opencode/
cd ~/.config/opencode && npm install
```

### Docker (stacks)

Don't back up images or volumes — they rebuild with `docker compose up -d`. I only need the compose files and the `.env`s. Of the 15 stacks found, 4 use EnvSitter (`.envsitter/pepper`).

```bash
# Backup of every stack with compose
#!/bin/bash
STACKS=(
  "/home/chris/projects/net.chrislabs/blog-chat"
  "/home/chris/projects/phone-2026/pricehooks"
  "/home/chris/projects/com.latitudm2m/fleet-operations"
  "/home/chris/projects/mx.com.crowsystems/crm"
  "/home/chris/projects/mx.com.crowsystems/web"
  "/home/chris/projects/mx.com.crowsystems/api"
  "/home/chris/projects/pallets-product-retail/infra"
  "/home/chris/projects/net.chrislabs/cook-tournament-2026"
  "/home/chris/projects/net.chrislabs/autonomous-opencode/web"
  "/home/chris/projects/net.chrislabs/CV_Host"
)

for stack in "${STACKS[@]}"; do
  name=$(echo $stack | sed 's|.*/||')
  mkdir -p /mnt/d/backups/docker/$name
  cp $stack/docker-compose*.yml /mnt/d/backups/docker/$name/
  cp $stack/.env* /mnt/d/backups/docker/$name/ 2>/dev/null
  # EnvSitter: copy pepper files
  [ -d "$stack/.envsitter" ] && cp -r $stack/.envsitter /mnt/d/backups/docker/$name/
done
```

> **Note:** cloudflared needs a new token on Omarchy. The cloudflare `.env`s won't work as-is. The restore script ([gist](https://gist.github.com/chris-cadev/de9317386e6f756a8287523bd5c87da0)) brings the stacks up automatically.

### Dotfiles

The komorebi, whkd and YASB configs are useless on Linux, but I keep them as reference in case I need to remember how they worked. What does migrate is Alacritty and Catppuccin.

```bash
# Backup: Alacritty + Catppuccin (migrate to Omarchy)
mkdir -p /mnt/d/backups/dotfiles
cp -r ~/.config/alacritty/ /mnt/d/backups/dotfiles/alacritty/
cp -r ~/.config/catppuccin/ /mnt/d/backups/dotfiles/catppuccin/ 2>/dev/null

# Backup: Windows references (komorebi, whkd, YASB)
cp -r /mnt/c/Users/chris/.config/komorebi/ /mnt/d/backups/dotfiles/komorebi/
cp ~/.config/whkd/ /mnt/d/backups/dotfiles/whkd/ 2>/dev/null
cp -r /mnt/c/Users/chris/.config/yasb/ /mnt/d/backups/dotfiles/yasb/ 2>/dev/null

# The Hyprland mapping is already in omarchy-mapping.md (in the move-out-windows repo)
```

### Entertainment

Steam cloud handles saves. The N64 ones are in Ares. Parsec works but Linux hosting is limited — evaluating Sunshine + Moonlight as an alternative.

```bash
# Backup: N64 saves (Ares)
mkdir -p /mnt/d/backups/gaming
cp -r ~/.ares/ /mnt/d/backups/gaming/ares-saves/

# Steam: no backup needed, but just in case
cp -r ~/.steam/steam/userdata/ /mnt/d/backups/gaming/steam-userdata/ 2>/dev/null
```

### Scripts

`tech-workspace/apps/` has ~30 bash scripts that do migrate. The Windows `.ps1` files (komorebi, run, obsidian-wsl) stay. They're already covered by the repo loop if `tech-workspace` is on the list.

```bash
# If tech-workspace isn't in the repo loop, copy just the scripts folder
rsync -av /home/chris/projects/tech-workspace/apps/ /mnt/d/backups/scripts/tech-workspace-apps/
cp /home/chris/projects/merge-media.sh /mnt/d/backups/scripts/
```

### Bootstrap: install scripts for Omarchy

These scripts run after installing Omarchy to prepare the environment. Each is standalone, but `bootstrap-all.sh` orchestrates all of them in order.

**Orchestrator** ([gist](https://gist.github.com/chris-cadev/221a40407be24082b9275bb30e48418a)): runs all scripts in sequence.

| Script | Gist | What it does |
|--------|------|----------|
| `mise.sh` | [gist](https://gist.github.com/chris-cadev/9acea44e34f7bcebeb5d1d7e2c2e73c4) | Installs mise, copies global config, runs `mise install` |
| `opencode.sh` | [gist](https://gist.github.com/chris-cadev/214ef0a8b3cae4e790db6c45f4f260ac) | Installs opencode, copies config, AGENTS.md, plugins |
| `shell.sh` | [gist](https://gist.github.com/chris-cadev/fe16289e4de9719e53d5e47c0490db71) | ZSH + fzf + zoxide + oh-my-posh + autosuggestions + syntax-highlighting |
| `ssh.sh` | [gist](https://gist.github.com/chris-cadev/1ab8c2fb9d90c8a0632ffac476f633e2) | Restores ED25519 keys, SSH config, correct permissions |
| `docker-restore.sh` | [gist](https://gist.github.com/chris-cadev/de9317386e6f756a8287523bd5c87da0) | Restores compose + .env of each stack, brings containers up |

The ones still to create (for now documented as inline commands): `fonts.sh`, `nvidia.sh`, `davinci-studio.sh`, `ares.sh`, `obs-portable.sh`, `coop.sh`, `opendesign.sh`.

```bash
# Quick use: download and run the orchestrator
curl -sL https://gist.githubusercontent.com/chris-cadev/221a40407be24082b9275bb30e48418a/raw/bootstrap-all.sh | bash -s ~/backups
```

## First steps on Omarchy

I installed Omarchy on Oct 23. First boot got going with the bootstrap scripts: mise with the versions, opencode with config and plugins, shell with ZSH plus fzf and zoxide, SSH keys and the docker stacks. My first impression was that the komorebi and YASB to Hyprland and waybar mapping did make sense in practice.

## Lessons learned

What worked was the inventory: knowing what I had before moving anything meant the restore wasn't blind. The mapping did work as a base, but I filled in what was missing with AI: it helped me close gaps and in several cases the new system already had a way to do the same thing differently, even better. That made the transition much easier. One surprise: I didn't need ShareX because the new system already had a very good screenshot manager. The hardest part was accepting that some tools have no one-to-one replacement, but several resolved themselves that way. If I did it again, I'd run the bootstraps in order from day one instead of trying them one by one. And the most expensive lesson: back up everything you want to take. What lived inside WSL and I hadn't pushed to GitHub or backed up got lost in the move, several little things I can't even remember now.

---

This log closes here. The story continues in [the 40-day Omarchy log](<!-- LINK draft 2026-12-02-1151-2 -->).
