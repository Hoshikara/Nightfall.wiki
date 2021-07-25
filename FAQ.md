### Does this skin work in portrait orientation?
This skin supports portrait orientation as of [`1.1.0`](https://github.com/Hoshikara/Nightfall/blob/main/CHANGELOG.md#110---may-17-2021).

***

### What do these things on the song select jacket mean?  
![jacket](https://images2.imgbox.com/e2/5c/BgSO31qU_o.png)

- Top left: the breakpoint if the chart is in your top 50 plays which is determined by volforce (read about this [here](https://bemaniwiki.com/index.php?SOUND%20VOLTEX%20EXCEED%20GEAR/VOLFORCE#VOLFORCE))
- Top right: the ranking of the chart if it is in your top 50 plays; your full list can be found in the `Player Info` screen accessible in the main menu
- Bottom: a graph that represents the chart's buttons per second (does not include holds or lasers) along with the peak buttons per second chart

***

### What do these smaller numbers on the results screen mean?  
![beststats](https://images2.imgbox.com/b4/43/8qEZJxsx_o.png)

These represent the best obtained for each corresponding stat, gathered from **all** of your scores. The values can be hovered over with your mouse to select the score from the score list that the stat belongs to.

***

### How can I change the thickness of the buttons?
In USC's settings under the `Visual` tab is a setting called `Distant button scale`; change the value of this setting.

***

### How can I enable backgrounds?
This skin does not include any backgrounds. If you want to use backgrounds from a different skin, simply replace the `backgrounds` folder with the `backgrounds` folder from the other skin.  
Be advised that gameplay elements may not appear as intended against a non-black background.

***

### How can I change my laser colors?
You cannot change laser colors using USC's built-in laser color picker. This is purely a design decision to utilize better looking laser shaders/textures.  
Instead, inside the `textures` folder is a folder named `laser_colors`; follow the instructions located inside this folder. Any colors not available here will have to be created by you using an image editor.

***

### How can I change the colors of the hit beams/lane lights?
Inside the `textures` folder is an image named `hitcolors`. This is a `4x1` px image where each pixel from left to right corresponds to `MISS`, `NEAR`, `CRITICAL`, and `IDLE` (button pressed with no object to be hit). Any of these pixels must be changed with an image editor.

***

### My volforce is at stuck at 0/does not increase after completing charts, how can I fix this?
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

