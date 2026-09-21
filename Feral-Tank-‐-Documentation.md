Feral Tank introduces simple new properties to the behind-the-scenes definitions of Pokemon to allow storage of 'equipment'. To make life simple, it also lets you handle Held Items!
## POTENTIAL FUTURE UPDATES
All items listed are pending the practicalities of implementation and are noted purely for reference.
* Trainer equipment support (this would change too much and increase the incompatibility of plugins dramatically, from my current perspective).
* Items.txt PBS effect and short description support (this would change too much and increase the incompatibility of plugins dramatically, from my current perspective).
* Default Essentials Item_Effect and Move integration (this affects a *lot* and would have big, echoing effects to other plugins - it's unlikely).

## INSTALLATION
* Add the Plugin to your Essentials install in the traditional method, merging the relevant folders. The Plugin consists of three Folders, \Graphics, \Plugins and \PBS. \Graphics and \Plugins are required, \PBS is optional.
  * \PBS consists of one file:
    * Items_feraltankdemo.txt, which contains the definitions of the 'default' items as examples. This is a valid Pokemon Essentials v21.1 items file and will be compiled if present.
  * \Graphics contains the various UI elements necessary.
    * \Items\ features the optional item icons used for the 'default', example items.
    * \UI\pluginFeralTank\ features the default menu elements for the Equipment screen.
    * \Graphics\UI\pluginFeralCamera\ will install the folders necessary for unique menus. Please see [the FeralCamera documentation](https://github.com/jondevarthur/feraltrainer/wiki/Feral-Camera-%E2%80%90-Setup) for more.
  * \Plugins\ [FT07]Feral Tank\ features the plugin files. Of note while installing:
    * 00_readme is the readme file - it includes a local list of valid functions and flags. Content is similar to the [Online Readme](https://github.com/jondevarthur/feraltrainer/wiki/Feral-Tank-%E2%80%90-Readme).
    * 01_setup is teh setup file. It will work fine from a full, 'default' installation as all references to items etc are present in the installation file.
    * 02_main contains the majority of the potentially 'incompatible' code that overwrites how stats are calculated.
    * 03_menu is the code for the equipment menu; at the top of this file are also a handful of menu and event handlers that may be in conflict with other plugins.
* No code is necessary to run at the start of your game - all menus etc feature in-built redundancies should elements not be missing. It should work out of the box, but your own settings and items will be needed to make it your own.

## SETUP
Setting up your equipment system is easy. The majority of work will be in defining items, icons etc. Before beginning work on this, however, you should handle the setup file side of things. This is 01_setup in the \plugins\[FT07]Feral Tank\ folder. 
### Equipment Settings:
* `EQUIP_SLOTS` - an array of arrays that defines your valid equipment slots. The format is ["itemflag","menu icon filename",game switch id] - e.g. ["eqrighthand","icon_sword",69].
  * `"itemflag"` is any valid string that can be placed against e.g. `Flags = itemflag` in the Items.txt PBS file. You do not need to predefine these somewhere else, as long as a word here matches a word in the PBS file's flags, it'll be valid. The item flag for held items is `"helditem"`.
  * `"menu icon filename"` is a valid image in `\pluginFeralTank\`. Variants can also be present in the Feral Camera folders. The menu_icon for Held Items is `"icon_held"` - this is hardcoded and not defined here.
  * `Game Switch ID` is the id of an in-game switch - if set to `0`, it won't be used. When an actual Switch ID value is given, that slot will only be usable when that switch is turned on. Items can still be equipped to that slot behind the scenes, the player just can't add or remove anything themselves. No switch toggle is offered for Held Items. 
    * Note that default spacing allows for 6 slots, including the Held Item if enabled. You can fit more with narrower slots, but Icon display will be affected. Current spacing is to accomodate the 48px item icons of default essentials - if your item icons are smaller, you may well fit more rows neatly!
* `INCLUDE_HELDITEMS` - if true, your final slot will be the Pokemon's Held Item.

### Design Settings:
* `COLLAPSE_UNUSABLE` - if true, locked / unusable slots will not be visible to the player. Items may still be placed in these by game code, even when not visible.
* `CAMERA_USESUBFOLDER` - if true, 'camera' images will be located in \Graphics\UI\pluginsFeralCamera\FeralTank\. if false, they will be located in the top-level \pluginsFeralCamera\ folder.
* `EQUIPMENTSLOTS_X`, `EQUIPMENTSLOTS_ICON_X`, `EQUIPMENTSLOTS_MENUICON_WIDTH`, `EQUIPMENTSLOTS_Y`, `EQUIPMENTSLOTS_HEIGHT`, `EQUIPMENTSLOTS_TEXT_X`, `EQUIPMENTSLOTS_TEXT_Y`, `TEXT_COLOR`, `TEXT_SHADOW` - adjusts the visual design of the equipment slots.
  * `EQUIPMENTSLOTS_ICON_X` sets where the equipped item's icon displays on the X axis; the Y value is set relative to the box itself.
  * `EQUIPMENTSLOTS_MENUICON_WIDTH` - the Category icon that renders will be rendered at `EQUIPMENTSLOTS_X` minus this value.
  * `EQUIPMENTSLOTS_HEIGHT` - this is the vertical spacing of the boxes.
  * `TEXT_COLOR` and `_SHADOW` are R,G,B colors.
* `NAME_X`, `NAME_Y`, `NAME_TEXT_COLOR`, `NAME_TEXT_SHADOW` - adjusts the appearance of the Pokemon's name section.
* `STATS_X`, `STATS_Y`, `STATS_SPACING`, `STATS_COLUMN_SPACING`, `STATS_TEXT_COLOR`, `STATS_TEXT_SHADOW`, `STATS_ORDER` - adjusts the visual appearance of the stat box.
  * `STATS_SPACING` is the vertical spacing between lines. `STATS_COLUMN_SPACING` is the horizontal spacing between columns. 
  * `ORDER` is the order in which stats will be drawn, 2 per column in this order (i.e. 1,2,new line,3,4). Valid values are `"hp", "speed", "attack", "defense", "spattack", "spdefense"`.
`DESCRIPTION_EMPTYTEXT` - Text to display when no valid item description is available (i.e. the item slot is empty).

### Function Settings:
* `BUTTONS` - Allows you to change the mapping of the non confirm/cancel buttons in the format `[Unequip, AutoEquip Toggle, Help, Unequip All]`. Valid buttons are `"SPECIAL", "ACTION", "AUX1", "AUX2", "JUMPUP", "JUMPDOWN"`. Use, Back and the Arrows are reserved for their usual functions.
* `HELP_COMMONEVENT` - An array of the format [state, Common Event Id]. If state is true, you will run the common event of the given id when pushing the "help" button. Use this to call a message with your help text (etc) - I am using this method to make it as easy as possible by using the standard essentials editor text markup rather than setting this in a text box.

### Banned Slot Settings:
* `BAN_SLOTS` - an array of arrays in where the sub-arrays are in the format `[:SPECIES,form_id]`. With these combinations, you can block certain Pokemon from using specific slots entirely (e.g. since Rotom does not have legs, it shouldn't have leg armor). It is an array of arrays in the same order as the `EQUIP_SLOTS` array. If `form_id` is -1, any form will be counted. For example, `[ [ [:TYNAMO,-1],[:ROTOM,1]],[:KYUREM,1],[:MAGIKARP,-1],[:GYARADOS,-1] ] ]` would mean Tynamo (any form) and Rotom (form 1) will not be able to use the first slot, and Kyurem (form 1), Magikarp (any form) and Gyarados (any form) cannot use the second slot.
* `HOLDITEM_ADDITIONALBANS` - an array of item flags that are banned from being used as held items. It is recommended you put the item flags from your equip slots here. This will be overridden by the presence of a valid helditem_flag and should be used to eliminate anything not in the default ban list (HM/TM, Key Items) and/or that belongs only in other slots.

### Auto-Equip Settings:
* `ENABLE_AUTOEQUIP` - if true, every Pokemon will always be able to use Auto-Equip as long as they have a valid held item.
* `TOGGLESWITCH_AUTOEQUIP` - Auto-Equip can only be used when this switch is turned on. Set to 0 to not use, otherwise set to a Game Switch ID. 
* `RIBBON_AUTOEQUIP` - As a final option, you can toggle Auto-Equip availability per Pokemon via ribbons. Set to `RIBBON_AUTOEQUIP = nil` if you don't want to use.

### Other Settings:
* `ALLOW_PARTYMENU_HELDITEMS` - if false, disables the Party Menu held items management option. If true, operates as normal. Adjustments have been made to the Party Menu item functions to accommodate; these updated handlers are in the `03_menu` file. Using the Party Menu Give/Take item functions will automatically disable Auto-Equip (to avoid bugs); it is recommended you give your players a single point of contact.

## Equipment Setup