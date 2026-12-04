# Features

A quick tour of what you get. The details of the bigger parts have their own pages: [walking](walk.md), [real checks and the garage](checks.md) and [the tachograph](tachograph.md).

## The HUD

The HUD is drawn inside the game while you drive. Your truck already has a speedometer and turn signals, so the HUD shows what the cab doesn't.

**On a delivery** it shows the city you are going to, the cargo, the distance and time left, and a deadline chip (amber under an hour, red when you are late). A ring shows the condition of the cargo, and the fuel shows litres and range. Your speed only appears when you are over the limit.

**On a Coaches DLC job** it shows the next stop and when you should arrive, a ring with the passengers' rating, and your on-time score.

**With no job there is no HUD.** The main panel, the coach hint and the trip assistant only appear while you have a delivery or a coach job. If you want the old speedometer back, switch off "Only show the HUD with a job" in Settings.

Other parts of the HUD:

- **Status chips** for lights, parking brake, cruise control, low fuel, oil, temperature, battery and air pressure. Only the ones that are on.
- **A coach hint**: one short line when it matters (over the limit, time to rest, long idling, high revs).
- **A trip score ring** with your running grade.
- **Event cards** at the side for a fine, toll, ferry or cargo damage, with what it cost.
- **A summary after each delivery.** When you stop, it grows into a large card with the route, the score, the money and how the trip compares with your last ten.

Every part can be switched off, moved or resized. In Settings, choose **Arrange the HUD**, drag the parts where you want them, and use the sliders to resize or hide them. There are six colour themes (Amber, Ocean, Forest, Crimson, Violet and Contrast), and the HUD dims a little at night.

## Trip assistant

It looks at your deadline, the distance left, your average speed, your rest timer and your fuel, and tells you:

- **The speed you need** to arrive on time, next to what you average. It says when you are on track and how much time you have to spare. It reacts to the last few minutes too, so a traffic jam shows up quickly.
- **When a rest is due**, if it falls before you arrive.
- **Whether your fuel gets you there.** It learns your consumption from earlier trips with the same cargo and always keeps a reserve (15 litres or 8% of the tank, whichever is more) that it never plans on. It also shows what a full tank costs at your fuel price.
- **A fine warning**, when you have been at least 8 km/h over the limit for more than a few seconds. This is an estimate. The game doesn't say where the cameras are.

## The window

Press **Delete** to open the window.

| Page | What is on it |
|---|---|
| **Home** | Your level, your week (net income against your goal, jobs, score), three weekly challenges and your last trip |
| **Dashboard** | Truck condition, the current job, the trip assistant, a speed chart and your latest deliveries. On a coach job: the rating, the timetable and punctuality. |
| **Coach** | The score for the current trip, what to improve, and what cost points |
| **Logbook** | Every job, with filters, reports, statistics and compare |
| **Insights** | Reports for the week, the month and all time, and an income goal |
| **Profile** | Your level, 20 badges, clean-job streaks and personal bests |
| **Checks** | The pre trip inspection |
| **Trucks** | The truck you are in: condition, fuel, gauges, warnings and a card per trailer |
| **Walk** | What the walk is doing, the keys and two switches |
| **License** | Your key and the days left |
| **Settings** | Themes, units, HUD, profiles, fuel price and updates |
| **About** | Version, where your files are, and a button that copies your support details |

## Driving coach

Every trip is scored for **economy**, **safety**, **smoothness** and **technique**, with an overall grade from A to F and a few tips. The **Coach** page also has a card called **Why this score**. It lists what cost points, biggest first, so you can see exactly what to change.

What it looks at:

- **Smoothness**: hard braking and hard launches.
- **Safety**: time over the limit, driving when you should rest, and cargo damage.
- **Economy**: idling with the engine on, high revs, not using cruise control on fast roads, too little coasting, and burning more fuel than you usually do.
- **Technique**: steering (quick left-right corrections at speed), gears and engine braking, brake heat, parking and reversing, and rough roads. An automatic gearbox is never blamed for its shifts.

Technique counts for 15% of the overall score when there was enough driving to judge it. Otherwise the overall is 40% economy, 35% safety and 25% smoothness.

You can set how strict the coach is with `scorestyle` in `settings.ini`: 0 is arcade (forgiving), 1 is normal and 2 is strict. The limits are first estimates and will be tuned with real drives, so treat the numbers as guidance.

## Coaches DLC

During a coach job the Dashboard shows the passengers' satisfaction with a chart of how it developed, the stop you are on, the timetable with planned and actual times, a punctuality score, passengers on board and the expected income.

Punctuality is scored from the real arrival times. A stage that arrives on time (up to 5 minutes late, or early) scores 100. Fifteen minutes late scores 80, thirty minutes scores 50 and eighty minutes scores 0. Your score is the average over the stages you have finished.

When the job ends, a summary compares what it paid with what the game expected, and the job is saved in the logbook as a coach tour or a bus line. Coach jobs don't count in your truck fuel average.

A coach also gets its own pre trip checklist: see [Real checks](checks.md).

If you load a save that is already in the middle of a coach job, the game may not send the stop details. The plugin still shows the rating. Start the job after launching the game to get everything.

## Logbook

Every finished delivery or coach job is saved on your computer in `%LOCALAPPDATA%\TcdCoDriver\logbook.tsv`.

- **Search, sort and filter.** Filter by freight or coach, by year, by truck, or for scores of 80 and up.
- **A full report** for each job: score breakdown, income, fuel cost, fines, tolls, net income and net per hour.
- **A route map and charts.** The map marks where you were over the limit, braked hard, paid a fine, toll or ferry, or damaged the cargo, and charts show speed and fuel along the way. Routes of the newest 150 trips are kept.
- **Compare.** Set a trip against your last ten and your best, or against any one other trip you pick.
- **Statistics.** Totals, weekly income, top cargo and routes, and tables by month, by year and by truck. Records, and coach totals if you drive coaches.
- **Share a trip card.** Saves a page of the trip in `Documents\TCD Co-Driver`, or a PNG picture (1200 x 630) ready to post, and copies a short text for chat. Nothing is uploaded.
- **Export.** As CSV for a spreadsheet, or as JSON for other programs.

Your logbook, routes and scores stay on your computer.

## Insights and Profile

**Insights** compares this week, this month and all time with the period before: net income, jobs, distance, net per hour and average score. It has an income goal for the week, charts, what your money goes on, and your best and worst job.

**Profile** gives you experience for every job (more for a clean, punctual, well-scored one), a level and a title. There are 20 badges, each marked Common, Uncommon, Rare or Epic, with your progress. You also get a streak of clean jobs, three weekly challenges and your personal bests. It is all worked out from your logbook, so older logbooks count too.

## Walk, checks and the tachograph

- **[Walk around your truck](walk.md)** with F9.
- **[Real checks and the garage](checks.md)**: inspect each place on the truck and trailer, seal the rear, and hand your records in.
- **[The tachograph](tachograph.md)** with F8: a driver card, the EU driving time rules and a printer.
