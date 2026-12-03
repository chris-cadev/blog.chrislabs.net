---
title: '40 días en Omarchy: lo que sí funcionó y lo que dolió'
created: '2026-12-02'
updated: '2026-12-02'
description: Cuarenta días fuera de Windows con Omarchy, lo que jaló y lo que dolió,
  con fechas, comandos y capturas.
tags:
- omarchy
- linux
- hyprland
- bitacora
slug: 40-dias-en-omarchy
lang: es
lang_group: 40-dias-en-omarchy
---

Instalé [Omarchy](https://omarchy.org/) el 23 de octubre de 2026. Hoy 2 de diciembre, 40 días después, así va el día a día fuera de Windows.

<!-- Secuela de content/_drafts/2026-09-22-moving-out-windows.md y content/es/volver-a-linux.md, citar sin repetir inventario -->

## Lo que sí jaló

Desde el día uno diagnosticar con IA funcionó: tronó xdg-desktop-portal-hyprland (el puente para compartir pantalla y tomar capturas) y lo abrí con el core dump. Desde ahí las herramientas de IA tiran comandos de Linux directo, sin andar traduciendo a [PowerShell](https://learn.microsoft.com/en-us/powershell/). [Opencode](https://opencode.ai) corre sin el "unknown hard error" que me daba en Windows al cerrar con Ctrl+C.

El 24 de octubre arreglé los delays de sleep y logout. El 25 de octubre dejé el screensaver en 15 min y el lock en 17 para que no saliera a media película en [Netflix](https://www.netflix.com/) o viendo videos, y configuré el Caps Lock a mi modo: caps para mayúsculas con doble shift, y los acentos de español con mis teclas de siempre. Al principio me chocó lo del doble shift, pero luego le agarré la idea, igual el doble alt para cambiar de idioma. Todo eso quedó en la config de [Hyprland](https://hypr.land/).

El 26 de octubre quité la pantalla blanca con líneas al entrar y puse la luz nocturna automática por sunset y sunrise según mi ubicación.

![Calendario de diciembre abierto desde la barra superior de Omarchy](../assets/omarchy-calendario-waybar.png)

El mapeo de mi setup anterior avanzó: venía de [komorebi](https://github.com/LGUG2Z/komorebi) con padding 4 y 7 workspaces, [YASB](https://github.com/amnweb/yasb) arriba y unos 30 atajos en [whkd](https://github.com/LGUG2Z/whkd), todo hacia Hyprland y [waybar](https://github.com/Alexays/Waybar). El 1 de noviembre limpié el launcher de SUPER+Space: quité las entradas de [Minecraft](https://www.minecraft.net/), [Zen](https://zen-browser.app/) y editores que no uso para no darles click por error. El launcher sí cubre lo de [PowerToys Run](https://learn.microsoft.com/en-us/windows/powertoys/run) y [Flow Launcher](https://github.com/Flow-Launcher/Flow.Launcher): trae apps, sistema, toggles, clipboard, emoji y capturas en un solo menú. Faltan calculadora y búsqueda web, eso queda para después junto con cómo agregarle más cosas al launcher.

![Menú raíz de Omarchy con SUPER+Space: Apps, Learn, Appearance, Trigger, Setup, Install, Remove, Update, About y System](../assets/omarchy-menu-super-espacio.png)

La cosa más entre frustrante y graciosa que me pasó fue el 2 de noviembre: quise cambiar el fondo del lock screen y me instalé un plugin de terceros. Me dejó fuera: escribía la contraseña y no entraba, sin error ni aviso de intentos. Reinicié para entrar por el login normal, quité el plugin y le pedí a la IA que cambiara el fondo. Lo hizo y ya. Fue frustrante porque pensé que iba a tener que reinstalar todo, pero bastó reiniciar y entrar por el login inicial que ya trae. No sé si los maintainers pensaron en ese caso, pero me salvó. Yo andaba clavado en que todo era con plugins y al final solo era cambiar el path de la imagen que agarraba.

Los scripts de bootstrap corrieron el mismo 23 de octubre y me ahorraron la configuración a mano: shell quedó con [ZSH](https://www.zsh.org/) más [fzf](https://github.com/junegunn/fzf) y [zoxide](https://github.com/ajeetdsouza/zoxide) lista para trabajar, las llaves SSH restauradas con permisos correctos y los stacks de [docker](https://www.docker.com/) levantados con restore sin pelear compose por compose.

El 4 de noviembre arreglé la licencia de [DaVinci Studio](https://www.blackmagicdesign.com/products/davinciresolve) con permisos de carpetas: no validaba la clave porque la carpeta de la licencia y las de plugins y descargas no tenían permiso de escritura. Yo ya estaba escribiéndole a soporte con la información de mi compra, el modelo y todo eso. Dijeron que sí me iban a responder, creo que contestaron como a los dos días. Pero antes de esos dos días ya lo había resuelto con la IA a puro comando de Linux: sudo chmod y sudo chown carpeta por carpeta (`/opt/resolve/.license` y `~/.local/share/DaVinciResolve`).

El audio de [WhatsApp](https://www.whatsapp.com/) volvió a sonar el 9 de noviembre y la causa dio risa: al abrir el audio en la barra de arriba puedes escrolear, pero al escrolear le había bajado sin querer el volumen a WhatsApp. Nomás escroleé ahí y se lo volví a subir. Andaba peleado con el sistema porque días antes había movido cosas de audio para las dictations y no sabía si fui yo.

![Panel de audio de Omarchy con salidas Scarlett Solo USB, entradas y sources por app como LibreWolf](../assets/omarchy-audio-sources.png)

El 11 de noviembre conecté el escáner porque necesitaba escanear unos papeles. No los escaneé ese día, nomás lo dejé listo para los siguientes.

El 13 de noviembre instalé [Affinity](https://affinity.serif.com/) y [Stremio](https://www.stremio.com/), eso sí con la IA, sin comandos. Affinity fue por [AppImage](https://appimage.org/) con enfoques de foros comparados contra mi sistema, más escala DPI revisada en mi monitor e icono al launcher. En el camino reusé datos de un Docker en otro proyecto y conecté el reloj por Bluetooth.

![Panel de audio de Omarchy con salidas Scarlett Solo USB y monitor de sistema con CPU, memoria y procesos](../assets/omarchy-audio-monitor.png)

[ShareX](https://getsharex.com/), que pensé que iba a extrañar, no hizo falta: el sistema trae omasnap, su manejador de screenshots, con Print para capturar y Alt+Print para grabar.

Los scripts que faltaban ya existen en el repo, del 00 al 16: fonts, nvidia, davinci, ares, obs, coop, opendesign y hasta gaming y librewolf. Ya no son gists sueltos.

Las capturas caen en ~/Pictures y las grabaciones en ~/, eso lo tengo que arreglar, con fecha y hora en el nombre.

El 27 de octubre empecé a crear timers que se adaptaran a mi rutina: mis modos de usar la compu, mis ciclos de sueño y el trabajo de cada día. Todo con ayuda de la IA, pero pensados para mí. Así nacieron: el 27 de octubre el nightlight-sync, la noche del 1 de noviembre todo el sistema de reviews con briefing, rollups y autocommit, el 16 de noviembre el archive de dictations para el tar del día 28, y el 29 de noviembre el refresh de cliamp. Qué hace cada uno, en corto:

- [`nightlight-sync`](https://gist.github.com/chris-cadev/961306e45d474326df1fd01e42b7741f), diario 10:00: refresca el horario de [hyprsunset](https://github.com/hyprwm/hyprsunset) según tu ubicación.
- [`review-briefing`](https://gist.github.com/chris-cadev/da78602d6d5d93e073d78502f2719e48), diario 7:55: genera el briefing del día.
- [`rollup-weekly`](https://gist.github.com/chris-cadev/ce4f54b92e394affbf4b37ccef9971d0), domingo 8:30: resume la semana. El [`rollup-weekly-remind`](https://gist.github.com/chris-cadev/5ea929d51fb18163f1c0a015a4772cea) avisa el sábado tres veces.
- [`rollup-monthly`](https://gist.github.com/chris-cadev/49b5a6cd3c2256cfcc844f6570544be5), día 1 a las 10:00: resume el mes. El [`rollup-monthly-remind`](https://gist.github.com/chris-cadev/d289e439f27e30126523f6d5d5d98431) checa tres veces al día si mañana toca.
- [`rollup-quarterly`](https://gist.github.com/chris-cadev/f12793505783fa6f7717a1fb0cb0bde7), 1 de enero/abril/julio/octubre a las 13:00: resume el trimestre. También con [`rollup-quarterly-remind`](https://gist.github.com/chris-cadev/a4e431bfcf2994800b214fce801fa16a).
- [`opencode-autocommit`](https://gist.github.com/chris-cadev/3427f16b1bdbd0c9c7530dc1435c2a6f), 15:00 y 21:00: commitea ~/projects solo y se pone al corriente si se pasó la hora.
- [`dictation-archive`](https://gist.github.com/chris-cadev/972972fb975139ced37725b496ca5729), día 28 a las 3:00: mete las dictations de más de 30 días en un tar.
- [`refresh-cliamp-playlists`](https://gist.github.com/chris-cadev/3bd6fd5847525d2949886653d3fa3a92), diario 6:30: scan rápido. El [`refresh-cliamp-playlists-weekly`](https://gist.github.com/chris-cadev/747efb22dcf3aa004347dab9606aabd6) del domingo 5:30 hace el completo.

## Lo que todavía duele

Los crashes de apps siguen: [rustc](https://www.rust-lang.org/), [Ghostty](https://ghostty.org/), [LibreWolf](https://librewolf.net/) varias veces y [Chromium](https://www.chromium.org/). Sí es fricción que en Windows no tenía, pero al final me ayuda a entender mejor el sistema que uso día a día. Cada crash me enseña dónde mirar: logs, versiones y qué rompió el update. Cuando truenan sale la ventanita del robot: se intenta resolver con IA o se publica a Omarchy para que lo resuelvan. Eso ya está fuera del scope de usar el sistema y está bien, pero quema tokens aunque la IA sea gratis o subsidiada. Todas esas fricciones se resuelven diciéndole a la IA qué leer, siempre con cautela, backups y conciencia de qué hace la compu. Los prompts del sistema ya cubren no romper nada grave. El update no me corre completo por mis customs: DaVinci, Affinity, [OBS](https://obsproject.com/) y cosas así. En un sistema directo sin tanto invento no da problemas.

Lo de DaVinci tuvo dos partes: la licencia quedó el 4 de noviembre, pero arrastrar y soltar de omafile al media pool no jalaba y para mí eso es requisito duro. Mover archivos con el explorador de DaVinci cuando estás editando es una lata, así que voy a tener que abrir otra sesión o buscar en internet cómo resolverlo. DaVinci ya lo resuelve con su explorador, pero el drag and drop es más fácil y rápido. Además los MP4 del mount persist se oían sin sonido, por eso dejé yt-dlp por defecto a mkv con h264 y flac para editar.

La [GTX 1060](https://www.techpowerup.com/gpu-specs/geforce-gtx-1060-6-gb.c2862) con driver 580 anda sin quejas. De gaming, [Steam](https://store.steampowered.com/) quedó instalado y el [Nintendo Switch](https://www.nintendo.com/us/gaming-systems/switch/) con Smash Ultimate cubre lo poco que juego. Hace poco instalé mods de [GTA San Andreas](https://www.rockstargames.com/games/sanandreas) con una sesión de opencode y todo bastante bien: jugable, con detalles de mouse y cinemáticas congeladas, crashes de correr fuera del sistema para el que se diseñó el juego.

## Dónde estoy parado

Instalado el 23 de octubre, hoy 2 de diciembre son 40 días fuera de Windows. En este punto ya no se considera prueba, es mi sistema del día a día.

En este sistema: 12 hilos y 6 núcleos de CPU (Ryzen 5 3600), 31 GB de RAM, 6 GB de video (GTX 1060), 1 TB NVMe para el sistema y casi 6 TB entre todos los discos.

Qué sigue: ir tumbando los dolores de arriba, poda de extensiones (traía 181 y hoy hay 187) y drag and drop de DaVinci. Ya experimenté el sistema, me gusta y me lo quedo al menos un año para usar Linux para casi todo. Con [mc.chrislabs.net](https://mc.chrislabs.net?utm_source=blog&utm_medium=post&utm_campaign=40-dias-en-omarchy) montado, toca darle calor a los proyectos: side-hustles, itube, el blog y crowsystems.

![Escritorio Omarchy con tiling: LibreWolf con el índice del blog, terminal y VS Code abiertos, barra superior con fecha miércoles 2 de diciembre](../assets/omarchy-40-dias-escritorio.png)

Cuarenta días y contando.
