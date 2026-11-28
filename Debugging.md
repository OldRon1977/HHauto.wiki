# Debugging

## Before anything else

Check the version you are running (Tampermonkey shows it, the script prints it
in the console) against the newest entry in the
[changelog](https://github.com/OldRon1977/HHauto/blob/main/CHANGELOG.md).
A good part of what gets reported is already fixed in the current version.

## The script seems slow, or is stuck on one activity

Browsers throttle inactive tabs: timers are slowed to one second, and after a
while to one minute. The script uses timers everywhere, so in a background tab
it crawls — most visibly where it loops a lot, such as building the league
opponent list or collecting salaries in the harem.

Keeping the game in its own window, rather than in a background tab, is the
only reliable way around it.

## The script stands still and a red notice is at the top

While you work on a team or on your hero's gear, the script pauses on
purpose. Opening **Team optimization** on the edit-team page or the **HH Gear**
menu on the market starts the pause; it holds through every reload of that
work, and through Level-up team, Stuff Team, Level-up gear and Upgrade Gear on
the pages they visit. The red notice at the top of the page says what it is paused for and
how many minutes are left.

The pause ends

* when you leave the team page or the market yourself,
* when you press **Resume automation** in the notice,
* after 15 minutes without mouse, keys, wheel or touch on the page — a
  running calculation and every step of a run count as activity,
* when Level-up gear or Upgrade Gear runs out of material or money: the run
  stops and goes to the home page.

If the minutes jump back to 15 although nobody touched the page, the log says
why: look for `Work pause: activity after ... quiet -- ...`.

## The script fights only in the season and a blue notice is at the top

A **Season target** is running (see [The menu](The-menu#season-target)). Until
it is reached, the script fights in the season and does nothing else. The blue
notice shows the count; **Cancel target** ends it. A green notice afterwards
shows how it ended and stays until you press **OK**.

The log says why a target ended: look for `Season target: ended -- ...`.

## The labyrinth waits and its row in the info box is yellow

The labyrinth pauses after three draws in a row against the same opponent.
A fight counts as a draw when it changes nothing the labyrinth page shows:
the same opponent stays next with the same power, and your squad keeps its
health. After the third one the labyrinth waits 60 minutes, and the rest of
the script carries on in the meantime; then it tries three more times. While
the pause runs, the labyrinth row in the info box is yellow and says
**paused: draw**.

The log shows each draw (`Labyrinth: draw 2/3 against ...`) and the pause
(`... changed nothing (draw), pausing 60 minutes.`).

## Which way the labyrinth takes

With **Path** set to a strategy, the script plans the floor from the hero to
the boss after every step and enters the first hex of that plan. The log shows
the plan as row/hex and type:
`Labyrinth treasure path: 3/2 treasure, 4/2 opponent_medium, ... 11/1 opponent_boss`.
The log uses the internal names: `treasure` is Treasures first, `red` Most
red, `safe` Avoid red, `xp` XP, `kisses` Kisses.

If no plan can be made, the script chooses step by step for that move and
says so: `Labyrinth: no ... path on this board, choosing step by step.` or
`Labyrinth: planned hex ... not clickable, choosing step by step.`

With **Wait for contest** on, the labyrinth stops shortly before the daily
contest ends and carries on once the next contest has started. A run can stop
in the middle of a floor there; nothing is wrong.

## The labyrinth stops in the team editor

The game keeps **Validate** in the team editor disabled while it saves the
team, and lets it go only when the save succeeds. If it stays disabled on a
full team, the script waits 15 seconds, reloads the editor once and, if
Validate is still disabled, pauses the labyrinth for 30 minutes; everything
else carries on.

The log says why: `Labyrinth team save refused: ...` carries the game's
answer, and `Labyrinth team editor: Validate ...` lists the team's slots and
what the script did.

## Narrowing a problem down

1. Open the **Debug Menu** from the footer of the script menu and use
   **Delete temp storage**. That clears the temporary state without touching
   your settings.
2. Check whether the problem is still there.
3. If it is, turn off everything except the one function that misbehaves.
4. Repeat step 1 with only that function enabled.
5. If it survives that, produce a log and open an issue.

![The Debug Menu](https://raw.githubusercontent.com/wiki/OldRon1977/HHauto/images/debug-menu.png)

**Reset defaults** in the same menu puts every setting back to its delivered
state. Save your configuration first if you want it back afterwards — the
footer of the menu has a save button for exactly that.

## Producing a log

**Save Debug** in the Debug Menu writes the log file. The script keeps its log
in a ring buffer, so a log taken after the fact still contains what happened.
How far back it reaches depends on how much the script does. Three user logs
measured over a quiet stretch wrote between about 40 and 300 KB an hour,
so the buffer of roughly 5.5 MB held between a day and several days; a busy
labyrinth or champion run fills it faster. If the problem happened a while
ago, save the log soon after you notice it.

Reading it: the times are your local time, and the file names your time zone
in `HHAuto_timeZone`. A line that repeats straight after itself is written
once, followed by `(same line N more times)`.

Attach that file to the issue. It carries what the script did and decided —
that is usually the difference between a report that can be acted on and one
that cannot.

## Pipeline Diagnostics

**Pipeline Diagnostics** in the Global tab is off by default, and an ordinary
log does not need it. Without it the log already records which activity the
script started, which one it skipped and why (each reason once, not on every
tick), and when a run finished. An activity that starts and finds nothing to
do leaves a single `ev=idle` line until it does something again.

Switched on, the log gets one line for every single step inside a run. That is
what separates *the activity never started* from *it started and stopped at its
third step*, so it is worth turning on when

* an activity looks like it runs but nothing happens in the game,
* the script seems to sit on one area and never moves on,
* the order in which activities are worked through is in question,
* or an issue asks you for it.

It costs log volume: those extra lines fill the buffer faster, so the log then
covers fewer hours. The useful way round it is to switch it on, reproduce the
problem, save the log right afterwards, and switch it off again. The export
records whether the switch was on, so there is no need to mention it.

## A dump of the game state

For a bug that depends on what the game shows, a dump of the page helps more
than a description. The inspector userscript makes one, and its share mode
anonymises it for a public issue.

1. Install it:
   <https://github.com/OldRon1977/HHauto/raw/main/bonus-scripts/HHAuto_debug_inspector.user.js>
2. Open the page where the problem occurs and wait until it has loaded.
3. Click the orange **DUMP FOR SHARING** button in the inspector overlay. The
   dump downloads as one JSON file.
4. Attach it to the issue.

Share mode removes the hero nickname, chat token, club details, exact XP, the
browser fingerprint blocks and most HHAuto settings. Girls, opponents and ids
are pseudonymised with a fresh salt per dump, so two dumps of the same player
cannot be linked. A dump that went through it carries `meta.pii.mode` =
`"share"` and an audit block at `meta.pii.layer_counts`. The full field list is
in [`docs/reference/inspector-pii-share-mode.md`](https://github.com/OldRon1977/HHauto/blob/main/docs/reference/inspector-pii-share-mode.md).

## Network capture for "Access forbidden"

For "Access forbidden" pages, or anything that looks like requests getting in
each other's way, the network sniffer records every request a userscript can
see (XHR, fetch, sendBeacon, WebSocket, EventSource, and the browser's resource
timing as a catch-all) and shows a live counter in the top right corner.

1. Install it:
   <https://github.com/OldRon1977/HHauto/raw/main/bonus-scripts/HHAuto_network_sniffer.user.js>
2. Switch HHAuto off (Tampermonkey dashboard, or the master switch), so it does
   not interfere.
3. Reload the page where the Forbidden happens and repeat the clicks that cause
   it.
4. In the browser console, `__x1598.stats()` gives a summary and
   `__x1598.dumpAll()` the full table; the **CSV** and **JSON** buttons in the
   overlay copy a dump to the clipboard.
5. Remove session tokens (`sess=...`) and attach the dump to the issue.

## Timers

If one activity waits far longer than it should, the Debug Menu lets you pick a
single timer and reset it, instead of clearing everything.
