<img src="https://github.com/user-attachments/assets/5027a6a0-4f9d-4ac0-aea4-c961e057e6f9" height="600">  
  
The preference dialog consists of the following tabs:
- General
- Navigation
- Miscellaneous
The settings are not stored in the "RibbonStructure_default.json" file but in FreeCAD itself like all FreeCAD's own settings.  
You can find these settings under Tools -> Parameters

<ins>Dialog buttons</ins>  
With the close and cancel button you can close the dialog with or without saving your settings.

<ins>Reset button</ins>  
With the reset button, all values will be set to their default values.
  
### General settings  
There are two main group of settings:
1. Backup settings
1. Ribbon settings

<ins>Backup settings</ins>  
Standard the backup function is enabled. When enabled, every time you update the ribbon design, a backup version of "RibbonStructure_default.json" will be saved in the backup location. Standard this is the folder "Backup" in the location of the addon. You can change the location to another location.  
  
<ins>Ribbon settings</ins>  
Here you can set the following settings:
1. You can set the tab style with the following options: 
   1. Set tab bar to show tabs with icon with text, icon only or text only.
   1. Set the toolbar position for the quick access toolbar and right toolbar to either above the tab bar or inline with the tab bar
   1. Hide the window title bar
1. The size for the small, medium and large buttons.
1. Enable text for the buttons per size
1. Set the font size for:
   1. Menus
   1. Buttons
   1. Tabs
   1. Panel titles
1. Set a maximum number of columns per panel. The commands that are beyond these columns, will be added to a pulldown menu:  
   <img src="https://github.com/user-attachments/assets/6f235534-650d-4fcc-80d9-243d59b1ab9c" height="200"> 
1. Select a stylesheet for the ribbon. Standard is "default.qss" selected, but you can create your own stylesheet.
  
### Navigation settings
<img src="https://github.com/user-attachments/assets/78601c2d-7dad-4ecf-ac9e-955d768871dc" height="600">  
  
 Here you can set the following settings:
- Scroll speed for the mouse wheel
- Scroll speed for the scroll buttons  
The shortcut keys can be set with FreeCAD's customize menu.  

### Colors and Icons
![image](https://github.com/user-attachments/assets/c90d5928-08d3-45e3-a135-b7ef22866755)

You can set your own colors for:
- The borders of the buttons when you hover over them  
- The background of the buttons when you hover over them  
- The background color for the application button

You can also choose your own icons for:
- The scroll buttons of the tab bar  
- The scroll buttons of the ribbon  
- The overflow menu for extra command
- The icons for the pin button 

### Miscellaneous
<img src="https://github.com/user-attachments/assets/b8902508-f679-4935-9681-b3f3852fa1b0" height="500">  

On this tab, you will find settings that are not categorized.
You can set: 
- The preferred view panel:
  - Individual views panel
  - View panel (based on the classic FreeCAD views toolbar
  - Views panel (FreeCAD Ribbon specific design, created as a new panel) 
- The use of a standard "Tools" panel. (FreeCAD Ribbon specific design, created as a new panel)   
- You can enable overlay functions. Standard the Ribbon Overlay function is used.  
   - You can enable the original overlay function of FreeCAD.   
However, the original overlay function has compatibility issues. Enable this on your own risk.  
  This is also the reason that the pinbutton is removed when these functions are enabled.  
  _In case there is an issue, you can restore the default overlay function by adding a file named "OVERLAY_DISABLED" (No extension) in the folder of the_   
  _add-on._ 

### Ribbon commands
<img src="https://github.com/user-attachments/assets/5f5429bc-a224-4ca4-a4ed-c4ee14805ea5" height="300">  

The application menu, ribbon layout menu, ribbon preferences and the pin button are added as commands to FreeCAD.
Via the customize menu of FreeCAD you can apply shortcut keys to them. The default commands and their shortcut keys are:  
 - Ribbon_Menu          -> Shows the application menu (default: Alt+A)
 - Ribbon_Layout        -> Opens the Ribbon layout dialog (default: Alt+L)
 - Ribbon_Preferences   -> Opens the Ribbon preferences dialog (default: Alt+P)
 - Ribbon_Pin           -> Toggles autohide Ribbon (default Alt+T)
  
_Notes:_
1. After unchecking "Use standard Tools panel", you have to remove the panel from the "New panels" tab in the layout menu.  
1. The Tools and Views panel can be changed afterwards. Only when the panels are removed, they will be recreated on the next startup.