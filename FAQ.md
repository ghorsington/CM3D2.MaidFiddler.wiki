## Installation and updating
#### Q: How do I properly update the tool?
**A:** If you are a Sybaris user, simply replace the old files with new ones. Otherwise it depends on the version of Maid Fiddler. Simply refer to the README found in the official builds or the original post on [HongFire](http://www.hongfire.com/forum/showthread.php/445102-Maid-Fiddler-A-real-time-game-manipulator) for information on how to update the tool.

## Features
#### Q: How do I change the key which opens Maid Fiddler?
**A:** Maid Fiddler comes bundled with a configuration file (MaidFiddler.ini) that is located in `UnityInjector\Config` directory.
In it, you can set the key or key combination to trigger the GUI. Specify either one key or multiple keys separated by a plus sign ('+'). In the latter case, Maid Fiddler will open when the specified keys are pressed at the same time. To see all valid key codes, refer to [Unity API documentation on KeyCode](http://docs.unity3d.com/ScriptReference/KeyCode.html).

#### Q: I don't like the Western name style. Can I change it to Japanese?
**A:** You sure can! Head to the configuration file bundled with Maid Fiddler (MaidFiddler.ini) that is located in `UnityInjector\Config`. In it, set the `UseJapaneseNameStyle` flag to True.

#### Q: Can I change the order in which the maids are shown in Maid Fiddler?
**A:** As of Beta 0.6.1, yes you can! Simply edit MaidFiddler.ini found in `UnityInjector\Config`: in the file there are two options: `OrderStyle` and `OrderDirection`. The values of `OrderStyle` may be one of the following:

| Value for `OrderStyle` | Description |
| ------- | ---------- |
| `GUID`   | Sorts the maids by their internal ID (unique to every maid). This is the default ordering style |
| `CreationTime` | Sorts the maids by their creation time. This is the default used in CM3D2 |
| `FirstName_LastName` | Sorts first by first name and then by last name |
| `LastName_FirstName` | Sorts first by last name and then by first name |
| `EmployedDay` | Sorts by the day the maid was employed (Beta 0.7+ only) |

*In Beta 0.7* you can also specify multiple order styles! Simply separate the style names with `|`. For instance, using `EmployedDay|FirstName_LastName` will first sort by the day employed and then by the first name (if there are multiple maids who were employed on the same day). `GUID` will always be used as a "last resort" if any other sorting methods fail to specify the order.

As for `OrderDirection`, the value can be either `Ascending` or `Descending` (self-explanatory).

#### Q: I don't see MaidFiddler.ini in my Config directory. How do I fix that?
**A:** If you have Maid Fiddler installed, simply run CM3D2 once. After that the file will be automatically created to `UnityInjector\Config` directory. Make sure the `UnityInjector\Config` has writing permission enabled.

## Requests, planned features
#### Q: Why doesn't Maid Fiddler have sliders for maids' physical properties? Will it get such a feature?
**A:** As of right now, the feature is not planned, and might not be implemented for some time, as bug fixing and optimisiation are a bigger priority. IF you are really desperate for such a feature, I suggest taking a look at **hiremi**'s [Body Parameter Changer plug-in](http://www.hongfire.com/forum/showthread.php/445138-BodyParamChanger).

## Issues
#### Q: Maid Fiddler does not load when I press the key combination I specified. What do I do?
**A:** First of all, make sure you have followed the installation instructions (found in the README, in the original thread on HongFire or [this wiki](../Installation-and-basic-usage)) to the point (especially the patching step). Also verify that you have the latest requirements installed (found on [the wiki](../Installation-and-basic-usage#requirements) as well). If that does not help, you can try to do a full re-patch by restoring a fresh version Assembly-CSharp.dll (found in the game update installers) and running ReiPatcher.

Some users have also reported that the key combination does not work for them. You can change this according to [this guide](#q-how-do-i-change-the-key-which-opens-maid-fiddler).

#### Q: Maid Fiddler crashes when I try to use it. What do I do?
**A:** When crashing, Maid Fiddler creates a text file containing some information related to the crash. Grab that file from the direction where CM3D2 is located and consult this FAQ and the troubleshooting section first. If that didn't solve the problem, send the report to me detailing what you attempted to do. See the troubleshooting section on how to contribute and send issue reports.

#### Q: When I open Maid Fiddler and click on a maid, the GUI closes randomly. Also, when I reopen the GUI, only maid's general information is loading. Did I do something wrong?
**A:** You have most likely forgot to apply the patch. Simply run ReiPatcher and make sure the output log says that Maid Fiddler patch has been applied.

#### Q: My game doesn't load after I installed Maid Fiddler. What is happening?
**A:** The chances are there is a plug-in that is conflicting with Maid Fiddler. It might also be that the version of Maid Fiddler you have installed contained a game-breaking bug. In any case you should attempt to troubleshoot according to the [Troubleshooting guide](../Errors-and-troubleshooting#troubleshooting). If that doesn't help, remove Maid Fiddler by restoring the back-up (or getting a fresh version) of Assembly-CSharp.dll, remove CM3D2.MaidFiddler.Plugin.dll from `UnityInjector` folder and report the problem according guide in the Troubleshooting section.

#### Q: Why does the GUI have randomly disappearing scroll bars and other visual artifacts?
**A:** Mono and WinForms don't go well together. Since Unity uses Mono's implementation of CIL, some of libraries initially maid by Microsoft do not function well with it. Moreover, since the plug-in is run within the game, it is forced to use Mono as its runtime. Trust me, had Unity used Microsoft's CIL, the visuals would be much better.

