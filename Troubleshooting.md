# Failed to load vertex shader
This error occurs when a nested folder is created during extraction of the skin.

The folder structure should be as follows:

```
USC > skins > Nightfall > ...skin files (audio, backgrounds, fonts, etc. folders)
              ^^^^^^^^^
```

If instead the folder structure is as follows, remove the nested `Nightfall` folder:

```
USC > skins > Nightfall > Nightfall > ...skin files (audio, backgrounds, fonts, etc. folders)
              ^^^^^^^^^^^^^^^^^^^^^
```

For proper installation, please see the [installation guide](https://www.youtube.com/watch?v=Hqxcwzge06I).


# Game not updated
The following error messages may appear if your USC version is out-of-date:
* `gameplay.lua: Attempt to perform arithmetic on a nil value (field 'xOffset')`
* `common.lua: No such file or directory`
* `settingswheel.lua: No such file or directory`

## Solution
###### You can update your game by **either**:
* Running `updater.exe` in your USC folder:

![](https://images2.imgbox.com/cb/00/r4PLZPVm_o.png)

**OR**

* Heading to the USC repository [**here**](https://github.com/Drewol/unnamed-sdvx-clone), and downloading and installing the latest _Windows build_. Do **not** download the latest _release version_.

![](https://images2.imgbox.com/68/61/5oj45TGm_o.png)

![](https://images2.imgbox.com/b2/d9/T6hdkgQ8_o.png)

Following this solution, you will want to copy over your charts, config, and scores if this is not your first time installing USC:

![](https://images2.imgbox.com/de/92/ZdbD2Lau_o.png)

###### If after following either solution, you encounter this message when opening your game:
* `The code execution cannot proceed because VCRUNTIME140_1.dll was not found. Reinstalling the program may fix this problem.`

Head to this Microsoft support page [**here**](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads), and download and install the following:

![](https://images2.imgbox.com/fb/6d/bEJ0YzQe_o.png)

## Still having trouble?
Open a new issue for this repository [here](https://github.com/Hoshikara/Nightfall/issues/new) or contact me on Discord: hoshikara


