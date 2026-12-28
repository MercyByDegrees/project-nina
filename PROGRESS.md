# Development log

[Project Nina](README.md) · [Discussions](https://github.com/MercyByDegrees/project-nina/discussions)

## Phase 8 · New Game reaches the loading screen

**In progress**

Choosing **New Game** used to stop the Windows build as the menu closed. We tracked down a set of routines the game calls indirectly, including the ones that hand control from the menu to the loader. The build now draws the animated **NOW LOADING** screen.

We let the Windows build run for more than 5,000 display updates from boot. The icon kept spinning. In the original game, another movie plays before the courtyard tutorial. We found two values that change just before that movie starts in the emulator. Both stayed unchanged in our Windows tests. We’re tracing what should change them.

### How we’ll know the courtyard works

In the original game, Nina can’t move while the first tutorial prompt is open. We checked that holding left does nothing, dismissed the prompt, then tested movement in four directions. We’ll repeat that sequence on Windows. Seeing the courtyard is only the first part of the test.

### The opening movie

Our first full playback count came up 145 pictures short. We traced the first gap to a decoder error and checked more than 5,500 blocks of video data against the disc. They all matched. We still need to find out why the decoder loses its place.

## Earlier milestones

| Phase | What we verified |
| --- | --- |
| 7 | Skipped the opening movie, navigated the main menu and returned from Options in the Windows build. |
| 6 | Played the opening movie through the native graphics pipeline and compared images across both input profiles. |
| 5 | Rendered the startup notice, logo and caution screen on Windows. |
| 4 | Started the game’s support modules, read controller input and built a configurable combat input prototype. |
| 3 | Read the first game archive in the native test program. Tested control and appearance changes separately in the emulator. |
| 2 | Tested individual translated input routines and built an offline costume viewer. |
| 1 | Mapped the disc archives and located controller presets, model parts and textures. |

The combat and costume prototypes are experiments. We still need to test them during native gameplay.
