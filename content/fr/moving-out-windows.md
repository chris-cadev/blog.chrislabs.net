---
title: 'Moving Out Windows : journal de migration vers Omarchy'
slug: moving-out-windows
tags:
- linux
- omarchy
- windows
- mudanza
- productividad
created: '2026-09-22'
updated: '2026-09-22'
description: Journal de migration de Windows vers Omarchy, une distribution Arch
  Linux créée par DHH. Inventaire, outils et leçons apprises.
lang: fr
lang_group: moving-out-windows
---

J'utilise Windows depuis mes six ans, pratiquement toute ma vie. Linux est arrivé après, par épisodes, quand j'ai commencé l'université (2015). Les quatre années de licence sont celles où je l'ai le plus touché, mais toujours comme second système. J'avais déjà essayé de migrer en mai 2026, mais ça ne s'est pas fait. Cette fois j'ai fait l'inventaire complet avant de bouger quoi que ce soit. Maintenant j'ai décidé de sauter complètement vers [Omarchy](https://omarchy.org/), une distribution Arch Linux créée par [DHH](https://world.hey.com/dhh). Ce journal documente le processus : de l'inventaire de ce que j'ai jusqu'à l'installation et la configuration finales.

<!-- PLACEHOLDER : image de bienvenue ou capture Omarchy -->

## Pourquoi je quitte Windows

