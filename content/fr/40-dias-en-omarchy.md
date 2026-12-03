---
title: '40 jours sur Omarchy : ce qui a marché et ce qui a fait mal'
created: '2026-12-02'
updated: '2026-12-02'
description: Quarante jours hors Windows avec Omarchy, ce qui a marché et ce qui
  a fait mal, avec dates, commandes et captures.
tags:
- omarchy
- linux
- hyprland
- bitacora
slug: 40-dias-en-omarchy
lang: fr
lang_group: 40-dias-en-omarchy
---

J'ai installé [Omarchy](https://omarchy.org/) le 23 octobre 2026. Aujourd'hui 2 décembre, 40 jours après, voilà le quotidien hors Windows.

<!-- Suite de content/_drafts/2026-09-22-moving-out-windows.md et content/es/volver-a-linux.md, citer sans répéter l'inventaire -->

## Ce qui a bien marché

Depuis le premier jour, diagnostiquer avec l'IA a marché : xdg-desktop-portal-hyprland (le pont pour partager l'écran et prendre des captures) a planté et je l'ai ouvert avec le core dump. Depuis, les outils d'IA balancent des commandes Linux direct, sans traduire vers [PowerShell](https://learn.microsoft.com/en-us/powershell/). [Opencode](https://opencode.ai) tourne sans le « unknown hard error » que j'avais sur Windows en fermant avec Ctrl+C.

Le 24 octobre j'ai réparé les délais de sleep et logout. Le 25 octobre j'ai mis le screensaver à 15 min et le lock à 17 pour qu'il ne sorte pas en pleine scène sur [Netflix](https://www.netflix.com/) ou en regardant des vidéos, et j'ai configuré le Caps Lock à ma façon : caps pour les majuscules avec double shift actif, et les accents espagnols avec mes touches de toujours. Au début le double shift m'a perturbé, mais après j'ai pigé l'idée, pareil pour le double alt pour changer de langue. Tout ça est resté dans la config [Hyprland](https://hypr.land/).

Le 26 octobre j'ai viré l'écran blanc avec des lignes à la connexion et mis la veilleuse auto selon sunset et sunrise d'après ma position.

![Calendrier de décembre ouvert depuis la barre du haut d'Omarchy](../assets/omarchy-calendario-waybar.png)

Le mapping de mon ancien setup a avancé : je venais de [komorebi](https://github.com/LGUG2Z/komorebi) avec padding 4 et 7 workspaces, [YASB](https://github.com/amnweb/yasb) en haut et une trentaine de raccourcis dans [whkd](https://github.com/LGUG2Z/whkd), le tout vers Hyprland et [waybar](https://github.com/Alexays/Waybar). Le 1er novembre j'ai nettoyé le launcher SUPER+Space : viré les entrées [Minecraft](https://www.minecraft.net/), [Zen](https://zen-browser.app/) et éditeurs que je n'utilise pas pour ne pas misclicker. Le launcher couvre bien [PowerToys Run](https://learn.microsoft.com/en-us/windows/powertoys/run) et [Flow Launcher](https://github.com/Flow-Launcher/Flow.Launcher) : apps, système, toggles, clipboard, emoji et captures dans un seul menu. Manquent calculette et recherche web, ce sera pour plus tard avec comment ajouter plus de trucs au launcher.

![Menu racine d'Omarchy avec SUPER+Space : Apps, Learn, Appearance, Trigger, Setup, Install, Remove, Update, About et System](../assets/omarchy-menu-super-espacio.png)

Le truc le plus entre frustrant et drôle m'est arrivé le 2 novembre : je voulais changer le fond du lock screen et j'ai installé un plugin tiers. Il m'a bloqué dehors : je tapais le mot de passe et ça ne rentrait pas, sans erreur ni aviso de tentatives. J'ai rebooté pour entrer par le login normal, viré le plugin et demandé à l'IA de changer le fond. Fait, basta. C'était frustrant parce que je pensais devoir tout réinstaller, mais rebooter et entrer par le login déjà inclus a suffi. Je ne sais pas si les designers avaient prévu ce cas, mais ça m'a sauvé. J'étais persuadé que tout passait par des plugins et au final c'était juste changer quelle image il prend.

Les scripts de bootstrap ont tourné le même 23 octobre et m'ont épargné la config à la main : shell avec [ZSH](https://www.zsh.org/) plus [fzf](https://github.com/junegunn/fzf) et [zoxide](https://github.com/ajeetdsouza/zoxide) prêt à bosser, clés SSH restaurées avec les bonnes permissions et stacks [docker](https://www.docker.com/) remontés avec restore sans se battre compose par compose.

Le 4 novembre j'ai réparé la licence [DaVinci Studio](https://www.blackmagicdesign.com/products/davinciresolve) avec les permissions de dossiers : elle ne validait pas la clé parce que le dossier de licence et ceux des plugins et téléchargements n'avaient pas le droit d'écriture. J'étais déjà en train d'écrire au support avec mes infos d'achat, le modèle et tout. Ils ont dit qu'ils allaient répondre, je crois qu'ils ont répondu genre deux jours après. Mais avant ces deux jours je l'avais déjà résolu avec l'IA en pur commandes Linux : sudo chmod et sudo chown dossier par dossier (`/opt/resolve/.license` et `~/.local/share/DaVinciResolve`).

Le son [WhatsApp](https://www.whatsapp.com/) est revenu le 9 novembre et la cause était drôle : en ouvrant l'audio dans la barre du haut on peut scroller, mais en scrollant j'avais baissé le volume de WhatsApp sans faire exprès. J'ai juste scrollé là et remonté le son. Je me battais avec le système parce que des jours avant j'avais touché à l'audio pour les dictations et je ne savais pas si c'était moi.

![Panneau audio d'Omarchy avec sorties Scarlett Solo USB, entrées et sources par app comme LibreWolf](../assets/omarchy-audio-sources.png)

Le 11 novembre j'ai branché le scanner parce qu'il me fallait scanner des papiers. Je ne les ai pas scannés ce jour-là, je l'ai juste laissé prêt pour les jours suivants.

Le 13 novembre j'ai installé [Affinity](https://affinity.serif.com/) et [Stremio](https://www.stremio.com/), ça oui avec l'IA, sans commandes. Affinity via [AppImage](https://appimage.org/) avec approches des forums comparées à mon système, plus échelle DPI vérifiée sur mon écran et icône vers le launcher. En chemin j'ai réutilisé des données d'un Docker dans un autre projet et connecté la montre en Bluetooth.

![Panneau audio d'Omarchy avec sorties Scarlett Solo USB et moniteur système avec CPU, mémoire et processus](../assets/omarchy-audio-monitor.png)

[ShareX](https://getsharex.com/), qui allait me manquer je pensais, pas besoin : le système a omasnap, son gestionnaire de screenshots, avec Print pour capturer et Alt+Print pour enregistrer.

Les scripts qui manquaient existent déjà dans le repo, du 00 au 16 : fonts, nvidia, davinci, ares, obs, coop, opendesign et même gaming et librewolf. Plus des gists en vrac.

Les captures tombent dans ~/Pictures et les enregistrements dans ~/, faut que je règle ça, avec date et heure dans le nom.

Le 27 octobre j'ai commencé à créer des timers adaptés à ma routine : mes façons d'utiliser l'ordi, mes cycles de sommeil et le boulot de chaque jour. Tout avec l'aide de l'IA, mais pensés pour moi. Comme ça sont nés : le 27 octobre nightlight-sync, la nuit du 1er novembre tout le système de reviews avec briefing, rollups et autocommit, le 16 novembre l'archive de dictations pour le tar du 28, et le 29 novembre le refresh de cliamp. Ce que fait chacun, en bref :

- [`nightlight-sync`](https://gist.github.com/chris-cadev/961306e45d474326df1fd01e42b7741f), quotidien 10:00 : rafraîchit l'horaire de [hyprsunset](https://github.com/hyprwm/hyprsunset) d'après ta position.
- [`review-briefing`](https://gist.github.com/chris-cadev/da78602d6d5d93e073d78502f2719e48), quotidien 7:55 : génère le briefing du jour.
- [`rollup-weekly`](https://gist.github.com/chris-cadev/ce4f54b92e394affbf4b37ccef9971d0), dimanche 8:30 : résume la semaine. [`rollup-weekly-remind`](https://gist.github.com/chris-cadev/5ea929d51fb18163f1c0a015a4772cea) prévient le samedi trois fois.
- [`rollup-monthly`](https://gist.github.com/chris-cadev/49b5a6cd3c2256cfcc844f6570544be5), jour 1 à 10:00 : résume le mois. [`rollup-monthly-remind`](https://gist.github.com/chris-cadev/d289e439f27e30126523f6d5d5d98431) vérifie trois fois par jour si demain il faut.
- [`rollup-quarterly`](https://gist.github.com/chris-cadev/f12793505783fa6f7717a1fb0cb0bde7), 1 jan/avr/juil/oct à 13:00 : résume le trimestre. Aussi avec [`rollup-quarterly-remind`](https://gist.github.com/chris-cadev/a4e431bfcf2994800b214fce801fa16a).
- [`opencode-autocommit`](https://gist.github.com/chris-cadev/3427f16b1bdbd0c9c7530dc1435c2a6f), 15:00 et 21:00 : commite ~/projects seulement et rattrape s'il a raté l'heure.
- [`dictation-archive`](https://gist.github.com/chris-cadev/972972fb975139ced37725b496ca5729), jour 28 à 3:00 : met les dictations de plus de 30 jours dans un tar.
- [`refresh-cliamp-playlists`](https://gist.github.com/chris-cadev/3bd6fd5847525d2949886653d3fa3a92), quotidien 6:30 : scan rapide. [`refresh-cliamp-playlists-weekly`](https://gist.github.com/chris-cadev/747efb22dcf3aa004347dab9606aabd6) du dimanche 5:30 fait le complet.

## Ce qui fait encore mal

Les crashs d'apps continuent : [rustc](https://www.rust-lang.org/), [Ghostty](https://ghostty.org/), [LibreWolf](https://librewolf.net/) plusieurs fois et [Chromium](https://www.chromium.org/). Oui c'est de la friction que je n'avais pas sur Windows, mais au final ça m'aide à mieux comprendre le système que j'utilise au quotidien. Chaque crash m'apprend où regarder : logs, versions et ce qui a cassé l'update. Quand ça plante la petite fenêtre du robot sort : on essaie de résoudre avec l'IA ou on publie vers Omarchy pour qu'ils réparent. C'est déjà hors du scope d'utiliser le système et c'est bien, mais ça brûle des tokens même si l'IA est gratos ou subventionnée. Toutes ces frictions se résolvent en disant à l'IA quoi lire, toujours avec prudence, backups et conscience de ce que fait l'ordi. Les prompts système couvrent déjà le fait de ne rien casser de grave. L'update ne passe pas complet à cause de mes customs : DaVinci, Affinity, [OBS](https://obsproject.com/) et trucs comme ça. Sur un système stock sans autant bidouiller ça roule.

DaVinci c'était en deux parties : la licence réglée le 4 novembre, mais glisser-déposer d'omafile vers le media pool ne marchait pas et pour moi c'est un hard requirement. Bouger des fichiers avec l'explorateur de DaVinci en éditant c'est pénible, donc va falloir ouvrir une autre session ou chercher sur internet comment le résoudre. DaVinci le résout déjà avec son explorateur, mais le drag and drop est plus facile et rapide. En plus les MP4 du mount persist se jouaient sans son, donc j'ai laissé yt-dlp par défaut en mkv avec h264 et flac pour éditer.

La [GTX 1060](https://www.techpowerup.com/gpu-specs/geforce-gtx-1060-6-gb.c2862) avec driver 580 tourne sans broncher. Côté gaming, [Steam](https://store.steampowered.com/) est resté installé et la [Nintendo Switch](https://www.nintendo.com/us/gaming-systems/switch/) avec Smash Ultimate couvre le peu que je joue. Il y a peu j'ai installé des mods [GTA San Andreas](https://www.rockstargames.com/games/sanandreas) avec une session opencode et dans l'ensemble très bien : jouable, avec détails de souris et cinématiques figées, crashs de tourner hors du système pour lequel le jeu a été conçu.

## Où j'en suis

Installé le 23 octobre, aujourd'hui 2 décembre ça fait 40 jours hors Windows. À ce stade c'est plus un test, c'est mon système au quotidien.

Dans ce système : 12 threads et 6 cœurs CPU (Ryzen 5 3600), 31 Go de RAM, 6 Go de vidéo (GTX 1060), 1 To NVMe pour le système et presque 6 To sur tous les disques.

La suite : faire tomber les douleurs ci-dessus, élagage des extensions (j'en avais 181 et il y en a 187) et drag and drop DaVinci. J'ai déjà bien testé le système, il me plaît et je le garde au moins un an pour utiliser Linux pour presque tout. Avec [mc.chrislabs.net](https://mc.chrislabs.net?utm_source=blog&utm_medium=post&utm_campaign=40-dias-en-omarchy) en ligne, place aux projets : side-hustles, itube, le blog et crowsystems.

![Bureau Omarchy en tiling : LibreWolf avec l'index du blog, terminal et VS Code ouverts, barre du haut avec mercredi 2 décembre](../assets/omarchy-40-dias-escritorio.png)

Quarante jours et on continue.
