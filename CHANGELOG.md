# Changelog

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
