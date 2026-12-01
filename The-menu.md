# The menu

The script menu opens from the button in the top right corner of the game.
Since 8.10.0 the settings are grouped by area of the game instead of one long
list. Every option carries a tooltip — hover it to see what it does and which
values it accepts.

![The script button in the top right corner of the game](https://raw.githubusercontent.com/wiki/OldRon1977/HHauto/images/menu-button.png)

![The open menu, Global tab](https://raw.githubusercontent.com/wiki/OldRon1977/HHauto/images/menu-open.png)

## Header and footer

The **master switch** sits at the top of the panel and turns the whole script
off in one click.

The footer holds the buttons that act on the configuration rather than on the
game: **Save Config** and **Load Config** for your settings, **Save defaults**,
**Block Order** for the order in which the script works through its activities,
**Menu Order** for the order of the menu itself, and on the right **Settings
Survey**, **GitHub**, **Report Bugs** and **Debug Menu**.

The number on each tab counts how many of its functions are switched on, so you
can see at a glance where the script is active without opening every tab.

## Tabs

| Tab | What lives there |
| --- | --- |
| ⚙️ Global | Koban spending switch and koban bank, paranoia mode, settings per tab, menu layout, free bundles and event chest |
| 👁️ Display | Info panel, battle simulation, rewards recap, ad handling |
| 📅 Daily Activities | Salaries, missions, contests, daily goals, free pachinko, quests, places of power, Path of Valor and Path of Glory collection |
| 🗺️ Adventure | Troll battles and their thresholds, event and mythic event fights, love raids, girl skins; the x10 and x50 fight options appear only with debug mode on |
| ❄️ Season | Season fights, focus, tier limit, collection |
| 🏆 Leagues | League fights, opponent selection and sorting, target league, thresholds |
| 🥊 Champions | Champions and club champion, ticket purchase with energy, champion filter, Pantheon |
| 🌀 Labyrinth | Difficulty, path (plans the whole floor: treasures first, most red, avoid red, XP, kisses, or step by step), sweep, custom team builder |
| 🛒 Market | Stat upgrades, books, gifts, boosters (buying and equipping), market tools |
| 🎪 Events | Penta drill, seasonal event, double penetration, lively scene, sultry mysteries, boss bang, Path of Attraction |
| 💕 Harem | Missing girl avatars, harem tools, skill buttons |

## Spending kobans

Everything that can spend kobans sits behind one switch, **Spend Kobans**, in
the Global tab. While it is off, no function spends a koban, however it is
configured. **Kobans Bank** is the amount that is never touched.

## Thresholds

Several tabs have a **Threshold**: the amount of energy or combativity the
script leaves alone. It is what keeps one activity from eating the points you
wanted somewhere else.

## Events that only hand out rewards

Double penetration, lively scene and Path of Attraction have nothing to fight;
the script only collects their rewards there. It opens these event pages only
while one of their collect switches in the Events tab is on.

The collect switches of double penetration, lively scene, the seasonal event
and boss bang stay on between events. While no such event runs, the script
does nothing for it and the info panel shows no timer for it; the next event
is picked up with the switch as you left it.

## Choosing what to collect

Turning on the collect switch of a reward path or an event opens a popup with
one checkbox per reward type. A tier is collected only when every reward in it
has its box ticked.

- **Toggle All** inverts every box.
- **All but XP** ticks every box except Exp.
- **Copy to all** copies the selection to the collect lists of every other
  reward path and event, the daily goals and the free bundles. Sultry
  Mysteries picks from rewards of its own and keeps its list.

Mythic boosters, books and light bulbs count under **Boosters**, **Potions**
and **Light Bulbs**; **Mythic Equipment** covers mythic equipment only, and
**Equipment** the equipment of every other rarity.

With **Show rewards recap** on (Display tab), the reward pages show a box
**Unclaimed rewards** under *Claim All* with the sum of every reward still to
claim on the page.

## Collect all

Next to most collect switches sits a **Collect all** switch. Near the end of
the event it collects every tier, whatever the collect list says. **Collect
all timer** (Global tab, *Timing & safety*) sets how many hours before the end
that starts.

For Path of Valor, Path of Glory, the season, the seasonal event and the penta
drill:

- Inside that window, every visit the script makes to the event page collects
  everything, including the visits for the normal collection.
- The script comes back on its own a few minutes after the window opens, and
  once more 10 to 15 minutes before the end, so a tier reached in the last
  hours is collected too.
- Opening the event page yourself collects nothing; that is left to the
  script's own visits.

## Season target

On the season page, the **Season target** button beside **Find Opponents**
fights in the season until a number is reached. Choose **Wins**, or **Fights,
won or lost**, enter the number and press **Start**.

While the target runs, the season settings in the Season tab do not apply —
thresholds, Max Tier, Season focus, Boosted only, Skip low mojo — and no other
activity runs in between. The script picks the opponent with the best chance
to win; among equal chances, the one worth the most mojo. **Pass 3 reds**
applies as set. Wins are counted from the season mojo before and after each
fight.

- **Kisses:** with none left the target stops. With **Buy kisses with kobans**
  ticked it buys one kiss at a time instead, as long as the **Kobans Bank**
  stays untouched. This needs **Spend Kobans** on.
- **Mouse Pause:** your click on Start counts as mouse activity, so the first
  fight waits until the Mouse Pause has run out.
- **Ending it:** a blue notice at the top shows the count, with **Cancel
  target**. Leaving the season pages or starting a fight yourself also ends
  the target — noticed once the Mouse Pause is over. Come back before that and
  it carries on.
- **The result:** when the target is reached or runs out of kisses, a green
  notice shows the result on every page until you press **OK**, at most 30
  minutes. The rest of the automation carries on meanwhile. The info panel
  shows the count as well.

## Team calculation

On the edit-team page, **Team optimization** opens a popup with the team
rubrics. Every rubric compares the girls without the gear and the skills they
hold today, so a girl does not win only because she already wears good items or
holds skills. Nothing is reset for it: the script calculates each girl from her
base stats, which it reads once from the harem list and keeps.

- **The first run:** reads the harem list and lets the game calculate ten
  teams; on a large harem this takes up to a minute. After that a rubric takes
  a few seconds.
- **How the team is found:** the rubrics weigh a large set of candidate
  teams, then swap one girl at a time — from the best candidate and from the
  team in the hexagons — until no swap makes the team stronger. The leader
  stays a girl of the same rarity and leader skill.
- **What the rubrics count:** every candidate as she will be after Stuff Team
  — Tier 2 stats, the Tier 3 trait bonus on the team's damage, Tier 4 for every
  girl and Tier 5 for the leader in the league simulation. The "best now"
  rubrics count the tiers her level and grades unlock today, the "possibly
  best" rubrics all of them at level 750.
- **The result:** the seven girls, leader first, each with her element and
  rarity and, under her name, her eye colour, hair colour, zodiac sign and
  favourite position. Girls not in the hexagons are marked.
- **Why a girl is in:** under every marked girl, the hexagon girl she replaces
  and what she brings over her, split into stats, elements and Tier 3. Girls
  the calculation cannot tell apart do not replace one another; the hexagons
  stay.
- **Your team against the proposal:** when the hexagons hold another team, a
  line under the result splits the gap between them the same way.
- **Why not?:** type a girl's name in the field under a result. It shows what
  she would change on each position of the proposed team, split the same way;
  the league rubrics add the change in expected points. Position 1 is tried
  only for girls of the leader's rarity and leader skill.
- **When the calculation does not fit:** if the team formula misses the
  game's own calculation by more than 5 %, the rubric shows a warning instead
  of a team — most often a booster ran out while it calculated. Reload the
  page and calculate again, or press **Understood, calculate anyway**.
- **The order afterwards:** **Apply**, **Level-up team**, **Stuff Team**,
  **Best gear**.

## Unequip & Unskill

In the right-hand column of the popup, under **Unequip All**. It takes off all
items and resets the skills of every girl in the game. It is optional: the team
calculation does not need it, and it does not necessarily give a better team.
Use it to start over with a bare harem, or to free the bulbs held by girls
outside the team. Their items do not need it: **Best gear** takes them.

- **Before it starts:** a window shows the warning, how many girls carry items
  and skills, the estimated cost, and the **Money to keep** of Stuff Team.
  **Launch** runs it, **Back** returns to the popup.
- **What it spends:** money, 5M per skill point. A girl whose reset would take
  the money below the limit keeps her skills.
- **The end:** the edit-team page reloads.

## Team gear

In the popup, under **Team gear**. **Best gear** plans the items of the girls in
the hexagons as a whole team; **Possibly best gear** does the same with mythics
counted at level 10, where **Level-up gear** takes them. Both show the plan
first; nothing is equipped before **Equip**.

- **Where the items come from:** the inventory and what every girl wears, the
  team's and the rest of the harem's. The plan names the girl an item comes
  from. Only what the team gets is taken off her; the rest of the harem keeps
  its gear. Among equal items a free one comes first.
- **The order:** the strongest items go down the team, leader first; among
  equal items the team gets the most resonance.

## Level-up team

On the edit-team page, **Team optimization** opens a popup with
**Level-up team XP & grades** above **Stuff Team**. It takes every girl in the
hexagons who is not fully developed, leader first, and gives her all the grades
and then all the levels your resources allow. It starts without a question.

- **Grades:** Max Grade-up, or the gifts in the inventory when the money does
  not cover it, then every grade quest, the last one included.
- **Levels:** at the level cap the girl is awakened first, then Max Level-up
  uses the books and the gems for the awakenings.
- **What it spends:** money, gifts, books and gems — never kobans.
- **When it cannot go on:** a grade quest the money does not cover, or an
  awakening the game refuses, is passed over. That girl keeps what she got and
  the next one follows.
- **The end:** the run comes back to the edit-team page, which shows the saved
  team. A line-up in the hexagons that was not saved is gone then.

Skills unlock by grade and level, so **Stuff Team** comes after it.

## Stat upgrades

**Buy stats** in the Market tab raises your hero's stats up to the cap the game
names for your level. **Money to keep** is the amount it never spends: buying
stops there, and it also stops if the game refuses a buy.
