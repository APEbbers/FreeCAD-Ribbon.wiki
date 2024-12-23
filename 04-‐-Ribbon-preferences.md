<img src="https://github.com/user-attachments/assets/b8a1f0ef-fa7a-45e1-a16a-717618066cc3" height="500">  
  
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
1. You can currently set the tab style to Icon + Text or text only.
1. The size for the small, medium and large buttons.
1. Enable text for the buttons per size
1. Set a maximum number of columns per panel. The commands that are beyond these columns, will be added to a pulldown menu:
   <img src="https://github.com/user-attachments/assets/6f235534-650d-4fcc-80d9-243d59b1ab9c" height="200"> 
1. Select a stylesheet for the ribbon. Standard is "default.qss" selected, but you can create your own stylesheet.
  
### Navigation settings
<img src="https://github.com/user-attachments/assets/7fa02ba5-8269-4fdc-ad4d-5f5f46f9b320" height="500">  
  
 Here you can set the following settings:
- Scroll speed for the mouse wheel
- Scroll speed for the scroll buttons

### Miscellaneous
<img src="https://github.com/user-attachments/assets/524d7e49-ef88-42b6-af2b-af8e78dc9f79" height="500">  
  
On this tab, you will find settings that are not categorized.
You can set: 
- The preferred view panel:
  - Individual views panel
  - View panel (based on the classic FreeCAD views toolbar
  - Views panel (FreeCAD Ribbon specific design, created as a new panel) 
- The use of a standard "Tools" panel.  
  
_Notes:_
1. After unchecking "Use standard Tools panel", you have to remove the panel from the "New panels" tab in the layout menu.  
1. The Tools and Views panel can be changed afterwards. Only when the panels are removed, they will be recreated on the next startup.