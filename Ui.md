# CKLib UI Main System
## Version 1.043
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [UI](https://github.com/CraftKontrol/CKUI/wiki/Ui)

This module is used in the CKLib UI system to handle the main UI.
It manages UI modules dynamically based on the current project state.
The top menu is built automatically from the CKUI modules found in the project.

## Perform mode
The **Perform** tab of the top menu hides the UI panels and shows the **Perform** button (Windows only).
Open the output window first (Output tab), then press the button:

- the output window comes to the front and takes the focus,
- the mouse is hidden and locked inside the output monitor, so no click can take the focus away from the show,
- *Escape* no longer closes the output window,
- the lock and the focus are checked every 10 frames and put back if Windows drops them (Alt+Tab, notification...).

Press **F5** to release the mouse and come back to the control window. The mouse is also released when TouchDesigner closes.

Several outputs can be open, but only one is protected: choose it with **Protected Output** (0 = the first one).

## Troubleshooting
- **The Perform button does nothing:** the output window is not open. Open it in the [Output](https://github.com/CraftKontrol/CKUI/wiki/Output) tab.
- **The mouse is stuck on the output:** press F5.

## Parameters
Each color has four parameters, with the suffix r, g, b and a.

| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Maincolor|RGBA| Main color of the buttons and menus |
|Maincolorselect|RGBA| Color of the selected buttons and menus |
|Bordercolor|RGBA| Color of the borders |
|Bgcolor|RGBA| Background color |
|Textcolor|RGBA| Color of the labels |
|Textcoloron|RGBA| Text color of a button when On |
|Textcoloroff|RGBA| Text color of a button when Off |
|Protectedoutput|Int| Perform page: output protected by the Perform mode, the first one is 0 |
