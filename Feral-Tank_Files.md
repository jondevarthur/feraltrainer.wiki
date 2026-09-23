This page goes over the various files installed and used by Feral Tank by default. This section is organised by the structure of the \Folders\. Looking for the download? [Click here!](https://github.com/jondevarthur/feraltrainer/releases/tag/FeralTank)

## \Graphics\Items\
### Optional Files:
All item icons added here are strictly for the default, example items and are optional. 
## \Graphics\UI\pluginFeralTank\
### Required Files:
Please note, all graphics here are compatible with Feral Camera.
* `icon_auto` and `icon_auto_off` - Used for the Auto-Equip function.
* `icon_body`, `icon_feet`, `icon_head`, `icon_held`, `icon_shield`, `icon_sword` - Category icons for the Menu. Only `icon_held` is hardcoded, otherwise these are named in the `01_Setup` file when setting your slot definitions. 
* `menupane` - the menu graphic itself. 
  * `menupane_2 line description version - for reference only` - an unused `menupane` variant for testing message window-style descriptions.
* `selectbox`, `selectbox_locked`, `selectbox_select`, `selectbox_select_lock` - these are the boxes used for your equip slots.
* `selection` - cursor for Pokemon selection at the top of the page.
## \Graphics\UI\pluginFeralCamera\(FeralTank\)
Please note that which folder to use is defined by the relevant setting in `01_Setup`. All graphics in this folder should be a version of the files in `\Graphics\UI\pluginFeralTank\` with the appropriate Feral Camera extensions - see the [Feral Camera Documentation](https://github.com/jondevarthur/feraltrainer/wiki/Feral-Camera-%E2%80%90-Setup) for more information.

## \PBS\
### Optional Files:
Comes with `items_feraltankdemo`, which contains some example items that show how to implement item flags. This is a valid item file that _will_ safely compile if placed in the `\PBS\` folder.

##\Plugins\[FT07]FeralTank\
* meta.txt - mandatory part of PE Plugin structure.
* 00_readme - basic readme file for quick reference
* 01_setup - contains all essential setup code. While no changes are required for other files, this one will require some amount of tweaking to meet your needs. A [detailed description of this file is provided](https://github.com/jondevarthur/feraltrainer/wiki/Feral-Tank-%E2%80%90-Documentation#setup).
* 01a_setup_equipment - contains the definitions of the effects of your equipment; this must be updated to make your equipment do anything. A [detailed description of this file is provided](https://github.com/jondevarthur/feraltrainer/wiki/Feral-Tank-%E2%80%90-Documentation#equipment-setup).
* 02_main - contains the overwritten code for recalculating Pokemon stats. This is the code most likely to be incompatible with other plugins.
* 03_menu - contains the code for the Equipment menu.