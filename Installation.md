# Contents

This mod consists of 
- one DLL ("Binoculars.dll") implementing the game logic
- one Unity AssetBundle ("binoculars.unity3d") containing the model and other assets.

Both are required!

The current version of both files can always be found under [Releases](https://github.com/WulfMarius/Binoculars/releases/latest)

# ModLoader

Using this mod requires the [ModLoader](https://github.com/zeobviouslyfakeacc/ModLoaderInstaller) (or a similar tool) for injection into the game. Install it according to its instructions before installing this mod.

# Prerequisites

This mod uses other infrastructure mods for proper integration. These need to be installed as well.
- AssetLoader, [version 1.0.2](https://github.com/WulfMarius/AssetLoader/releases/tag/1.0.2)
- ModComponent, [version 1.0.4](https://github.com/WulfMarius/ModComponent/releases/tag/1.0.4) (both DLLs!)

### DeveloperConsole
If you want / need to spawn Binoculars manually, you will also want [DeveloperConsole](https://github.com/FINDarkside/TLD-Developer-Console), but this is not a strict requirement.

# Installation

Copy "Binoculars.dll" and "binoculars.unity3d" into the "mods" folder (if you're using ModLoader).

When done, your "mods" folder should contain
- AssetLoader.dll
- binoculars.unity3d
- Binoculars.dll
- ModComponentAPI.dll
- ModComponentWrapper.dll


> ### Note:
> If you need more help finding the right files and folders to copy them to, try this [tutorial](https://github.com/WulfMarius/ModComponent/wiki/Installing-a-Mod).