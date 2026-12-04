# Real checks and the garage

Before you drive off, you walk round your truck and inspect it. Afterwards, you hand your tachograph records in at your own garage.

> The places on the truck and trailer come from the real wheel and coupling positions the game reports, so they follow the vehicle. The game doesn't report the hood, the doors or the seal, so those are estimated and can sit a little off on an unusual truck. If a marker is in the wrong place, tell us which truck it was.

## The checks

A checklist starts with every job. To do the outside checks:

1. Park and put the handbrake on, then press **F9** to step out (see [Walk around your truck](walk.md)).
2. Every place on the truck and trailer has a marker, a ring on the vehicle. Amber means open, green with a tick means done, red with a cross means a problem.
3. Look at a marker. When you are close enough it lights up and shows what to do.
4. Press **I** if it is fine, or **O** if something is wrong.

The HUD tells you which place is next and how far away it is. The Checks page in the window ticks each item as you finish its places. A tyre item is done when every tyre place is done, and one problem flags the whole item.

For the engine you have to look at the hood from the front.

These checks can't be ticked from the list in the window, with `F5`, or by anything the game reports. That is the point. A warning light still flags a fault on its own, and "Reopen" puts a check back to open.

The checks you do from the driver's seat (papers, mirrors, warning lights, engine start, seat belt, brakes and air pressure, fuel, tachograph) work as before.

If you use **TM Real Walk**, it does the walking, and the checklist works the way it did before 1.3.0.

### What gets a marker

**On a truck:**

- every tyre: each axle, both sides, truck and trailer
- the front and rear lights
- the hood, for the engine
- the fuel and AdBlue caps
- the coupling, and the air hoses and cables
- the landing legs
- both sides of the load
- the seal and the rear doors

**On a coach**, which has a list of its own:

- every tyre and the lights
- the engine bay at the back
- the passenger door, and the saloon (look in through the door)
- the fire extinguisher and first aid kit
- three luggage bays
- the emergency roof hatch and rear window
- the wheelchair ramp

A coach has no trailer, no coupling and no delivery papers.

## The final check: rear closed and sealed

This one is always done. The moment you take a job, a final check is added: walk to the back of the trailer and press **I** to say the doors are closed and sealed.

- It can't be skipped.
- Nothing the game reports can tick it.
- It stays on screen until it is done. A problem flagged there keeps it open.

A truck with no trailer has the same check at its own back. A coach doesn't have one.

## <a name="garage"></a>The garage

A real driver gives the company the card data and the printouts every so often. You do the same, at your own garage.

1. **Mark your garage once.** Stand at your garage, in the truck or on foot, and press **F3**. The game doesn't tell a plugin where your garage is, so you show it. It is saved in `garage.tsv` next to your settings.
2. **Records pile up.** Every printout you tear off and keep from the [tachograph](tachograph.md), every finished delivery or coach job, and every infringement is added to the pile.
3. **Hand them in.** Walk up to the spot (within about 12 metres) and press **I**. Everything is handed in and you get a receipt as a text file next to your printouts.

A handover is due 28 game days after the records started to pile up, and overdue after 35. The Checks page shows what is waiting.
