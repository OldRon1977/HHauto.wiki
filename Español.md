## Requisitos previos

Chrome or Chromium

Tampermonkey

## Installar

**https://github.com/Roukys/HHauto/raw/main/HHAuto.user.js**

## Funcionalidades :

| Nombre | Funcion |
| --- | --- |
| Master switch | Activa o desactiva todo el script |
| Questionable Shit<br>Are you sure<br>You've been warned | Tres opciones de seguridad para gastar Kobans<br>Tienen que estar las tres activadas para funcionar |
| Koban Bank | Cantidad minima de Kobans que el jugador desea tener siempre en su cuenta <br> El Script no consume mas llegado a ese limite |
|Buy comb. in events<br>Hours to buy Comb **(numero)**| Habilitado:<br>Comprar puntos de combate para durante las ultimas X horas del evento <br> Siempre respetando el minimo definido en "Koban Bank"|  
| Pass 3 reds | use kobans to renew opponents if 3 reds |
| Show CalculatePower | Muestra el simulador de batalla para ligas, battalas y temporada |  
| Own limits (red;yellow) | Define your own red and orange limits for Opponents<br> -6000;0 do mean<br> <-6000 is red, between -6000 and 0 is orange and >=0 is green|
| Settings per tab | Permite configurar las opciones del script por instancia del sitio |  
| AutoSal.<br>min wait **(numero)**| Habilitado:<br>Recoleccion automatica del Salario <br> Define cada cuantos minutos se hace |  
| AutoContest | Habilitado: Recolecta los premios de las Competencias |  
| AutoMission<br>Collect | Habilitado: Hace las misiones<br>Habilitado: Recolecta las recompensas de las misiones |  
| AutoQuest | Habilitado: Avanza en la aventura (Historia principal) |  
| Threshold | minimum points to keep for each function |
| AutoTrollBattle<br>Troll selector<br>Min Value<br>Event<br>Event Troll Order **(numero separados por ;)** | Habilitado: Pelea contra el jefe del mundo seleccionado<br>Permite seleccionar contra que jefe se va a pelear<br>Cantidad de puntos de combate que se deben tener siempre en la reserva sin gastar<br>Habilitado: Ignora el punto anterior cuando hay un evento y selecciona un jefe que tenga chica de evento<br>Establece la prioridad de los jefes cuando hay evento |  
| Threshold | minimum points to keep for each function |
| +Mythic Event | Enable grabbing girls for mythic event, should only play them when shards are available |
| Priorize over Event Troll Order | Mythic event girl priorized over event troll order if shards available |
| ~AutoArenaBattle~ | ~Habilitado: Hace las peleas de arena (deprecado)~ |  
| AutoSeason<br>Collect | Habilitado: Hace la "Temporada" de combate (Se intenta eleguir siempre al rival mas debil)<br>Habilitado: Recolecta las recompensas de la "Temporada" (Si hay muchas para recolectar las hace de a poco no todas a la vez) |  
| Threshold | minimum points to keep for each function |
| AutoPachinko(Free) | Habilitado: Recoleccion automatica de las jugadas "gratis" de Pachinko |  
| Paranoia mode | Habilitado: Simula tiempos de espera y inactividad (Documentacion detalla pendiente) | 
| Spends points before | On will spends point for options (quest, Troll, Leagues and Season)<br>only if they are enabled<br>and spends points that would be above max limits<br>Ex : you have power for troll at 17, but going 4h45 in paranoia<br>it would mean having 17+10 points (rounded to higher int), thus being above the 20 max<br> it will then spends 8 points to fall back to 19 end of Paranoia, preventing to loose points.  | 
| AutoLeagues<br>UsePowerCalc<br>Collect<br>~Max rank (0 for none) **(numero)**~| Habilitado: Hace las batallas de la "Torre de la fama" <br>Habilitado: Selecciona a los oponentes analizando su nivel (La lista expira cada 10min y le lleva un par de minutos volver a armarla)<br>Habilitado: Recolecta la recompensas de la "Torre de la fama"<br>~No hace peleas si el rango actual es igual o mayor al actual~ |
| Target League | League to target, to try to demote, stay or go in higher league depending :) |  
| Threshold | minimum points to keep for each function |
| AutoPowerPlaces<br>Index Filter **(numero separados por ;)**<br>Do All | Habilitado: Hace "Lugares de poder"<br> Permite poner el orden y caules hacer (El orden se respeta cuando multiples lugares expiran al mismo tiempo)<br>Habilitado: Ignora el punto anterior y hace todos |  
| AutoChampions<br>UseEne<br>Filter **(numero separados por ;)** |Habilitado: Automaticamente pelea contra los campeones (Si los mismos ya tienen un combate iniciado)<br>Habilitado: Usa la energia del jugador para comprar ticket de combate<br>Permite seleccionar contra que campeones luchar |  
| AutoStats **(numero)** | Automaticamente comprar estadisticas en el mercado respetando el minimo de plata puesta en el texto (Si se pone "true" ignora el monto y compra siempre que pueda) |  
| Buy Exp switch<br><br>Buy exp money bank **(numero)**<br>Buy exp max exp **(numero)** | Habilitado: Compra Libros (Exp) en la tienda<br>Solo compra si el monto de "Money Bank" es mayor a lo que tiene el jugador<br>Solo compra si el total de Regalos es menor del valor <br>Si se desea compra TODO siempre poner "0" en el primer valor y un numero muy grande en el segundo |
| Buy Aff switch<br>Buy Aff money bank **(numero)**<br>Buy Aff max exp **(numero)** | Habilitado: Compra Regalos en la tienda<br>Solo compra si el monto de "Money Bank" es mayor a lo que tiene el jugador<br>Solo compra si el total de Regalos es menor del valor <br>Si se desea compra TODO siempre poner "0" en el primer valor y un numero muy grande en el segundo |  
| Buy Leg Gear Mono<br>Buy Leg Gear Mono Money bank **(numero)** | Habilitado: Compra el equipamiento "Mono Legendary" en la tienda<br>Solo compra si el monto de "Money Bank" es mayor al valor |  
| Buy Leg Gear Rainbow<br>Buy Leg Gear Rainbow Money bank **(numero)** |Habilitado: Compra el equipamiento "Rainbow Legendary" en la tienda<br>Solo compra si el monto de "Money Bank" es mayor al valor |  
| Buy Leg. Boosters<br>Buy Leg. Boosters filter **(valores separadso por ;)** | Habilitado: Permite comprar Potenciadores automaticamente (Respentando el valor de "Koban Bank")<br>Configura que potenciadores y en que orden se deben comprar (B1:Raiz de Ginseng B2:Azufaifo B3:Clorela B4:Cordyceps) |  
| Show info  | Habilitado: Muestra informacion sobre las opciones habilitadas del script |






