# Release 1.1
This is the first release of the "Working with source" page.
This documentation describes Maid Fiddler Beta 0.8 and earlier versions.

Expect typos and minor errors.

***

This page is intended for those who want to contribute to Maid Fiddler in the form of source-code. This page contains information on how to build from source and how to work with the source. 

## Table of Contents
1. [Building](#building)
    1. [Required assemblies](#required-assemblies)
    2. [Assembly references](#assembly-references)
    3. [Building phases](#building-phases)
2. [`CM3D2.MaidFiddler.Hook` overview](#cm3d2maidfiddlerhook-overview)
    1. [Purpose](#purpose)
    2. [General hook structure](#general-hook-structure)
    3. [`MaidChangeType` and `PlayerChangeType` to automate patching](#maidchangetype-and-playerchangetype-to-automate-patching)
    4. [The Maid Fiddler Attribute](#the-maid-fiddler-attribute)
    5. [General hook guidelines](#general-hook-guidelines)
3. [Patcher overview (`CM3D2.MaidFiddler.Patch` and `CM3D2.MaidFiddler.Sybaris.Patcher`)](#patcher-overview-cm3d2maidfiddlerpatch-and-cm3d2maidfiddlersybarispatcher)
    1. [Purpose](#purpose-1)
    2. [Static and dynamic patching](#static-and-dynamic-patching)
    3. [Mono.Cecil and Cecil.Inject](#monocecil-and-cecilinject)
    4. [`CM3D2.MaidFiddler.Patch`](#cm3d2maidfiddlerpatch)
    5. [`CM3D2.MaidFiddler.Sybaris.Patcher`](#cm3d2maidfiddlersybarispatcher)
    5. [General patcher guidelines](#general-patcher-guidelines)
4. [`CM3D2.MaidFiddler.Plugin` overview](#cm3d2maidfiddlerplugin-overview)
    1. [The tool's lifespan during runtime](#the-tools-lifespan-during-runtime)
    2. [Structure of the GUI](#structure-of-the-gui)
    3. [`MaidInfo` and `PlayerInfo` wrappers](#maidinfo-and-playerinfo-wrappers)
    4. [Summary and suggestions](#summary-and-suggestions)

## Building
The solution files are included in the repository, 

### Required assemblies
To successfully build Maid Fiddler from source, the following assemblies/executables are required
* CM3D2 core assemblies (Assembly-CSharp.dll, UnityEngine.dll)
* ReiPatcher assemblies (ReiPatcher.exe, ExIni.dll) (**Cannot be replaced by Sybaris!**)
* UnityInjector.dll
* Mono.Cecil.dll
* Mono.Cecil.Inject.dll

You can download the libraries/programs from the [Installation](https://github.com/denikson/CM3D2.MaidFiddler/wiki/Installation-and-basic-usage#requirements) section.

### Assembly references
The solution and project files should be already set up with all the required references -- just put the required assemblies into the `Libs` folder found at the root of the repository.

In case one wants to manually create the references, here is a table of what assemblies each of the projects in Maid Fiddler must reference.

| Project | Required assembly references (besides .NET assemblies) |
| ------- | ---------------------------- |
| CM3D2.MaidFiddler.Hook | Assembly-CSharp.dll, UnityEngine.dll |
| CM3D2.MaidFiddler.Patch | Assembly-CSharp.dll, Mono.Cecil.dll, Mono.Cecil.Inject.dll, ReiPatcher.dll, UnityEngine.dll, CM3D2.MaidFiddler.Hook |
| CM3D2.MaidFiddler.Plugin | Assembly-CSharp.dll, ExIni.dll, UnityEngine.dll, UnityInjector.dll, CM3D2.MaidFiddler.Hook |
| CM3D2.MaidFiddler.Sybaris.Patcher | Mono.Cecil.dll, Mono.Cecil.Inject.dll, UnityEngine.dll, CM3D2.MaidFiddler.Hook |

Note that `CM3D2.MaidFiddler.Hook` is also one of the required references. The reference is basically achieved by referencing the project, not the hook DLL itself.

### Building phases
If you have msbuild or Visual Studio installed, you can simply run `build.bat` found at the root of the repository. Follow the directions that are shown in the console window to successfully build all Maid Fiddler assemblies.

To manually build Maid Fiddler, the project must be built in two phases: the patcher building phase and the plug-in building phase. The reason for this is explained in the later parts of this page.

#### Patcher building
You may be able to skip this step if the patcher/hook haven't been changed.

1. Build the solution. If Assembly-CSharp.dll used by the compiler isn't patched, it will not build the CM3D2.MaidFiddler.Plugin project.
2. Use the fresh hook and the patcher DLLs to patch Assembly-CSharp.dll with ReiPatcher.
3. Replace the Assembly-CSharp.dll used by the compiler with the patched one.

#### Plugin building

0. Perform the first phase (patcher building) first if you haven't done so yet.
1. Build the patches. Skip this step if patch building phase has been done.
2. Build the solution. It now should be able to also build the plug-in, since the compiler will use the patched Assembly-CSharp.dll.
3. If the plug-in has failed to be built, check the references and that the patcher building phase was performed successfully.

## CM3D2.MaidFiddler.Hook overview
In this section you will be given an overview of the hook project, how hooks are added and how they are wrapped into events.

### Purpose
The CM3D2.MaidFiddler.Hook contains the methods that are invoked by the game. The call to the hook methods themselves are added into the game by the patcher. The hook methods and the event wrappers are divided into four public, static classes: `FiddlerHooks` for general game-related hooks; `MaidStatusChangeHooks` for maid and maid's status related hooks; `PlayerStatusChangeHooks` for player and salon hooks; and `ValueLimitHooks` for hooks to value clamping methods in the game.

### General hook structure
Every hook in Maid Fiddler consists of the following parts: the hook method, the appropriate `EventArgs` class, and the `event` that uses the defined delegate.

#### Hook methods
The hook methods are methods the call to which is injected into the game itself. The parameters and the return types of the hook methods depend on the hook type and the method they are being hooked to. Maid Fiddler uses the hook method structure specified by Cecil.Inject. Thus, for more information on how to write hook methods refer to the GitHub wiki of Cecil.Inject.

The hook methods in Maid Fiddler don't do any game logic (and **they must not do so**) -- all the hook does is that it creates an appropriate `EventArgs` container, passes it to the appropriate event handler and (possibly) returns the value from the same container.

As an example, here's a hook for an in-game method `ScheduleAPI.EnableNightWork` that checks whether a certain night event should be displayed for a certain maid.

```csharp
// A hook for ScheduleAPI.EnableNightWork. Notice how last three arguments are the same as in ScheduleAPI.EnableNightWork.
public static bool OnNightWorkEnableCheck(out bool result, int workID, Maid maid, bool calledTargetCheck)
{
    // Create the parameter container
    WorkEventArgs args = new WorkEventArgs
    {
        Tag = MaidChangeType.NightWorkId,
        CallerMaid = maid,
        CheckCalledTarget = calledTargetCheck,
        ForceEnabled = false,
        ID = workID
    };
    // Call the appropriate event handler (if any specified)
    CheckWorkEnabled?.Invoke(null, args);
    // Set the result value, specifying whether the night event should be visible for the maid
    result = args.ForceEnabled;
    // Specify whether ScheduleAPI.EnableNightWork should not execute its original game logic
    return args.ForceEnabled;
}
```

#### `EventArgs` class
To comply with the .NET specifications, the hook method does not pass its parameters straight to the event handlers. Instead, all the parameters the hook receives are encapsulated into an appropriate `EventArgs` override class. The class simply contains read-only properties that Maid Fiddler can use when handling the events. The only exception are "force" values: booleans that are used by some hook methods to prevent the game's original code from executing. Those are set-and-get properties.

For example, here's how the containers `HookEventArgs` and `WorkEventArgs` looks like (used by the previous example):

```csharp
// Generic container used by most hooks
public class HookEventArgs : EventArgs
{
    // The maid for whom the hook was called
    public Maid CallerMaid { get; internal set; }
    // Specifies which maid parameter is being modified (more info on this below)
    public MaidChangeType Tag { get; internal set; }
}

// The container used in OnNightWorkEnableCheck. Notice how it inherits HookEventArgs which inherits EventArgs
public class WorkEventArgs : HookEventArgs
{
    // Note how read-only values have only public setters and assembly-only setters
    public bool CheckCalledTarget { get; internal set; }
    // This value on the other hand can be also set by the event handlers (like those in Maid Fiddler plug-in)
    public bool ForceEnabled { get; set; }
    public int ID { get; internal set; }
}
```

#### Event
The event is of type `EventHandler<T>` where T is the appropriate `EventArgs` container. The event is the main hooking point for other plug-ins, like Maid Fiddler. That way the hooks are nicely and seamlessly wrapped into C# code and the hooks can have multiple event handlers attached to them at the same time.

Again, for example, here's the aforementioned `CheckWorkEnabled` event declaration:

```csharp
public static event EventHandler<WorkEventArgs> CheckWorkEnabled;
```

### `MaidChangeType` and `PlayerChangeType` to automate patching
To make Maid Fiddler do what it is supposed to (changing game values and responding to changes in the game) we need a vast number of hooks and handlers. However, writing a patcher and value tracker for each of the hook would be very time consuming. That is why there are special enumerations in the hook assembly that help to automate the process a little bit.

The `ChangeType` enumeration contains values that represent the parameter type related to a single maid. If you look closely at some of the names of the values, you will notice that they are almost the same as the names of some method(s) in CM3D2. For instance, for `CurExcite` value there are `AddCurExcite` and `SetCurExcite` in the game and so on. You will probably also notice that the values are grouped and commented into such groups as *Add/Set (int)* and *Custom set*. The patcher relies on the names and the grouping to patch a bunch of methods with the same properties. For instance, `Care`, `Charm` and `Hp` are both under the *Add/Set (int)* group, so the patcher simply appends "Set" and "Add" to the name of the values and uses them to search for the appropriate method to patch. Note that the type in the parentheses specifies the type of the parameter. 

Using such grouping also reduces the number of needed hooks: instead of making one hook method for each setter/adder, the patcher hooks all the methods of the same group into one single methods. Thereafter, Maid Fiddler uses the same `ChangeType` enumeration to recognise which setter/adder method called the hook.

Here are some of the important guidelines and aspects to grasp:
* **DO NOT** remove the comments that specify the groups. They are crucial for the sake of readability.
* **Changes in the enumerations may always require changes in the patcher**
* If you decide to add a hook that belong to a certain group, add the value **between** the first and the last items of the group. However, if you decide to do that nonetheless, **remember** to update the patcher so that it iterates over the group normally.
* You can add new groups safely after the last values of the enumeration (currently it's the *Misc* group)
* Isn't there a better way without adding a plethora of new hooks? Need to re-think it.

### The Maid Fiddler Attribute
While this features is more related to the patcher and the plug-in itself, a brief overview is still in place.
The `MaidFiddlerPatched` attribute is an additional attribute injected into CM3D2's `Maid` class. Its main purpose is to ensure that the Maid Fiddler patcher has been applied properly. When the plug-in loads up, it checks that Assembly-CSharp.dll has the attribute and that the attribute has the "correct version number". If there are any issues, Maid Fiddler shows an error message and simply terminates itself without crashing or closing the game.

From the perspective of the hook DLL, there are two reasons why the attribute class is in the Hook assembly
1. The `Patched` attribute provided by ReiPatcher is inaccessible when the game is run without loading ReiPatcher.exe into memory itself. Such a way is clearly too complex for just a single attribute check.
2. CM3D2.MaidFiddler.Hook is always used by both the patcher and the plug-in, which ensures that the attribute class is always accessible and thus the attribute can be retrieved.

As mentioned, more information on the attribute is found in the overview of CM3D2.MaidFiddler.Patcher.

### General hook guidelines
To wrap up, here are some useful tips when working with the hooks:
* **Minimize the number of hooks.** That way `CM3D2.MaidFiddler.Hook` will be compact and there will be a small chance of making a "broken" hook.
* **Follow the .NET guidelines when creating events.** That is, wrap parameters into `EventArgs`, create an event of type `EventHandler<MyEventArgs>` and simply invoke the event in the hooks. That way the plugin will stay separated from the hooks.
* **Keep groups consistent.** Check that after changing the groups the patcher is still functional.

## Patcher overview (CM3D2.MaidFiddler.Patch and CM3D2.MaidFiddler.Sybaris.Patcher)
### Purpose
The patcher contains code responsible for linking the hooks introduced in `CM3D2.MaidFiddler.Hook` assembly with the appropriate in-game methods. Moreover, the patcher also changes the accessibility of a few member fields allowing Maid Fiddler to "fiddle" with the game more efficiently.

### Static and dynamic patching
Maid Fiddler provides its patcher in two flavours: static (`CM3D2.MaidFiddler.Patch`) and dynamic (`CM3D2.MaidFiddler.Sybaris.Patcher`). The differences are as follows:

* The **static** patch must be applied manually using *ReiPatcher* every time Assembly-CSharp.dll is replaced (either after an update, a backup or a fresh install). The patched version of Assembly-CSharp.dll replaces the original, and thus the patch doesn't need to be applied every time before the game is run.
* The **dynamic** patch is applied automatically every time before the game is run. The patch is only temporary and does not affect the original Assembly-CSharp.dll in any way. That way the user doesn't need to worry about running patchers and backing up assemblies. Dynamic patching is done through Sybaris, which is why it does not require a working ReiPatcher setup.

Both patchers contain exactly the same patching code with a few minor differences in the API. Since the static patcher contains more code, we shall take a look at it first.

### Mono.Cecil and Cecil.Inject
ReiPatcher (and Sybaris) uses Mono.Cecil to work with Assembly-CSharp.dll. Mono.Cecil provides a high-level API for editing managed CIL (Common Intermediate Language) assemblies. However, Mono.Cecil does not perform any validation nor code optimisation. That being said, patching **must be done right** always -- otherwise the game will not even start. Since Maid Fiddler contains a foison of patches, validation is one of the important aspects to apply a patch successfully. That is why the patchers use Cecil.Inject -- an extension library to Mono.Cecil that contains basic, yet powerful methods to safely inject methods into assemblies. That is why the reader is encouraged to read the Cecil.Inject wiki to understand what methods it contains. Here, we will discuss only some of the core methods of the said library.

### CM3D2.MaidFiddler.Patch
The `CM3D2.MaidFiddler.Patch` uses ReiPatcher to statically patch Assembly-CSharp.dll.

#### `MaidFiddlerPatcher` class
The assembly contains only one class -- `MaidFiddlerPatcher`. The class extends `PatchBase` class provided by ReiPatcher. The base class is used by ReiPatcher to find patches and it all the methods needed to apply the patch.

#### Patcher version tag and patch-state check
In order to prevent the patch from running multiple time on the same assembly, we need to check that it has not been patched already. That is done in `CanPatch` method. All the method does is that it checks that the assembly to patch is really Assembly-CSharp.dll and that it hasn't been patched before with Maid Fiddler. The latter is done by checking if the assembly doesn't have `Patched(TAG)` attribute set to it, where `TAG` is a string that is used to identify the Maid Fiddler patch. As you may notice, in the `Patch` method (that does the patching) one of the last method calls is `SetPatchedAttribute` that adds the above-mentioned tag as an attribute to the assembly. The attribute is provided by ReiPatcher itself.

Note that Maid Fiddler also adds a `MaidFiddlerPatched` attribute using `SetCustomPatchedAttribute` method. The class for the attribute is defined in `CM3D2.MaidFiddler.Hook` and contains only one parameter -- patcher version. The version of the patch is specified in the `PATCHER_VERSION` constant.

Here are some important guidelines considering the patcher version:
* **Always** increment the patcher version when changing the functionality of the patcher.
* Only version increment is permitted. Do not set the value to a lower one than it was before (except only for testing purposes).
* If the patcher version is changed, update the supported patcher versions in `CM3D2.MaidFiddler.Plugin`. Otherwise Maid Fiddler will display an error message and won't load. More information on that in the overview of `CM3D2.MaidFiddler.Plugin`.

#### Loading external assemblies
Assembly loading is done in `PrePatch` method. The method uses `RPConfig.RequestAssembly` to load the assemblies that require patching. Additional assemblies (like `CM3D2.MaidFiddler.Hook`) is loaded with `AssemblyLoader.LoadAssembly` method provided by Cecil.Inject.

#### Patching method
The `Patch` method contains of the following parts:

1. Loading needed Assembly-CSharp classes that contain the methods to patch
2. Loading hook classes from `CM3D2.MaidFiddler.Hook`
3. Loading references to the hook methods
4. Patching in-game methods
5. Patching in-game fields

The method uses the `GetMethod` extension method provided by Cecil.Inject to find the needed methods the require patching or that are the hooks. Refer to the Cecil.Inject wiki or the source code of the library for more information on that.

Most importantly you can see that the patching method contains a bunch of for-loops that iterate over different value groups of `MaidChangeType`. As documented [above](#maidchangetype-and-playerchangetype-to-automate-patching), the groups contain methods of the same type and are linked to the same hook method. As an illustration, consider the following snippet:

```csharp
// Notice how we iterate over the "Add/Set (int)" group
for (int i = (int) MaidChangeType.Care; i <= (int) MaidChangeType.TotalEvaluation; i++)
{
    WritePreviousLine($"Add{typeNames[i]}"); // Simply prints the name of the method being patched to the console.
    // Note the name of the method we hook: Add + <name of the value>.
    // For instance, when i = MaidChangeType.Care, the method hooked will be AddCare.
    maidParam.GetMethod($"Add{typeNames[i]}")
             .InjectWith(statusChangeHook, 0, i, features1, typeFields: new[] {maidParam.GetField("maid_")});

    WritePreviousLine($"Set{typeNames[i]}"); // Simply prints the name of the method being patched to the console.
    // We use InjectWith method provided by Cecil.Inject. Refer to its documentation to understand what the parameters do.
    maidParam.GetMethod($"Set{typeNames[i]}")
             .InjectWith(statusChangeHook, 0, i, features1, typeFields: new[] {maidParam.GetField("maid_")});
}
```

The snippet's function can be read in as follows: for each method in the *Add/Set (int)* group, hook the method `MaidStatusChangeHooks.OnStatusChanged` to methods `Add<name>` and `Set<name>` where `<name>` is the name of the value in the group. Additional injection parameters specify that the call to the hook must be added at the beginning of the methods; that the hook method must receive the name of the group value (the tag) and the `maid_` field from `MaidParam` class; and that the hook method is allowed to prevent the original methods from executing.

There are also `PatchFuncEnum` and `PatchFuncEnumBool` that are used instead of the functionality provided by Cecil.Inject. That is done because Cecil.Inject is too "strict" on validation hook method arguments, which is why it would require to create separate hooks for at least 4 methods. Instead, the problem is solved by doing doing a manual IL code injection and relying on the fact that CIL will automatically cast the arguments to the needed value.

Lastly, the patch uses `ChangeAccess` method provided by Cecil.Inject to make some of the private fields public. That is done because Maid Fiddler needs to change some of the values of some structures which are impossible to edit using Reflection without a risk of creating a data race.

### CM3D2.MaidFiddler.Sybaris.Patcher
The dynamic patcher contains the same code as the static patcher, but with a few exceptions. Those are:
* The assembly's name must end with Patcher. Otherwise Sybaris will not use it.
* The `MaidFiddlerPatcher` class is static and does not extend any other classes.
* No patch-state checks are done because they are not needed (the patcher assumes we always patch a clean version of Assembly-CSharp.dll).
* The assemblies that need to be patched are specified in `TargetAssemblyNames` array.
* The hook assembly is loaded in the `Patch` method.
* There **must not be** any references to Assembly-CSharp.dll. That means that, for instance, `GetMethod` calls that search for a method by parameters must be replaced with its string alternative.
* There are no logging methods because Sybaris doesn't have a console to log the patching information to.

### General patcher guidelines
To wrap up, here are main things to consider when working on the patcher:
* **Minimize the number of hooks.** Consider if there is already a hook that solves the problem or if the problem can be solved otherwise. Prefer adding more calls to the same hook method than creating a hook for each method separately. That way `CM3D2.MaidFiddler.Hook` will be compact and there will be a small chance of making a "broken" hook.
* **Prefer using Cecil.Inject** to writing raw IL injections. Cecil.Inject makes sure the injection is valid and will provide exact information on possible errors.
* **Log every injection/modification.** If an issue occurs during patching, locating the issue will be much easier.
* **Update both static and dynamic patchers.** Make sure both patch the exact same things.
* **Increment the version every time** you update the patcher.

## CM3D2.MaidFiddler.Plugin overview  
The core of Maid Fiddler is the plugin project itself. The plugin contains the code for the GUI, its logic, the CM3D2/Unity Engine data wrappers and event handlers for the events defined in CM3D2.MaidFiddler.Hook.

This overview covers how Maid Fiddler's GUI is initialized and disposed of, how the GUI logic is (roughly) performed, how Maid Fiddler changes and reacts to changes in CM3D2. In addition, some other important concepts, like logging, error asserting and version checking are mentioned.

Note that all the detailed implementation is found in the source code itself. This part is merely to point out the basic structure.

### The tool's lifespan during runtime
Maid Fiddler uses UnityInjector mainly to launch itself when the game starts. The launching is performed in `MaidFiddler` class that is basically a `MonoBehaviour` with UnityInjector-specific code, like configuration loading. The lifespan of Maid Fiddler can be thus described in the following steps:  

0. Perform patch verification.
1. Load the configuration file and parse it (done in `LoadConfig` method). If parsing fails for some variable, load the default value for it (the defaults are specified in the beginning of `MaidFiddler` class).
2. Create a thread for the GUI.
3. Poll keyboard for the key combination to open the GUI (done in `Update` method).
4. Open the GUI (either creates an instance of the GUI or opens it) if the key combination has been pressed.
5. Poll for changes in the maid lists (done in `Update` method) and perform normal Maid Fiddler operations.
6. Dispose of the GUI when not needed (either an error occurred or the game is closing).

While configuration loading and parsing is rather a trivial task, one must separately mention patch verification, the usage of `Update` methods provided by `MonoBehaviour` and the disposal of the plugin resources.

#### Patch verification
The execution of Maid Fiddler's code starts from the `Awake` method in `MaidFiddler` class. The very first thing that is done is patch version checking (using `CheckPatcherVersion` method from `FiddlerUtils`). The method checks that Assembly-CSharp has the `MaidFiddlerPatched` attribute (from CM3D2.MaidFiddler.Hook) on the `Maid` class and that the version of the patch is inclusively between `MaidFiddler.SUPPORTED_PATCH_MIN` and `MaidFiddler.SUPPORTED_PATCH_MAX`. If the previous check fails, Maid Fiddler displays an appropriate warning message and destroys its `MonoBehaviour`.  
For more information on the patch verification refer to the previous overviews.

Important things to remember:
* **Change patcher version** every time its functionality is altered.
* **Remember to keep the supported versions up to date** with the patcher.

#### Creating the GUI and updating maid list
The GUI itself is created in its own separate thread. That way Maid Fiddler does not interfere with the game when not needed -- game event handling is done with the hook events. Every operation that requires Maid Fiddler's `MonoBehaviour` to communicate with the GUI should be done asynchronously.

Currently Maid Fiddler GUI uses `MonoBehaviour` to perform two main operations: updating the list of loaded maids and updating the GUI after a hook event has been raised. The former is done in the `Update` method and is there because that way Maid Fiddler can react to changes in any events -- otherwise one would have to identify each method that possibly changes the layout of loaded maids and add a hook to it. The latter function is done in `LateUpdate` method and is used to prevent possible data races when values change. If the hook events were processed just as they came, there would be a small chance that CM3D2 could edit the same property at the same time Maid Fiddler would do so, thus causing a data race. That is why all GUI and hook event updates are instead queued and performed after the game's logic.

A few notes regarding maid lists and event queues:
* Since using event queues should prevent data races, some changes in the GUI or the game are not immediate.
* The concept is not final and probably should be changed. The proposed changes are the following:
    - Replace maid list updating with hooks to methods that change loaded maids. The less the GUI is connected to the `MonoBehaviour`, the better.
    - Disregard the data race and do immediate GUI updates. Might cause desynchronization, though.
    - Keep the event queue and instead replace patching of `MaidParam.status_` with using Reflection in the plugin. That way it would be possible to build the solution in one pass.

#### Disposal of resources
Albeit being in a separate thread, Maid Fiddler still depends on the game's main message loop and its thread -- as witnessed by the usage of `Update` and `LateUpdate`. The dependency is also used when closing the GUI and disposing of the resources it uses. Said dependency on the main thread is due to having Maid Fiddler as a plugin instead of as a standalone application. One of the side-effects of having this dependency is that failing to properly dispose of the plugin may cause in game crashing on close. Of course, the problem is merely cosmetic: no important data is lost when the game is closed, but having an error message may be interpreted wrongly by some end-users. That is why it is important to handle Maid Fiddler's resources and properly destroy the GUI on close.

Since Beta 0.6, Maid Fiddler should cause less crashes on disposal, but issues may still arise. The real reason is still unknown to me, but I suspect that the crashes are caused by somewhat poor thread synchronization (which on one hand should not be the issue, since inter-thread methods are called using asynchronous invoking, but on the contrary Mono itself may be to blame). All in all, fixing this issue is one of the more minor priorities.

To summarize, remember the following when working with the plugin to ensure the plugin is destroyed properly:

* Maid Fiddler has its own override of `Close` method that should be called when closing the GUI.
* If you add new hook event handlers, remember to **remove them when the GUI is closing**. This is done in `RemoveHookCallbacks` method found in `MaidFiddlerGUI.Hooks`.
* Call methods between threads asynchronously. Since CM3D2 uses Mono that supports .NET Framework 3.5, you can do that by using `BeginInvoke` method (or the `InvokeAsync` helper method found in `GUIHelper`).
* Even though the GC should take care of most of resources, manually disposing of some of them might actually help.

### Structure of the GUI
The GUI is the main part of Maid Fiddler and is located in the `MaidFiddlerGUI` class. Since the GUI has a lot of components and the logic related to it, the class itself is divided into multiple partial classes. (Almost) All the partial classes follow the naming convention `MaidFiddlerGUI.*.cs` where `*` is a tag that gives an idea of what methods or fields the part contains. Below is a list of current GUI parts and what methods they contain.

| Class tag | Basic description |
| --------- | ----------------- |
| No tag | Contains the constructor that initializes all the other parts of the GUI. Also has generic methods to render the maid list and manage some of the GUI. |
| `Cheats` | Contains the cheat methods |
| `Classes` | Contains methods for maid/yotogi classes tab (tab initialization and update logic). |
| `Controls` | Generic methods to create/initialize basic text boxes/check boxes for appropriate `MaidChangeType`/`PlayerChangeType` values. Also methods to handle setting/updating those fields. |
| `Designer` | Initializes the GUI and its general components. Generated by Visual Studio and is not really meant to be edited by itself.
| `Game` | Methods for initializing and handling "Game and salon" tab. |
| `Hooks` | Event handlers for the hooks specified in CM3D2.MaidFiddler.Hook. |
| `Info` | Methods for initializing and handling "General maid info" tab. |
| `Maids` | Contains methods to handle loaded maids list. Mainly maid comparison, reloading and updating. |
| `Misc` | Method for initializing and handling "Propensity and features" tab. |
| `Player` | Methods for updating player values (Just like `Maids`, but for player). |
| `Skills` | Methods for initializing and handling "Skills" tab. |
| `Stats` | Methods for initializing and handling "Maid parameters" tab. |
| `Work` | Methods for initializing and handling "Work" tab. |

In addition to those, there is also `GUIHelper` that has a few additional helper methods.

While the structure of different partial classes vary, most of them (especially for separate tabs) are almost the same:

* A method to initialize the components and insert the right translations using the `Resources` class. This name is usually named `Init<TabName>` where `<TabName>` is the name of the tab.
* Method(s) to handle the events when a user (or the game) changes the value within a control.

Only one important piece of advice can be given: put the functionality in appropriate classes. That way finding the methods should be really easy.

### `MaidInfo` and `PlayerInfo` wrappers
As mentioned before, Maid Fiddler has its own wrapper classes for maids (`MaidInfo`) and the player (`PlayerInfo`). The structure of both is roughly the same: both contain methods to get in-game values and update the GUI, methods to set in-game values specified by user through the GUI, references to the maid/player objects and dictionaries that map different `MaidChangeType`/`PlayerChangeType` to aforementioned setters/getters. In addition to those, `MaidInfo` also contains value locks for a certain maid.

#### About value updating
You may notice that the different GUI tabs have some kind of special boolean values that determine when the GUI calls the appropriate value setter from either `MaidInfo` or `PlayerInfo` (for instance one of those boolean values/lists is `valueUpdate` located in `MaidFiddlerGUI.Info`). Those boolean switches are crucial to prevent infinite loops of GUI updating and setting in-game values. To understand those boolean switches, here are the basic events of a single GUI component in Maid Fiddler:

1. Wait for user input.
2. If the in-game value is changed by the game, and appropriate method in `MaidInfo` or `PlayerInfo` is called to update the value in the component.
3. If the value in the component is updated (either by user or Maid Fiddler itself), an appropriate `MaidInfo` or `PlayerInfo` method is called to update the in-game value.

You may notice there an issue: event 3. causes event 2. to happen and vice versa, creating and infinite loop. To prevent this, the GUI components have a special boolean switch, which can be either `true` or `false`. When event 3. occurs, the component that is being updated checks the value of its own switch: if set to `true`, it means that event 3. was caused automatically by event 2. and thus the component does not call the setter method from `MaidInfo` or `PlayerInfo` and instead sets the switch to `false`; instead if the switch is `false`, the setter method is called.  
On the contrary, when event 2. occurs, the updater method in `MaidInfo` or `PlayerInfo` sets the appropriate switch to `true` before setting the value and sets it back to `false` after completing the task.

Finally, here are some notes on what should be remembered and what should be "fixed":

* If you create a new controller, remember that it has an appropriate switch implemented. Otherwise it might cause the aforementioned infinite event loop.
* Currently some boolean switch implementations are inconsistent and should be fixed.

### Summary and suggestions

Here is a brief summary and some notes on what could be fixed or reimplemented:

* **Remember logging!** Logging is done with the `Debugger` class provided by Maid Fiddler. In order to see the debugger logs, build Maid Fiddler with the "Debug" build setting. Since Mono (at least in Unity) doesn't allow to hook JIT debuggers (at least Visual Studio ones) in itself, logging onto the debugger console of UnityInjector is crucial in finding errors.
* **Use `Debugger.Assert` in error-prone parts!** Maid Fiddler provides its own `Assert` method that takes a delegate and executes it. If an exception is thrown, Maid Fiddler will create an error log. Use this method whenever you are dealing with code parts that might break easily (either because of new CM3D2 versions or users' "stupidity").
*  **Dev note:** Currently `MaidInfo` are quite memory-heavy, since one is created for each maid and each wrapper creates its own large delegate list to handle value updates. Another possibility would be to create a one single giant wrapper class for all parameter updaters which would the in turn call appropriate updaters for the selected `MaidInfo`. That way instead of having multiple dictionaries that map `MaidChangeType` to a certain method in a certain `MaidInfo` there would be only one such static dictionary. On the other hand that would require to increase the number of updater methods by almost two times (one static method for the dictionary, another for a single `MaidInfo`).