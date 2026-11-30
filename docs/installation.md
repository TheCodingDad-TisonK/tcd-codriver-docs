# Installation

> **Where things live:** the public overview and prices are on the [landing page](https://thecodingdad-tisonk.github.io/tcd-codriver/), accounts and keys are on the license site linked there, and these guides are in [this repo](https://github.com/TheCodingDad-TisonK/tcd-codriver-docs).

TCD Co-Driver 0.4.0: about two minutes.

## What you need

- Euro Truck Simulator 2 or American Truck Simulator on Windows
- A license key. Create an account on the website and confirm your email to get a free 14-day trial key.

## Steps

1. Close the game.
2. Download the zip from your account page on the website and extract it anywhere (right-click → Extract All). Do not run `Install.bat` from inside the zip.
3. Double-click `Install.bat`. It looks for your game and asks before copying anything. Answer `Y` for the game you want.
4. Start the game. The first time, the game asks once whether to allow the plugin to use "advanced SDK features". Choose **Yes**.
5. In the game press **Delete**. The TCD Co-Driver window opens. Go to **License**, paste your key and press **Activate**.

## Updating

To update, close the game, extract the new zip and run `Install.bat` again. It replaces the plugin and `hry-core.dll`. The `hry-core.dll` in the zip is required (since 0.3.0 the older one does not pass the game's coach job events on to the plugin), so always run `Install.bat` again rather than copying only the plugin file. Your key, settings and logbook are kept, and older logbooks and settings files load as they are; the new options start at their defaults. If the window shows an "Update available" notice, a newer version is waiting on your account page.

## Windows warning

Windows may show "Windows protected your PC" because the plugin is not digitally signed yet. If you downloaded the zip from your account page, choose **More info**, then **Run anyway**. To check that the download is genuine, compare its SHA-256 hash with the one shown on your account page:

```powershell
Get-FileHash <the zip file>
```

## Manual install

If `Install.bat` does not find your game, it asks for the game folder: the one that contains the folder `bin`. To install by hand, copy everything inside `files\bin\win_x64\plugins` into:

```
<game folder>\bin\win_x64\plugins
```

Create the `plugins` folder if it is not there. You can install into both games; `Install.bat` asks once for each game it finds.

## Keys

| Key | What it does |
|---|---|
| `Delete` | Opens and closes the TCD Co-Driver window (and gives you the mouse; game keys do not work while it is open) |
| `F7` | Shows or hides the HUD |

The plugin runs on the open-source hry-core framework, which is included in the download. You do not need to install it separately. Its own menu is hidden, so to change either key close the game and edit `Documents\hry_core\keybinds\tcd-codriver.json`.

## Uninstalling

Run `Uninstall.bat` from the extracted folder. It removes only `tcd-codriver.dll`. `hry-core.dll` and `hry_assets` are left in place in case another plugin uses them; remove them yourself if nothing else does. It asks before it deletes your own files (license, settings, logbook, trip routes and profiles in `%LOCALAPPDATA%\TcdCoDriver`). Trip cards you saved stay in `Documents\TCD Co-Driver`.
