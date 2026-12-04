# Installation

It takes about two minutes.

## What you need

- Euro Truck Simulator 2 or American Truck Simulator, on Windows
- A license key. Make a free account on the website and confirm your email, and you get a 14 day trial key.

## Install

1. Close the game.
2. Download the zip from your account page and extract it anywhere (right-click, Extract All). Don't run `Install.bat` from inside the zip.
3. Double-click `Install.bat`. It finds your game and asks before it copies anything. Answer `Y` for the game you want.
4. Start the game. The first time, it asks whether to allow "advanced SDK features". Choose **Yes**. Plugins can't read the game's data without it.
5. In the game, press **Delete** to open the TCD Co-Driver window. Open **License**, paste your key and press **Activate**.

You can install into both games. `Install.bat` asks once for each one it finds.

## Update

Close the game, extract the new zip and run `Install.bat` again. Always run it, rather than copying only the plugin file: the `tcd-core.dll` in the zip has to be updated too.

Your key, settings and logbook are kept. If the window shows an "Update available" notice, a newer version is waiting on your account page.

## "Windows protected your PC"

The plugin isn't signed yet, so Windows doesn't recognise the publisher. If you downloaded the zip from your account page, choose **More info**, then **Run anyway**.

To check the download is genuine, compare its SHA-256 with the one on your account page:

```powershell
Get-FileHash <the zip file>
```

## If the installer can't find your game

It asks for the game folder, the one that contains the folder `bin`. To install by hand, copy everything inside `files\bin\win_x64\plugins` from the zip into:

```
<game folder>\bin\win_x64\plugins
```

Create the `plugins` folder if it isn't there.

## Keys

The main ones are `Delete` (the window), `F7` (the HUD), `F8` (the tachograph) and `F9` (walk). The full list, and how to change them, is in [Keys and settings](keys-and-settings.md).

## Uninstall

Run `Uninstall.bat` from the extracted folder. It removes only `tcd-codriver.dll`. It leaves `tcd-core.dll` and `tcd_assets` in case another plugin uses them. It asks before it deletes your own files: license, settings, logbook, routes and profiles in `%LOCALAPPDATA%\TcdCoDriver`. Trip cards and printouts you saved stay in `Documents\TCD Co-Driver`.
