# Keys and settings

## Keys

| Key | What it does |
|---|---|
| `Delete` | Opens and closes the TCD Co-Driver window. It also gives you the mouse, and the game's own keys stop working while it is open. |
| `F7` | Shows or hides the HUD |
| `F8` | Opens and closes the tachograph. The mouse is free and the driving keys keep working. |
| `F9` | Gets you out of the truck (handbrake on) and back in |
| `I` | On foot: inspects the place you are looking at. At your garage: hands in your records. |
| `O` | On foot: flags a problem at the place you are looking at |
| `F3` | Marks where your garage is |
| `F6` | Opens the keyboard checklist on foot |
| `F5` / `F4` | In that checklist: OK / defect for the highlighted check |
| `PageUp` / `PageDown` | Move through the checklist |

On foot, `W A S D`, `Shift`, `Ctrl`, `Space` and the mouse move you around. The game doesn't see them while you walk.

### Changing a key

Close the game and edit this file:

```
Documents\tcd_core\keybinds\tcd-codriver.json
```

Delete the file and the game writes a fresh one with the defaults next time it starts. If a key does nothing, or does something odd in the game, another plugin or the game itself probably uses it too. Two actions should never share a key.

## Settings

Most options are in the **Settings** page of the window. Everything is also in this file:

```
%LOCALAPPDATA%\TcdCoDriver\settings.ini
```

The file is live. Change a line while the game runs and it takes effect within about a second. Delete a line to get that option's default back. A line the plugin doesn't understand is ignored. The file as it was when the game started is kept as `settings.ini.bak`, so a bad edit can always be undone.

On the Settings page, **Save a copy** writes a copy of the file to your Documents folder and **Load a copy** reads it back. That is the easy way to back up a setup or move it to another computer.

### The options

| Line | What it does |
|---|---|
| `hud=1` | Shows the HUD while you drive (F7 toggles it) |
| `jobhudonly=1` | Draws the HUD only while you have a job. Set it to `0` for the speedometer with no job. |
| `units=metric` | `metric` or `imperial` |
| `scale=1` | HUD size, 0.7 to 1.5 |
| `opacity=0.9` | HUD background, 0.3 to 1 |
| `anchor=0` | Where the HUD sits: 0 bottom centre, 1 bottom left, 2 bottom right, 3 top centre |
| `theme=0` | 0 Amber, 1 Ocean, 2 Forest, 3 Crimson, 4 Violet, 5 Contrast |
| `nightdim=1` | Dims the HUD after dusk and when the lights are on |
| `cues=1` | Short coach hints on the HUD |
| `livescore=1` | The running trip score on the HUD |
| `assistant=1` | The trip assistant line on the HUD |
| `events=1` | Pop-up cards for fines, tolls, ferries and damage |
| `summary=1` | The large summary card when you stop after a delivery |
| `toast=1` | The short summary while you are still moving |
| `route=1` | The route line under the HUD |
| `truckhud=1` | On a delivery, shows the destination, deadline and cargo |
| `coachhud=1` | On a coach job, shows the next stop and the rating |
| `scorestyle=1` | How hard the coach judges a trip: 0 arcade, 1 normal, 2 strict |
| `fuelprice=1.5` | Your fuel price per litre, used for fuel costs |
| `walk=1` | Lets F9 get you out of the truck |
| `walksound=1` | The seatbelt sounds |
| `markers=1` | Markers on the places to inspect while you walk |
| `markerfov=0` | `0` uses the game camera's own field of view. If the markers don't line up with the truck, set the vertical field of view in degrees (20 to 120). |
| `updatecheck=1` | Asks which version is newest |
| `tripsync=0` | Backs up a one-line summary of each finished job to your account. Off by default. |
| `community=0` | Shows a few totals on the website's community board. Off by default. |

The tachograph has its own lines, all starting with `tacho`: warnings, sound, fines, forced rest, auto rest, the no-card alarm and how many minutes of warning you get before a limit. They are also in the device's Settings menu.

Settings also accept `true`, `yes` and `on` as well as `1`.

### Profiles

In Settings you can save the whole setup under a name and load it again later, for example one for daily driving and one for recording. A profile holds the look and the options, never your fuel price or goals.
