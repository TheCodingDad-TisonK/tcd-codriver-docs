# The tachograph (F8)

Press **F8** to open a digital tachograph, drawn as a real device: a display, four keys, three activity buttons, an eject button, a driver card slot and a printer. The mouse is free while it is open and the driving keys still work. F8 closes it again.

## The card

Your driver card waits in a tray beside the device. Click it and it slides into the slot, the device runs its self test and reads the card. Without a card nothing is recorded, and the device asks for it. Your record is kept between sessions in `tachograph.card` next to your settings.

The eject button asks whether to print the daily report first, then the card slides out. While the card is out nothing is recorded: a card taken out parked, with the engine off, counts as rest for that time, anything else as work.

## The display and the keys

The main page shows what you are doing (driving, work, availability or rest) and for how long, the game clock, your speed, the time until your next break, and your day and week. **Back**, **Up**, **Down** and **OK** open the menu:

- **Remaining times**: the next break, daily driving, the daily rest window, weekly driving, two weeks, in bars
- **Activities**: the last 24 hours as a chart, with the totals
- **Infringements**: what was broken and when
- **Print**: the daily report or the infringements
- **Settings**: the switches below
- **Driver card**: the holder, the card number, infringements and fines

The mouse wheel over the display moves the selection.

## Your activity

The three buttons on the right set **other work**, **availability** or **rest**. Driving is automatic when the truck moves. After you stop, the device shows work until you change it. Parked with the engine off and the handbrake on counts as rest by itself (switch it off in the settings).

## The rules

The EU driving time rules (Regulation 561/2006):

| Rule | Limit |
|---|---|
| Driving without a break | 4 h 30, then a break of 45 minutes, or 15 minutes followed by 30 |
| Driving per day | 9 h, or 10 h twice between weekly rests |
| Daily rest | 11 h, or 9 h reduced (three times between weekly rests), within every 24 hours. A rest can be split into 3 h and then 9 h |
| Driving per week | 56 h (the calendar week, Monday to Sunday) |
| Driving in two weeks | 90 h |
| Weekly rest | 45 h, or 24 h reduced, started within six days of the last one |

Only rest counts as a break. Work and availability do not. The device warns 15 minutes before a limit (you can change that) and again when one is broken. The compensation for reduced weekly rests is not tracked.

## The printer

Print the daily report or your infringements from the menu. The ticket rolls out under the device. Click it to tear it off and keep it as a text file in `Documents\TCD Co-Driver\Tachograph`.

## Handing your printouts in at your garage

A printout you tear off and keep is added to the records waiting to be handed in at your own garage, together with your trips and infringements. Mark the garage with `F3`, then walk up to it and press `I`. See [Real checks and the garage](checks.md#garage).

## Consequences are switches

Each one is its own switch, in the device's Settings menu and in the TCD window (Settings):

- **Warnings on screen**: a card before each limit and when one is broken
- **Chime**: a sound with each warning
- **Fines**: an infringement writes a fine on the card. It is recorded there and never taken from the game's own money
- **Forced rest**: after an infringement the device demands a rest and shows a red banner until a 45 minute rest is taken. If you drive on, the alarm sounds after 5 seconds and beeps while the truck rolls
- **Parked means rest**
- **Alarm when driving without a card**: after 5 seconds of driving without a card in the device an alarm sounds, with a card on screen and a red banner on the display. It beeps while the truck rolls and stops the moment the truck is stopped (or the card goes in). It only arms once you have opened the tachograph, so it never nags someone who does not use it

The plugin cannot touch the game's own money or stop the truck: the game does not allow either.
