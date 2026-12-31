# Changelog

## v1.3.2 (2026-12-31)
- The title and story screens now show a keyboard option alongside the controller button. With default controls, press **Enter** or **Space** to continue. The X in a circle means PlayStation Cross. The keyboard X key still controls the sword. (#2)
- Automatic logs in `data/logs` now cover the latest 20 runs, including the current one. A large log can span several files. **Move any older logs you want to keep out of that folder before the first launch after updating.** (#1)

## v1.3.1 (2026-12-20)
- Adjusted the palace camera framing to stop a bright strip from flashing at the top of the screen during climbs.
- Fixed a bug that left both health bars and their glow on screen after a guard fell to his death or landed on spikes.

## v1.3 (2026-12-19)
- Parry moved to Triangle / Y (V on the keyboard). The Xbox 360 game put sword parry on Cross / A together with
  jump; it now has its own button, and during a fight that button only parries (its show time / health action is
  off while a guard is on screen). The fight hint shows the new button.
- Control remapping: the four face-button actions (jump, roll, sword, time & health) and the parry button can be put
  on any face button, and every keyboard action (jump, roll, sword, time & health, grab ledge, walk, pause) can get any
  key. In the game: SETTINGS > PROFILES & PC OPTIONS > CONTROLS (applies at once, with a reset to defaults); in
  Settings.exe: Controls. Hints follow the layout. Return and Backspace always work as accept and back in menus.
- Right stick rolls: a flick left or right makes the prince roll that way, from standing (turning him if needed) or
  while running, using the game's own roll (animation, collision and gravity unchanged).
- Short taps on the d-pad or the left stick now walk instead of starting a run, so small steps near ledges and traps
  are safe; holding a direction runs as before.
- Blood: the blood pool the game draws under a fallen guard or the prince lay almost entirely under the body. It is
  now wider, lifted off the floor and dark red, so it shows around the body.
- When a controller is connected, the first screens show its buttons (a key still held from starting the game no
  longer switches the icons to the keyboard).

## v1.2.1 (2026-12-18)
- Fixed the guard's health bar sometimes staying on screen after he was killed. The game keeps sending the guard's
  empty health slots for a while after a kill, and the port's "keep the health bars up in fights" fix took them for
  a fight still going on, so both bars stayed up. The empty row of a guard who is down is no longer drawn; combat
  itself was never affected.

## v1.2 (2026-12-17)
- Keyboard play: on by default next to any controller, with keys made for this game (arrows / WASD move,
  Space or Enter jump and accept, C roll, X sword, E grab ledge, Escape pause). The keyboard now also drives the
  menus: it sent no button events ("keystrokes"), which the title screen and menus read, so it could not get past
  "PRESS (A) TO CONTINUE" even when turned on in the F4 overlay.
- Keyboard icons: with button icons on auto, pressing a key switches every prompt to keyboard keys (the font's button
  icons, hints like "PRESS E TO GRAB A LEDGE", the port's menus, a keyboard CONTROLS diagram); the controller switches
  them back. The keys are drawn by the setup next to the PlayStation icons; an existing install gets them when this
  version is unpacked over it (PoPClassic.exe adds them to data.pak in a few seconds).
- Numpad movement: 8 4 6 2, 5 = down, 7 9 1 3 = diagonals.
- Fixed a crash at start (guest read at 0x8FA43850), seen on the first start after files changed: the game drew its
  boot logo screen once before setting it up, with a leftover logo index; depending on what was in that memory it
  read an unmapped address. That one draw is now skipped.

## v1.1 (2026-12-17)
- Clean install folder: the first start packs everything the game reads (the unpacked game, the smoothed
  ledge-hang animation, HD textures, PlayStation icons, achievement sound) into data\data.pak, read in place by the
  game. The folder holds PoPClassic.exe, Settings.exe, pop_settings.toml, saves\ and data\ only.
- The game program moved to data\ (pop.exe + DLLs); the one-time setup lives in data\setup and deletes itself
  once the HD textures are built.

## v1.0 (2026-12-17)
- First release: Prince of Persia Classic (Xbox 360 / Xbox Live Arcade) as a native Windows game (static
  recompilation, Direct3D 12), set up from the player's own copy by PoPClassic.exe on the first start (check,
  unpack, smooth ledge-hang animation, HD textures built on the player's graphics card).
- Real 120 fps without frame generation (split logic step, camera and all animations at 120, the console's exact
  timing), smooth ledge hang, even frame pacing, no jump after level loads.
- Real 720p / 900p / 1080p / 1440p / 4K rendering, the whole screen used with the HUD placed for it, AI-upscaled HD
  textures and font, faster one-pass GPU path, display modes, V-Sync / VRR.
- Controller: PlayStation / Xbox button icons, DualSense diagram, working vibration, d-pad, no accidental walking,
  health bars kept on screen in fights.
- Settings.exe (presets, Max frame rate) and in-game PC SETTINGS, save profiles, achievements with pop-up and sound,
  local leaderboards and ghosts, EXIT GAME / EXIT TO TITLE.
