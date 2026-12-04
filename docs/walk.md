# Walk around your truck

New in 1.1.0. Park the truck, press **F9**, and you step out next to it: you can walk all the way around it, look at it from every side, and press **F9** again to get back in.

It uses the game's own free camera, so what you see is the real game from eye height beside the truck: the whole truck, outside and in, and the world around it. Nothing is faked.

## Inspecting on foot (1.3.0)

While you walk, stand at a place on the truck or the trailer and press `I` to inspect it, or `O` to flag a problem. For the engine you have to look at the hood. At your own garage `I` hands in your tachograph records. See [Real checks and the garage](checks.md).

## How to use it

1. **Park and put the handbrake on.** The walk only starts with the handbrake set. If it is off, a message at the top of the screen tells you.
2. **Press F9.** The seatbelt comes off. You see a message ("Unfastening seatbelt", then "Seatbelt unfastened") and hear the click of the buckle.
3. **The screen fades to black** with a loading bar ("Getting out of the truck...") while the game loads the world around the truck, so you never see it pop in. Then you stand beside the driver's door at eye height.
4. **Walk around.** See the keys below.
5. **Press F9 again.** The screen fades ("Getting in the truck..."), you are back in the cab, the seatbelt goes on ("Seatbelt fastened") and the game gets its cab camera back. You can drive on.

## The keys

| Key | What it does |
|---|---|
| F9 | Get out of the truck, or walk back and get in |
| W A S D | Walk |
| Mouse | Look around |
| Shift | Sprint |
| Ctrl | Crouch |
| Space | Jump |
| Delete | Open the TCD window (the walk keeps going) |

W, A, S, D, Shift, Ctrl and Space are hidden from the game while you walk, so they cannot steer the truck or set the handbrake. F9 can be changed in `Documents\tcd_core\keybinds\tcd-codriver.json`, like the other TCD keys.

## The Walk page and the settings

Open the TCD window with **Delete** and choose **Walk**. It shows what the walk is doing right now (ready, getting out, on foot, getting in), the five steps with the current one marked, the keys, and two switches:

- **Walk mode**: on by default. Turn it off and F9 does nothing in the truck. A walk that is already under way can still be ended.
- **Seatbelt sounds**: the click of the buckle. The message on screen stays either way.

Both are also in `settings.ini` (`%LOCALAPPDATA%\TcdCoDriver\settings.ini`) as `walk=1` and `walksound=1`. Set a value to `0` to turn it off. The file is live: a change takes effect within a second.

## If F9 does nothing

A message at the top of the screen says why:

- **Put the handbrake on**: park the truck first.
- **Walk mode is off**: turn it on on the Walk page.
- **Walk mode is not ready**: the game has not built its camera yet. Load a save and try again. If you loaded a second save in the same game session, restart the game.

If there is no message at all, check that TM Real Walk is not installed. When it is, it does the walking and TCD's walk mode switches itself off, so the two never fight for the camera or the keys.

## Good to know

- Made for **single player**. Online and convoy sessions have not been tried.
- You walk on flat ground at the height of the truck. There is **no collision yet**, so you can walk through the truck and the trailer.
- While you walk, the game shows its own small "far" camera preview in the top right corner. It belongs to the game's free camera and goes away when you get back in.
- The walk is tied to the game version it was made for (**Euro Truck Simulator 2 1.62**). After a game update it stays off rather than guess, and the rest of TCD keeps working. If you think a game update broke it, switch it off on the Walk page and tell support which game version you run.
- The passenger seat and the bunk that the 1.0.0 notes mentioned are **not available yet**.

## How it works, for the curious

When you press F9 with the handbrake on, TCD asks the game to switch to its free camera and places that camera beside the driver's door, at the height of the driver's eyes. The game moves the free camera by itself every frame, so TCD switches that one routine off while you walk and switches it back on when you return. The seatbelt step and the fade give the game time to load the world around you. Everything is checked before it is used; if the game does not look the way TCD expects, nothing is touched and the walk stays off.
