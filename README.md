[English](README.md) | [简体中文](README.zh-CN.md)

# Neon Road · NIGHTFALL

**Drive the same blind intersection with three ways of seeing it.** Neon Road is a Godot driving demo in which you can switch between onboard sensing, conventional V2X, and an AI-assisted warning mode. In the onboard mode, the dark area marks what the vehicle's sensors cannot see. Conventional V2X adds roadside information; the AI-assisted view highlights priority targets and driving suggestions.

[**Download Windows x64 · R2.0.2 4K**](https://github.com/Cher1shovo/neon-road/releases/download/v2.0.2-4k/NeonRoad-R2.0.2-4K-Windows-x64.zip) · [Release notes](https://github.com/Cher1shovo/neon-road/releases/tag/v2.0.2-4k)

## Play on Windows

1. Download the named Windows ZIP above, not GitHub's auto-generated **Source code** ZIP.
2. Extract the whole folder and run `NeonRoad.exe`. Keep `NeonRoad.pck` in the same folder. No Godot editor is required.
3. On the title screen, press **B** to choose a scene. Try a plaza scenario, then switch modes with **Tab**. After the plaza run, the replay lets you compare when each strategy first issued a warning for that run.

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Steer | A / D | Left stick |
| Accelerate / brake | W / S | RT / LT |
| Switch sensing mode | Tab | D-pad up |
| Change camera | C | RB |
| Pause | Esc | Start |

## Build and scope

- Godot 4.5, Windows x64. This version uses a fixed **3840 × 2160 internal render resolution**; changing the window size does not lower it. Minimum hardware requirements have not been established.
- Gamepad vibration can be adjusted in the in-game haptics test. Specific controller models have not been verified across devices.
- This is a playable simulation, not a production driver-assistance system. The public release includes the playable build and its license notices, not the Godot project source.
