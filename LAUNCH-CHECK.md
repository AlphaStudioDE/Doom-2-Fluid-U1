# Doom 2 on Fluid U1

Add your own doom2.wad to Doom-II. The first launch check used Freedoom Phase 2.

## Verify the download

Download [Doom-2-Fluid-U1-v0.1.0-lab.zip](https://github.com/AlphaStudioDE/Doom-2-Fluid-U1/releases/download/v0.1.0-lab/Doom-2-Fluid-U1-v0.1.0-lab.zip) from the [release page](https://github.com/AlphaStudioDE/Doom-2-Fluid-U1/releases/tag/v0.1.0-lab). Run one of these commands from the download directory and compare the result with the SHA-256 below.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Doom-2-Fluid-U1-v0.1.0-lab.zip'
```

```sh
sha256sum 'Doom-2-Fluid-U1-v0.1.0-lab.zip'
```

```text
0ce3f0479822da3803be2ada26e1fc8200d06720374e0e1cb1f0607e0e8e7fb9
```

## Before starting

Use a Fluid build with the matching Games adapter. The presence of the Games menu alone does not confirm compatibility. If the launcher does not recognize the folder, check the folder layout in the [setup guide](README.md) and confirm adapter support with the firmware maintainer. Keep the printer idle and leave the drive connected until Fluid returns.

The U1 integration tests used internal storage. Touchscreen registration from removable media, normal controller exit and save recovery still need a full test on the integrated firmware.
