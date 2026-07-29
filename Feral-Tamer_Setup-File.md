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

**DISPLAY LENGTH** - `RATESHOWTIME`<br>
This is how long the notification will remain on screen, when displayed. The higher the value, the longer it is.<br>

**POSITIONING** - `SHOWRATE_X` + `SHOWRATE_Y`<br>
These are the X and Y co-ordinates of the Rate Text. Pokemon Icon will be automatically calculated based on this. IMPORTANT NOTE: The animation will always appear as a push-in from the right-hand side, so the X value should only be adjusted if fine-tuning.

## MENU CUSTOMISATION SETTINGS<br>
These settings affect how the menu appears.<br>

**MESSAGES** - `CONVERSIONSCREEN_ERROR` + `CONVERSION_MESSAGE_PRE` + `CONVERSION_MESSAGE_POST`<br>
Affects the text displayed. `_ERROR` shows if (somehow) the menu is called while having no valid conversion data. `_PRE` and `_POST` show after conversion, in a similar message to "Your Eevee evolved into Vaporeon!". If your options are "A wild" and "appeared!" respectively, the message will read e.g. "A wild Vaporeon appeared!"; pre and post here refer to being pre- and post- the name. Please note that spaces are not assumed, so your messages should include a space at the beginning/end respectively if necessary.

**SOUNDS** - `CONVERSION_FIRST_ME` + `CONVERSION_ME`<br>
These are the ME files that play on successful conversion. You can designate a separate sound for when it is a Pokemon yet to be registered to the Pokedex (your `_FIRST` owned), otherwise just make them the same file if you don't want to use this feature.

**WINDOWSKINS** - `CONVERSIONSCREEN_WINDOW_CHOICES` + `_WINDOW_RATE` + `_WINDOW_HELP`<br>
Each of the three pieces of text (list of Pokemon, rate/level message and Pokeball help) can have a custom window skin. These are in the \Graphics\UI\pluginFeralTamer folder NOT the standard windowskins folder! Set to a blank image (e.g. the included "choice 0" file) to show the text directly on the menu background.

**BASE STAT WIDTH** - `CONVERSIONSCREEN_BASESTAT_MAX`<br>
This is the maximum base stat possible for a Pokemon; the simple Base Stats image will scale based on this number. By default, it is 250. Set this too low and e.g. Shuckle's defence will render way too far across!

**POKEBALLS** - `CONVERSIONSCREEN_BALL_STYLE` + `_BALL_DATA` + `_BALL_STYLE_HELP`<br>
As you are not catching these Pokemon, you can handle Pokeballs a number of ways. 4 styles are included, but savvy coders can always add more themselves! Styles are as follows:<br>
  * 0 - Will be whatever Pokeball is in the `_DATA` array, so if it's `["POKEBALL"]`, it will convert them into a Pokeball every time. This does not use Pokeballs from the player's bag. If `_HELP` is defined, this will be shown instead. `_HELP` value should be either `CONVERSIONSCREEN_BALL_STYLE_HELP = nil` or `"Your text here"`
  * 1 - Same as 0, but player must have at least 1 in their bag as they will be consumed to generate the Pokemon.
  * 2 - Use a Pokeball depending on conversion rate. Nothing is used from the player's bag. Data should be e.g. `[[100,"POKEBALL"],[125,"PREMIERBALL"],[150,"GREATBALL"],[175,"ULTRABALL"],[200,"MASTERBALL"]]`. `_HELP` will be shown when the Pokemon cannot be converted yet.
  * 3 - Select a Pokeball from the player's bag. Any Pokeball in the Pokeball tab may be used but conversion cannot occur until one is selected. `_DATA` is not used. `_HELP` is what will display when no Ball is selected. Players must press the AUX1 or ACTION buttons to open the Pokeball select menu; I personally recommend just identifying this in your `_HELP` message.
<br><br>Note that no ball-consuming version of 2 is used; this is to prevent accidentally locking players out of being able to convert Pokemon at all. 

