A simple and easy to use audio system that allows you to quickly start a new project with audio included, it uses mixers to separate the channels, and already has a save system based on PlayerPrefs.

  [Audio System Download](#)
  
  - Last Released: June 16, 2023
  - Last Version: 1.0.0
  - Namespace: PainfulSmile.Runtime.Systems.AudioSystem 
  - Dependencies: [PainfulSmileCore](https://github.com/CanvasDeveloper/painful-internal-assets/-/wikis/assets/core/painfulsmile-core)
  - Unity dependencies: TextMeshPro
  - Used for samples: none

## Explanation ##
The main script of the system is the `AudioManager`, a singleton that is basically responsible for playing, updating and stopping all audio sources, as well as saving and set the volume of the mixers. 

To use the audio files, you need to create a `SoundData` which is a scriptable, and pass it as a parameter to various methods.

## How to use ##
1. Download and import the package from onedrive link;
2. Create sound data scriptable using scriptable path in [home page](https://github.com/CanvasDeveloper/painful-internal-assets/-/wikis/home) and configure it according to your needs.
3. Place the `AudioManager` prefab in the scene
4. (Optional) Put the prefab `AutoMusicPlay` in the same scene as the audio manager if you want to test it quickly.
5. (Optional) Inherit from the **AudioTriggerBase** script to create new triggers, or use existing ones.

## Change Log ##

## `[ 1.1.0 ] - Unreleased`
```
Added
- UI sound support
- Ambience sound support
- Ambience sound trigger
- Automatic lerp ambience sound support

Changed
- For 3d audio sources, create a prefab insted create a game object at runtime
```

## `[ 1.0.1 ] - Unreleased`

```
Added
- Create a function in AudioManager to stop all audio sources

Changed
- Refactoring AudioManager
- Refactoring AudioTriggerBase and triggers scripts
- AudioTriggerBase support more than one play type
```

## `[ 1.0.0 ] - 2023-06-16`
```
Added 
- Initial version

Know issues
- none
```