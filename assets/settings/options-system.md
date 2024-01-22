A simple and easy to use options system that allows you to quickly start a new project with resolution, vsync, mouse sensibility and other options included, already has a save system based on PlayerPrefs.

  [Options System Download](#)
  
  - Last Released: July 03, 2023
  - Last Version: 1.0.0
  - Namespace: PainfulSmile.Runtime.Systems.OptionsSystem 
  - Dependencies: [PainfulSmileCore](https://github.com/CanvasDeveloper/painful-internal-assets/-/wikis/assets/core/painfulsmile-core)
  - AssetStore dependencies: none
  - Unity dependencies: Cinemachine
  - Used for samples: none


## Explanation ##
The main script of the system is the `OptionsManager`, a singleton that is basically responsible for initialize already saved or default options, integrate the save system, and notify other scripts that some option has been changed by sending the type and its new value. 

To create a new option, you must add to the `OptionType`enum a new type, and add to `OptionSaveSystem` a new reference in the `StorePlayerPrefsKeys` method together with a string key, after that initialize it in the options manager with a default value, you can create this using scriptables. 

For a script to receive a value, you can implement the `IReceiveOptionValue` interface and register in the `OnUpdateOptionValue` event of the OptionsManager.

## How to use ##
1. Download and import the package from onedrive link;
2. Place the `OptionsManager` prefab in the main/initialization scene
3. Put the UI prefab `UIOptionsPanel` in the same scene as the options manager if you want to test it quickly.
4. (Optional) Change the `UIOptionsPanel` prefab according to your project.
5. (Optional) Add in your cinemachine camera the component `CinemachineFovController` in case you need a field of view controller. 

## Change Log ##

## `[ 1.1.0 ] - Unreleased`
```
Added
- Frame rate limit support
- Quality settings support
- Post processing Toggle support
- Create a base class for the IReceiveOptionValue interface to make the creation of new options more user-friendly.

Changed
- Change the responsibility of the options manager to only update and trigger saving of values, removing from it for other scripts the options of vsync, resolution and fullscreen. 

```

## `[ 1.0.0 ] - 2023-07-03`
```
Added 
- Initial version

Know issues
- When the manager is in the same scene as the UI, the "OptionsToggle" and "ResolutionDropdown" scripts when registering to an event during OnEnable, results in a NullReferenceException
```
