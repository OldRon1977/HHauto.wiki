
# Index

* [Installation](https://github.com/Roukys/HHauto/wiki/Home/_edit#installation)
   * [Pre-requisites](https://github.com/Roukys/HHauto/wiki/Home/_edit#Pre-requisites)
   * [Install script](https://github.com/Roukys/HHauto/wiki/Home/_edit#Install-script)
* [Debugging](https://github.com/Roukys/HHauto/wiki/Home/_edit#Debugging)
   * [Known Issues](https://github.com/Roukys/HHauto/wiki/Home/_edit#Known-Issues)
   * [Self debugging](https://github.com/Roukys/HHauto/wiki/Home/_edit#Self-debugging)
   * [Extracting the debug log](https://github.com/Roukys/HHauto/wiki/Home/_edit#Extracting-the-debug-log)
   * [Opening an issue](https://github.com/Roukys/HHauto/wiki/Home/_edit#Opening-an-issue)
* [Proposing new ideas](https://github.com/Roukys/HHauto/wiki/Home/_edit#Proposing-new-ideas)
* [Discussions](https://github.com/Roukys/HHauto/wiki/Home/_edit#Discussions)

# Installation
## Pre-requisites
* Chrome or Chromium
* Tampermonkey

## Install script
[Main version](https://github.com/Roukys/HHauto/raw/main/HHAuto.user.js)

# Debugging
## Known Issues
### Script seems slow and is always on building list or collecting money.

For all I've discovered that in Chrome or firefox based browsers inactive tab are slowed down:

setTimeouts and setInterval are set to minimum 1sec if tab is inactive (this a old settings less visible)
setTimeouts and setInterval are set to minimum 1min in certain conditions since January
most of the script works with these, but where it loop the most it is in League for building opponent list and in harem for manual collection of salaries

Only good solution I've found -> open each tab in a new window so it stays active...

## Self debugging

1. Go in debug menu and use the button "Delete temp storage" to reset temp var,
1. Check if issue persist,
1. If issue persist, try to only enable the faulty functionality,
1. Re-do step 1 with only the functionality enabled,
1. If issue persist, use debug menu to generate a log and open an issue.

## Extracting the debug log
1. Open Script menu : 
![ScriptMenu](https://user-images.githubusercontent.com/73461293/161919199-8b9e701d-fb49-4a1e-9795-ea35ccb834fd.png)
1. Open debug menu :
![Capture d’écran 2022-04-06 à 09 10 26](https://user-images.githubusercontent.com/73461293/161919257-39eaa585-43a4-4ba4-b640-4dca0151d2b6.png)
1. Extract the debug log : 
![Capture d’écran 2022-04-06 à 09 10 41](https://user-images.githubusercontent.com/73461293/161919305-f178efd2-b61a-4cef-a3cd-eaf2ae0f8925.png)


## Opening an issue
1. [New issue](https://github.com/Roukys/HHauto/issues/new/choose)
1. Choose bug report and be as precise as possible on the context
1. Attach the debug log

# Proposing new ideas
[New issue](https://github.com/Roukys/HHauto/issues/new/choose)  
Use template Enhancement request to suggest an enhancement of existing feature  
Use Feature request to suggest an idea for this project. 

# Discussions
Use [Discussions](https://github.com/Roukys/HHauto/discussions) to share some ideas and see reactions, or ask some questions to other users of the script.

***


Welcome to the HHauto wiki!

[English](https://github.com/Roukys/HHauto/wiki/English)

[Español](https://github.com/Roukys/HHauto/wiki/Espa%C3%B1ol)

[Français](https://github.com/Roukys/HHauto/wiki/Fran%C3%A7ais)
