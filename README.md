# Retro Machine Icons

Free icons of retro gaming machines — home consoles, handhelds, home computers and
arcade boards — drawn on a transparent background, ready to drop into any application,
launcher or emulator front-end.

![All 38 icons](icons-preview.png)

## Contents

| Folder / file | Description |
|---|---|
| [`png/`](png/) | 38 icons as transparent PNGs, longest side 512 px |
| [`ico/`](ico/) | The same icons as multi-size Windows `.ico` files (16 to 256 px) |
| [`icons.json`](icons.json) | Machine name → icon file mapping |

## Machines

### Home consoles
[SG-1000](png/SG-1000.png) · [Master System](png/Master-System.png) · [Mega Drive](png/Mega-Drive.png) · [Mega-CD](png/Mega-CD.png) · [32X](png/32X.png) · [Saturn](png/Saturn.png) · [NES](png/NES.png) · [Super Nintendo](png/Super-Nintendo.png) · [Nintendo 64](png/Nintendo-64.png) · [PC Engine](png/PC-Engine.png) · [PC Engine CD](png/PC-Engine-CD.png) · [Neo Geo](png/Neo-Geo.png) · [PlayStation](png/PlayStation.png) · [ColecoVision](png/ColecoVision.png)

### Handhelds
[Game Boy](png/Game-Boy.png) · [Game Boy Color](png/Game-Boy-Color.png) · [Game Boy Advance](png/Game-Boy-Advance.png) · [Game Gear](png/Game-Gear.png)

### Home computers
[MSX](png/MSX.png) · [MSX2](png/MSX2.png) · [MSX2+](png/MSX2+.png) · [ZX Spectrum](png/ZX-Spectrum.png) · [Amstrad CPC](png/Amstrad-CPC.png) · [Commodore 64](png/Commodore-64.png) · [Commodore Amiga](png/Commodore-Amiga.png) · [Commodore Amiga 1200](png/Commodore-Amiga-1200.png) · [Atari ST](png/Atari-ST.png) · [Sharp X68000](png/X68000.png)

### Arcade boards
[CPS-1](png/CPS-1.png) · [CPS-2](png/CPS-2.png) · [System 16](png/System-16.png) · [System 24](png/System-24.png) · [System 32](png/System-32.png) · [X Board](png/X-Board.png) · [Y Board](png/Y-Board.png) · [GX400](png/GX400.png) · [Konami 68000](png/Konami-68000.png)

### Other
[ScummVM (adventure games)](png/ScummVM.png)

## Machine → icon mapping

`icons.json` links every machine name to its icon files, so a single lookup resolves
a machine name to an icon:

```json
"Game Boy Color": {
  "png": "png/Game-Boy-Color.png",
  "ico": "ico/Game-Boy-Color.ico"
}
```

Paths are relative to the repository root. To fetch icons programmatically, resolve
them against
`https://raw.githubusercontent.com/ArthurReboulSalze/retro-machine-icons/main/`.

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) — the icons are released
to the public domain: use, modify and redistribute them freely, no attribution required.
