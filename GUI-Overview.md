This page provides a look at Maid Fiddler's GUI and a description to various parts thereof.

The GUI can be divided into three different parts:

1. Editing view
2. Maid list
3. Cheats and tools

![Maid Fiddler GUI](https://raw.githubusercontent.com/denikson/CM3D2.MaidFiddler/master/thumbnail_ui.png)

## 1. Editing view
The editing view contains all the information of the currently selected maid and stats of the Empire Club itself.

The view is locked until a maid is selected from the Maid list.

The view contains the following tabs:

#### Information
This tab contains the most basic information of the selected maid: her name, personality, contract type, love status, sexual experience and currently active classes. All in all, this tab has everything one should know about a maid.

#### Parameters
The *Parameters* tab allows to edit all the numerical parameters of a maid: lust, perversion, elegance, etc.

All the values can be edited and some of them even locked. A locked value can only be edited by Maid Fiddler -- thus the game itself cannot change the value of the locked parameter. For instance, locking values *Current Mind* and *Current Reason* prevent CM3D2 from decreasing them when using yotogi commands. That way one can use yotogi commands infinitely.

#### Classes
In the *Classes* tab one can view and edit information about maid's Day and Night classes. In addition, the classes can be given to the maid and removed from her.

#### Work Data
Here information about maid's work can be edited. In this tab one can see and change maid's current work. The maid does not have to meet any criteria to change the work to another, which makes it possible to play VIP events that a cannot be selected through the game's schedule screen.

Moreover, day work and VIP events can be forced to be enabled for the selected maid. That way the event becomes selectable from the schedule screen.

**NOTE**: Forcing a VIP event enabled does not necessarily make it visible in the schedule screen. To overcome this, use ``Maid cheats -> VIP encounters always visible`` cheat.

#### Yotogi Skills
As the name of the tab suggests, it contains a list of all the yotogi skills. In this tab you can add, remove and edit stats of all the maid's yotogi skills.

If you wish to edit multiple skills at once, consider using cheats available in ``Selected maid`` menu.

#### Traits and Fetishes
This tab contains two simple checkbox lists: one for maid's traits and one for her fetishes. This tab simple allows to add and remove the traits and fetishes.

Note that traits mainly affect the maid interview, so consider editing them when creating a new maid.

#### Game General
The last tab contains the information of the Empire Club and current save file. Such information is player name, money, debt, current phase, maid points and club status (clean, beauty, grade).

## 2. Maid list
The list contains all the maids currently loaded in CM3D2. When a save file is loaded, the list displays all owned/rented maids.

Selecting a maid updates the values in the editing view and enables the values in the view to be edited.

## 3. Cheats and tools

The menu bar contains different tools to edit the behaviour of CM3D2 and Maid Fiddler itself.

Below is description of each of the menu and the tools they contain.

#### Game and Salon

* **Clean debt** -- Removes the debt set in the beginning of the game.
* **Maximum grade and evaluation** -- Sets Clean, Beauty and Evaluation to 999 and Club Grade to 5
* **Maximum credits** -- Gives player the maximum number of credits
* **Enable all items** -- Purchases all items from the shop and gives all trophy items to the player
* **Get all trophies** -- Get all the achievements!

#### Maid cheats

* **Remove all value limits** -- Removes value limit for all game's values. That way, for instance, basic maid parameters can be set to value over 9999. **Use with caution!**
* **Unlock and set all to max for every maid** -- Unlock all yotogi skills, classes, works, traits and fetishes; and set all values to their maximum to *every maid*.
* **All yotogi skill commands enabled** -- Makes all skill commands (the red ones) always visible. **NOTE**: Using the skills when the in-game requirements are not met might lead to errors.
* **All yotogi skills always visible** -- Makes all skills visible in the skill selection screen. **NOTE**: Using some skills in the "wrong" locations might produce floating maids and even crash the game.
* **Reset all VIP encounters** -- Marks all VIP events to be unplayed.
* **VIP encounters always visible** -- Sets all VIP events to be visible in the schedule screen. **NOTE**: Enabling this does not necessarily allows the VIP event to be selected. Use the *Work Data* tab to force the event to be enabled.
* **Enable all scenes in Free Mode** -- Makes all daily and VIP scenes playable in Free Mode.

#### Selected maid (Current maid)
This menu becomes available when a maid is selected from the Maid list. The cheats in this menu affect only the selected maid.

* **Unlock**
    - **Yotogi skills** -- Unlocks all yotogi skills for the maid.
    - **Noon classes** -- Unlocks all noon classes for the maid.
    - **Night classes** -- Unlocks all night classes for the maid.
    - **All of the above** -- Unlocks all yotogi skills, noon classes and night classes for the maid.
* **Unlock and set to maximum**
    - **Maid/Yotogi class levels** -- Unlocks all noon and night classes and sets their level to 10.
    - **Maid parameters** -- Sets all maid parameters to their maximum value.
    - **Erogenous zones** -- Sets sensitivity of all erogenous zones to 1000.
    - **Yotogi skill level** -- Unlocks all yotogi skills and sets their level to 3.
	- **Noon work play count** -- Unlock all noon work and gives maximum work experience.
	- **Traits** -- Gives all traits to the selected maid.
	- **Fetishes** -- Gives all fetishes to the selected maid.
	- **All of the above**
* **Set values**
    - **Set all class levels to...** -- Set all maid and yotogi class level to a specific value.
	- **Set enabled yotogi skill play count to...** -- Set all enabled yotogi skill play count to a specific value.
* **Force all work enabled** -- Forces all noon and night work enabled. **NOTE**: Forcing a VIP event enabled does not necessarily make it visible in the schedule screen. To overcome this, use ``Maid cheats -> VIP encounters always visible`` cheat.
* **Disable force all work** -- Disables **Force all work enabled** cheat.
* **Lock all parameters** -- Locks all maid's parameters and prevets the game from changing them. For more info, refer to the *Parameters* tab.
* **Unlock all parameters** -- Unlocks all maid's parameters and allows the game to change them. For more info, refer to the *Parameters* tab.

#### Other
This menu contains minor options that are only related to Maid Fiddler.

* **Language** -- Change the language of Maid Fiddler. For more information on how to add translation, refer to the [Translations](./Translations) section.
* **Settings** -- Change the settings of Maid Fiddler. Has the same effect as manually editing ``MaidFiddler.ini``.
* **About Maid Fiddler** -- Displays information about Maid Fiddler version, game version and contributors.
