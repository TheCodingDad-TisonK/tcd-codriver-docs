# FAQ

## Getting started

**Do I need to install anything else first?**
No. The download contains tcd-core, the small open-source framework the plugin runs on. Run `Install.bat` and you are done.

**The game asks about "advanced SDK features". Should I allow it?**
Yes. Choose **Yes** once. Without it, plugins can't read the game's data.

**Windows says "Windows protected your PC".**
The plugin isn't signed yet, so Windows doesn't know the publisher. If you downloaded the zip from your account page, choose **More info**, then **Run anyway**. You can check the file against the SHA-256 on your account page.

**I got a "You are about to visit" page from an old link.**
That came from the free tunnel the site used to run through. The license site now has its own address — https://license.tcdcodriver.cc — so bookmark that one. The plugin's own license checks aren't affected either way.

**The window opens but the mouse doesn't work.**
Press `Delete` again. The window gives you the mouse while it is open, and the game's own keys don't work until you close it.

**What does the plugin change in the game?**
Nothing. It reads the data the game shares with plugins and draws it back to you. It adds no trucks, maps or cheats.

**Does it work in multiplayer?**
We haven't tested it. Check the rules of the server you play on before you use any plugin.

## The HUD

**Why is there no speedometer?**
Your truck already has one in the cab. On a job the HUD shows what the cab doesn't: where you are going, the deadline, your cargo and your fuel. Speed only appears when you are over the limit. With no job there is no HUD at all (since 1.3.0). To bring the speedometer back, switch off "Only show the HUD with a job" in Settings, or set `jobhudonly=0` in `settings.ini`.

**Can I move the parts of the HUD?**
Yes. In Settings, choose **Arrange the HUD**, drag the parts where you want them and use the sliders to resize or hide them. **Reset the layout** puts everything back. You can also save a whole setup as a named profile.

**Where are all the keys and options?**
In [Keys and settings](keys-and-settings.md).

## Walking and checks

**How do I walk around my truck?**
Park, put the handbrake on and press `F9`. See [Walk around your truck](walk.md). If F9 does nothing, a message on screen says why.

**Does the walk work with TM Real Walk?**
They don't run together. If TM Real Walk is installed, it does the walking and this plugin's walk switches itself off. The pre trip checklist works with both.

**How do the real checks work?**
Step out with F9, look at a marker on the truck or trailer and press `I` if it is fine or `O` if something is wrong. See [Real checks and the garage](checks.md).

**What is the final check?**
The back of the trailer must always be closed and sealed. The check is added as soon as you take a job and stays on screen until you have pressed `I` at the back of the trailer. It can't be skipped.

**I can't see any markers.**
You need a job, you need to be on foot (F9), and `markers=1` must be set in `settings.ini`. They are drawn even when the HUD is switched off. If they are there but don't line up with the truck, set `markerfov=` to the vertical field of view in degrees (try 60 to 75).

**How do I hand my tachograph records in?**
Press `F3` at your garage to mark it. Walk up to the spot later and press `I`. See [the garage](checks.md#garage).

## The tachograph

**What is it?**
A tachograph drawn as a real device, with a driver card and a printer. It follows the EU driving time rules and warns you before a limit. See [The tachograph](tachograph.md).

**Why does it beep while I drive?**
You are driving without a card in the device. After 5 seconds an alarm sounds and keeps beeping while the truck rolls. It stops when you stop or put the card in. There is a switch for it in the settings.

**Does it take money from the game or stop my truck?**
No. The game doesn't let a plugin do either. Fines are written on your driver card, and each consequence is its own switch.

## Coach, logbook and score

**Does it support the Coaches DLC?**
Yes. See [Features](features.md#coaches-dlc). If you load a save that is already in the middle of a coach job, the game may not send the stop details. Start the job after launching the game for the full picture.

**What is Technique in the score?**
A fourth score for how you handle the truck: steering, gears and engine braking, brake heat, parking and rough roads. It counts for 15% of the overall score when there was enough driving to judge it.

**How can I see what cost me points?**
The **Coach** page has a card called **Why this score**. It lists what cost points, biggest first.

**Why does an older delivery have no route map?**
Routes are recorded from version 0.4.0, and only the newest 150 are kept.

**What is the trip card?**
In the Logbook, **Share trip card** saves a page of one trip (route, score and money) in `Documents\TCD Co-Driver`, and **Save as picture** saves it as a PNG. A short text is copied for chat. Nothing is uploaded.

**Where is my logbook?**
In `%LOCALAPPDATA%\TcdCoDriver\logbook.tsv`. You can export it as CSV or JSON from the Logbook page.

## Privacy

**Does the coach send my driving data anywhere?**
No. Scores, settings, routes and the logbook stay on your computer. The license check only sends your key and a computer identifier. Two things are off until you switch them on: **Trip sync** backs up a one-line summary of each finished job to your account, and the **community board** shows your level, badges and a few totals on the website under a name you choose.

**What does the update notice send?**
Only the plugin version and the game. No key, no computer identifier, no logbook data. You can turn it off in Settings under Updates.

## Licensing

**What happens when the trial ends?**
The key stops and we email you. Your account stays, and you can subscribe whenever you like. See [Licensing and payments](licensing.md).

**The plugin says my license can't reach the server.**
The server can be offline now and then. A working license keeps going offline for up to a week. Try again later and press **Re-check** on the License tab.

## Problems

**Where do I send a bug report?**
Use the contact form on the website and include the end of `Documents\tcd_core\ets2\tcd_core.log` (or the `ats` folder), from right after the problem.
