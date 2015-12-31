## Troubleshooting
Every problem is worth reporting -- that way they can be fixed. However, before sending a message about every single issue and therefore fill the thread/my inbox with pointless reports, attempt to troubleshoot yourself with the following guide:

1. Run ReiPatcher. If the problem is in the patcher, ReiPatcher will let you know.
2. Make sure you have all the **latest** [requirements](../Installation-and-basic-usage#requirements) installed and configured properly.
2. Check that you have put all the DLLs and external files in the Maid Fiddler archive in their appropriate locations. Refer to the README that comes with this plug-in.
3. Make sure you have all the required libraries and tools installed. If Maid Fiddler refuses to be patched, you most likely have forgotten to install Cecil.Inject.
4. Attempt to re-patch Assembly-CSharp.dll. ReiPatcher creates a backup of the DLL before it patches it. Restore the backup and attempt to run ReiPatcher again.
5. If the patch is applied successfully, but Maid Fiddler crashes when used, enable the debug console to check for possible errors. That can be done by changing the `Enable` value to True in `<CM3D2 Directory>\UnityInjector\Config\DebugPlugin.ini`. That way when Maid Fiddler crashes, you may see an error message in the game's debug console.
6. It also may be possible that Maid Fiddler manages to catch the error and show an error message. If that is the case, consult the error message on where to obtain the error log.
7. After you have acquired the error log or screenshot of a debug console containing the error consult the FAQ and this page first. Most likely the issue is known and documented in the FAQs.
9. If you can't find help on the wiki, contact me (either by PM or posting on the [original thread](http://www.hongfire.com/forum/showthread.php/445102-Maid-Fiddler-A-real-time-game-manipulator)).
10. If you are going to report a major issue, ALWAYS post the list of patches/plug-ins you have applied and screenshots or text files of ReiPatcher output and CM3D2 debugger console output when the error occurs.

## Common errors
Here is a small list of common errors and exceptions Maid Fiddler can throw and how to attempt to fix them.
##### `System.FieldAccessException: Field 'MaidParam:status_' is inaccessible...`
This is the most common error the cause of which is usually failed patching. Check that you have all the requirements downloaded and properly installed. Restore your old Assembly-CSharp from a back-up (or get a fresh one) and attempt to run ReiPatcher. Look out for possible errors ReiPatcher prints out! They will most likely tell where the issue lies.