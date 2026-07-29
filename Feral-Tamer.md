# FERAL TAMER - HELP DOCUMENTATION

Feral Tamer adds two key mechanics - Conversion / Research (an alternative to catching) and Menu-Based Evolution (for handling larger and more branching evolution methods). These are loose adaptations of how these function in the Digimon Story games. This page goes through installation, settings and usage methods.
## INSTALLATION
* Add the Plugin to your Essentials install in the traditional method, merging the relevant folders. The Plugin consists of three Folders, \Graphics, \Plugins and \PBS. \Graphics and \Plugins are required, \PBS is optional. 
  * \PBS consists of two files: 
    1. an example edited Pokemon.txt PBS to show how to implement branching evolutions and demo them in a default Essentials project. 
    1. ribbons_feralsuite.txt, which features a single new ribbon as a default handler for Ninjask (as you can go back and forth freely under ideal circumstances and generate infinite Shedinjas, the ribbon method is used by default to designate Pokemon who have previously Shed their Shell).
  * \Graphics contains the various UI elements necessary to handle both methods.
    1. \Icons\ features visual icons used in text, primarily in the Evolution method as the default shorthands for evolution method detail rendering.
    1. \UI\pluginFeralTamer\ features the various visual elements used by both the Conversion and Evolution menus.
  * \Plugins\ [FT06]Feral Tamer\ features the plugin files. Of note while installing:
    1. 01_Setup contains the setup values for both research and evolution. [Full Documentation for this file is available](https://github.com/jondevarthur/feraltrainer/wiki/Feral-Tamer_Setup-File).
       * The bottom of this file also contains four additional pieces: the two Party Menu handlers for Evolution and Devolution options, the Pause Menu Conversion Menu handler and a simple 'rewrite' / nullification of pbEvolutionCheck to prevent traditional evolution from occurring after battle etc. Remove any of these elements to not use the associated function.
    1. 02_EvolutionHandler contains a long method that takes each required evolution handler and adds both a simple unified check and a description of the evolution method that can be read by the menu. This is in one long command that has two passes - pass 0 (can this Pokemon evolve?) and pass 1 (the description of the evolution method involved). As a result, once you understand what you're looking at, it's very easy to add new Evolution methods as long as they use the data made available to this method.
    1. 06_optional_convert_battlecode is the function that adds conversion/research checks to battle, which requires rewriting the code for those sections of battle. It has been streamlined as much as possible, but obviously any other code that modifies these sections of combat will be in conflict here. As a result, this file is optional - it contains clearly marked what lines are changed, and where to merge them in compatible code from other plugins. Conversely, if you do not want to use Conversion/Research at all, remove this file to prevent the combat research triggers from firing.
    1. 07_supplmentarycode - this is actually a simplified port of the contents of Feral Terminal to pull out what's necessary to make this work; this file can actually be discarded if you are using Feral Terminal, though any code in here should match what's in FTerminal.
* Once installed, add the following script call to the intro of your game - this initialises the necessary methods and sets them to their defaults. If adding to an existing save, make sure this autoruns on the map you're loading before accessing any menus etc, as uninitialized constants can break things. Yes, if you receive a popup error that says $PokemonGlobal.convertarray is nil, it's because you haven't done this!
  * script: `ftInitTamer`
  * If using Feral Terminal also, this will also be done in the standard `ftGameStart` call required for that plugin, you don't have to do both. This specific step is only required if using Feral Tamer as a standalone plugin.
## CONVERSION / RESEARCH
<img alt="pkmnResearch" src="https://github.com/user-attachments/assets/64012ef8-4d54-491b-abc1-b48ccafe4222" />

This section will primarily cover the features and settings related to the Conversion/Research function.
### SETTING UP
Setup is done primarily via the 01_setup file within the plugin folder. Essential settings are described within that file. Important settings are for when to add research data, how to handle Pokeballs, Form handling, Held Item rates and how to handle the Pokemon's level on generation. A full breakdown of the setup file is available here: [Setup File Documentation](https://github.com/jondevarthur/feraltrainer/wiki/Feral-Tamer_Setup-File)
### USING IT IN GAME
Use in-game is largely automatic. If you do not see the conversion menu or the in-battle notification, please revisit the installation instructions above and check the troubleshooting section below. Please note the conversion menu, by default, will only show if at least one Pokemon is available to be converted.<br>
Research is obtained at the start of Battle, matching the Digimon Story games. It is not lost when fleeing etc; options are not provided to modify this.

**FORMS** - forms are handled in two ways:
* Random: recorded form is ignored and the form is assigned manually when the Pokemon is converted from data. The list of possible forms is set in the setup file (i.e. no accidentally giving the player Eternal Flower Floette!).
* Set: each form encountered is recorded individually and appears as a discrete entity in the list.<br>

**SHINIES** - if you encounter a Shiny, your conversion data stays shiny until you convert that Pokemon. I.e. if you encounter a Shiny Pikachu at 20% rate, when you reach 100% your data will still be shiny. After converting that 100% Pikachu, the record is wiped from your data and Pikachus converted will not be shiny again until you encounter another.<br>
### TROUBLESHOOTING
* If you do not see the notification in-battle, you likely have a conflict with another plugin that modifies the necessary sections of the battle code. Please see the contents of the file 06_optional_convert_battlecode for more.
* If you do not see the conversion menu option, you either have nothing to convert (working as intended) or your Pause Menu has been heavily modified to use different menu handlers. Please see the documentation for your menu plugin(s) in that instance.
* If you receive a crash that specifies $PokemonGlobal.convertarray.length (or similar) is nil, you have not initialised the plugin. Please run either ftInitTamer (or, if using Feral Terminal, ftGameStart).
### COMMANDS
`ftInitTamer` - initialises the Conversion data. Run once at the start of the game (or run the command from Feral Terminal if using that plugin also). Do not run after the player has begun research, as this will wipe all data.<br>
`ftFeralTamerConvertMenu_Call` - used as part of calling the Conversion Menu. See the Menu Handler in 01_Setup for the safe way to do this.<br>
`ftTamerConvertManualAdd(:mon,rate,form,shiny?)` - adds a specific combination of Pokemon and Form to the player's data; e.g. (:KIRLIA,200,0,true) will add a fully researched shiny Kirlia to the player's data, (:SHELLOS,80,1,false) will add a non-shiny, 80% researched East Sea Shellos.<br>
`ftTamerConvertManualClear(:mon,form)` - removes a specific combination of Pokemon and Form from the player's research.<br>
`ftTamerDebugClearConvertArray` - completely wipes the player's research. Don't use this unless absolutely necessary, it's meant for debug purposes only!<br>
`ftTamerDebugPrintConvertArray` - prints the player's data into a message box; use only for debug purposes.<br>
`ftDebugCheckPokemonLevels` - also for debugging; used to quickly check the expected levels after conversion.<br>
`ftDebugTamerRateMax` - one last debug feature, but only if you encounter a bug I haven't managed to iron out. In the rare event a Pokemon's conversion level somehow ends up greater than 200%, this will check the array and pull them back down to earth. 

## EVOLUTION MENU
<img alt="pkmnEvo" src="https://github.com/user-attachments/assets/0fe0762b-eaa3-42a1-badf-499f00eeddbb" />