**HELP** - `CONVERT_SHOWHELPMESSAGE` <br>
A simple array in the format [boolean,#]. If boolean = true, pressing the SPECIAL key will activate the associated Common Event Id #. Use this to call a message with your help text (etc) - I am using this method to make it as easy as possible by using the standard essentials editor text markup rather than setting this in a lengthy text box that needs editing via code.

**LEVEL HANDLING** - `RATE_STYLE` + `RATE_MODIFIER_DATA` + `LEVEL_LOWESTPOSSIBLE` <br>
When converting a Pokemon, it needs a level after conversion. You can choose Styles of handling this:
* 0 - At 100%, a level based on the balanced level of your party will be chosen. At 200%, the highest level of your party will be used.
* 1 - Defines a series of modifiers in `RATE_MODIFIER_DATA`, in the bracket [100%,120%,140%,160%,180%,200%]. The conversion level will be balanced party level, plus the modifier (e.g. 20 + -7 = 13, 20 + 1 = 21). 200% modifier is not used, and the highest party level will instead be used. When using negative modifiers, level cannot be lower than `LEVEL_LOWESTPOSSIBLE`.
* 2 - Same as 1, but 200% uses the final modifier in the array instead of highest party level. This is my personal recommended mode.

**LEVEL MESSAGE** - `LEVELDISPLAY_UNABLE` + `_ABLE_PRE` + `_ABLE_POST` <br>
The expected conversion level is rendered as text beneath the Rate bar. `_UNABLE` displays beneath 100% conversion rate, otherwise it will display as `_PRE` + Level + `_POST`.

**FORM HANDLING** - `IGNOREFORMS` + `RANDOMFORMS` + `RANDOMFORMS_RANGE` <br>
Any Pokemon listed in the `IGNOREFORMS` array (e.g. `[:CASTFORM,:PIKACHU]` ) will be treated as Form 0 under all circumstances. This is intended for e.g. Castform, Arceus and Deoxys, or more specifically those 'mons whose forms are not an inherent part of their identity and should be handled as one discrete 'mon.<br><br>
Any Pokemon listed in the `RANDOMFORMS` array (e.g. `[:UNOWN,:SHELLOS]` ) will have a random form chosen when they are converted. To make this work, a second array is present (`RANDOMFORMS_RANGE`) which lines up 1:1 with the `RANDOMFORMS` array - i.e. the first named form will be the first number in the range. To explain, `[:UNOWN,:SHELLOS,:GASTRODON,:BURMY]` and `[27,1,1,2]` means up to form 27 for Unown and up to form 2 for Burmy. Remember that the default 'mon in Pokemon.txt is form 0; the numbers here are as listed in Pokemon_Forms.txt. Range denotes the maximum form ID - so listing 4 for Floette but form 5 is Eternal Flower means you will never convert Eternal Flower Floette.

**HELD ITEMS ON CONVERSION** - `HELDITEMS` + `HELDITEMCHANCE` + `HELDITEMRARITY` <br>
Manually adjusts the held item chance so that you can farm them better since you can't just outright catch 20 Caterpies in a row.
* If `HELDITEMS` is true, Conversion will have a chance of holding an item.
* `HELDITEMCHANCE` is the chance out of 100% per rate of conversion - [100%, 125%, 150%, 175%, 200%], e.g. the second index of HELDITEMCHANCE will be used when the conversion rate is between 125 and 149%. Chance is out of 100 (e.g. 50 = 50%).
* `HELDITEMRARITY` - Rate of encountering rare and uncommon held items (respectively), out of 100. Rarity check is a d100 roll based on these markers, so if the array is [10,35] then 1-10 will return a rare item, 11-35 will return an uncommon item and 36-100 will return the common item. Rarity will descend - so if you get the rare chance, but they have no rare item defined, the uncommon will be checked (and so on). This does not work in reverse (i.e. rolling common does not give uncommon if common is not defined).

# EVOLUTION SETTINGS