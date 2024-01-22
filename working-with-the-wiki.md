## How to add a new package

You need to clone the internal asset repository to add or update the package, and the wiki repository to update the documentation. let's go!

- Clone internal assets [project](https://github.com/CanvasDeveloper/painful-internal-assets) with HTTP or SSH
- Clone internal assets [wiki](https://github.com/CanvasDeveloper/painful-internal-assets/-/wikis/git_access) with HTTP or SSH

**NOTE: You don't need gollum to edit the markdown pages, only the visual studio code with the extension, and some git GUI to upload to the repository, the link is above only to have access to the HTTPS and SSH codes.**

You will need a few steps:
`Exporting`, `refactoring`, `validation`, `export to drive` and finally `documentation`.

### Exporting
 In the source project you should export a .package of the system or functionality you want to add to the internal assets.

```
1.Right click on the folder or asset > Export Package...
2.Not Include dependencies, sometimes the unity may end up tagging other folders, place manually when exporting.
```

- Use `<asset-name><version>.package` to packages files, for example: `MyAwesomeAsset1.0.0`
- Import the package into the internal assets unity project

### Refactoring
This package should have as few dependencies as possible that require other packages, so when it is imported it is expected that some errors may occur, and refactoring the code to look for couplings and dependencies will be necessary, but if the namespaces are applied correctly, they will help you in this process. The only exception to this rule is `painfulsmile.core`, packages may depend on it, but don't use it unnecessarily. 

During this step and the validation, use the gitflow pattern for the repository, and it is of **extreme importance** that when finishing, use the tags for better version control, with the asset name and version, for example: `my-awasome-asset-1.0.0`

### Validation
After refactoring, testing what has been refactored is essential, this will help avoid possible errors and speed up the workflow when importing into real projects.

### Export to drive and documentation
When you have completed the steps above, you can create a new `.package` following the same name rule in exporting step, upload it to awesomedrive, and finally update the wiki page using the defaults mentioned [here](https://github.com/CanvasDeveloper/painful-internal-assets/-/wikis/assets/core/default-asset-page).

## How to use markdown
Markdown is the markup language that was used to create the wiki pages, it is versatile and simple to use. In this documentation step I really encourage the use of Visual Studio Code + the ["Markdown All In One" extension](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one), you can access the markdown documentation [here](https://docs.gitlab.com/ee/user/markdown.html).

## Change log guide
- The latest version comes first.
- The release date of each version is displayed. For example:  `[1.1.0] - 2023-06-01`

### Types of changes ###
- `Added` for new features;
- `Changed` for changes to existing features;
- `Deprecated` for features that will be removed in upcoming releases;
- `Break` for features that are no longer working;
- `Removed` for features removed in this release;
- `Fixed` for any bug fixes;
- `Security` in case of vulnerabilities;
- `Optimized` for changes that affect the performance of the package;
- `Know issues` for bugs that were found in that version;

Always keep an `Unreleased` section at the top to keep track of new changes.
