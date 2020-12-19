# Lua Errors
### Issues
The following error messages may appear if your USC version is out-of-date:
* gameplay.lua: Attempt to perform arithmetic on a nil value (field 'xOffset')
* common.lua: No such file or directory
* settingswheel.lua: No such file or directory

### Solutions
You can update your game by either:
* Running `updater.exe` in your USC folder:

![](https://images2.imgbox.com/cb/00/r4PLZPVm_o.png)

* Heading to the USC repository [here](https://github.com/Drewol/unnamed-sdvx-clone) for the USC repository, and downloading and installing the latest Windows build. Do **not** download the latest release version.


If after following either solution, you encounter this message when opening your game:
* The code execution cannot proceed because VCRUNTIME149_1.dll was not found. Reinstalling the program may fix this problem.

Head to this Microsoft support page [here](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads), and download and install the following:



