# Project Nina

![Anna and Nina Williams face off across the Project Nina title, with their kicks crossing in the background.](assets/project-nina-faceoff.png)

**An unofficial Windows recompilation of *Death by Degrees* for PlayStation 2.**

[Development log](PROGRESS.md) · [Announcements and discussion](https://github.com/MercyByDegrees/project-nina/discussions)

## What works today

**Played through a chunk of the story mode up to the Prison.** In our private Windows build, we finished the courtyard tutorial, cleared the sniper sequence and made it inside the ship. The game now runs with Vulkan graphics, audio and working saves.

We’re [replaying fights and trips between rooms](PROGRESS.md) to catch crashes and slowdowns. We still need to verify the campaign from start to finish. Currently testing improvements such as internal resolution scaling and native 60 FPS. **There’s no public build or release date yet.**

## How we’re bringing it to PC

We’re using **static recompilation**. We translate the original game’s instructions ahead of time into code that runs on a PC, then build the support it needs for graphics, audio, input and saves.

## Is AI being used?
Yes. AI is being used as it vastly reduces the time needed for a fresh recompilation, and quickly assists in creating the code for the modern enhancements. However, all direction is being carefully human lead and each subsequent build with a new feature is human-tested and refined before added to the release.

## Features and plans

| Feature | Status |
| --- | --- |
| Controls | **Working in tests.** Original keeps right-stick attacks. A Modern control scheme is being tested on DualSense - aim with the left stick, attack with Square and use Circle to perform dodges. |
| Launcher | **In use for test builds.** Choose a control scheme and set the game volume. Graphics and skin options are planned. |
| Custom skins | **Planned.** Load alternate outfits and switch back to the originals. |
| Graphics | **Planned.** Improve backgrounds and character models while preserving the original art direction. |

Current scope is getting the game fully playable start to finish with enhanced controls and graphics, then gradually adding custom skins, improved backgrounds, possible custom mods (Nina & Anna co-op mode...?)

## Follow development

Use **Watch** and **Star** this repository, as it helps me gauge community interest! You can also [ask a question or share an idea](https://github.com/MercyByDegrees/project-nina/discussions).

This repository is for progress updates and eventual release once a playable build is ready. The plan is for players to supply their own copy of *Death by Degrees* (USA). Please keep game files and download links out of discussions.

Project Nina is an unofficial fan project. It is independent of the original developers and publisher and has no official endorsement.
