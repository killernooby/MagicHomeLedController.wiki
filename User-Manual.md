# Overview
![Basic light control](https://github.com/killernooby/MagicHomeLedController/blob/master/Wiki/images/wiki-lights.png)  
1. In this list you can select the LED system you want to control. The information and controls for the LED highlighted in blue are shown in the right panel. The refresh button sends a signal on your local network for any compatible LED controller to respond. You may need to press the refresh button a couple of times before all your LEDs show up.  
2. In this area the controls for individual colors and warm white are accessible. The sliders and number box are linked are linked to the color( or warm white) indicated underneath. On the bottom of the color control area is a preview of the color[[¹|color-warning]]. You can also click in the area to open a color picker menu.  
3. In this area you have an on and off button. These will turn the lights on and off. The refresh button gets all settings from the LED controller and overwrites any displayed settings.
[¹](color-warning) Warning the color shown here can differ from the color output by your LED lights.
***
![Function List](https://github.com/killernooby/MagicHomeLedController/blob/master/Wiki/images/wiki-functions.png)  
1. Clicking any item in the list will activate the function immediately. 
2. This slider determines the speed of the function.
***
![Advanced Functions](https://github.com/killernooby/MagicHomeLedController/blob/master/Wiki/images/wiki-advanced.png)  
1. Clicking this checkbox activates Ambiance mode. During Ambiance mode the program reads the section of the screen as setup in area 2, determines the average color and sets the color of the LED to that color.  
2. In this area you can setup the area for the Ambiance mode. You can set the starting X-coordinate. The width of bounding box and the amount of pixels to skip(stride). A stride of 1 means no skipping. Similarly for the Y-coordinate. You can set the height and stride for Y as well. The show region checkbox allows you to check if you have set up the region you wanted the average color from.[[²|change-warning]]
3. In this area are some tools to help you determine which coordinates you need to input. If you enable the Mouse Tracking checkbox coordinates and color under the mouse are shown.
***
![Setting](https://github.com/killernooby/MagicHomeLedController/blob/master/Wiki/images/wiki-settings.png)  
1. In the text box you give the currently selected LED controller a custom name. Click save to confirm the name.
2. In this area you can setup the color tuning. Each base color modifier can be changed as needed. Clicking the button will change the modification method. Currently available methods are:  Addition and multiplication.[[²|change-warning]]  
[²](change-warning) If you change values used in Ambiance mode while it is running, the code running Ambiance mode may crash and need to be re-enabled manually.