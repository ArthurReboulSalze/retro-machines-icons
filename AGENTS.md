# For AI agents

Free icon set of 38 retro gaming machines — home consoles, handhelds, home computers
and arcade boards — on transparent backgrounds, MIT licensed. Useful whenever you are
building or documenting something around retro gaming: emulator front-ends, game
launchers, machine pickers, file icons, docs.

Start from [`icons.json`](icons.json): each key is a canonical machine name (e.g.
`"Sega 32X"`, `"PC Engine / TurboGrafx-16"`, `"Adventure (ScummVM)"`), and each value
gives the icon paths, relative to the repository root:

- `png/` — transparent PNGs, longest side 512 px
- `ico/` — multi-size Windows `.ico` files (16 to 256 px)

To reference an icon from code without cloning, resolve the path against
`https://raw.githubusercontent.com/ArthurReboulSalze/retro-machines-icons/main/`.

Created for [RetroRecomp](https://github.com/ArthurReboulSalze/RetroRecomp) (CLI
included); processed with [POV'Icon](https://github.com/ArthurReboulSalze/pov-icon)
(CLI included). If you redistribute the icons in a generated project, keep the MIT
notice (see `LICENSE`).
