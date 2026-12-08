# The tachograph (F8)

Press **F8** to open a digital tachograph, drawn as a real device with a display, four keys, three activity buttons, an eject button, a driver card slot and a printer. The mouse is free while it is open and the driving keys still work. F8 closes it again.

It follows the EU driving time rules and warns you before you break one. It needs an active license. **Easy mode** in Settings turns the limits off: insert the card, drive, take it out and hand the printout in at your garage.

## The card

Your driver card waits in a tray beside the device. Click it and it slides into the slot. The device runs a self test and reads the card. Without a card nothing is recorded, and the device asks for one.

Your record is kept between sessions in `tachograph.card` next to your settings.

The eject button asks whether to print the daily report first, then the card slides out. While the card is out nothing is recorded. If you took it out parked with the engine off, that time counts as rest. Anything else counts as work.

## The display

The main page shows what you are doing (driving, work, availability or rest) and for how long, the game clock, your speed, the time until your next break, and your day and week.

The four keys under the display (Back, Up, Down, OK) open the menu:

- **Remaining times**: the next break, daily driving, the daily rest window, weekly driving and two weeks, as bars
- **Activities**: the last 24 hours as a chart, with totals
- **Infringements**: what was broken and when
- **Print**: the daily report or the infringements
- **Settings**: the switches further down
- **Driver card**: the holder, the card number, infringements and fines

The mouse wheel over the display moves the selection too.

## Your activity

Driving is automatic when the truck moves. The three buttons on the right set **other work**, **availability** or **rest**. After you stop, the device shows work until you change it. Parked with the engine off and the handbrake on counts as rest by itself (there is a switch for that).

## The rules

With **Easy mode** on, none of the limits below are checked: no warnings, fines or forced rest. The card still records what you do and the printer still produces a daily report. Switch Easy mode off in Settings to use the full rules again.

With Easy mode off, the device uses the EU driving time rules (Regulation 561/2006):

| Rule | Limit |
|---|---|
| Driving without a break | 4 h 30, then a break of 45 minutes, or 15 minutes and then 30 |
| Driving per day | 9 h, or 10 h twice between weekly rests |
| Daily rest | 11 h, or 9 h reduced (three times between weekly rests), within every 24 hours. A rest can be split into 3 h and then 9 h. |
| Driving per week | 56 h (calendar week, Monday to Sunday) |
| Driving in two weeks | 90 h |
| Weekly rest | 45 h, or 24 h reduced, started within six days of the last one |

Only rest counts as a break. Work and availability don't. The device warns you 15 minutes before a limit (you can change that) and again when you break one. It doesn't track the compensation for reduced weekly rests.

## The printer

Print the daily report or your infringements from the menu. The ticket rolls out under the device. Click it to tear it off and keep it as a text file in `Documents\TCD Co-Driver\Tachograph`.

## Handing your printouts in

A printout you keep is added to the records waiting to be handed in at your own garage, together with your trips and infringements. Mark the garage with `F3`, then walk up to it and press `I`. See [Real checks and the garage](checks.md#garage).

## What happens when you break a rule

Every consequence is its own switch, in the device's Settings menu and in the window's Settings page:

- **Warnings on screen**: a card before each limit and when one is broken.
- **Chime**: a sound with each warning.
- **Fines**: an infringement writes a fine on the driver card. It stays on the card. It is never taken from the game's money.
- **Forced rest**: after an infringement the device demands a rest and shows a red banner until you have taken a 45 minute rest. If you drive on, an alarm sounds after 5 seconds and keeps beeping while the truck rolls.
- **Parked means rest**.
- **No-card alarm**: after 5 seconds of driving without a card, an alarm sounds and the device shows a red banner. It beeps while the truck rolls and stops when you stop or put the card in. It only starts once you have opened the tachograph, so it never bothers someone who doesn't use it.

The plugin can't take money from the game or stop your truck. The game doesn't allow either.