La raison principale, c'est la vitesse. PowerShell met une seconde à charger, ça semble rien, mais ces micro-frictions s'accumulent quand on fait du travail créatif numérique. Pareil avec [Open Code](https://opencode.ai) : sur Windows c'est lent, et quand je le ferme avec Ctrl+C j'ai un « unknown hard error » et le terminal se ferme. Je ne sais pas si c'est un truc de Bun, de Node, ou de mon setup PowerShell, mais c'est une friction de plus que je subis.

VS Code charge parfois lentement, peut-être à cause des 181 extensions installées. Il faudra analyser lesquelles j'utilise vraiment et lesquelles je peux virer. Les intégrations Docker pourraient être plus simples. Et il y a quelque chose de plus profond : j'ai l'impression que mon système d'exploitation détermine comment les services numériques me trackent. Google, Instagram, Facebook, YouTube, Reddit reçoivent tous des données qui finissent par biaiser ce qu'on me montre, me poussant vers des produits physiques dont je n'ai pas besoin. Avec Linux il y a moins de ça. J'aime l'idée d'être moins consommateur et plus créateur.

![Mème en quatre panneaux sur l'espionnage : Microsoft dit « Wait, I can explain! », Google « You spy through the whole OS?? I spy only the web », Apple « Your users know that you're spying? » et Linux « You guys are spying? »](../assets/os-privacy-meme.jpg)

Omarchy m'a attiré parce que c'est Arch sans la douleur de la configuration initiale. DHH l'a pensé pour marcher dès le premier démarrage, sans cacher ce qu'il y a dessous.

Il y a aussi les jeux vidéo. Je ne joue presque plus, et ce à quoi je joue est souvent coopératif sans anti-cheat agressif. Pas besoin de Windows pour ça, avec les jeux qui tournent sous linux et ma Nintendo Switch avec Smash ça suffit. Je veux me faire plus de temps pour lire, et une partie de cette réorganisation passe par simplifier mon setup.

<!-- PLACEHOLDER : capture du bureau actuel sur Windows ou comparatif -->

## L'inventaire : ce que j'ai avant de migrer

La première étape, c'est savoir ce que j'emporte. J'ai utilisé `winget list` (~170 entrées), le registre Windows, `Get-AppxPackage`, `wsl --list`, `code --list-extensions` (181), `docker ps/images` et `mise ls` pour une carte complète.

### Système de base

Windows 10 Pro (build 26100) avec AtlasOS. WSL2 avec Debian + docker-desktop. Driver NVIDIA 581.57. Shell : PowerShell 7.6, Windows Terminal, Alacritty. Le tiling actuel c'est komorebi + whkd + YASB, un setup perso que je vais mapper vers Hyprland + waybar sur Omarchy.

### Disques

5 disques physiques : NVMe Samsung 970 EVO 1To (système, 258 Go libres), Kingston 120Go (backup), WD Blue 1To (DaVinci Projects, SteamLibrary), WD Black 2To (lab, anime, un mp4 de 58 Go), WD Blue 2To (PARA, Downloads, Videos, notes vocales). Sur Arch il faut monter les NTFS via ntfs-3g et confirmer les UUID avec `blkid`.

### Outils dev

- **mise** : gestionnaire de versions : bun 1.3.14, deno 2.8.0, go 1.26.5, java 26.0.1, maven 3.9.16, node 26.9.0, python 3.14.5, rust 1.95, neovim 0.12.2. La config est déjà dans `mise-config.toml`
- **Docker** : 22 conteneurs, 8 stacks : job-seeking, crowsystems (app + api), crowsys (api + nginx + copyparty + db), cook-2026, pricehooks, pallet-flow, pc/syncthing, autonomous-opencode. 38 volumes (1,96 Go, 87 % récupérable), images 15 Go + build cache 13 Go
- **VS Code** : 181 extensions catégorisées : 88 langages (Python+data, JS/TS/web, systèmes/JVM/mobile, DB), 20 plateforme (Docker, remote, git), 7 docs, 21 esthétique, 25 productivité, 14 config, 3 IA. Élagage suggéré : 9 thèmes vers 1 (Catppuccin), virer remote-wsl (inutile sur Arch), powershellprotools et tfswitcher (Windows-only), doublons sqlite et mysql
- **SSH** : connexions perso que je migre telles quelles

### Projets

32 sur Windows (`C:\Users\chris\projects`), 26 repos sur WSL (`/home/chris/projects`). Classés en trois tiers : **en cours** (job-ops, cv-tailoring, blog-chat, opencode-go, crowsystems), **en attente** (auto-editor, obsidian-clipper, cook-2026, pricehooks, autonomous-opencode) et **en hold** (fleetops, micoach, palets, net.chrislabs/contenedor). Ceux en hold ne migrent pas pour l'instant.

### Scripts

Il y a des scripts en vrac dans `~/projects/` non versionnés, le plus utile c'est `merge-media.sh` pour joindre des fichiers par date. Dans les repos, `tech-workspace/apps/` a ~30 scripts bash qui migrent. Les `.ps1` Windows (komorebi, run, obsidian-wsl) restent.

### Raccourcis et tiling

komorebi gère les fenêtres avec padding 4, 7 workspaces BSP, bordures Catppuccin Mocha. YASB c'est la barre du haut : workspaces, horloge, media, systray, volume, CPU, mémoire. whkd a ~30 raccourcis pour apps, fenêtres et système. PowerToys ajoute Alt+Espace (PowerToys Run) et FancyZones. Tout ça se mappe vers Hyprland/waybar sur Omarchy.

### Jeux

30 jeux sur Steam. 11 sont natifs Linux (Terraria, Hades, Undertale, SpeedRunners). 7 tournent platinum avec Proton. 8 sont gold (à tester). Fall Guys et THE FINALS utilisent EAC, le matchmaking peut rater sur Linux. Pour l'accès distant j'utilise Parsec, mais l'hébergement sur Linux est limité, l'alternative c'est Sunshine + Moonlight.

### Shell et profils

PowerShell 7 a oh-my-posh, posh-fzf (Ctrl+T fichiers, Alt+C dossiers, Ctrl+R historique), zoxide, Terminal-Icons. ZSH sur WSL est plus basique, sans fuzzy ni autosuggestions, et a JAVA_HOME et ANDROID_HOME cassés. Sur Arch il me faudra zsh + fzf + zoxide + oh-my-posh + autosuggestions + syntax-highlighting, tout a déjà un script d'installation.

### Médias et modèles locaux

DaVinci Resolve 21 avec licence Studio, nécessaire pour H.264/H.265 sur Linux. 121 LUTs. Modèles locaux ~10 Go (gemma-4 E2B/E4B). OBS portable. Calibre avec 34 auteurs. Affinity 3.2.3 (Photo+Designer+Publisher, gratuit). Pake emballe 5 webs en apps : WhatsApp, ChatGPT, ExcaliDraw, Netflix, PairDrop. Pake supporte Linux, on peut les reconstruire avec pake-cli.

### Licences et réseau

Windows 11 Pro Retail, Office 365 Home Premium (abonnement, sur Arch on utilise le web). Que des imprimantes virtuelles. Réseau maison avec Syncthing qui synchro les dossiers entre appareils. 2 coffres Obsidian.

### Usage réel (historiques)

Ce que je lance le plus : `git` (182 sur PowerShell, 1345 sur WSL), `docker` (130/294), `opencode` (122/525), `python` (84), `nvim` (39/50), `mise` (29/443). Le schéma est clair : WSL est déjà mon vrai environnement de travail, Windows n'est que l'hôte.

### Configs et dotfiles

Tout est documenté dans le repo `move-out-windows` : komorebi.json, config + styles YASB, whkdrc, config mise, opencode.jsonc. Le mapping vers Hyprland/waybar est déjà dans `docs/migracion/omarchy-mapping.md`.

## Ce que je veux garder

La checklist est déjà dans le repo `move-out-windows` :

- **Toolchain** : MISE avec toutes les versions (bun, deno, go, java, maven, node, python, rust, neovim)
- **SSH** : config et clés perso
- **opencode** : jsonc + plugins + AGENTS.md global
- **Docker** : 8 stacks avec compose et `.env` via EnvSitter (sauf cloudflared sans nouveau token)
- **Repos** : ceux « en cours » et « en attente ». Ceux en hold restent.
- **Dotfiles** : mapping komorebi/whkd/YASB → Hyprland/waybar, configs Alacritty + Catppuccin Mocha
- **Scripts** : tout `tech-workspace/apps/`, `merge-media.sh`, scripts blog-chat et pricehooks
- **Divertissement** : saves N64 sauvegardées, Steam cloud couvert, Ares pour l'émulation, Parsec pour l'accès distant (hébergement Linux limité, évaluer Sunshine/Moonlight comme alternative)
- **Bootstrap** : 10 scripts d'install dans le repo (mise, opencode, opendesign, ares, nvidia, coop, fonts, davinci-studio, obs-portable, shell) et prompts pour qu'opencode décide chaque migration

Ce que je dois remplacer (je n'écarte pas l'idée, juste l'implémentation Windows-only) : komorebi (tiling des fenêtres → Hyprland), whkd (raccourcis clavier → binds Hyprland), YASB (barre de statut → waybar), PowerToys Run (launcher → rofi/wofi), Flow Launcher (un autre launcher). J'aime ces outils, mais ils sont natifs Windows. Le mapping vers Hyprland/waybar couvre déjà komorebi/whkd/YASB ; restent PowerToys Run et Flow Launcher.

## Archivage avant de migrer : commandes pour le disque D

Avant d'effacer Windows, je veux compresser et bouger l'important vers le disque D (WD Blue 2To). Tout se fait depuis WSL — là j'ai accès aux deux disques : `/home/chris/projects` et `/mnt/c/Users/chris/projects`.

**Règle générale :** ne pas sauvegarder ce qui peut se régénérer. Si c'est dans `.gitignore`, ça ne va pas sur le disque D. `npm install` reconstruit `node_modules`, `bun run build` reconstruit `dist/`.

### Empaqueter un repo : code + `.git` en un seul fichier

L'idée c'est qu'en décompressant sur Omarchy le repo soit prêt avec remotes, branches et historique. Un seul `.tar.gz` par repo.

```bash
# Depuis WSL, un repo sur l'un ou l'autre disque
cd /home/chris/projects/blog-chat
tar -czf /mnt/d/backups/blog-chat.tar.gz --exclude-vcs-ignores .

# Si le repo est sur le disque C de Windows
cd /mnt/c/Users/chris/projects/otro-repo
tar -czf /mnt/d/backups/otro-repo.tar.gz --exclude-vcs-ignores .

# Sur Omarchy, décompresser et c'est prêt
tar -xzf blog-chat.tar.gz -C ~/projects/
# Résultat : ~/projects/blog-chat/ avec .git, remotes, tout
```

`--exclude-vcs-ignores` lit les `.gitignore` de chaque dossier et exclut ce qui y figure (node_modules, dist, build, .venv, etc.). Rien à hardcoder.

### Empaqueter tous les repos d'un coup

```bash
# Repos sur WSL (/home/chris/projects/)
WSL_REPOS="job-ops cv-tailoring blog-chat opencode-go crowsystems"

# Repos sur Windows (/mnt/c/Users/chris/projects/)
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

Pour décompresser sur Omarchy :

```bash
mkdir -p ~/projects && cd ~/projects
for f in /mnt/d/backups/*.tar.gz; do tar -xzf "$f"; done
```

### Vérifier ce qui a été archivé

```bash
# Voir le contenu d'un archive (sans extraire)
tar -tzf /mnt/d/backups/blog-chat.tar.gz | head -20

# Compter les fichiers
tar -tzf /mnt/d/backups/blog-chat.tar.gz | wc -l

# Vérifier que .git est inclus
tar -tzf /mnt/d/backups/blog-chat.tar.gz | grep '\.git/' | head -5
```

### Miroir vivant (non compressé, actualisable)

Si au lieu d'un snapshot je veux un miroir qui se met à jour :

```bash
rsync -avz --delete --exclude-from=.gitignore /home/chris/projects/blog-chat/ /mnt/d/backups/blog-chat/
```

### Toolchain (MISE)

Mise garde la config globale dans `~/.config/mise/config.toml`. Chaque repo peut avoir son `mise.toml`, mais la globale définit les versions de base.

```bash
# Backup : copier la config globale
cp ~/.config/mise/config.toml /mnt/d/backups/mise-global.toml

# Backup : copier les configs de chaque repo qui a mise.toml
for repo in /home/chris/projects/*/; do
  [ -f "$repo/mise.toml" ] && cp "$repo/mise.toml" /mnt/d/backups/mise-$(basename $repo).toml
  [ -f "$repo/.mise.toml" ] && cp "$repo/.mise.toml" /mnt/d/backups/mise-$(basename $repo).toml
done

# Restore sur Omarchy :
# 1. Installer mise
curl https://mise.run | sh
# 2. Copier la config globale
cp mise-global.toml ~/.config/mise/config.toml
# 3. Installer toutes les versions
mise install
```

### SSH

Une seule clé ED25519, différente sur WSL et Windows. Le `known_hosts` se régénère à la connexion, ça ne vaut pas la peine de le sauvegarder.

```bash
# Backup (depuis WSL, la clé que je vais utiliser sur Omarchy)
mkdir -p /mnt/d/backups/ssh
cp ~/.ssh/id_ed25519 /mnt/d/backups/ssh/
cp ~/.ssh/id_ed25519.pub /mnt/d/backups/ssh/
cp ~/.ssh/config /mnt/d/backups/ssh/

# Restore sur Omarchy
mkdir -p ~/.ssh
cp ~/backups/ssh/id_ed25519 ~/.ssh/
cp ~/backups/ssh/id_ed25519.pub ~/.ssh/
cp ~/backups/ssh/config ~/.ssh/
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub ~/.ssh/config
```

### opencode

La config complète vit dans `~/.config/opencode/`. Il y a des plugins locaux, AGENTS.md global, commandes perso et skills.

```bash
# Backup : tout le dossier opencode, moins node_modules
rsync -av --exclude='node_modules' ~/.config/opencode/ /mnt/d/backups/opencode-config/

# Restore sur Omarchy
rsync -av ~/backups/opencode-config/ ~/.config/opencode/
cd ~/.config/opencode && npm install
```

### Docker (stacks)

Ne pas sauvegarder images ni volumes — ils se reconstruisent avec `docker compose up -d`. Il me faut juste les compose files et les `.env`. Sur les 15 stacks trouvés, 4 utilisent EnvSitter (`.envsitter/pepper`).

```bash
# Backup de tous les stacks avec compose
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
  # EnvSitter : copier les pepper files
  [ -d "$stack/.envsitter" ] && cp -r $stack/.envsitter /mnt/d/backups/docker/$name/
done
```

> **Note :** cloudflared a besoin d'un nouveau token sur Omarchy. Les `.env` de cloudflare ne marcheront pas tels quels. Le script de restore ([gist](https://gist.github.com/chris-cadev/de9317386e6f756a8287523bd5c87da0)) monte les stacks automatiquement.

### Dotfiles

Les configs de komorebi, whkd et YASB ne servent plus sur Linux, mais je les garde comme référence au cas où je dois me rappeler comment ils marchaient. Ce qui migre vraiment c'est Alacritty et Catppuccin.

```bash
# Backup : Alacritty + Catppuccin (migrent vers Omarchy)
mkdir -p /mnt/d/backups/dotfiles
cp -r ~/.config/alacritty/ /mnt/d/backups/dotfiles/alacritty/
cp -r ~/.config/catppuccin/ /mnt/d/backups/dotfiles/catppuccin/ 2>/dev/null

# Backup : références Windows (komorebi, whkd, YASB)
cp -r /mnt/c/Users/chris/.config/komorebi/ /mnt/d/backups/dotfiles/komorebi/
cp ~/.config/whkd/ /mnt/d/backups/dotfiles/whkd/ 2>/dev/null
cp -r /mnt/c/Users/chris/.config/yasb/ /mnt/d/backups/dotfiles/yasb/ 2>/dev/null

# Le mapping vers Hyprland est déjà dans omarchy-mapping.md (dans le repo move-out-windows)
```

### Divertissement

Steam cloud s'occupe des saves. Ceux de N64 sont dans Ares. Parsec marche mais l'hébergement sur Linux est limité — évaluer Sunshine + Moonlight comme alternative.

```bash
# Backup : saves N64 (Ares)
mkdir -p /mnt/d/backups/gaming
cp -r ~/.ares/ /mnt/d/backups/gaming/ares-saves/

# Steam : pas besoin de backup, mais au cas où
cp -r ~/.steam/steam/userdata/ /mnt/d/backups/gaming/steam-userdata/ 2>/dev/null
```

### Scripts

`tech-workspace/apps/` a ~30 scripts bash qui migrent. Les `.ps1` Windows (komorebi, run, obsidian-wsl) restent. Ils sont déjà couverts par la boucle des repos si `tech-workspace` est dans la liste.

```bash
# Si tech-workspace n'est pas dans la boucle des repos, copier juste le dossier des scripts
rsync -av /home/chris/projects/tech-workspace/apps/ /mnt/d/backups/scripts/tech-workspace-apps/
cp /home/chris/projects/merge-media.sh /mnt/d/backups/scripts/
```

### Bootstrap : scripts d'installation pour Omarchy

Ces scripts s'exécutent après installer Omarchy pour préparer l'environnement. Chacun est indépendant, mais `bootstrap-all.sh` les orchestre tous dans l'ordre.

**Orchestrateur** ([gist](https://gist.github.com/chris-cadev/221a40407be24082b9275bb30e48418a)) : exécute tous les scripts en séquence.

| Script | Gist | Ce qu'il fait |
|--------|------|----------|
| `mise.sh` | [gist](https://gist.github.com/chris-cadev/9acea44e34f7bcebeb5d1d7e2c2e73c4) | Installe mise, copie la config globale, exécute `mise install` |
| `opencode.sh` | [gist](https://gist.github.com/chris-cadev/214ef0a8b3cae4e790db6c45f4f260ac) | Installe opencode, copie la config, AGENTS.md, plugins |
| `shell.sh` | [gist](https://gist.github.com/chris-cadev/fe16289e4de9719e53d5e47c0490db71) | ZSH + fzf + zoxide + oh-my-posh + autosuggestions + syntax-highlighting |
| `ssh.sh` | [gist](https://gist.github.com/chris-cadev/1ab8c2fb9d90c8a0632ffac476f633e2) | Restaure les clés ED25519, config SSH, bonnes permissions |
| `docker-restore.sh` | [gist](https://gist.github.com/chris-cadev/de9317386e6f756a8287523bd5c87da0) | Restaure compose + .env de chaque stack, monte les containers |

Ceux qui restent à créer (pour l'instant documentés comme commandes inline) : `fonts.sh`, `nvidia.sh`, `davinci-studio.sh`, `ares.sh`, `obs-portable.sh`, `coop.sh`, `opendesign.sh`.

```bash
# Usage rapide : télécharger et exécuter l'orchestrateur
curl -sL https://gist.githubusercontent.com/chris-cadev/221a40407be24082b9275bb30e48418a/raw/bootstrap-all.sh | bash -s ~/backups
```

## Premiers pas sur Omarchy

J'ai installé Omarchy le 23 oct. Le premier démarrage a marché avec les scripts de bootstrap : mise avec les versions, opencode avec config et plugins, shell avec ZSH plus fzf et zoxide, clés SSH et les stacks docker. La première impression : le mapping de komorebi et YASB vers Hyprland et waybar avait bien du sens en pratique.

## Leçons apprises

Ce qui a marché c'est l'inventaire : savoir ce que j'avais avant de bouger a fait que le restore ne s'est pas fait à l'aveugle. Le mapping a bien servi de base, mais ce qui manquait je l'ai complété avec l'IA : elle m'a aidé à fermer les trous et dans plusieurs cas le nouveau système avait déjà comment faire pareil autrement, voire mieux. Ça a bien allégé la transition. Une surprise : pas besoin de ShareX parce que le nouveau système avait déjà un très bon gestionnaire de screenshots. Le plus dur a été d'accepter que certains outils n'ont pas d'équivalent un à un, mais plusieurs se sont résolus seuls comme ça. Si je le refaisais, je lancerais les bootstraps dans l'ordre dès le premier jour au lieu de les tester un par un. Et la leçon la plus chère : sauvegarder tout ce que je veux emporter. Ce qui vivait dans WSL et que je n'avais ni poussé sur GitHub ni sauvegardé s'est perdu dans la migration, plusieurs petits trucs dont je ne me rappelle même plus ce que c'était.

---

Ce journal se ferme ici. La suite dans [le log des 40 jours sur Omarchy](<!-- LINK draft 2026-12-02-1151-2 -->).
