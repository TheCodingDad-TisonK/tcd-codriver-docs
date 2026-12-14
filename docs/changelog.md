# Changelog

> **Where things live:** the public overview and prices are on the [landing page](https://tcdcodriver.cc/), accounts and keys are on the license site linked there, and these guides are in [this repo](https://github.com/TheCodingDad-TisonK/tcd-codriver-docs).

## 1.4.1 (Dec 2026)

- **New home**: the website and license site moved to the custom domain **tcdcodriver.cc** — the plugin now checks in at `license.tcdcodriver.cc`. If you have the old address bookmarked, use the new one.
- **Support email**: **support@tcdcodriver.cc** reaches us directly.
- **Fixed**: various small robustness fixes in the license client and installer

## 1.4.0 (Dec 2026)

- **Fixed**: several bugs in the plugin
- **New**: tachograph **Easy mode** toggle in the device menu and Settings. No break or rest rules: insert the card, drive, take it out and hand in the printout
- **Cabin mode (partial)**: press Shift+O from the driver seat to move around the cabin, sit in the passenger seat, lie in the bunk and get back out. Rendering uses the free camera, so the view is not as good as the normal cab view yet
- **Checks reduced**: the outside walkaround no longer has a stop at every tyre, the lights or the trailer hitch. The engine bay, both sides of the trailer, the seal and the final rear check are still there
- **Fixed**: the tachograph no longer keeps the break bar full after a night's rest in the game
- **Cleaned up**: old plugin code removed after the reverse engineering work
- **Docs**: the readme, website and these guides were updated

## 1.3.0 (Dec 2026)

**Real checks**

- The outside pre trip checks are done in the world. Press F9, walk round the truck and trailer, look at a marker and press I (fine) or O (problem). There is a place at every tyre, the lights, the hood, the fuel caps, the coupling, the air hoses, the landing legs, the load, the seal and the rear doors.
- Those checks can't be ticked from the list, with F5, or by a reading from the game. "Reopen" puts one back to open.
- A final check that is always done: the rear of the trailer must be closed and sealed. It is added the moment you take a job, can't be skipped and stays on screen until it is done.
- A coach has a checklist of its own: the engine bay at the back, the passenger door, the saloon, the fire extinguisher, three luggage bays, the emergency exits and the wheelchair ramp.
- Markers show the places on the vehicle. They are drawn even when the HUD is off. `markers=` and `markerfov=` in `settings.ini` switch them off or line them up.

**Garage**

- Hand your tachograph records in at your own garage. Press F3 where it is, and press I there to hand in the printouts you kept, your finished jobs and your infringements. You get a receipt. A handover is due every 28 game days.

**HUD**

- With no job there is no HUD. The main panel, the coach hint and the trip assistant only appear while you have a delivery or a coach job. "Only show the HUD with a job" in Settings turns this off.

**Coach and assistant**

- A new card on the Coach page, **Why this score**, lists what cost points, biggest first.
- `scorestyle` in `settings.ini` sets how hard the coach judges a trip: 0 arcade, 1 normal, 2 strict. 1 is the scoring of every earlier version.
- The trip assistant blends in your speed over the last few minutes, so it reacts after a traffic jam.
- Badges now show how rare they are.

**Logbook**

- Filter by freight or coach, by year and by truck. The logbook now remembers which truck drove each job.
- Statistics by year and by truck.
- Compare any trip with any other trip.
- Save the trip card as a PNG picture (1200 x 630).
- Export as JSON as well as CSV.
- Every finished job also writes its raw numbers to `calibration.tsv`, which helps tune the coach against real drives.

**Changed**

- The delivery papers check now belongs to the truck list only, and the coach list gained the fire extinguisher check.

## 1.2.0 (Dec 2026)

- **Fixed**: a customer could be locked out when the license server answered badly (for example an error page while the server tunnel was down, or a rate limit). A working license now keeps working until the server clearly says the key is turned off or expired
- **Fixed**: the tachograph could report a missed daily or weekly rest, and write a fine, right after you loaded a different save or put in a card from another save. The card now starts clean at the new time and keeps its earlier record
- **Fixed**: a 3 hour rest counted as the first half of a split daily rest for ever. It now counts for 24 hours. An old alert no longer stays on the device after an earlier save is loaded, and the daily printout leaves out records from the future
- **Fixed**: without an active license, F8 no longer frees the mouse for a device that is not drawn, and the tachograph alarms no longer sound. F6 does nothing without a license
- **Fixed**: the no-card alarm no longer counts a game pause, so it does not start the moment you resume
- **Fixed**: with trip sync on, a job finished while the previous upload was still running was never uploaded. Every finished job is now queued and sent
- **Fixed**: a possible crash while the game was still creating its telemetry
- **Faster**: the Logbook list only draws the deliveries on screen. A logbook with thousands of deliveries no longer slows the game while the tab is open
- **Fixed**: dragging a slider in Settings no longer writes the settings file on every frame. It is saved when you let go
- **Safer files**: the settings file, the logbook, the license file and the tachograph card are written through a temporary file, so a full disk cannot leave a cut-off copy. `settings.ini.bak` is now the file as it was when the game started, so it can undo a bad edit or a bad session
- **Better settings file**: `settings.ini` accepts `true`, `yes` and `on` as well as `1`, spaces around the `=` and any letter case. Deleting the community or trip sync line no longer switches those choices off by itself
- **Fixed**: walking around the parked truck is no longer counted as wasted idling in the coach score
- **Fixed**: coach tips use mph and mpg when you use imperial units. The weekly challenges skip the coach challenge when you have no coach jobs
- **Fixed**: a rare mismatch in the HUD window when the game hid it, and the Home page showing old notes under "What is new"
- **Fixed**: a walk that is under way now ends by itself when you go back to the main menu or load another save. The mouse and the walking keys go back to the game, and the game's own camera update is switched on again. If the free camera cannot be taken, the camera is given back at once instead of staying stuck
- **Fixed**: the imperial setting is followed on the Profile page (miles, mpg, best per mile) and in the trip assistant's fuel line
- **Fixed**: the pre trip checks no longer lose an air pressure or fuel warning to a good reading in the same moment
- **Fixed**: city names with accents are never cut in half when they are shortened to fit, a number that rounds to zero is shown as 0 instead of -0, and the walk checklist panel and its selected row get their rounded border back
- **Smaller**: the "What is new" card on Home reads the changelog, so a release is written once, and the tcd-core plugin page takes its newest entries from the same list
- **Smaller**: the license key is cleared from the box once it is accepted, the list of saved setups is not read from disk on every frame, the raw tuning file stops at 4 MB, and the Walk page says F9 gets you back in the truck from anywhere

Server side (not in the download): trip uploads are de-duplicated and one key keeps its newest 20,000 trips, and a support chat that the owner has blocked can no longer be reopened by mistake.

## 1.1.0 (Dec 2026)

- **The tachograph (F8)**: a digital tachograph drawn as a real device, with a display, buttons, a driver card slot and a printer. It replaces the tablet. Click your driver card and it slides into the slot, the device runs its self test and reads the card
- **The EU driving time rules** (561/2006): 4 h 30 then a 45 minute break (or 15 + 30), 9 hours a day (10 twice a week), daily and weekly rest, 56 hours a week and 90 in two weeks. The display shows what is left and warns 15 minutes before each limit. See [tachograph.md](tachograph.md)
- **Real buttons**: back, up, down and OK, three buttons for work, availability and rest, and an eject button that asks if you want the daily report. The printer rolls the ticket out under the device; click it to tear it off and keep it as a text file
- **An alarm when you drive without a card**: after 5 seconds it beeps, and the beeps stop the moment the truck is stopped (or the card goes in). A switch in the settings
- **Your record stays on the card** between sessions. Warnings on screen, a chime, fines written on the card, a demanded rest and parked-means-rest are each their own switch
- **The HUD layout editor** can now move and hide the pre trip prompt, the walk messages and the on foot checklist too
- **Fixed**: the HUD no longer shows over the game's pause menu
- **Removed**: the tablet and its apps. The same information is in the TCD window
- **Walk mode that works**: with the handbrake on, press F9 and the seatbelt comes off, the screen fades to black with a loading bar while the world loads around the truck, and you stand beside the driver's door at eye height. You see the whole truck, outside and in, and the world around it. F9 again fades out, puts you back in the cab and fastens the seatbelt
- **The keys**: WASD walks, the mouse looks, Shift sprints, Ctrl crouches and Space jumps. These keys are hidden from the game while you walk, so they can no longer steer the truck or set the handbrake
- **The seatbelt**: a message at the top of the screen and a click of the buckle (made in code, no sound files) when it comes off and when it goes on. When F9 does nothing, a message says why: the handbrake is off, walk mode is off, or the game is not ready yet
- **A new Walk page** in the window: what the walk is doing now, how it works, the keys and two switches, Walk mode and Seatbelt sounds. Both are also in `settings.ini` as `walk=` and `walksound=`
- **On from the start**: the opt-in file that 1.0.0 needed is gone. Switch the walk off on the Walk page, or with `walk=0`
- **Fixed**: the game could freeze for minutes at the menu while the plugin looked for the camera. It now looks a little at a time, and only once a truck exists
- **Fixed**: loading a second save in the same game session could make the plugin write into memory that no longer held the camera. It now checks the camera before every write and finds it again when a save is loaded
- **Tied to the game version**: the walk is made for ETS2 1.62. On another version it stays off instead of guessing
- **Not yet**: the passenger seat and the bunk that the 1.0.0 notes mentioned are not available. There is no collision, so you can walk through the truck and the trailer. The game shows its own small "far" camera preview in a corner while you walk

## 0.9.0 (Dec 2026)

- **The tablet**: press F8 to open a full on-screen tablet with a home screen, a clock and nine apps - Navigation, Gauges, Trip, Coach, Logbook, Money, Profile, Notifications and Settings. The mouse works on the tablet while you keep driving with the keyboard, and F8 closes it again
- **Navigation and Gauges**: Navigation reads like a sat-nav, with your speed and the limit, the distance to go, the ETA, the arrival time and the deadline; Gauges shows the live instruments and Trip the trip computer
- **An admin app**: the wrench in the corner of the tablet opens a control panel behind a warning. It can add test deliveries, reset the trip, clear the logbook and change the fuel price
- **Trip sync**: switch it on in Settings to upload a one-line summary of each finished job (the score, grade, distance, fuel and money) to the license server, where it backs up your driving history. It is off until you turn it on, and nothing is sent while it is off

## 0.8.0 (Nov 2026)

- **The settings file is live**: `settings.ini` can be edited while the game runs and the change takes effect within about a second, and deleting a line puts that setting back to its default. The previous file is kept as `settings.ini.bak`, so a bad edit can be undone
- **Save a copy and Load a copy** in Settings keep a settings file in your Documents folder, so a setup can be backed up or moved to another computer. Loading a copy never changes whether you share the community board, or the name you chose there
- **Copy support details** on the About page now copies everything a question needs: the version, the game, the license state and the time left offline, TM Real Walk status, the HUD and theme settings and the exact files in use. It contains no key, no name and no logbook rows
- **Logbook statistics**: a **By month** table, newest first, with each month's income and average score next to the others
- **Correct key bind guidance**: this build hides hry-core's own Key binds page, so the About page and the README name the file directly, `Documents\hry_core\keybinds\tcd-codriver.json`
- The coach, HUD, checklist and logbook behave as they did in 0.7.0

## 0.7.0 (Nov 2026)

- **Live support chat**: ask a question from any page of the website and get a reply in the owner's inbox on the license server. The visitor needs no account; one email tells the owner when a chat starts
- **Chat safety and privacy**: the chat is locked to the website, rate limited and uses a random token for each conversation. Messages are escaped, chats close after seven idle days and are deleted after 90 days. The privacy notice now describes the chat data, the browser token and how long they are kept
- **A shorter website**: one short page per topic instead of one long scroll, with a new Workshop mods page
- **New companion add-on**: Co Driver Add-On: Cab Screen, a compact windshield-mounted live telemetry screen for ETS2, available for 23 trucks and the three Coaches DLC vehicles. It is a separate Workshop mod, not part of the plugin download
- The plugin window and HUD are unchanged from 0.6.0; this release is the service, website and companion add-on work

## 0.6.0 (Nov 2026)

- **Every page redesigned**: a header with the key numbers on each page, gauges, charts, icons, switches, sliders and segmented buttons made for this window
- **Home**: what you are doing right now, your week day by day, numbers with a twelve week trend line, shortcuts and a tip
- **Dashboard**: the route between the two cities with your truck on it, lights and controls as lamps, a gauge for every instrument, the pedals and the average and top speed
- **Coach**: where the time went, how you used the pedals and the engine, every tip on request, and the band you drive in marked on the speed chart
- **Checks and Trucks**: checks grouped by where they are done, with filters and an OK / Defect / Skip choice on each check; Trucks with a condition ring, a fuel tank, six gauges and a card per trailer
- **Logbook, Insights and Profile**: freight and coach job filters, net income and dates in the list, and when in the day and week you deliver; where the money goes as a ring; lifetime totals, the title ladder and twelve weeks of activity
- **Settings and About**: Settings use the whole window, with a picture of the screen to place the HUD, live theme previews and restoring the defaults; About can copy your file paths and support details
- **Community board**: switch it on in Settings to show your level, title, badges and a few totals under a name you choose. It is off until you turn it on, and turning it off removes you
- Older logbooks and settings load as they are

## 0.5.0 (Nov 2026)

- **Pre trip inspection**: a checklist that opens with every job, with a readiness score, a grade and ranked tips. With TM Real Walk installed it is a walkaround list for the outside of the truck or coach; without it, a driver seat list of what you can see from the cab or read from telemetry. TCD adds no walking of its own, so the two plugins do not compete for the camera, keys or the interact prompt
- **The checks**: walk around, tyres, lights, mirrors, fluids, warning lights, engine start, seat belt, brakes, fuel, documents, writing the trip down from start to end, the starting odometer, the tachograph, delivery papers and rest planning, plus truck items (coupling, hoses, landing legs, caps, load, seal) and coach items (passenger door, emergency exits, luggage, saloon, destination display, ticket machine, wheelchair access, timetable)
- **Telemetry fills in what it can**: engine, trailer, fuel, existing damage, warning lights, air pressure, brake heat, low beam and wear. A reading never overwrites a decision you made yourself
- **Checks tab and HUD prompt**: the readiness card, every check with OK / Defect / Skip / Reset, and a short prompt while checks are open. The HUD prompt can be turned off with `inspection=` in settings.ini
- **On foot with Real Walk**: F6 opens a keyboard only checklist that needs no mouse or overlay; F5 marks OK, F4 marks a defect and PageUp/PageDown move the highlight. All five keys can be changed on the Key binds page. In the cab the Checks tab also opens with Delete as usual
- **Trucks tab rebuilt**: one overall condition score with the most worn part called out, a warnings panel with plain-English advice, a fuel card with a tank bar, range, average use and cost to fill, instrument tiles that turn amber or red on a warning or hot brakes, trailer condition bars, and the pre trip state at the top
- **The coach and the logbook**: inspection tips join the driving tips, a defect caps the safety score, and readiness and the defect count are saved with each delivery. Older logbooks and settings still load
- **Defect ledger**: faults are kept between jobs in `inspection.tsv`, and anything flagged on three of the last ten jobs is shown as a repeating fault at the top of the Checks tab

## 0.4.0 (Nov 2026)

- **Route map and replay**: every trip keeps its route (the newest 150 trips are kept). The logbook draws it and marks the fines, tolls, ferries, hard braking and cargo damage on it, with charts of the speed and the fuel along the way. Older deliveries have no route, and the logbook says so
- **Live trip assistant**: on the HUD and the Dashboard. The average speed you need to arrive on time (against what you average), a rest that falls due before you arrive, whether your fuel reaches the destination and what a full tank costs, and a warning when a speeding fine is likely
- **A deeper driving coach**: a fourth score, Technique, from steering at speed, gears and engine braking, brake temperature, parking and reversing, and rough roads. The overall score counts it at 15% when there was enough driving to judge it (34% economy, 30% safety, 21% smoothness, 15% technique); otherwise it is 40%, 35% and 25% as before
- **Home, Insights and Profile**: a home page with your week, your level and three weekly challenges; reports for the week, the month and all time against the period before, charts, an income goal and what the money goes on; a driver level, 20 badges, clean-job streaks and personal bests
- **Compare** any trip with your last ten and your best, and **share a trip card**: a page with the route, the score and the money saved in your Documents folder, with a short text copied for chat. Nothing is uploaded
- **HUD**: six colour themes, a layout editor to drag, resize and hide every part, pop-up cards for fines, tolls, ferries and cargo damage, a HUD that dims at night, and a large summary with the route when you stop after a delivery
- **Dashboard**: the sections can be moved up or down or hidden
- **Settings profiles**: save the whole setup under a name and switch between setups. A profile never holds your fuel price or income goal
- **Hover help** on the numbers, and an **update notice** in the window when a newer version is available. The check sends only the plugin version and the game, and can be turned off in Settings
- Fixed: the derived G indicator measured sideways and up; it now measures sideways and along the truck, so braking and acceleration count
- The logbook file gained optional columns for the new measurements. Older logbooks and settings files load as they are
- Coming next: calibrated coach score thresholds, after real-drive testing

## 0.3.0 (26 Nov 2026)

- **A HUD that follows your job**: on a delivery the main panel shows the destination with the distance and time to go and a deadline chip, the cargo condition and the fuel; on an ETS2 Coaches DLC job it shows the next stop with its arrival time and a late or on-schedule chip, the passengers' rating live and your on-time score. The speed and the limit sign appear only while you are over the limit. With no job the classic speedometer HUD is shown. Each job HUD can be turned off in Settings
- **No turn signals on the HUD**: the cab already shows them
- **ETS2 Coaches DLC job fixed**: the stop details now reach the plugin. hry-core already held the game's job events, so the plugin never received them; hry-core now passes them on. The `hry-core.dll` in the zip is required (`Install.bat` copies it)
- **Coach job card**: a timetable with planned and actual times, delays, boarding and alighting and the current stage marked; bus lines of up to 64 stages (the old limit was 16)
- **Punctuality score** from the actual arrival times, a chart of the passengers' rating over the job, and status chips (tour or bus line, on time, running late, passengers on board)
- **Coach hints**: behind the timetable, passengers feeling hard driving, a falling rating. The HUD shows a short late hint. Rest hints stay quiet during a coach job
- **Coach jobs in the logbook**: saved as a Coach tour or a Bus line with the passengers' rating, punctuality, passengers carried, the income the game expected and the planned distance; the CSV export and the Statistics tab have the coach columns and totals. A bus does not count in the truck fuel average or the most economical record
- **Coach summary**: after a coach job a card compares what it paid with what the game expected, and the distance driven with the planned one. The last coach job stays on the Dashboard until the next one starts
- Only the first job after the game starts is marked as a partial trip (every later job was marked by mistake)
- Game times are shown as a time of day instead of raw game minutes
- Coming next: calibrated coach score thresholds, after real-drive testing

## 0.2.0 (25 Nov 2026)

- **ETS2 Coaches DLC**: passenger satisfaction, stage and stop details, timetable, boarding/alighting counts and expected income on the Dashboard; a coach job loaded from a mid-job save is detected from live telemetry when the game does not send its config
- **Dashboard**: instruments (AdBlue, brake temperature, air pressure, oil, water, battery), in-game clock, vehicle identity, derived G indicator and connected-trailer readouts
- **Logbook**: trip reports show partial trips, autopark/autoload shortcuts and the currency of each game
- **Settings**: every option explained in the file itself, a `.bak` copy is kept, and failed file writes are reported on the About tab
- **Menu**: new Changelog tab; the website link on the About tab is now clickable
- Coming next: calibrated coach score thresholds and bus-job settlements in the logbook after real-drive testing

## 0.1.0 (first version)

- **Heads-up display**: speed, limit, gear, rpm with an economy zone, fuel, status chips, a coach strip, a trip score badge, a route line and a summary card after each delivery
- **Dashboard**: truck condition, current job, a two-minute speed chart, a coach summary and your latest deliveries
- **Driving coach**: scores each trip for economy, safety and smoothness, with ranked tips (limits are first estimates)
- **Logbook**: search and sort, a full report for each delivery, statistics and CSV export
- **License**: free 14-day trial, then a subscription; the plugin works offline for up to a week between check-ins
