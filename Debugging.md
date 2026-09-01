# Debugging

## Before anything else

Check the version you are running (Tampermonkey shows it, the script prints it
in the console) against the [latest release](https://github.com/OldRon1977/HHauto/releases).
A good part of what gets reported is already fixed in the current version.

## The script seems slow, or is stuck on one activity

Browsers throttle inactive tabs: timers are slowed to one second, and after a
while to one minute. The script uses timers everywhere, so in a background tab
it crawls — most visibly where it loops a lot, such as building the league
opponent list or collecting salaries in the harem.

Keeping the game in its own window, rather than in a background tab, is the
only reliable way around it.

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

**Save Debug** in the Debug Menu writes the log file. Since 8.10.0 the script
keeps its log in a ring buffer covering roughly the last 16 hours, so a log
taken after the fact still contains what happened.

Leave **Pipeline Diagnostics** (Global tab) off while you do this. The log
records what the script did either way; the switch only adds a detailed line
per step, and those lines fill the buffer faster, so the log ends up covering
fewer hours. Turn it on only when asked for it.

Attach that file to the issue. It carries what the script did and decided —
that is usually the difference between a report that can be acted on and one
that cannot.

## Timers

If one activity waits far longer than it should, the Debug Menu lets you pick a
single timer and reset it, instead of clearing everything.
