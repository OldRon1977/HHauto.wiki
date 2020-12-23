## Pre-requisites

Chrome or Chromium

Tampermonkey

## Installation

**https://github.com/Roukys/HHauto/raw/main/HHAuto.user.js**

## Usage

| Name | Function |
| --- | --- |
| Master switch | On/off switch for full script |
| Questionable Shit<br>Are you sure<br>You've been warned | 3 security switches for usage of kobans<br>Need to be enabled from up to down<br>All 3 needs to be active for Koban spending functions |
| Koban Bank | Minimum Koban kept when using Koban spending functions |
|Buy comb. in events<br>Hours to buy Comb **(integer)**| If enabled :<br>Buying combat point during last X hours of event (if not going under Koban bank value)|  
| Pass 3 reds | use kobans to renew opponents if 3 reds |
| Show CalculatePower | Display battle simulation indicator for Leagues, battle, Seasons |
| Own limits (red;yellow) | Define your own red and orange limits for Opponents<br> -6000;0 do mean<br> <-6000 is red, between -6000 and 0 is orange and >=0 is green|  
| Settings per tab | Allow the settings to be set for this tab only |  
| AutoSal.<br>min wait **(integer)**| if enabled :<br>Collect salaries every X mins |  
| AutoContest | if enabled : Collect finished contest rewards |  
| AutoMission<br>Collect | if enabled : Automatically do missions<br>if enabled : Automatically collect missions |  
| AutoQuest | if enabled : Automatically do quest | 
| Threshold | minimum points to keep for each function | 
| AutoTrollBattle<br>Troll selector<br>Event<br>Event Troll Order **(integers with ; separator)** | if enabled : Automatically battle troll selected<br>Allow to select which troll is automatically battled<br>If enabled : ignore selector during event to battle event trolls<br>Allow to select in which order event troll are automatically battled |
| Threshold | minimum points to keep for each function | 
| +Mythic Event | Enable grabbing girls for mythic event, should only play them when shards are available |
| Priorize over Event Troll Order | Mythic event girl priorized over event troll order if shards available | 
| ~AutoArenaBattle~ | ~if enabled : Automatically do Arena (deprecated)~ |  
| AutoSeason<br>Collect | if enabled : Automatically fight in Seasons (Opponent chosen following PowerCalculation)<br>if enabled : Automatically collect Seasons ( if multiple to collect, will collect one per kiss usage) | 
| Threshold | minimum points to keep for each function |
| AutoPachinko(Free) | if enabled : Automatically collect free Pachinkos |  
| Paranoia mode | if enabled : will simulate sleep, and human user (To be documented further) |
| Spends points before | On will spends point for options (quest, Troll, Leagues and Season)<br>only if they are enabled<br>and spends points that would be above max limits<br>Ex : you have power for troll at 17, but going 4h45 in paranoia<br>it would mean having 17+10 points (rounded to higher int), thus being above the 20 max<br> it will then spends 8 points to fall back to 19 end of Paranoia, preventing to loose points.  |  
| AutoLeagues<br>UsePowerCalc<br>Collect<br>~Max rank (0 for none) **(integer)**~| if enabled : Automatically battle Leagues<br>if enabled : will choose opponent using PowerCalc (Opponent list expires every 10 mins and take few mins to be built)<br>If enabled : Automatically collect Leagues<br>~Do not fight is current League rank is = or above this~ | 
| Target League | League to target, to try to demote, stay or go in higher league depending :) | 
| Threshold | minimum points to keep for each function |
| AutoPowerPlaces<br>Index Filter **(integers with ; separator)**<br>Do All | if enabled : Automatically Do powerPlaces<br>Allow to set filter and order on the PowerPlaces to do (order respected only when multiple powerPlace expires at the same time)<br>If enabled : ignore filter and do all powerplaces |  
| AutoChampions<br>UseEne<br>Filter **(integers with ; separator)** |if enabled : Automatically do champions (if they are started only)<br>If enabled : use Energy to buy tickets<br>Allow to set filter on champions to be fought |  
| AutoStats **(integer)** | Automatically buy stats in market with money above the setted amount |  
| Buy Exp switch<br><br>Buy exp money bank **(integer)**<br>Buy exp max exp **(integer)** | if enabled : allow to buy Exp in market<br>Only buy if money bank is above the value<br>Only buy if total exp owned is below value |  
| Buy Aff switch<br>Buy Aff money bank **(integer)**<br>Buy Aff max exp **(integer)** | if enabled : allow to buy Aff in market<br>Only buy if money bank is above the value<br>Only buy if total Aff owned is below value |  
| Buy Leg Gear Mono<br>Buy Leg Gear Mono Money bank **(integer)** | if enabled : allow to buy Mono Legendary gear in the market<br>Only buy if money bank is above the value |  
| Buy Leg Gear Rainbow<br>Buy Leg Gear Rainbow Money bank **(integer)** |if enabled : allow to buy Rainbow Legendary gear in the market<br>Only buy if money bank is above the value |  
| Buy Leg. Boosters<br>Buy Leg. Boosters filter **(values separated by ;)** | if enabled : allow to buy booster in the market (if not going under Koban bank value)<br>Set which booster to buy , order is respected (B1:Ginseng B2:Jujubes B3:Chlorella B4:Cordyceps) |  
| Show info  | if enabled : show info on script values and next runs |