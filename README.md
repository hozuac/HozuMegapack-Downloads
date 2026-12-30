# HozuMegapack 1.1 for XCOM 2

[Download the ten archive parts](https://github.com/hozuac/HozuMegapack-Downloads/releases/tag/v1.1) · [Checksums](https://github.com/hozuac/HozuMegapack-Downloads/releases/download/v1.1/SHA256SUMS.txt)

This is the free manual installation for **Windows, XCOM 2: War of the Chosen and all DLC**. It includes Ultimate 1.27a, LWOTC 1.2.2 and a ready-to-use 370-mod profile. You do not need a separate mod launcher or Workshop downloads. Some custom text may be in Russian.

If you're coming from update 50 you can continue your campaign. If you're coming from 49.1, start a new campaign. Back up your existing mod setup before switching.

## Download and extract

1. In **Assets**, download all ten files from `HozuMegapack_1.1.zip.001` through `HozuMegapack_1.1.zip.010` into the same folder. Keep their names unchanged. GitHub's automatic “Source code” downloads do not contain the modpack.
2. With [7-Zip](https://www.7-zip.org/), right-click **only** `HozuMegapack_1.1.zip.001` and choose **7-Zip → Extract here** in an empty staging folder containing the parts. If that produces a single .zip, extract that ZIP as well. You should see `Config`, `HozuMegapack` and `XCom2-WarOfTheChosen`.
3. If extraction fails, check that no part is missing or renamed. Use PowerShell in the download folder to compare the files with SHA256SUMS.txt.

```powershell
Get-FileHash -Algorithm SHA256 HozuMegapack_1.1.zip.* | Format-List Hash, Path
```

The SHA-256 of the joined ZIP is `8fb951bfd02797202b86f42e7518c34ed4dc53afba7c1b3862e2810fcc39f410`.

## Install

1. Launch unmodded War of the Chosen once if you've never run it. Quit the game and close all launchers. In Steam, browse the local files for XCOM 2 and locate `XCom2-WarOfTheChosen`.
2. Back up `Documents\My Games\XCOM2 War of the Chosen\XComGame\Config`, the game's `XCom2-WarOfTheChosen\XComGame\Mods` and any existing `dinput8.dll` and `hozuboost.ini` in `XCom2-WarOfTheChosen\Binaries\Win64`. Move old mods outside the game directory. Do not merge this installation with an older modpack.
3. Move the extracted `HozuMegapack` folder to the root of C:. Confirm that `C:\HozuMegapack\HozuMegapack_profile.txt` exists. For another local drive, change the drive letter in the three paths and the shortcut below.
4. Copy the contents of the extracted `XCom2-WarOfTheChosen` into the game's folder of the same name. The game's `XComGame\Mods` should now contain `X2WOTCCommunityHighlander` and `DLC2CommunityHighlander`. Duplicate or outdated copies can cause crashes.
5. Copy the extracted `Config\XComModOptions.ini` into `Documents\My Games\XCOM2 War of the Chosen\XComGame\Config`, replacing the existing file. Open **XComEngine.ini** in that same Documents folder. Under **[Engine.DownloadableContentEnumerator]**, replace only the old `ModRootDirs=` lines with the following three lines. Keep their order and trailing backslashes.

```ini
ModRootDirs=C:\HozuMegapack\Ultimate\
ModRootDirs=C:\HozuMegapack\Ultimate\1-SENTINEL\
ModRootDirs=C:\HozuMegapack\
```

6. Create a shortcut to the game's `XCom2-WarOfTheChosen\Binaries\Win64\XCom2.exe`. Open its Properties. At the end of **Target**, after the closing quotation mark, add a space followed by:

```text
-review -noRedScreens -allowConsole -nostartupmovies -HozuPack="C:\HozuMegapack"
```

7. Start Steam and launch the game through this shortcut. Check for **HozuMegapack 1.1** in the in-game modpack window. Other launchers may overwrite your mod list.

## Restore your previous setup

Close the game. Remove the two installed Highlander folders and the two added files in Win64. Restore your backed-up Mods, Config and Win64 files. Leave your saves intact.
