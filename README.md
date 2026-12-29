# Project Nina

**An unofficial Windows recompilation of *Death by Degrees* for PlayStation 2.**

[Development log](PROGRESS.md) · [Announcements and discussion](https://github.com/MercyByDegrees/project-nina/discussions)

## What works today

**The Windows build reaches the loading screen after New Game.** It boots, plays the opening movie and lets you skip to the title screen. You can navigate the main menu and open Options. The loading icon spins, but the courtyard tutorial hasn’t started in the native build yet.

The build is silent, runs below full speed on our test machine and drops some movie frames. **There’s no public build or release date yet.**

## How we’re bringing it to PC

We’re using **static recompilation**. We translate the original game’s instructions ahead of time into code that runs on a PC, then build the support it needs for graphics, audio, input and saves.

We also run the original game in a PS2 emulator as needed to see how each scene should behave.

## Planned options

| Feature | Goal |
| --- | --- |
| Controls | Keep the original right-stick attacks or aim with the left stick and attack with a button. |
| Custom skins | Load alternate outfits and switch back to the originals. |
| Graphics | Improve backgrounds and character models while preserving the original art direction. |
| Launcher | Choose your controls, skins and graphics settings before starting the game. |

Current scope is getting the game fully playable start to finish with enhanced controls and graphics, then gradually adding custom skins, improved backgrounds, possible custom mods (Nina & Anna co-op mode...?)

## Follow development

Use **Watch** and **Star** this repository, as it helps me gauge community interest! You can also [ask a question or share an idea](https://github.com/MercyByDegrees/project-nina/discussions).

This repository is for progress updates and eventual release once a playable build is ready. The plan is for players to supply their own copy of *Death by Degrees*. Please keep game files and download links out of discussions.

Project Nina is an unofficial fan project. It is independent of the original developers and publisher and has no official endorsement.
