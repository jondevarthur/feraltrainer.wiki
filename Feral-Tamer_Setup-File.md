This page goes in depth on the various options available in the Feral Tamer Setup File.
All settings are implemented in the module `FeralTamerConfig`. If creating any custom code to use alongside this plugin, call these with e.g. `FeralTamerConfig::CONVERT_STYLE`
## CONVERSION SETTINGS
### FUNCTION SETTINGS
**CONVERT STYLE** - `CONVERT_STYLE`<br>
There are three basic styles of conversion: <br>
&nbsp; &nbsp; 0 - Wild Only<br>
&nbsp; &nbsp; 1 - Trainer Only<br>
&nbsp; &nbsp; 2 - Wild and Trainer<br>
Each functions roughly as you'd expect - this is when you will gain research information. If set to 0 or 1, it will only be added to your data when in the appropriate type of battle. When set to 2, all battles will increase your research level for the opposing Pokemon present.<br>
**CONVERT - IN-GAME SWITCH TOGGLE** - `CONVERT_TOGGLE_GAMESWITCH`<br>
As you might imagine, this is an in-game switch that affects the function of the conversion/research system. When this switch is turned **on**, no research will be gained in battle. This is a **disabling** switch, not an enabling one.<br>
**CONVERT RATE - BASE RATE** - `CONVERTRATE_BASE`

**CONVERT RATE - MODIFIER VARIABLE** - `CONVERTRATE_MODIFIER_VARIABLE`

**CONVERT RATE MODIFIER FLAGS** - `CONVERTRATE_MODIFIER_FLAGS` and  **CONVERT RATE MODIFIER RATES** - `CONVERTRATE_MODIFIER_RATES`

**CONVERT RATE - SHINY INCREASE ** - `CONVERTRATE_MODIFIER_SHINY`

## EVOLUTION SETTINGS