## Requirements
In order to install Maid Fiddler, the following libraries/programs are needed:
* CM3D2
* One of the following patchers
 - ReiPatcher 0.9.0.8+ ([**HongFire**](http://www.hongfire.com/forum/showthread.php/444566-ReiPatcher-General-Purpose-Net-Assembly-Patcher), [**GitHub**](https://usagirei.github.io/#!/downloads/reipatcher/main))
 - Sybaris 15117+ ([**Seesaawiki**](http://seesaawiki.jp/cm3d2/d/%b2%fe%c2%a4#sybaris))
* UnityInjector 1.0.4.0+ ([**HongFire**](http://www.hongfire.com/forum/showthread.php/444567-UnityInjector-Plugin-Powered-Unity-Code-Injector), [**GitHub**](https://usagirei.github.io/#!/downloads/unityinjector/main))
* Mono.Cecil (comes with ReiPatcher and Sybaris)
* Cecil.Inject 1.2+ ([**HongFire**](http://www.hongfire.com/forum/showthread.php/444581-Cecil-Inject-An-extension-to-Mono-Cecil-1-0-1), [**GitHub**](https://github.com/denikson/Mono.Cecil.Inject/releases))

## Getting Maid Fiddler
To get Maid Fiddler you can either

* Download the latest distribution from [**Releases page**](../releases) or
* Build the latest version from source. The guide can be found [here](./Working-with-source#building).

Versions prior to Beta 0.8c can be downloaded from [HongFire](http://www.hongfire.com/forum/showthread.php/445102-Maid-Fiddler-A-real-time-game-manipulator-BETA-0-8b?p=3716334#post3716334).

**Note:** The build available on HongFire might not be up-to-date. Either wait for the new builds to come out or build the tool yourself.

## Installation (ReiPatcher)
The file structure of Maid Fiddler for ReiPatcher is the following (folders are prefixed with `+`, contents of a folder with `|--`):

    +Patches
    |-- CM3D2.MaidFiddler.Patch.dll
    
    +Managed
    |-- CM3D2.MaidFiddler.Hook.dll
    
    +UnityInjector
    |-- CM3D2.MaidFiddler.Plugin.dll
    |-- +Config
        |-- MaidFiddler.ini
        |-- +MaidFiddler
            |-- +Translations
                |-- ENG.txt
                |-- [Other optional translation files]
            |-- +Images
                |-- no_thumbnail.png

**Note:** If you are building from source, you can find `ENG.txt` and `no_thumbnail.png` from the [Resources](https://github.com/denikson/CM3D2.MaidFiddler/tree/master/Resources) folder. There might be multiple UI Translations available -- in that case download both `ENG.txt` and the translation of your choice and place them into `Translations` folder.

The installation process is as follows (assuming the previous file structure)

1. Copy the contents of "Managed" folder into `<CM3D2 Install Directory>\CM3D2(x86/x64)_Data\Managed`
   * Choose x86 or x64 depending on the executable you use to play the game.
2. Copy the contents of "Patches" folder into `<ReiPatcher Install Directory>\Patches`
3. Copy the contents of "UnityInjector" folder into `<CM3D2 Install Directory>\UnityInjector`
4. Run ReiPatcher and make sure Maid Fiddler Patch was applied without errors
5. Run the game

## Installation (Sybaris)
The file structure of Maid Fiddler for Sybaris is the following (folders are prefixed with `+`, contents of a folder with `|--`):

    +Loader
    |-- CM3D2.MaidFiddler.Sybaris.Patcher.dll
    
    +Managed
    |-- CM3D2.MaidFiddler.Hook.dll
    
    +UnityInjector
    |-- CM3D2.MaidFiddler.Plugin.dll
    |-- +Config
        |-- MaidFiddler.ini
        |-- +MaidFiddler
            |-- +Translations
                |-- ENG.txt
                |-- [Other optional translation files]
            |-- +Images
                |-- no_thumbnail.png

**Note:** If you are building from source, you can find `ENG.txt` and `no_thumbnail.png` from the [Resources](https://github.com/denikson/CM3D2.MaidFiddler/tree/master/Resources) folder. There might be multiple UI Translations available -- in that case download both `ENG.txt` and the translation of your choice and place them into `Translations` folder.

The installation process is as follows (assuming the mentioned file structure)

1. Copy the contents of "Managed" folder into `<CM3D2 Install Directory>\Sybaris\Plugins\Managed`
2. Copy the contents of "UnityInjector" folder into `<CM3D2 Install Directory>\Sybaris\Plugins\UnityInjector`
3. Copy the contents of "Loader" folder into `<CM3D2 Install Directory>\Sybaris\Loader`

## Basic usage
Assuming the tool has been installed, you can use it in the following manner:

1. Run the game
2. Press `Keypad Enter+Keypad 0`
3. ???
4. Go crazy

Closing Maid Fiddler does not terminate it; the tool will stay in background until the activation key(s) has/have been pressed again.

Maid Fiddler closes completely when the game is shutting down.