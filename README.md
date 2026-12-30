# Doom 2 FluidU1

> **FluidU1 1.3.8 · Compatibility check**  
> The v0.1.0-lab ZIP matches the 1.3.8 Games profile. We compared the manifest and every file listed in the firmware’s checksum table. Keep the WAD beside fluid-game.json. Earlier gameplay results were measured on previous builds. We have not run this package on a printer with 1.3.8 yet.

Once the first Doom was running on the U1, I wanted the sequel to have its own place in FluidU1 Games. This is a separate USB package for Doom II. Copy over your WAD, connect a controller and launch it from the printer’s screen.

**[Download Doom II for FluidU1](https://github.com/AlphaStudioDE/Doom-2-Fluid-U1/releases/tag/v0.1.0-lab)**

**[USB package · v0.1.0-lab](https://github.com/AlphaStudioDE/Doom-2-Fluid-U1/releases/download/v0.1.0-lab/Doom-2-Fluid-U1-v0.1.0-lab.zip)** · [Verify the download and check compatibility](LAUNCH-CHECK.md)

## Using the portable FluidU1 Games launcher

On a build with the Games adapter, open **FluidU1 Labs → Games → Add game**, select **Doom-II**, then choose **Use this folder**. Play from USB with the drive connected or choose **Copy to printer** with at least 1 GiB free beyond the package size. Copying will stop if a local installation already exists.

Place doom2.wad or DOOM2.WAD next to the manifest. Keep the original `fluid-game.json` and runtime files together. If the folder is missing from Games, check that your FluidU1 build includes the matching **v0.1.0-lab** profile. Editing the manifest or mixing files from different releases can prevent launch.

**Tested on a Snapmaker U1** — Freedoom Phase 2 supplied the test data. The retail WAD still needs a separate check. We launched the adapter directly from internal test storage with sound muted and verified FluidU1 returned after a timed stop. USB selection from the touchscreen and normal controller exit remain to be checked on the integrated build.

## Play from a USB drive

1. Extract the ZIP and copy the **`Doom-II`** folder to the root of your flash drive.
2. Copy **`doom2.wad`** from your copy of Doom II into that folder, next to `fluid-game.json`.
3. Connect the drive and a USB controller to the printer. With the printer idle, open **FluidU1 Labs → Games → Add game**, select **Doom-II**, choose **Use this folder**, then **Play from USB**.
4. Open **Doom II** from Games. Hold **Start + L1 + R1** for about a second to return to FluidU1.

You need a [FluidU1](https://github.com/jarczakpawel/fluid-u1) build with **portable USB Games support** and the **Mali runtime**. The launcher also checks that the printer is idle and that **Root Access** is enabled. Keep the flash drive connected while playing. The download contains the ARM64 player and PrBoom core. You supply the game data.

## Find the game data

- **Steam** — Open the game in your library, then choose **Manage → Browse local files**.
- **GOG GALAXY** — Open the installed game’s menu, then choose **Manage installation → Show folder**. If you used the offline installer, open the destination folder you selected during installation.
- In the installation folder, search for **`doom2.wad`**, including subfolders. If your edition also includes the classic DOS release, prefer its WAD. Copy the file itself, keeping its extension. On the flash drive it goes directly inside **`Doom-II/`**.

Both classic titles are available in the combined DOOM + DOOM II release. [Steam](https://store.steampowered.com/app/2280/DOOM_II/) · [GOG](https://www.gog.com/en/game/doom_doom_ii)

When the drive is ready, it should look like this.

```text
USB/
└── Doom-II/
    ├── fluid-game.json
    ├── doom2.wad
    ├── bin/game
    └── cores/prboom_libretro.so
```

## Captured on the Snapmaker U1

I ran this hardware test with [Freedoom Phase 2](https://freedoom.github.io/about.html), a separate compatible campaign with its own artwork and levels. The screenshots and the performance figures show that test. Use your own `doom2.wad` to play id Software’s Doom II.

<img src="screenshots/gameplay-1.png" width="480" height="320" alt="Freedoom Phase 2 title screen, used to identify the test game data">

*Freedoom Phase 2 title screen, used to identify the test game data.*

<img src="screenshots/gameplay-2.png" width="480" height="320" alt="A first-person view on the U1 with the status bar visible">

*A first-person view on the U1 with the status bar visible.*

<img src="screenshots/gameplay-3.png" width="480" height="320" alt="A later gameplay frame with the shotgun and armor pickups">

*A later gameplay frame with the shotgun and armor pickups.*

## Hardware test

| Test data | LCD presentation | CPU at idle | CPU during gameplay |
| --- | ---: | ---: | ---: |
| Freedoom Phase 2 v0.13.0 | **44.94 FPS** | 3.3% | **9.8%** |

The test ran an automatic gameplay demo for about 20 seconds and recorded 898 frames written to the LCD. CPU is the average across all four cores, sampled for about nine seconds during gameplay with USB audio muted. The 320 × 200 game image is shown in 4:3 on the 480 × 320 LCD. FluidU1 returned after the session.

— Damian Borkowski

Thanks to Paweł Jarczak and the FluidU1 team, the [PrBoom contributors](https://github.com/libretro/libretro-prboom/tree/ab781e69a8bdb1e8b086df960b09a786f69850f1) and id Software. Freedoom screenshots credit the [Freedoom contributors](FREEDOOM-LICENSE.txt).

[PrBoom source and build notes](BUILD-PRBOOM.md) · [Doom 1 FluidU1](https://github.com/AlphaStudioDE/Doom-1-Fluid-U1) · [Doom 3 FluidU1](https://github.com/AlphaStudioDE/Doom-3-Fluid-U1)
