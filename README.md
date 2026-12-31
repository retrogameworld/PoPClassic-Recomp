# PoPClassic-Recomp

**Prince of Persia Classic** (Xbox 360 / Xbox Live Arcade, 2007) as a native Windows game, made by static
recompilation. The game's PowerPC code was translated to C++ and compiled into a 64-bit Windows program that draws
with Direct3D 12. No emulator runs underneath it.

**No game files are included.** You need your own copy of the Xbox 360 game (title ID 58410865).

**Download:** see [Releases](../../releases).

![PoPClassic-Recomp: native 4K, 120 fps, the whole screen used](screenshots/gameplay_full_screen.webp)

| | |
|---|---|
| ![A fight, health bars kept on screen](screenshots/fight.webp) | ![PlayStation button icons in the game's hints](screenshots/hint_playstation_icons.webp) |
| ![The palace intro, real-time at 4K / 120 fps](screenshots/intro_cutscene.webp) | ![Title screen](screenshots/title.webp) |
| ![Story screen with sharp, upscaled text](screenshots/story_screen.webp) | ![4K gameplay](screenshots/gameplay_4k.webp) |

*All pictures: native 4K (3840 x 2160) with the HD textures made by the first start.*

## WHAT'S NEW IN v1.3.2

  - The title and story screens now show a keyboard option alongside the controller button. With default controls, press **Enter** or **Space** to continue. The X in a circle means PlayStation Cross. The keyboard X key still controls the sword. (#2)
  - Automatic logs in `data/logs` now cover the latest 20 runs, including the current one. A large log can span several files. **Move any older logs you want to keep out of that folder before the first launch after updating.** (#1)

## WHAT'S NEW IN v1.3.1

  - Adjusted the palace camera framing to stop a bright strip from flashing at the top of the screen during climbs.
  - Fixed a bug that left both health bars and their glow on screen after a guard fell to his death or landed on spikes.

## WHAT'S NEW IN v1.3

  - **Parry is on Triangle / Y** (V on the keyboard). The original game put it on Cross / A together with jump; the
    fight hints show the new button.
  - **Remap the controls:** controller buttons and keyboard keys, in the game (SETTINGS > PROFILES & PC OPTIONS >
    CONTROLS, applies at once) and in Settings.exe.
  - **Roll with the right stick:** flick it left or right and the prince rolls that way, from standing or running.
  - **Short taps walk:** quick taps on the d-pad or left stick walk instead of starting a run (safer near ledges and
    traps); holding a direction runs as before.
  - **Blood:** the dark-red blood pool under a fallen guard or the prince is now visible (the game drew it hidden
    under the body).
  - The first screen shows controller buttons when a controller is connected (before, the key that started the game
    could switch the icons to the keyboard).

## WHAT'S NEW IN v1.2.1

  - Fixed the guard's health bar sometimes staying on screen after he was killed.

## WHAT'S NEW IN v1.2

  - Keyboard play works, on by default (see KEYBOARD). Before, the keyboard could not get past the title screen,
    even when turned on in the F4 overlay.
  - Keyboard icons: press a key and every button prompt, hint and the CONTROLS screen show the keyboard keys; pick up
    the controller and they switch back.
  - The numpad moves the prince too (8 4 6 2, with 7 9 1 3 for diagonals).
  - Fixed a crash at start that could happen on the first start after an update.

## WHAT'S NEW IN v1.1

  - Clean folder: everything the game reads (game files, smoothed animation, HD textures, PlayStation icons,
    achievement sound) is packed into one file, data\data.pak, next to the game program in the data folder.
    No loose pictures, sounds or game files any more.
  - The setup files (data\setup: the small Python, the upscaler) delete themselves once the HD textures are built.

## WHAT'S NEW IN v1.0

  - First public release. See CHANGELOG.md.

## INSTALL

  1. Download the zip from [Releases](../../releases) and unzip it anywhere, for example C:\Games\PoPClassic-Recomp.
  2. Put your own game into the **game** folder. Any of these works:
       - the game package from your console's hard drive or an emulator's content folder (the folder named
         58410865, or the file inside it), or
       - an already unpacked game folder (default.xex and the data*.bar files).
     Xbox Live Arcade games come as a package, not as an ISO.
  3. Double-click **PoPClassic.exe**. The first time, a window opens and:
       - checks that your game is the exact version this port was made from,
       - unpacks it into **data\data.pak** (one packed file: game files, HD textures, icons, sound),
       - smooths the prince's ledge-hang animation (see below),
       - asks whether to build the HD textures now: your graphics card upscales the game's textures once with
         Real-ESRGAN, roughly 20 to 60 minutes. Say no to play straight away with the original textures; switch
         "HD textures" on in Settings.exe later and start the game to build them then.
     Then the game starts.
  4. From then on PoPClassic.exe starts the game directly, and the setup files (data\setup, ~110 MB) delete
     themselves once the HD textures are built. Your package in the game folder is not needed any more. Change options with **Settings.exe** (it has a Play
     button too). Nothing is sent anywhere.

## HOW TO PLAY

  - A controller is recommended (DualSense, DualShock 4, Xbox or any SDL-supported pad); button icons follow the
    controller you use. The keyboard works too (see KEYBOARD).
  - F11 = window / full screen, F9 = FPS counter, main menu EXIT GAME or Alt+F4 = quit.
  - Settings.exe: every option, with High / Medium / Low presets and Max frame rate (60 or 120). The same options
    are in the game: HELP & OPTIONS > SETTINGS > PROFILES & PC OPTIONS > PC SETTINGS; options that need a restart
    offer RESTART NOW.

## SMOOTH 120 FPS ANIMATION (NO FRAME GENERATION)

The game's logic is locked to 60 steps a second, and it measures time in those steps: simply running it faster
makes the whole game run fast. This port draws **120 real frames a second** and leaves the game's timing untouched:

  - **Split logic step.** Every second step is the original 60 Hz step, unchanged. The step in between only moves
    the prince's and the guards' animations, their movement and their on-screen position by half a step. Jumps,
    traps, guards, timers, sounds and the level clock keep the console's exact timing: a 60 fps and a 120 fps run of
    the same input go through the same 48 of 48 prince states, within 30 ms.
  - **The camera moves at 120** as well, so the background scrolls smoothly with the prince (on the Xbox 360 it only
    updated every other frame).
  - **Everything else that animates** - torches, gates, traps, potions, menus, story screens, the intro - moves in
    120 steps a second too.
  - **Smooth ledge hang.** While the prince hangs and swings from a ledge (holding R1 / RT), the original animation
    has a jerk built into its keyframes: a pulse every 83 ms that you can see on the Xbox 360 too. The first start
    re-filters that one animation (a 3-key low-pass, then a smooth curve resampled at 1/120 s). The swing keeps its
    shape, its slowest moment goes from 0.21x to 0.85x of its average speed and its peak angular acceleration drops
    6x. All other animations are untouched.
  - **The prince's position while hanging** is updated 120 times a second (it was 60, which made a visible stutter).
  - **Exact timing.** The original counted time in whole milliseconds, which gave 62.5 steps a second and a stutter
    every 0.4 s on a 60 or 120 Hz screen. This port uses exactly 60 / 120 steps a second from a high-resolution clock.
  - **Frame pacing.** Each frame is shown at its own time (adaptive pacing in the game plus a present pacer), so
    frames arrive evenly, without short-long-short rhythms. On a 240 Hz screen with V-Sync every frame stays exactly
    two refreshes.
  - **No jump after a level loads.** The original fast-forwarded the time it spent building a level, so the prince
    and the camera jumped right after a level started. That catch-up is removed.
  - The original 60 fps is one click away (Max frame rate = 60).

## GRAPHICS

  - **Real render resolutions:** 720p (original), 900p, 1080p, 1440p, native 4K, or 4K Upscaled (1440p + AMD FSR).
    900p and 1080p are drawn at their real size with a fractional render scale (1.25x / 1.5x), not stretched.
  - **The whole screen is used:** in gameplay the game drew black borders over the top and bottom 6% of the
    picture. They are gone, and the HUD (health potions, timer, hints, pause menu) is placed for the full screen,
    at the same distance from the edges as before.
  - **AI-upscaled HD textures** (Real-ESRGAN): walls, floors, characters, menus and pictures, made on your PC from
    your own game files.
  - **Sharp menu text:** the font atlas is upscaled 4x (4096 x 4096), so letters stay crisp at 4K.
  - **Faster GPU path:** above 720p the picture is drawn once without the game's 4x MSAA, which the console drew in
    4 strips (less than half the draw calls; the extra resolution smooths the edges instead). Lighter floor
    reflection options, whole-target clears and direct resolves.
  - **Visible blood:** the blood pool under a fallen character is widened and darkened so it shows around the body.
  - Holds **120 fps at real 1080p on a ROG Ally X** handheld, and 120 fps at native 4K on desktop graphics cards.
  - Anti-aliasing (MSAA auto / on / off), FXAA, texture filtering up to 16x, floor reflections (low / optimized /
    original), sharpened upscaling (AMD CAS).
  - **Display modes:** borderless fullscreen (default), exclusive fullscreen (switches the screen to its native
    resolution and top refresh rate) and windowed. V-Sync, or VRR for G-Sync / FreeSync screens.

## CONTROLLER

  - **Button icons follow your controller:** PlayStation symbols and a DualSense controller diagram on a DualSense /
    DualShock, Xbox buttons on an Xbox pad, switched live.
  - **Vibration that you can feel:** the original timed rumble in controller polls, which run far more often on a
    PC, so every rumble stopped the moment it started. Rumble is now timed by the clock and scaled for today's pads,
    with a strength setting that gives a sample buzz when you change it.
  - **No accidental walking:** the game only ran at 96% stick tilt and walked on any trigger touch, and a DualSense
    often stops short. Full tilt now starts at 88%, small trigger touches are ignored, and quick stick pushes are
    read correctly.
  - **The d-pad moves the prince** (it did nothing on the Xbox 360).
  - **Parry on Triangle / Y** instead of Cross / A (where it shared the button with jump), **right-stick rolls**
    (flick left or right) and **short taps walk** (holding runs).
  - **Remapping:** every face-button action and every keyboard key can be changed, in the game (SETTINGS >
    PROFILES & PC OPTIONS > CONTROLS) or in Settings.exe.
  - **Health bars stay on screen in fights:** the original slid them away whenever a hint was shown, including the
    fight tutorials.
  - Skip the boot logos with A / Cross. The mouse cursor hides while you play.

## KEYBOARD

  Keyboard play is on by default, next to any controller (no setting to turn on):

  | Key | Controller button | In the game |
  |---|---|---|
  | Arrow keys, W A S D or numpad | Left stick | Move, run, climb, crouch (numpad 7 9 1 3: diagonals) |
  | Space or Enter | A / Cross | Jump, accept |
  | C or Backspace | B / Circle | Roll, back |
  | X or J | X / Square | Sword |
  | V | Y / Triangle | Parry, show time & health |
  | E | Right trigger | Grab a ledge |
  | Q | Left trigger | |
  | 1 / 3 | LB / RB | |
  | Escape | Start | Pause |
  | Tab | Back | |

  While you play with the keyboard, the button icons show the keys (the game's prompts and hints, the menus and a
  keyboard version of the CONTROLS screen), and switch back as soon as you use the controller. Keys can be changed
  in the game (SETTINGS > PROFILES & PC OPTIONS > CONTROLS) or in Settings.exe; the icons show the default keys.

## PC POLISH

  - **PoPClassic.exe** starts the game; **Settings.exe** is a styled settings window (mouse and controller).
  - **No emulator dialogs anywhere:** native, game-styled screens for achievements, messages and saves.
  - **Save profiles:** several players on one PC (new, rename, switch, delete a save, reset achievements), with a
    profile picker at start-up. Saves live in the saves folder next to the game.
  - **Achievements** with an Xbox 360-style pop-up at the top of the screen and its own sound, plus a full
    achievements list.
  - **Local leaderboards** for Normal, Time Attack and Survival (other profiles shown as friends), and Time Attack
    ghosts saved as files.
  - **EXIT GAME** in the main menu quits to Windows; the pause menu's exit is **EXIT TO TITLE**. All Xbox LIVE Arcade
    wording is replaced.
  - FPS counter (F9) and an optional performance log for bug reports.

## WHAT'S IN THE FOLDER

    PoPClassic.exe       starts the game (and runs the one-time setup the first time)
    Settings.exe         the settings window
    pop_settings.toml    your settings
    game\                put your game package here for the first start
    saves\               save profiles, saved games, achievements, leaderboards (made on the first start)
    data\                the game program (pop.exe + DLLs) and data.pak, made by the first start from your own
                         game: game files, smoothed animation, HD textures, PlayStation icons, achievement sound
    data\setup\          the one-time setup (a small Python, the AI upscaler Real-ESRGAN, texconv) - deleted
                         automatically once the HD textures are built

## REQUIREMENTS

  - Windows 10 or 11, 64-bit.
  - A graphics card with Direct3D 12 (and Vulkan for building the HD textures).
  - About 1.5 GB of free space during the first start.

## KNOWN LIMITS

  - The 4K remake of the Gameloft logo video is not included (it would be made from the game's video); the
    original logo video plays.
  - Max frame rate is 60 or 120. Lower caps would slow down effects that the game counts per drawn frame.
  - Exclusive fullscreen has not been tested on every kind of screen; borderless is the default.

## HOW IT WORKS (SHORT)

  - Static recompilation with the ReXGlue SDK (a Xenia-derived runtime and recompiler): the game's PowerPC code runs
    as native x64 code, and its Xenos GPU commands are translated to Direct3D 12.
  - The game-specific changes are hooks on the recompiled functions (logic step split, camera, animation, pacing,
    input, vibration, HUD, menus, saves), so the original code still runs underneath.
  - The first start rebuilds everything that comes from the game's data (unpacked files, the smoothed animation, HD
    textures, the HD font and PlayStation icons) on your own PC, from your own copy.

## CREDITS

  - ReXGlue SDK and the Xenia project (runtime, GPU translation).
  - Real-ESRGAN by Xintao Wang et al. (realesrgan-ncnn-vulkan), used for the HD textures.
  - texconv from Microsoft DirectXTex (MIT licence); Python, NumPy and Pillow (the first-start import).
  - Achievement sound: "Level Up" by Universfield (Pixabay).
  - Licence texts: THIRD_PARTY_LICENSES.txt in the download.

## LEGAL

This is a non-commercial fan project, not affiliated with or endorsed by Ubisoft, Gameloft or Microsoft. No game
files are or will be included. Prince of Persia Classic (c) 2007 Ubisoft Entertainment, developed by Gameloft.
Prince of Persia is a trademark of Jordan Mechner, used under license by Ubisoft Entertainment.

XBOX 360 Recomp by r/evillurkz
