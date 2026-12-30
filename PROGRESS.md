# Development log

[Project Nina](README.md) · [Discussions](https://github.com/MercyByDegrees/project-nina/discussions)

## December 29, 2026 · Phase 10D · The trip back through the door

Nina made it through a door just fine. On the way back, our Vulkan renderer stopped drawing the game. We fixed the bug and can now replay the trip automatically to check that the fix holds.

Across **15 replay routes**, Nina made **20 successful door crossings**, including revisits. That covers 17 distinct connections when we count each direction separately. For a crossing to count, Nina has to arrive near the expected spot and respond to movement input once the player regains control.

We’re using the same approach for combat. In one replay, Nina pulled off an **X-ray attack** and the game returned to normal play. All 86 frames we sampled matched on the repeat run.

Next we’re looking into occasional long pauses and checking more routes during normal story progression.

## Phases 10A–10C · Getting back to a bug

In a manual playtest, we saved just before the first boss. The game froze as the fight began. We restored a missing routine that plays a sound effect on a delay. On replay, Nina could move and attack during the fight.

The test launcher now backs up the memory card before play and lets us start in selected rooms so we can retry a trouble spot quickly.

We tried starting directly on **90 maps across four chapters**. On 87, we confirmed Nina could move before leaving the starting map. On the other three, we first saw movement later in the route, so we still need to check those starting rooms. Jumping straight to a room can bypass story events, which is why we also test how Nina gets there.

## Phase 9 · From the courtyard to the ship

We got past **NOW LOADING** and took control of Nina on Windows. In playtests, we completed the courtyard tutorial and sniper sequence, then headed inside the ship and reached the main hall.

Our private Windows build gained Vulkan rendering, audio, saves and a launcher. We also tested button attacks on DualSense. Aim with the left stick, press Square to attack and use Cross in menus.

We timed the same courtyard walk, turn and attack before and after a round of optimizations. The game went from about 9 to **30 game updates per second** on that route. Performance still varies by scene.

## Phase 8 · New Game reached the loading screen

Choosing **New Game** used to stop the Windows build as the menu closed. We tracked down a set of routines the game calls indirectly, including the ones that hand control from the menu to the loader. The build then drew the animated **NOW LOADING** screen.

We let the Windows build run for more than 5,000 display updates from boot. The icon kept spinning. In the original game, another movie plays before the courtyard tutorial. We found two values that change just before that movie starts in the emulator. Both stayed unchanged in our Windows tests at the time.

### How we set up the courtyard test

In the original game, Nina can’t move while the first tutorial prompt is open. We checked that holding left does nothing, dismissed the prompt, then tested movement in four directions. That gave us a way to check when the player should gain control on Windows.

### The opening movie

Our first full playback count came up 145 pictures short. We traced the first gap to a decoder error and checked more than 5,500 blocks of video data against the disc. They all matched.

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

The costume viewer was an early experiment. Custom skins are still planned.
