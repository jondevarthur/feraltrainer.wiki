This page goes in depth on the various options available in the Feral Tamer Setup File.
All settings are implemented in the module `FeralTamerConfig`. If creating any custom code to use alongside this plugin, call these with e.g. `FeralTamerConfig::CONVERT_STYLE`
# CONVERSION SETTINGS
## FUNCTION SETTINGS<br>
These are settings related to the basic function of research. Please note the following calculation for the rate of research, as explained below:<br>
`(Base Rate * Shiny Multiplier) + Variable Value + Flag Rate`<br> <br>
**CONVERT STYLE** - `CONVERT_STYLE`<br>
There are three basic styles of conversion: <br>
&nbsp; &nbsp; 0 - Wild Only<br>
&nbsp; &nbsp; 1 - Trainer Only<br>
&nbsp; &nbsp; 2 - Wild and Trainer<br>
Each functions roughly as you'd expect - this is when you will gain research information. If set to 0 or 1, it will only be added to your data when in the appropriate type of battle. When set to 2, all battles will increase your research level for the opposing Pokemon present.<br>

**CONVERT - IN-GAME SWITCH TOGGLE** - `CONVERT_TOGGLE_GAMESWITCH`<br>
As you might imagine, this is an in-game switch that affects the function of the conversion/research system. When this switch is turned **on**, no research will be gained in battle. This is a **disabling** switch, not an enabling one.<br>

**CONVERT RATE - BASE RATE** - `CONVERTRATE_BASE`<br>
This is the base rate of learning - by default, with no other modifiers, when entering battle against a Pokemon, your research level for that Pokemon will raise by this amount.<br>

**CONVERT RATE - MODIFIER VARIABLE** - `CONVERTRATE_MODIFIER_VARIABLE`<br>
This is an array that contains two values: `[state,id]`<br>
* If state is `true`, then the game variable #`id` will be checked each time standard research occurs in battle. The value of this game variable will then be added to the base rate - basically, if you want, you can modify the research rate at any time. You can therefore use this to e.g. make Legendaries instantly be max conversion rates. If state is `false`, this check will not occur. This setting cannot be changed in game; state is only used here to avoid the placeholder id causing havoc if you don't set it to a safe value.<br>

This value is added to the Base Rate as a simple calculation, so negatives can also be used - `CONVERTRATE_BASE` + game variable data, so 20 + 10 = 30, and 20 + -10 = 10.<br>

**CONVERT RATE MODIFIER FLAGS** - `CONVERTRATE_MODIFIER_FLAGS` and  **CONVERT RATE MODIFIER RATES** - `CONVERTRATE_MODIFIER_RATES`<br>
These are two paired arrays - each index of `_FLAGS` corresponds to the same index in `_RATES`, i.e. [1,2,3,4] = [a,b,c,d].<br>
`_FLAGS` is a series of strings that can be added as Flags to any Pokemon in the Pokemon.txt PBS. E.g. `Flags = Rookie,Legendary,InheritFormFromMother`. When you give a Pokemon a specific flag from the `_FLAGS` list, any time that Pokemon is encountered in Battle, the base rate will be modified by the matching amount (i.e. +10, -20 etc).<br>

**CONVERT RATE - SHINY INCREASE** - `CONVERTRATE_MODIFIER_SHINY`<br>
A simple array in the format `[state,multiplier]` - if state is true, then the base rate (pre-modifiers) will be multiplied by the multiplier value when a Shiny Pokemon is encountered. E.g. Base Rate 20 * Multiplier 2 = 40 when shiny.<br><br>

## BATTLE VISUAL SETTINGS<br>
These settings relate to the in-battle notification that research has occurred.<br>

**SOUND EFFECT** - `CONVERSION_BATTLE_SE_0` + `CONVERSION_BATTLE_SE_100` + `CONVERSION_BATTLE_SE_200`<br>
These are sound effect files that play when the notification appears. Each number is the threshold at which it plays - 200 at the highest level, then 100 at 100-199, and then 0 when below 100. Set these to the same value if you do not care about this feature - but a value *must* be set.<br>

**DDISPLAY LENGTH** - `RATESHOWTIME`<br>
This is how long the notification will remain on screen, when displayed. The higher the value, the longer it is.<br>

**POSITIONING** - `SHOWRATE_X` + `SHOWRATE_Y`<br>
These are the X and Y co-ordinates of the Rate Text. Pokemon Icon will be automatically calculated based on this. IMPORTANT NOTE: The animation will always appear as a push-in from the right-hand side, so the X value should only be adjusted if fine-tuning.

# EVOLUTION SETTINGS