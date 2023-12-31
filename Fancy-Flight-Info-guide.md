Fancy Flight Info (FFI)
===
[Workshop link](https://steamcommunity.com/sharedfiles/filedetails/?id=907619446)
Create your own LCDs showing data about your ship on any display!

* 27 data points tracked and updated live. (5 new!)
* 6 powerful ways to show them. (2 new!)
* Can trigger (toolbar) actions based on the data.
* Fully customizable (with no programming).
* Compatible with other scripts sharing the same cockpit.
* Descriptive error messages if you get the config wrong.

Setup
===
Install the script on a programmable block. (Works on rotor connected blocks as well).

**Now for your first LCD configuration.**
If you have used this script before, sorry, everything has changed.. But it's better now, no longer a whole bunch of mystery numbers in a confusing line.

1. Enter "Custom Data" of the block who's screen you want to use. Could be an LCD or any cockpit type.
2. Add the FFI header and what screen to use like this:  
	```
	[FFI]
	screen = 1
	```
	This is how you begin a screen configuration. You can have more than one for blocks with more than one screen. *(Note: The text within the brackets needs to be unique if other scripts are accessing this block, just add the screen number or something: `[FFI 1]`)*
	See **The FFI header** for background color and image options.
3. Add Widgets. A Widget is a thing that shows data.  Any widget defined after a FFI header will belong to that screen. The name needs to start with FFI and be within brackets, e.g: `[FFI Widget]`.
	*(Note: The text within the brackets needs to be unique if other scripts are accessing this block, `[FFI descriptive name]` maybe?)*
	The first value defined must be **type** , followed by **data** if needed, then the rest is free form.
	Here's an example showing speed as text:
	```
	[FFI_Speed]
	type = value
	data = speed
	position = 0, 0
	size = 2 
	color = 173, 255, 47
	decimals = 0
	```
	**Type** specifies how to show **data**, in this case, showing the ship's speed as a number/text, the simplest type of display.
	 Read about the other options further down.
4. Send the `update` command. For performance reasons, this script isn't continuously scanning the grid for changes to blocks or configs. If you've made a change that affects the script (changed a config, added a monitored block), you need to tell it to update. Do that by sending the argument `update` to script either via the argument field in the programmable block, or via a toolbar/button.
	And that's it, your LCD should have updated.

Which screen is which?
===
Hard to know. There are probably diagrams but FFI has a bult in way to do it.
If you add the header but no Widgets, the screen number will be displayed.
Add one for each to see all.
E.g.
```
[FFI 1]
screen = 1

[FFI 2]
screen = 2

[FFI 3]
screen = 3
```
In FFI the first screen is nr 1. 

The FFI header
===
Adding this to CustomData of a block tells the script that you want to display stuff on one of that block's screens.
You can use this header more than once for multi-screen blocks like the cockpit, but only once per screen index. (Can't have two headers pointing to screen 2 for example).
It looks like this:
```cs
[FFI]
```
No option is required.
Available options are:

Option | Value | Default | Description
---|---|---|---
screen | number | 1 | Which screen to use.
background | color | none | You can use this, or set the values using the normal sliders. Supports RGB and Hex. (A single RGB value is read as gray scale. Both 6- and 3-letter hex is supported).
background | sprite | none | Use one of the built in sprites. Use ? as value to get an error message listing all available sprites.
color | color | white | Color of the background sprite, if defined. Supports RGB and Hex, including using alpha values. (A single RGB value is read as gray scale. 3-letter hex is supported).

Example:
```cs
[FFI]
screen = 2
background = 0, 88, 15
background = Grid
color = 255, 255, 255
```
Note that the color value in the example is unnecessary as 255, 255, 255 = white, which is the default.

Widgets
===
Widgets defines a data point you want to show on the currently selected screen (selected with the FFI header). Data headers needs to start with FFI to be read by the script, and needs to consists of something more, than just FFI.
For example: 
```cs
[FFI Widget]
```
Next, type needs to be specified. E.g:
```cs
[FFI Widget]
type = value
```
You can see what options each type supports in the Widget types sections.

Widget options
===
Option | Value | Default | Description
---|---|---|---
type | type | none | How to show the data. Check this guide or use ? as value to get an error message detailing available types.
data | data name| none | What data to show. Data name for one of the built in data points. Check this guide or use ? as value to get an error message detailing available data names.
position | x, y | 0, 0 | Where to put the data. 0, 0 is in the center of the screen. Supports pixels (default) but also percentages. 10% means 10 percent of the smallest screen dimension, which usually is the height. 10w means 10 percent of the screen width, and 10w means 10 percent of the screen height.
color | color | white | Color of the data. Supports RGB and Hex, including using alpha values. (A single RGB value is read as gray scale. 3-letter hex is supported).
size | font size or x, y | 1 and 0, 0 | Font size for text-based Widgets and x, y for the rest. Giving a sprite-based Widget only one number will make both x and y that value. Supports the same number types as *size* (pixels, %, w, and h).
decimals | number or format | 0.## | Only for value type. By default 12.3 becomes 12.3. When setting decimals to 3 it becomes 12.300. Negative values acts on the whole numbers instead: -3 becomes 012. A custom format consist of 0 (zero-placeholder) and # (digit-placeholder). Best explained by example. (0.## -> 12.3). (0.000 -> 12.300). (000 -> 012). (000.000 -> 012.300). Note that it can only cut decimals. Format 00 on value 999 will not result in 99.
unit | unit or unit, show | default | Only for value and partially action type. How to show the value and if to show the unit. Available recalculations are: default, auto, %, k, M, G, T. "show, default" shows value as is, e.g. 1000W. Auto would convert that to 1kW. The remaining letters forces that unit, e.g. 0.001MW. Omitting "show" will still change the value but won't show the unit.
max | number | 0 | The highest the selected value can reach. This or min required for bar type. Converts the value type to percent.  
min | number | 0 | Same as above but lowest.
anchor | left, right, or center | center| Sets alignment of the item or text. Where on the item the position coordinate relates to.
rotation | degrees | 0 | Rotates the item clockwise. (Can't be used for text).
sprite | sprite | none | If the type is sprite, you specify which with this.
text | text | none | If the type is text, you specify what with this.
hide | condition | none | Allows you to hide an element if conditions are met, accepts several. A condition is written like this: "> 50" Meaning that the element is hidden if the value is greater than 50. >, >=, <, >=, ==, and != are available. Separate conditions whit comma. 
condition | condition | none | Written the same as above, but controls when actions should trigger.
action| action name| OnOff | Control any block or group based on the data. You could for example extend landing gears at low altitude or turn on O2/H2 generators when hydrogen gets low. [All actions on SE wiki.](https://spaceengineerswiki.com/Programming_Guide/Action_List) They are case sensitive!
block | block names or \*group names\* | none | The blocks you want to apply the action to. Can be more than one (comma separated). To control groups, put asterisks around just like in-game, e.g. \*Thrusters\*. 
text | text | none | For the text type. Any text entered here will show up on screen unaltered.

Example:
```cs
[FFI_Item]
type = text
data = Cool text
position = 128, 50
color = #252530
```

Widget type: Text
===
Show the text you enter.

Lines proceeded by **;** are optional for this type and are specified here with their default value.
```cs
[FFI_TextExample]
type = text
text = Cool text
;anchor = center
;color = #FFFFFF
;data = none
;hide = ;no default.
;position = 0, 0
;size = 1
```

Widget type: Value
===
Shows a data point as a number.

Lines proceeded by **;** are optional for this type and are specified here with their default value.
```cs
[FFI_ValueExample]
type = value
data = speed
;anchor = center
;color = #FFFFFF
;hide = ;no default.
;position = 0, 0
;size = 1
;unit = default
```

Widget type: Sprite
===
Shows an image. These are bult into Space Engineers, more can be added via mods.
There are simple ones like basic shapes, and more detail rich images like the a grid.

Type ? as data for the script to generate a list of all installed sprites in an error message.

These are case sensitive!

Lines proceeded by **;** are optional for this type and are specified here with their default value.
```cs
[FFI_SpriteExample]
type = sprite
sprite = Square
size = 50, 50
;anchor = center
;color = #FFFFFF
;data = none
;hide = ;no default.
;position = 0, 0
;rotation = 0
```

Widget type: Bar
===
Shows a progress bar.
Negative values will flip it. If you don't want that, use the hide option to hide when below 0.
I has no background. If you want that, add a sprite Widget before the bar with the same size and position.

Lines proceeded by **;** are optional for this type and are specified here with their default value.
```cs
[FFI_BarExample]
type = bar
data = speed
size = 50, 50
;anchor = center
;color = #FFFFFF
;hide = ;no default.
;min = 0
;max = 100 ;different defaults for different values
;position = 0, 0
;rotation = 0
```

Widget type: Meter
===
Shows a  circular progress bar. 
Has 3 types: `meter`, `half meter`, and `quarter meter`, covering the full 360 degrees, a half, and three fourths respectively.

Lines proceeded by **;** are optional for this type and are specified here with their default value.
```cs
[FFI_MeterExample]
type = meter
data = speed
size = 50, 0.3 ;Special case, Y here is line thickness between 0 and 1.
;anchor = center
;background = ;no default, is a color
;color = #FFFFFF
;hide = ;no default.
;min = 0
;max = 100 ;different defaults for different values
;position = 0, 0
;rotation = 0
```

Widget type: Line graph
===
Shows the last 10 values as a line graph.
I has no background. If you want that, add a sprite Widget before the line graph with the same size and position.

Lines proceeded by **;** are optional for this type and are specified here with their default value.
```cs
[FFI_LineGraphExample]
type = line graph
data = speed
size = 50, 50
;anchor = center
;color = #FFFFFF
;hide = ;no default.
;min = 0
;max = 100 ;different defaults for different values
;position = 0, 0
;rotation = 0
```

Widget type: Action
===
Acts on the data. Does not show up on screens. Can trigger anything you can trigger from a toolbar.

Lines proceeded by **;** are optional for this type and are specified here with their default value.
```cs
[FFI_ActionExample]
type = action
data = altitude
condition = < 100
block = *bottom lights*
;action = OnOff
```
The two `*` used here indicates that bottom lights is a group.
This action here toggles the blocks in the group \*bottom lights\* on or off when altitude reaches below 100m.

If you want several things to happen it would be easier to just add a timer as the block to control and use action `TriggerNow`, then set up all the things you want to happen in the timer.

[SE wiki with all actions.](https://spaceengineerswiki.com/Programming_Guide/Action_List)

Data
===

Name | Unit | Description
--- | --- | ---
pulse | none | For testing. Pulses slowly up and down between 0 and 100.
speed | m/s | Same as the UI speed. 
vertical speed | m/s | Speed towards the ground. 
altitude | m | Height above the ground
altitude sea | m | Height above sea-level. 
mass | kg | Weight of the ship. Takes cargo multiplier into account.
cargo mass | kg | Weight of just the cargo. Takes cargo multiplier into account.
gravity | g | Strength of natural gravity.
lift | g | How much thrust you have towards the planet/moon at the moment.
dampeners | on/off | State of the inertia dampeners. 
oxygen | l | Oxygen levels in your tanks.
hydrogen | l | Hydrogen level in your tanks. 
hydrogen time | s | How much time until your hydrogen runs out at current consumption.
jumpdrive distance | km | How far you can jump
jumpdrive charge | Wh | Jumpdrive charge.
battery charge | Wh | Battery level.
battery usage | W | Battery input and output.
solar usage | W | Solar panel output.
reactor usage | W | Reactor output.
engine usage | W | Hydrogen engine output
wind usage | W | Wind turbine output
power usage | W | Total power usage
landing gears | # | Number of landing gears currently attached.
connectors | # | Number of connectors currently connected.
seated | # | Number of seats occupied. Includes cryos, toilets, etc.. as well. 
in main seat | # | If the flight seat/cockpit the script uses is is occupied.
ruler | m | Uses all cameras tagged `FFI` to measure a distance up to 200m from the camera. Shows the closest measurement (but not which camera that measured it).
stopping distance | m | Stopping distance in your current heading with the thrusters pointing that way. A word of warning. The stopping distance can change rapidly in an atmosphere, so have safety margins.
handbrake | # | Whether the handbrake is pulled or not.

Preloads (a.k.a. TL;DR)
===
Preloads are configurations that comes packaged with the script. To use them, just copy and paste one or all of these into custom data of a block with screens. (Cockpits, flight seats, LCDs and the programmable block).
They will automatically add themselves when you send the argument `update` to the programmable block

Change the screen number and preload to the desired ones. If you use other scripts, make sure the FFI header is unique as well.

Template:
```
[FFI 1]
screen = 1
preload = speed
```
![Preloads loaded into a small grid cockpit.](https://github.com/Blargmode/Fancy-flight-info/assets/1888842/d0ad8a4c-5fa1-4d58-bbf8-0e78dbba612d)
*In the small ship cockpit, the screen indexes are from left to right: 2, 1, 3, 4. (4 is the keyboard).*

**Preloads in the picture in screen index order**
1. speed
2. propulsion
3. land and connect

**Additional preloads**
1. space rover (designed for a flight seat)

