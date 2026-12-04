# Real checks and the garage

New in 1.3.0. The outside pre trip checks are no longer a list you tick: you walk round your truck and trailer and inspect each place, and you hand your tachograph records in at your own garage.

> **Not yet played in the real game.** These features were tested with simulated trucks, trailers and drives. The places on the vehicles come from the real wheel and coupling positions the game reports, so they follow the vehicle, but the hood, the doors and the seal are estimates. Please report anything that sits in the wrong place.

## The checks

A checklist starts with every job. With the handbrake on, press **F9** to step out (see [Walk around your truck](walk.md)). Then:

| Key | What it does |
|---|---|
| `I` | Inspect the place you are standing at: it is fine |
| `O` | Flag a problem at that place |
| `F6` | Open the keyboard checklist (as before) |

The HUD tells you what to do where you stand ("I inspects: Left truck tyres, axle 2") and where the next open place is ("Next: Engine: look at the hood, 6 m ahead"). A confirmation shows how many places are done.

### On a truck

- every **tyre**: each axle, both sides, truck and trailer
- the **front lights** and the **rear lights**
- the **hood**: stand in front of the truck and look at it to check the engine
- the **fuel and AdBlue caps**
- the **coupling** and the **air hoses and cables**
- the **landing legs**
- both sides of the **load** (doors and curtains)
- the **seal** and the **rear doors**

### On a coach

A coach has a list of its own: every tyre, the front and rear lights, the engine bay at the back (look at it), the passenger door, the saloon (look in through the door), the fire extinguisher and first aid kit, three luggage bays, the emergency roof hatch and rear window, and the wheelchair ramp. No trailer, no coupling and no delivery papers.

### What the list in the window does now

Each item turns to done as its places are done. A tyre item is only done when every tyre place is. One flagged place makes the whole item a defect. The checks that are done in the world cannot be ticked in the window or with `F5`, and a reading from the game never ticks them either (a warning light still flags a fault by itself). "Reopen" puts one back to open. Checks done from the seat (papers, mirrors, warning lights, engine start, seat belt, brakes and air pressure, fuel, tachograph) work as before.

With **TM Real Walk** installed it does the walking and the checklist works as it did in 1.2.0.

## The final check: the rear closed and sealed

Always done. The moment you take a job, one more check is added: walk to the back of the trailer and press `I` to say the doors are closed and sealed. It cannot be skipped, no reading from the game can tick it, and it stays on the HUD until it is done. A defect there keeps it open. A truck without a trailer has the same check at its own back. A coach has none.

## <a name="garage"></a>Hand your records in at your garage

A real driver gives the company the card data and the printouts every so often. In the plugin:

1. **Mark your garage once.** Stand at your garage, in the truck or on foot, and press `F3`. The game does not tell a plugin where your garage is, so you mark it yourself. It is saved in `garage.tsv` next to your settings.
2. **Records pile up.** Every printout you tear off and keep from the [tachograph](tachograph.md), every finished delivery or coach job, and every infringement is added to the pile.
3. **Walk up and press `I`.** Within about 12 metres of the marked spot, on foot, `I` hands everything in. You get a receipt as a text file next to your printouts.

A handover is due 28 game days after the records started to pile up, and overdue after 35. The Checks page in the window shows what is waiting.
