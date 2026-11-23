Feral Camera is a simple series of folders used by multiple plugins, located at `\Graphics\UI\pluginFeralCamera\`. This file structure is used by plugins for both v21.1 and v22.

## BASIC SETUP
Subfolders are added for each plugin - these folders are **only** checked if the relevant setting is turned on in that plugin's setup file. Current subfolders are:
* `\feraltamer_conversion\`
* `\feraltamer_evolution\`
* `\FeralTank\`
* `\tripletriadmenuplus\`
* `\UI_LoadPlus\`
* `\TransferPlus\`

If the subfolder setting is not turned on, the top-level `\pluginFeralCamera\` folder will be used instead.

## WHAT FILES TO USE
Feral Camera uses files named in four formats, by the following priority. It will check for each in turn against the Pokemon's Species, Form and Type and return the first one found (if any). 
* `camera_SPECIES_FORMID` - e.g. `camera_PIKACHU_1`. 
* `camera_SPECIES`- e.g. `camera_PIKACHU`. 
* `camera_TYPE`- e.g. `camera_ELECTRIC`. 
* `camera` - this is the default, fallback image used. This must be present, and will be used if no other image is available. 

Specific plugins also use their own files - Feral Tamer, for example, uses `camera_shiny`, `camera_ready` and `camera_max` for specific functions. These must be located in the correct folder as per the setting in the setup file. Details on what these files are will be noted in that Plugin's documentation.

Demonstration files can be found [here](https://github.com/jondevarthur/feraltrainer/releases/tag/FeralCamera).