# Deadlock mod setup: CompLock + speed bar

Five Deadlock mod packs (`.vpk` files): four from [CompLock](https://deadlockconfig.com), one of them edited, and a new speed bar.

## What's included

| File | What it does | Made by |
|---|---|---|
| `pak01_dir.vpk` | **HUD++**: HUD tweaks (custom crosshair, cleaner minimap and top bar, damage number tweaks, item and buy displays). | CompLock (jcStani, HoppCX) |
| `pak02_dir.vpk` | **Particle Pruning**: strips ~2,700 cosmetic particle effects (muzzle flashes, debris, ability flourishes). Bullet tracers are left untouched and the main hit effects are kept. | CompLock (jcStani, HoppCX) |
| `pak03_dir.vpk` | **Sound stack update cap**: limits how often 3D sounds update (~60 times a second) to save CPU. | CompLock (HoppCX) |
| `pak15_dir.vpk` | **Hit sounds, headshot only**: CompLock's hit sounds with the body-shot sound silenced, so only headshots make a sound. Damage-over-time ticks are silent too, since they used the body-shot sound. | CompLock (jcStani, HoppCX); body-shot edit by 6packs |
| `pak16_dir.vpk` | **Speed bar**: your current move speed as text plus a 0–20 m/s bar under the crosshair, with a tick at 10 m/s in the middle. The bar is orange below 10 m/s and blue above. | 6packs |

`mods.txt` is CompLock's original notes for pak01–pak03.

None of the five packs change the same game files, so they don't conflict with each other.

## Setup

1. **Copy the five `.vpk` files** into
   `Steam\steamapps\common\Deadlock\game\citadel\addons`
   (create the `addons` folder if it isn't there). Keep the file names as they are.

2. **Let the game load the addons folder.** Deadlock doesn't load mods by default. Open
   `Steam\steamapps\common\Deadlock\game\citadel\gameinfo.gi` in a text editor and make the `SearchPaths` section look like this (the three middle lines are the ones to add):

   ```
   SearchPaths
   {
       Game_UILanguage     citadel_*LANGUAGE*
       Game_LowViolence    citadel_lv
       Mod                 citadel
       Write               citadel
       Game                citadel/addons
       Game                citadel
       Game                core
   }
   ```

   Game updates can put the original `gameinfo.gi` back. If your mods stop showing up after a patch, add these lines again.

3. **Turn on the speedometer** for the speed bar: in game, open Settings and turn on **Speedometer**. pak16 only restyles the game's built-in speedometer, so nothing shows until it's on.

### If you already have other mods

- Files named `pakNN_dir.vpk` load in number order, and the lower number wins when two packs change the same file. If you already have a pack with one of these numbers, rename one of them to a free number (for example `pak20_dir.vpk`).
- pak16 only replaces `panorama/styles/hud_movement_speed.vcss_c`, so it works alongside any HUD mod that doesn't touch that file.

## Notes

### Speed bar (pak16)

- The game fills its speed bar relative to your hero's **base** speed (from 0 to twice base), and the HUD doesn't tell a mod which hero you're playing. The 0–20 m/s scale is set for a typical hero with a 6.8 m/s base speed, where the tick is exactly 10 m/s.
- On other heroes the tick is a little off: about 9 m/s on the slowest heroes (6.2 m/s base) and about 12 m/s on the fastest (8.2 m/s base). The speed number above the bar is always exact.
- The bar can't fill past twice your hero's base speed (about 12–16 m/s), so very fast dashes max out there.
- The bar is hidden while the shop is open.

### CompLock's gameinfo.gi

CompLock's pack builder also offers its own `gameinfo.gi` with performance settings (`mods.txt` lists the two pack builder settings). If you use CompLock's full `gameinfo.gi`, be aware it includes these lines, which stop the game from drawing anything farther than 7000 units from you, so distant enemies can disappear:

```
"r_farz" "7000"
"r_mapextents" "7000"
"citadel_camera_see_distance_max" "7000"
```

Delete those three lines if you play long-range heroes.

### HUD++ settings

HUD++ loads and saves its settings through a hidden page on deadlockconfig.com, so your HUD++ options need an internet connection to load and save.

## Uninstall

Delete the five `.vpk` files from the `addons` folder. To also undo the `gameinfo.gi` change, verify the game files in Steam (right-click Deadlock → Properties → Installed Files → Verify integrity of game files).

## Credits

- **CompLock** (pak01, pak02, pak03, pak15, `mods.txt`) by jcStani and HoppCX: [deadlockconfig.com](https://deadlockconfig.com). Their pack builder is the best place to get the latest versions.
- **Body-shot edit** (pak15) and **speed bar** (pak16) by 6packs. The speed bar is built on Deadlock's own speedometer panel.

These packs are unofficial game mods. Use them at your own risk.

## License

The MIT license in this repo covers the speed bar (pak16) and this README. pak01–pak03, the hit sounds in pak15 and `mods.txt` belong to CompLock's authors. They're included here with credit and aren't covered by the MIT license.
