# Metroid-2-Gameboy-Recompilation
# Metroid II: Return of Samus — PC Port

Explore SR388 in a fan-made Windows port of the Game Boy classic. The port recompiles the supported color-patched ROM into a native PC executable and brings the game to a 4:3 playfield with a separate sidebar. The sidebar puts the minimap, health, energy tanks, missiles, and remaining Metroid count beside the action. The current release uses the original black backgrounds and original tile and sprite artwork.

## First-time setup

**The ROM is not included.** You’ll need to supply your own copy of the original *Metroid II: Return of Samus* Game Boy ROM.

1. Extract the Windows x64 port ZIP into a folder. It contains `m2.exe` and `SDL2.dll`.
2. Get a clean dump of your original Game Boy cartridge. The patch expects the **World** release with CRC32 **`DEE05370`**.
3. Apply the **EJRTQ Colorization v1.3** IPS patch to a copy of that ROM using an IPS patcher. The patched file should have CRC32 **`A2D565B0`**. [Patch details and credits](https://romhackplaza.org/romhacks/metroid-ii-ejrtq-colorization-game-boy/).
4. Name the **patched ROM** `Metroid2.gb`, even if the patcher saved it with a `.gbc` extension. Place it in the Metroid II PC port folder, alongside `m2.exe` and `SDL2.dll`.
5. Double-click `m2.exe` to play.

## Exploration and equipment

The minimap fills in as you explore. Pause to see a larger, pannable map of the current area and use the controller’s left stick to look around. White squares show explored space and yellow marks Samus’s position. Purple marks defeated Metroids, red marks collected missile expansions, and blue marks collected energy tanks.

The pause menu also lets you equip any beam you’ve collected, including Power, Ice, Wave, Spazer, and Plasma. Uncollected beams appear dimmed. An eligible older save can use **Restore Legacy Beams** if it predates beam tracking.

## Saving and video

The title screen opens a three-slot save menu. Occupied slots show collected beams, energy tanks, and current and maximum missiles. You can load a file, start a new game in an empty slot, or delete a file with a confirmation prompt. The **F1** menu also provides a separate save state and load state, so you can pick up from a specific moment between save stations.

Under **F1 → Video**, choose windowed, borderless, or exclusive fullscreen, toggle VSync, and enable or hide the minimap. The port detects your display’s refresh rate and offers refresh-rate selection in exclusive fullscreen. Optional smooth scrolling uses interpolation on supported high-refresh displays while gameplay keeps its original update rate. Display filters include CRT, scanlines, and monochrome. Audio queue handling helps keep sound effects responsive during fast transitions and high-refresh play. Keyboard and gamepad input are supported.

## Optional gameplay enhancements

| Enhancement | What it does |
| --- | --- |
| **Quick Items** | Collect eligible upgrades and expansions on the move, skipping the pickup pause and fanfare. |
| **Faster Bomb** | Shorten the Morph Ball bomb fuse to about 0.8 seconds. |
| **Missile Spamming** | Fire on each press while you have missiles. If all projectile slots are occupied, the newest shot replaces the oldest. |
| **Easy Space Jump** | Keep jumping in midair with more forgiving button timing after obtaining Space Jump. |
| **Save+Fill** | Refill health and missiles when you save at a station. |
| **Instant Morph Ball** | Use the controller’s left trigger to morph or stand back up when there’s room. |
| **Snappy Movement** | Make running, air steering, and Morph Ball travel more responsive, with quicker Spider Ball movement. The current tuning reduces sideways speed by 5% compared with the earlier enhancement. |
| **Quick Room Transitions** | Speed up room scrolling and fades while keeping the music at its usual tempo. |

## Release history

If you’re updating an existing installation, replace `m2.exe` and `SDL2.dll` and keep your patched ROM and saves in place.

Earlier development builds included a Windows builder using Python 3 and bundled LLVM-MinGW, as well as experiments with custom scenery, stalactite backdrops, visible ruins-pit tiles, and decorative tile cutouts. The latest release returns to the original backgrounds and artwork and retains the gameplay, map, save, and display enhancements.

