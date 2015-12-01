# WIP (Work In Progress)
This page is work in progress! Some parts may still change!

***

This page is intended for those who want to contribute to Maid Fiddler in the form of source-code. This page contains information on how to build from source and how to work with the source. 

## Table of Contents
1. [Building](#building)
    1. [Required assemblies](#requirements)
    2. [Assembly references](#assembly-references)
    3. [Building phases](#building-phases)
2. [CM3D2.MaidFiddler.Hook overview](#cm3d2maidfiddlerhook-overview)
    1. [Purpose](#purpose)
    2. [General hook structure](#general-hook-structure)
    3. [`MaidChangeType` and `PlayerChangeType` to automate patching](#maidchangetype-and-playerchangetype-to-automate-patching)
    4. [The Maid Fiddler Attribute](#the-maid-fiddler-attribute)

## Building
The solution files are included in the repository, but before compiling you must download and add a reference to some assemblies.

### Required assemblies
To successfully build Maid Fiddler from source, the following assemblies/executables are required
* CM3D2 core assemblies (Assembly-CSharp.dll, UnityEngine.dll)
* ReiPatcher assemblies (ReiPatcher.exe, ExIni.dll) (**Cannot be replaced by Sybaris!**)
* UnityInjector.dll
* Mono.Cecil.dll
* Mono.Cecil.Inject.dll

You can download the libraries/programs from the *Installation* section.

### Assembly references
Here is a table of what assemblies each of the projects in Maid Fiddler must reference.

| Project | Required assembly references (besides .NET assemblies) |
| ------- | ---------------------------- |
| CM3D2.MaidFiddler.Hook | Assembly-CSharp.dll, UnityEngine.dll |
| CM3D2.MaidFiddler.Patch | Assembly-CSharp.dll, Mono.Cecil.dll, Mono.Cecil.Inject.dll, ReiPatcher.dll, UnityEngine.dll, CM3D2.MaidFiddler.Hook |
| CM3D2.MaidFiddler.Plugin | Assembly-CSharp.dll, ExIni.dll, UnityEngine.dll, UnityInjector.dll, CM3D2.MaidFiddler.Hook |
| CM3D2.MaidFiddler.Sybaris.Patcher | Mono.Cecil.dll, Mono.Cecil.Inject.dll, UnityEngine.dll, CM3D2.MaidFiddler.Hook |

Note that `CM3D2.MaidFiddler.Hook` is also one of the required references. The reference is basically achieved by referencing the project, not the hook DLL itself.

### Building phases

The project must be built in two phases: the patcher building phase and the plug-in building phase. The reason for this is explained in the later parts of this page.

#### Patcher building
You may be able to skip this step if the patcher/hook haven't been changed.

1. Build the solution. If Assembly-CSharp.dll used by the compiler isn't patched, it will not build the CM3D2.MaidFiddler.Plugin project.
2. Use the fresh hook and the patcher DLLs to patch Assembly-CSharp.dll with ReiPatcher.
3. Replace the Assembly-CSharp.dll used by the compiler with the patched one.

#### Plugin building
1. Build the solution. It now should be able to also build the plug-in, since the compiler will use the patched Assembly-CSharp.dll.
2. If the plug-in has failed to be built, check the references and that the patcher building phase was performed successfully.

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