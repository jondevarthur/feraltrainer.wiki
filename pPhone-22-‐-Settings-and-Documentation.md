<img width="1028" height="416" alt="pPhone 2 0" src="https://github.com/user-attachments/assets/1a86f184-c9ff-45ca-80c4-f1ac9c688a2d" />

### HOW IT WORKS:
- A layered image (wallpaper, overlay, pause menu), placing a copy of the standard pause menu (now with icons) on top of a phone display.
  - These layered images can display themes and wallpapers of the players' choosing.
- Left and Right can (optionally) scroll wallpapers and themes respectively. Themes cover all overlay graphics.
- Action button increases the size of the notification window from two lines to three.
- Special Button (if available, such as via [wrigty12's plugin](https://eeveeexpo.com/resources/2050/))
- Support in the notification window for custom messages, safari zone and bug contest information, weather notifications and more! Designed so advanced users can easily hook in their own!
- Support for flavour text for your weather, including temperatures! Temperatures refresh only when first opening the pause menu after entering a new map.
- Tablet and Phone modes supported by default. You can optionally let the player swap as they wish! These are just hardcoded 'preset' values for object placement. 
  - Modular override system for object placement to adjust phone and tablet mode as you wish, within certain limitations.
  - At this time, themes and wallpapers are shared between phone and tablet modes - so theme 1 on the phone is theme 1 on the tablet, and vice versa.

### INSTALLATION:
Copy the relevant files to your v22 folder, merging the Plugins and Graphics folders. Nothing should overwrite.
Adjust the settings in the script file.

### INCLUDED FILES:

- `Plugins`
  - `Script files`
    - `Settings` contains the basic settings required to modify it to your own preferences. 
    - `Handlers` includes the menu handlers added for the options menu. 
    - `definitions_weather` is the code for handling the weather icon/text.
    - `definitions_notifications` is the code for handling notification hooks.
- `Graphics`
  - `Icons`
    - `icon_x` - default images for menu icons. These are named for the :symbol of as it appears in the pause menu menu handlers, e.g. icon_quit_game for quit game.
    - `pPhone_Theme_x` - folders for themes. If present, you can override the icons. If any icon is not present here, the default will be used.
  - `UI`
    - `pluginPPhone`
      - All default files.
      - `wp_x` - these are the wallpapers available to the player. You must give them a name in the settings file for them to show up in-game.
      - `pweather_x` - weather icons; these are defined in the settings file.
      - `theme_x` - theme folders. If you place a copy of any default file in there (excluding wallpapers), it will be used when using that theme. If you don't, it will use the default.

### GENERAL SETTINGS:
- `FONT_COLORS` - This is for all text except the notification box. Format is [base color],[shadow] in [r,g,b] style.
- `SOUNDS` - modifiable values for the sounds the menu uses
- `THEME_NAMES` - A list of names for your various themes. You can only select themes you give a name. 
- `WALLPAPERS` - A list of names for your various wallpapers. You can only select wallpapers you give a name.
- `L_R_BEHAVIOUR` - modifies what the left-and-right keys do (when usable, i.e. when only dealing with one column). Modes are:
  - 0	- None. Nothing will happen. 
  - 1	- Style. Wallpaper and Theme will scroll with left and right (respectively).
  - 2	- Notifications. Left and Right will scroll through notifications when multiple are available.
  - 3	- Hybrid. Style mode when the notification window is small; notifications mode when the notification window is large.
- `ACTION_BEHAVIOUR` - modifies what the action key does. Modes are:
  - 0	- None. Nothing will happen. 
  - 1	- Toggle Phone Mode / Tablet Mode.
  - 2	- Notification size. Changes the size of the notification box.
  - 3	- Notification scroll. Changes the message displayed on the notification box.
- `SPECIAL_BEHAVIOUR` - modifies what the special key does, if defined and available for the player to use. Modes are:
  - 0	- None. Nothing will happen. 
  - 1	- Toggle Phone Mode / Tablet Mode.
  - 2	- Notification size. Changes the size of the notification box.
  - 3	- Notification scroll. Changes the message displayed on the notification box.
- `SHOW_WEATHER` - If true, will display the weather as a notification if you have no higher priority weather.
- `NO_NOTIFICATIONS` - Default text to display when you have no notifications.
- `EGG_NOTIFICATIONS` - If true, will show a notification when you have an egg that's close to hatching (128 steps).
- `NOTIFICATIONS_BOX` - determines whether the notification box starts small (0) or large (1).
- `COMMON_EVENT` - Format [state,id,id]. If true, will call the first common event before opening the menu and will call the second after closing it - allowing you to manually handle things like notifications if you wish. Set to false to disregard this.
- `OVERRIDE_MAPNAME` - Format is "New Name",[Array, of, map, ids]. If your current map id is in the array, the New Name will be used instead of the map metadata id - this way, you can have pewter_gym as the internal name, "Pewter City Gym" as the map name that appears on entering/saving via map metadata and just "Pewter City" on the phone screen. If you don't use this, it will show the map metadata name. You can obviously only put a map in once - if you put it in multiple times, it will use the last one it finds.
- `DEFAULT_TABLET` - if true, opening the menu will default to tablet mode. If false, will be phone mode as standard.
- `TEMPERATURE_DEFAULT` - default temperature format, either 0 (celsius) or 1 (farenheit). Players can choose in the options menu.

### PHONE MODE SETTINGS:
- `COLUMNS_PHONE` - how many columns to show in the command menu when in phone mode. Only icons will be displayed when 2 or more columns are displayed, for spacing purposes. You cannot use Left and Right when in 2+ column mode.
- `ROW_HEIGHT_PHONE` - spacing between the rows in Phone Mode. Use to adjust, but be aware that without changing the dimensions it may experience issues. 
- `SHOW_LOCATION_WINDOW_PHONE`  - Whether or not to show the Location Window as per the standard v22 pause menu. Modes are:
  - 0	-	Hide. Window will not be shown.
  - 1	-	Shows the location window. The Map Name will be the Map Metadata.
  - 2 	-	Shows the location window. Will use the override name if present.
- `WEATHER_BAR_PHONE` - adjusts the appearance of the weather and map name bar at the bottom. Modes are:
  - 0 - 	Hide completely. Neither the weather icon nor the map name will display.
  - 1 - 	Standard. Shows the weather icon and the map name as normal.
  - 2 -	Icon only. Shows the weather icon only. Map name is hidden.
  - 3 -	Icon only (Adjusted). Shows the weather icon only. The icon is moved to the top-bar alongside the time.
  - 4 -	Standard (Adjusted). Shows the weather and location name. The weather is moved to the top-bar alongside the time, the location remains at the bottom.
- `SHOW_TEMP_PHONE` - if true, temperature will be displayed alongside the phone icon.
- `CYCLE_CURRENCY_PHONE` - a time interval in seconds after which the shown currency will cycle between pokedollars, coins and BP. If set to 0, will only ever show pokedollars. Does not show coins or BP if the player has none, as appropriate.  

### TABLET MODE SETTINGS:
- `COLUMNS_TABLET` - how many columns to show in the command menu when in tablet mode. Only icons will be displayed when 4 or more columns are displayed, for spacing purposes. You cannot use Left and Right when in 2+ column mode.
- `ROW_HEIGHT_TABLET` - spacing between the rows in Phone Mode. Use to adjust, but be aware that without changing the dimensions it may experience issues. 
- `SHOW_LOCATION_WINDOW_TABLET`  - Whether or not to show the Location Window as per the standard v22 pause menu. It will display in the notification area by default. Modes are:
  - 0	-	Hide. Window will not be shown.
  - 1	-	Shows the location window. The Map Name will be the Map Metadata.
  - 2 	-	Shows the location window. Will use the override name if present.
- `WEATHER_BAR_TABLET` - adjusts the appearance of the weather and map name bar at the bottom. Modes are:
  - 0 - 	Hide completely. Neither the weather icon nor the map name will display.
  - 1 - 	Standard. Shows the weather icon and the map name as normal.
  - 2 -	Icon only. Shows the weather icon only. Map name is hidden.
  - 3 -	Icon only (Adjusted). Shows the weather icon only. The icon is moved to the top-bar alongside the time.
  - 4 -	Standard (Adjusted). Shows the weather and location name. The weather is moved to the top-bar alongside the time, the location remains at the bottom.
- `SHOW_TEMP_TABLET` - if true, temperature will be displayed alongside the phone icon.
- `CYCLE_CURRENCY_TABLET` - a time interval in seconds after which the shown currency will cycle between pokedollars, coins and BP. If set to 0, will only ever show pokedollars. Does not show coins or BP if the player has none, as appropriate. If set to -1, it will show all three values, excluding any the player does not own yet.

### OFFSETS:  
Any values placed in here will be placed instead at the given X and Y value, overriding any default settings including those above. The format is arrays of the kind ["element",x position,y position]. Remember that every array must be separated by commas, e.g. ["e",x,y],["f",x,y],["g",x,y] etc. Valid elements are:
- `"overlay"` - items displayed above the wallpaper, like the phone edge. this is the file 'overlay' - make sure to set this also if you move the wallpaper.
- `"wallpaper"` - wallpaper display location - make sure to set this also if you move the overlay.
- `"notif_box"` - notification box position. affects both large and small versions
- `"notif_text"` - notification text position. affects both large and small versions
- `"notif_dims"` - special command, x will adjust instead the width of the notification text area and y will adjust instead the height. large version will be affected by menu_notif_offset
- `"time_display", "currency_display", "map_name_display", "party_display", "notification_icon_display"`
- `"weather_icon"` - position of the weather icon (and temperature if enabled)
- `"menu_options"` - top-left corner of the actual menu commands.
- `"menu_options_dimensions"` - special command, x will adjust instead the width of the menu commands area and y will adjust instead the height.
- `"menu_notif_offset"` - special command, this is the x,y offset of command menu when the notification box is larger. the box will also shrink in height by the y amount. This is only an *offset*, so the position will be the menu_options position + this amount.
- `"location_window" - position of the standard pause menu location window, if in use.

<img width="1028" height="832" alt="pPhone" src="https://github.com/user-attachments/assets/cce4c8f2-a5e7-4d4d-8a04-aafea780ce4d" />

### COMMANDS:
- `setPhoneNotification("key","value")` - sets "value" as a notification to display on the phone. Will display until cleared. Key is any unique string - so if you pass the same key twice, it will be updated rather than added twice, i.e. you only need to define "quest" not "quest1.1","quest1.2" etc.
- `removePhoneNotification(key)` - removes based on the key.
- `clearPhoneNotification`
- `$PokemonGlobal.pphonetheme = integer` - this will force the phone's theme to the number you select.
- `$PokemonGlobal.pphonewallpaper = integer` - this will force the phone's wallpaper to the number you select.
- `overrideTemperature(value)` - will forcibly set the temperature to the given value until you change it again or reset it.
- `normalTemperature` - clears any temperature overrides and recalculates the temperature.
- `$PokemonGlobal.pphoneweather` - a variable that, when either the phone has been opened at least once or pPhoneTemperature has been run, will contain the array [temperature, map id]. Temperature will be the last calculated temperature, and map id will be the last map where it was calculated. 