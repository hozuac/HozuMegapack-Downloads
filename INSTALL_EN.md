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

The SHA-256 of the joined ZIP is `8291fd88884e3898fa3e3830eb2f35dd5801f6853fdf055fb6823edd04fe55c7`.

## Install

If the game starts without mods and you have already copied the files, skip to [AML](#launch-with-aml) or [the shortcut](#launch-with-a-shortcut). You do not need to download the pack again. Steps 3 and 4 in the December 31 archive's `Установка.txt` are outdated. **Keep your own `XComModOptions.ini` file.**

1. If you have never run War of the Chosen, start it without mods once and quit at the main menu. Close all launchers. In Steam, browse the local files for XCOM 2 and locate `XCom2-WarOfTheChosen`.
2. Back up `Documents\My Games\XCOM2 War of the Chosen\XComGame\Config`, the game's `XCom2-WarOfTheChosen\XComGame\Mods` and any existing `dinput8.dll` and `hozuboost.ini` in `XCom2-WarOfTheChosen\Binaries\Win64`. Move old mods outside the game directory.
3. Move the extracted `HozuMegapack` folder to the root of drive C. Confirm that `C:\HozuMegapack\HozuMegapack_profile.txt` exists. If you chose another local drive, replace `C:\HozuMegapack` throughout this guide with your own path.
4. Copy the contents of the extracted `XCom2-WarOfTheChosen` folder into the game's folder of the same name. The game's `XComGame\Mods` should contain `X2WOTCCommunityHighlander` and `DLC2CommunityHighlander`.

Choose one of the following launch methods.

## Launch with AML

Alternative Mod Launcher (AML) writes the ini files for you. To keep a copy of your current mod list, use **Profiles → Save** first.

1. Open **Options → Settings**. In **Mod Directories**, keep the game's `XCom2-WarOfTheChosen\XComGame\Mods` folder or add it if missing. Then add these three directories in order.

   ```text
   C:\HozuMegapack\Ultimate
   C:\HozuMegapack\Ultimate\1-SENTINEL
   C:\HozuMegapack
   ```

2. Append a space and `-HozuPack="C:\HozuMegapack"` to **Active arguments**. Click **OK** and restart AML.
3. Select **File → Search for new mods**. On the **Profiles** tab click **Load** and select `C:\HozuMegapack\HozuMegapack_profile.txt`.
4. If prompted to overwrite tags and categories, click **No**. When AML asks **Adopt profile?** check that it says **370 mods found**. Click **Yes** and select **Run War of the Chosen**.

If AML reports missing mods, cancel the import and check all four directories. If it finds more than 370 mods, decline the import and check for duplicates from an older installation or the Steam Workshop. Search for mods again and reload the profile after resolving the issue.

## Launch with a shortcut

### 1. Copy the mod list

Close the game and all launchers. Open `XComModOptions.ini` in `Documents\My Games\XCOM2 War of the Chosen\XComGame\Config` with Notepad.

**If `[IniVersion]` is missing**, restore your backup of this file. If you have no backup, move the file out of `Config`, start War of the Chosen without mods, quit at the main menu and open the newly created file.

In a second window, open the extracted `Config\XComModOptions.ini`. Copy only the 370 lines starting with `ActiveMods=`. In your Documents copy, replace the old `ActiveMods=` lines directly under `[Engine.XComModOptions]` with the copied lines. Keep a single section heading. Leave `[IniVersion]` and all entries below it unchanged.

### 2. Set the mod directories

Open `XComEngine.ini` in the same Documents folder. Under `[Engine.DownloadableContentEnumerator]` replace only the `ModRootDirs=` lines with these four lines. The first points to the game's Mods folder containing both Highlanders. If you already have its absolute path, you can keep that line in place of the first line below.

```ini
ModRootDirs=../../XcomGame/Mods/
ModRootDirs=C:\HozuMegapack\Ultimate\
ModRootDirs=C:\HozuMegapack\Ultimate\1-SENTINEL\
ModRootDirs=C:\HozuMegapack\
```

Save both files. The archive's `Пути модов.txt` only lists the last three paths.

### 3. Create a shortcut

Create a shortcut to `XCom2-WarOfTheChosen\Binaries\Win64\XCom2.exe`. In its **Properties**, append a space and the following arguments after the closing quotation mark in **Target**.

```text
-review -noRedScreens -allowConsole -nostartupmovies -HozuPack="C:\HozuMegapack"
```

Start Steam and launch the game through this shortcut. Other launchers may overwrite your mod list.

## Check the launch

With either method, look for **HozuMegapack 1.1** in the in-game modpack window.

## Restore your previous setup

Close the game and all launchers. If you configured AML, remove the three added directories and the `-HozuPack` argument from its settings. Remove the two installed Highlander folders and the two added files in Win64. Restore your backed-up Mods, Config and Win64 files. If you saved your old AML profile, restore it with **Profiles → Load**. Leave your saves intact.
