## Does this skin work in portrait orientation?
This skin supports portrait orientation as of [`1.1.0`](https://github.com/Hoshikara/Nightfall/blob/main/CHANGELOG.md#110---may-17-2021).


## How can I change the thickness of the buttons?
`Settings` > `Visual` > `Distant button scale`

The recommended value for this skin is `1.8 - 2.2`.


## How can I enable backgrounds?
This skin does not include any backgrounds. If you want to use backgrounds from a different skin, simply replace the `backgrounds` folder with the `backgrounds` folder from the other skin.  
Be advised that gameplay elements may not appear as intended against a non-black background.


## How can I change the colors of the hit beams/lane lights?
Modify the `scorehit.png` image located inside the `textures` folder using an image editor.


## How can I change my profile picture?
Replace the image `avatar.png` located inside the `/textures/gameplay` folder. The new image must be either `PNG` or `JPG` format.

## The rainbow hit beam is shown for both `S-Critical` and `Critical` judgements, how can I make them separate?

Separate hit beam colors are only available when using the `develop` build of USC which can be downloaded [here](https://builds.drewol.me/develop/Game). You can copy over the game executable from the new game folder is avoid losing data.


## My volforce is at stuck at 0 or does not increase after completing charts, how can I fix this?
Only charts that exist in folders with names that contain either `SDVX` or `SOUND VOLTEX` (case insensitive) will count towards your volforce.  
- Examples of valid folder names:
`SOUND VOLTEX EXCEED GEAR`  
`SDVX EXCEED GEAR`  
`SDVX 6 EXCEED GEAR`  
`SDVX 6`  
`SDVX VI`  

- Examples of invalid folder names:  
`SOUNDVOLTEX EXCEED GEAR`  
`6 EXCEED GEAR`  
`VI EXCEED GEAR`  

If you happened to remove all songs from their folders after downloading, one solution is to create and place all songs in a folder named `SDVX`.

## Still have questions?
Open a new issue for this repository [here](https://github.com/Hoshikara/Nightfall/issues/new) or contact me on Discord: hoshikara
