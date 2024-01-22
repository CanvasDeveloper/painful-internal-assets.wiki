Utility for creating timers. Simply create a variable of type AutoTimer, initialize it with a new() and use .Start(time, loopable) to start counting.  Events and public variables can be accessed to create customizable behaviors.

  [Auto Timer Utility](#)
  
  - Last Released: August 18, 2023
  - Last Version: 1.0.0
  - Namespace: PainfulSmile.Runtime.Utilities.AutoTimer
  - Dependencies: none
  - AssetStore dependencies: none
  - Unity dependencies: none
  - Used for samples: none

## Explanation ##
The system's main class is AutoTimer, which is responsible for creating the manager and storing the time values. Use the `OnExpire` event to create an algorithm when the time runs out or `OnUpdateProgress` to get the current timer values. To start use `.Start()`, and to stop use `.Kill()`.

## How to use ##
1. Download and import the package from onedrive link;
2. Create a variable of type `AutoTimer` and initialize it with a `= new()`
3. Use .Start(time, loopable) to start counting.

## Change Log ##

## `[ 1.0.0 ] - 2023-06-19`
```
Added 
- Initial version

Know issues
- None
```