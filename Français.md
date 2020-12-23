# pré-requis

Chrome or Chromium
[Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=fr)

Firefox
[Tampermonkey](https://addons.mozilla.org/fr/firefox/addon/tampermonkey/)

# Installation

https://github.com/Roukys/HHauto/raw/main/HHAuto.user.js

## Utilisation : 

| Nom | Fonction |
| --- | --- |
| Master switch | Activation/Désactivation complete du script |
| Questionable Shit<br>Are you sure<br>You've been warned | 3 options de sécurité pour l'utilisation de Kobans<br>Doivent être activées de haut en bas<br>Les 3 doivent étre active pour les dépenses de Kobans |
| Koban Bank | Montant de Koban à conserver en banque lors des fonctions de dépenses de Kobans |
|Buy comb. in events<br>Hours to buy Comb **(Chiffre)**| Si activé:<br>Achète des points de combats lors des X dernières heures d'un évènement (sans dépasser la limite de Kobans défini dans Koban Bank)| 
| Pass 3 reds | use kobans to renew opponents if 3 reds | 
| Show CalculatePower | Affiche un indicateur de simulation de bataille pour les ligues, les combats et les saisons |
| Own limits (red;yellow) | Define your own red and orange limits for Opponents<br> -6000;0 do mean<br> <-6000 is red, between -6000 and 0 is orange and >=0 is green|  
| Settings per tab | Permet de configurer le script que sur cet onglet |  
| AutoSal.<br>min wait **(Chiffre)**| Si activé: collecte le salaire des filles toutes les X minutes |  
| AutoContest | Si activé: collecte les récompenses des compètes terminées |  
| AutoMission<br>Collect | Si activé: Lance automatiquement les missions<br> Si activé: Collecte automatiquement les missions terminées |  
| AutoQuest | Si activé: Effectue les quêtes automatiquement |
| Threshold | minimum points to keep for each function |  
| AutoTrollBattle<br>Troll selector<br>Event<br>Event Troll Order **(Chiffres séparés par ;)** | Si activé: combat automatiquement le vilains séléctioné<br>Permet de choisir quel vilains combattre<br>Si activé: Ignore le vilains sélectionné  pour combattre les vilains de l’événement en cours<br>Permet de choisir l'ordre de combat des vilains d'évènement  |
| +Mythic Event | Enable grabbing girls for mythic event, should only play them when shards are available |
| Priorize over Event Troll Order | Mythic event girl priorized over event troll order if shards available |
| Threshold | minimum points to keep for each function | 
| ~AutoArenaBattle~ | ~Si activé: Effectue les combats d’arène (déprécié)~ |  
| AutoSeason<br>Collect | Si activé: Effectue les combats de saisons (suivant PowerCalculation) <br>Si activé: collecte récompense de saison (Si plusieur, une sera collecté par utilisation de baiser ) |
| Threshold | minimum points to keep for each function |  
| AutoPachinko(Free) | Si activé: Collecte les récompenses gratuite du Pachinko|  
| Paranoia mode | Si activé: Simule un utilisateur humain (Documentation plus complète à venir) |
| Spends points before | On will spends point for options (quest, Troll, Leagues and Season)<br>only if they are enabled<br>and spends points that would be above max limits<br>Ex : you have power for troll at 17, but going 4h45 in paranoia<br>it would mean having 17+10 points (rounded to higher int), thus being above the 20 max<br> it will then spends 8 points to fall back to 19 end of Paranoia, preventing to loose points.  |  
| AutoLeagues<br>UsePowerCalc<br>Collect<br>~Max rank (0 for none) **(Chiffre)**~| Si activé: Effectue les combats de ligues<br> Si activé: : choisi l'adversaire en fonction de PowerCalc (Liste d'adversaires expires toutes les 10 mins et nécessite quelques minutes de traitement)<br> Si activé: : Collecte les récompenses de ligues<br> ~Pas de combat lorsque la place est atteinte ou dépassée (0 pour désactiver)~ |
| Target League | League to target, to try to demote, stay or go in higher league depending :) | 
| Threshold | minimum points to keep for each function | 
| AutoPowerPlaces<br>Index Filter **(Chiffres séparés par ;)**<br>Do All | Si activé: Effectue les lieux de pouvoirs<br>Filtre les lieux de pouvoir à effecuter et leur ordre à respecter (uniquement si la fin est identique)<br> Si activé: ignore les filtres et effectue tout les lieux de pouvoir |  
| AutoChampions<br>UseEne<br>Filter **(Chiffres séparés par ;)** | Si activé: Effectue les combats contre les champions (uniquement ceux commencé)<br > Si activé: Utilise de l'énergie pour acheter des tickets<br>Filtre les champions à combattre |  
| AutoStats **(Chiffre)** | Achète automatiquement de points de stats si l'argent est supérieur au montant renseigné |  
| Buy Exp switch<br><br>Buy exp money bank **(Chiffre)**<br>Buy exp max exp **(numero)** | Si activé: Achète de l’expérience au marché<br>Seulement si l'argent est supérieur au montant renseigné<br>Seulement si le nombre possédé est inférieur au montant renseigné |
| Buy Aff switch<br>Buy Aff money bank **(Chiffre)**<br>Buy Aff max exp **(Chiffre)** | Si activé: Achète de l’affection au marché<br>Seulement si l'argent est supérieur au montant renseigné<br>Seulement si le nombre possédé est inférieur au montant renseigné |  
| Buy Leg Gear Mono<br>Buy Leg Gear Mono Money bank **(Chiffre)** | Si activé: Achète de l'équipement légendaire simple stat<br>Seulement si l'argent est supérieur au montant renseigné |  
| Buy Leg Gear Rainbow<br>Buy Leg Gear Rainbow Money bank **(Chiffre)** | Si activé: Achète de l'équipement légendaire multi stat<br>Seulement si l'argent est supérieur au montant renseigné |  
| Buy Leg. Boosters<br>Buy Leg. Boosters filter **(Valeurs séparés par ;)** | Si activé: Achète des booster dans le marché (sans dépasser la limite de Kobans défini dans Koban Bank)<br>Defini les booster à acheter en respectant l'ordre(B1:Ginseng B2:Jujubes B3:Chlorella B4:Cordyceps) |  
| Show info  | Si activé: Affiche les informations du scripts (comme les montants et le temps restant avant la prochaine exécution |






