# Guardians_of_Sunshine
Recreation of the Guardians of Sunshine game from Adventure Time


Controls(Normal):

[SPACE] : 	Jump

[Z]: 		Kick

[X]: 		Take out/throw bomba

[LEFT ARROW]: 	Move left

[RIGHT ARROW]: 	Move Right

[RIGHT SHIFT]:	Quit Game

[LEFT SHIFT]: 	Reset Game




Controls(Combo Move):

[UP ARROW]: 	Up

[DOWN ARROW]:	Down

[LEFT ARROW]: 	Left

[RIGHT ARROW]: 	Right

[SPACE]: 	Jump

[Z]: 		Spin




Combo Move Sequence: 
UP, DOWN, LEFT, LEFT, RIGHT, RIGHT, DOWN, SPIN, DOWN, UP,
LEFT, RIGHT, LEFT, DOWN, SPIN, UP, DOWN, JUMP


Also a big thanks to ForeignGuyMike, the engine I made the game in is heavily based on the stuff I learned in his 2d platformer tutorial series.  It helped a lot, and I wouldn't have gotten nearly as far as I did without it.
https://www.youtube.com/user/ForeignGuyMike

Note: this is meant to compile for Linux, the Windows Version available here:
https://github.com/Jamal-Ra-Davis/Guardians-of-Sunshine---Win-exe


## Build

Install the SDL libraries listed in [README.txt](README.txt), then build with the [makefile](makefile):

```
make
```

## Where it fits

This is a controller-friendly version of [Jamal-Ra-Davis/Guardians_of_Sunshine](https://github.com/Jamal-Ra-Davis/Guardians_of_Sunshine), made to run on the BMO handheld (a Raspberry Pi in a 3D-printed BMO case running RetroPie). [rpi-bmo-setup](https://github.com/claytonsulby/rpi-bmo-setup) launches it from `bin/bmo.sh`. All three BMO pieces are submodules of [circuit-shield.workspace](https://github.com/claytonsulby/circuit-shield.workspace), under `packages/bmo/`:

```
circuit-shield.workspace/
└── packages/bmo/
    ├── rpi-bmo-setup/              # Pi configs, scripts and RetroPie menu
    ├── es-theme-mo-pixel/          # EmulationStation theme
    └── cpp-guardians-of-Sunshine/  # this game
```

## Status

Kept in the December 2026 repo cleanup. Forked from [Jamal-Ra-Davis/Guardians_of_Sunshine](https://github.com/Jamal-Ra-Davis/Guardians_of_Sunshine). Last pushed February 23, 2026.

## Claude rules

`.claude/settings.json` turns on the `workspace-standards` and `anything-apps` plugins from [claude-plugins](https://github.com/claytonsulby/claude-plugins), so Claude Code follows the same workspace rules here as in the other repos.
