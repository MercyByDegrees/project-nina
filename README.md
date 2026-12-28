# Project Nina

**An unofficial Windows recompilation of *Death by Degrees* for PlayStation 2.**

Remember flicking the right stick to attack? We want to bring Nina Williams’ PS2 adventure to PC and give you the choice to keep those controls or put attacks on a button. The original campaign, combat system and game modes are at the heart of the project.

[Development log](PROGRESS.md) · [Announcements and discussion](https://github.com/MercyByDegrees/project-nina/discussions)

## What works today

**The Windows build reaches the loading screen after New Game.** It boots, plays the opening movie and lets you skip to the title screen. You can navigate the main menu and open Options. The loading icon spins, but the courtyard tutorial hasn’t started in the native build yet.

The build is silent, runs below full speed on our test machine and drops some movie frames. **There’s no public build or release date yet.**

## How we’re bringing it to PC

We’re using **static recompilation**. We translate the original game’s instructions ahead of time into code that runs on a PC, then build the support it needs for graphics, audio, input and saves.

We also run the original game in a PS2 emulator to see how each scene should behave. Our next test is to reach the courtyard, dismiss the tutorial prompt and move Nina in all four directions in the Windows build.

## Planned options

| Feature | Goal |
| --- | --- |
| Controls | Keep the original right-stick attacks or aim with the left stick and attack with a button. |
| Custom skins | Load alternate outfits and switch back to the originals. |
| Graphics | Improve backgrounds and character models while preserving the original art direction. |
| Launcher | Choose your controls, skins and graphics settings before starting the game. |

We’re keeping the scope to the original game and its existing modes.

## Follow development

Use **Watch** at the top of this repository and include **Discussions** in your notifications to follow milestone posts. You can also [ask a question or share an idea](https://github.com/MercyByDegrees/project-nina/discussions).

This repository is for progress updates. The plan is for players to supply their own copy of *Death by Degrees*. Please keep game files and download links out of discussions.

Project Nina is an unofficial fan project. It is independent of the original developers and publisher and has no official endorsement.
