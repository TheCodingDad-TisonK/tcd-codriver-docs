# Walk around your truck

Park the truck, press **F9** and you step out beside it. You can walk all the way round it, look at it from every side, and press **F9** again to get back in.

It uses the game's own free camera, so what you see is the real game from eye height: the whole truck, inside and out, and the world around it.

## How to use it

1. **Park and put the handbrake on.** The walk only starts with the handbrake set. If it isn't, a message at the top of the screen tells you.
2. **Press F9.** The seatbelt comes off, with a message and the click of the buckle.
3. **The screen fades to black** while the game loads the world around the truck. A loading bar shows. Then you stand beside the driver's door.
4. **Walk around.**
5. **Press F9 again.** The screen fades, you are back in the cab, and the seatbelt goes on.

## The keys

| Key | What it does |
|---|---|
| `F9` | Get out of the truck, or get back in |
| `W A S D` | Walk |
| Mouse | Look around |
| `Shift` | Sprint |
| `Ctrl` | Crouch |
| `Space` | Jump |
| `I` | Inspect the place you look at, or hand in records at your garage |
| `O` | Flag a problem at the place you look at |
| `Delete` | Open the window (the walk keeps going) |

`W A S D`, `Shift`, `Ctrl` and `Space` are kept away from the game while you walk, so they can't steer the truck or set the handbrake. You can change `F9` and the others in `Documents\tcd_core\keybinds\tcd-codriver.json`.

## Inspecting on foot

While you walk, markers show the places to inspect on the truck and trailer. Look at one and press `I` or `O`. See [Real checks and the garage](checks.md).

## The Walk page

Open the window with **Delete** and choose **Walk**. It shows what the walk is doing right now, the keys, and two switches:

- **Walk mode**: on by default. Turn it off and F9 does nothing in the truck. A walk that is already going can still be ended.
- **Seatbelt sounds**: the buckle click. The message on screen stays either way.

Both are also in `settings.ini` as `walk=1` and `walksound=1`. Set one to `0` to turn it off.

## If F9 does nothing

A message at the top of the screen says why:

- **Put the handbrake on.** Park first.
- **Walk mode is off.** Turn it on on the Walk page.
- **Walk mode is not ready.** The game hasn't built its camera yet. Load a save and try again. If you loaded a second save in the same session, restart the game.

If there's no message at all, check whether TM Real Walk is installed. When it is, it does the walking and the walk in this plugin switches itself off, so the two never fight over the camera or the keys.

## Good to know

- It is made for **single player**. Online and convoy sessions haven't been tried.
- You walk on flat ground. There is **no collision yet**, so you can walk through the truck and the trailer.
- The game shows its own small "far" camera preview in the top right corner while you walk. It belongs to the free camera and goes away when you get back in.
- The walk is made for **Euro Truck Simulator 2 version 1.62**. After a game update it stays off rather than guess, and everything else keeps working. If you think an update broke it, switch it off on the Walk page and tell us which game version you run.
- Since 1.4.0 the passenger seat and bunk can be used in cabin mode: press Shift+O from the driver seat, then O to cycle stand, sit and bunk. Rendering in cabin mode uses the free camera and is not as good as the normal cab view yet.

## How it works, for the curious

When you press F9 with the handbrake on, the plugin asks the game to switch to its free camera and puts that camera beside the driver's door at eye height. The game moves the free camera by itself every frame, so the plugin switches that one routine off while you walk and back on when you return. The seatbelt step and the fade give the game time to load the world. Everything is checked before it is used. If the game doesn't look the way the plugin expects, nothing is touched and the walk stays off.
