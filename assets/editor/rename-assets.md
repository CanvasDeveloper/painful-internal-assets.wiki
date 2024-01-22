Tool to replace words in asset names by others, using string.Replace(). You can filter by texture, model or material.

**Caution: Make sure you commit to git or make a backup, this renaming is irreversible.**

  [Rename Assets Download](#)
  
  - Last Released: August 21, 2023
  - Last Version: 1.0.2
  - Namespace: PainfulSmile.Editor.RenameAssets
  - Dependencies: [PainfulSmileEditorCore](https://github.com/CanvasDeveloper/painful-internal-assets/-/wikis/assets/core/painfulsmile-editor-core)
  - Unity dependencies: none
  - AssetStore dependencies: none
  - Used for templates: none

## Change Log ##

## `[ 1.0.0 ] - 2023-08-21`
```
Added 
- Initial version

Know issues
- none
```

## How to use ##

1. Download and import the package from onedrive link;
2. Go to the editor tools tab mentioned on the home page, and select `Rename Assets`;
3. Choose the type of asset you want to rename by enum;
4. **Make sure you commit to git or make a backup, this renaming is irreversible.**
5. In the first field, enter the string you want to search for within the selected filter;
6. In the second field, enter the string you want to swap places with the selected string. **Note that if you leave it empty, it will be replaced by ""**;
7. Click on `"Generate"`, this will do the search and replace.