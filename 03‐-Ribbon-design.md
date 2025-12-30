When clicking on the button "Ribbon Design" in the Application menu, a Ribbon Design dialog will show up.  
Please be aware that in order to get all the commands per toolbar and per workbench, all workbenches need to be loaded. This will result in a loading time of the menu. It can take a minute or two.
  
The dialog will modify the "RibbonStructure.json" file which is used to store the design of the ribbon UI.
  
### The UI
<img src="https://github.com/user-attachments/assets/8e5949ee-13cd-4538-bdcc-deb8b693cf3b" height="500">  

The Ui is divided in 5 main sections:
* The button to generate or update the data file
* The tab bar
* Reset and restore buttons
* Dialog buttons
* Help button
  
<ins>Create or update the data file</ins>  
In previous versions of the FreeCAD Ribbon, every workbench had to be activated during opening of the Layout dialog. This resulted in a long loading time. Now the first time the Layout dialog is opened, a datafile is generated which stores all the information needed to show all the commands with their icons. With this datafile activating every workbench is no longer needed, which reduces the loading time of the dialog.
  
Press the reload button when an update is needed.

<ins>Tab bar</ins>  
With the tab bar you can select the different tabs
  
  
<ins>Reset and restore buttons</ins>  
The restore button is used to restore the current "RibbonStructure.json" to a previous version. For this the backup function needs to be enabled.
With the reset button you can reset the ribbon to the initial design. For this the file "RibbonStructure_default.json" is used. See chapter "Scripts"on how to create your own "RibbonStructure_default.json" file.
  
  
<ins>Dialog buttons</ins>  
The update button updates the "RibbonStructure.json" without closing the dialog.  
The cancel button closes the dialog without updating "RibbonStructure.json".  
The close button updates the "RibbonStructure.json" and closes the dialog. When changes are made, a dialog will be shown to ask you to restart FreeCAD.  
This is the same dialog used with the addon manager.  

<ins>Help button</ins>  
This button opens the home page of this wiki in your default browser.
  
### The initial setup
<img src="https://github.com/user-attachments/assets/d5060138-5cc7-4bb1-be8e-45f30b4be84d" height="500">  
  
<ins>Import/Export functions</ins>  
On the top left you find the functions to import and export the ribbon design file. This is the file "RibbonStructure.json". There are currently 5 functions:
- Import an entire layout.
- Export the current layout.
- Import custom panels.
- Import dropdown buttons
- Import layouts for specific workbenches  

The file from which the import is done, can be either a complete RibbonStructure.json file or a json file that contains only the data that needs to be added or updated.

<ins>Set the initial position of custom panels</ins>  
When you create a custom panel, its position is initially put at the end (right side) of the ribbon. Here you can set the position to the left if desired. 
  
_Note: This is only the initial position. After you have changed its position in the ribbon design tab, you have to change its position from the design tab always._

<ins>Set the default size of the buttons</ins>  
You can set the button size for the buttons for:
- Every workbench
- Specific workbenches
- Specific panels.
The section in the middle is used to set the icon for the workbenches. Select any workbench or "All". On the top set the dropdown button to the desired size and press generate.

On the right you can select any panel, select the desired size in the dropdown button and press generate.
  
### The quick access toolbar
<img src="https://github.com/user-attachments/assets/d2d67cb9-82e8-4558-9d97-affeeb2f76e6" height="500">

<ins>Filter area</ins>
The filter area can be used to shorten the list of commands. This can be helpful when searching for a command.  
  
<ins>Add commands to the quick access toolbar</ins>  
On the left you will see all commands with an icon that are present in FreeCAD. You can select multiple commands and add them to the list on the right by clicking on the right arrow. If you select a command on the list on the right and click on the left arrow, you remove the command from the quick access toolbar.  
You can sort the commands on the quick access toolbar by select a command and click on the up and down arrows.
  
### Exclude panels  
<img src="https://github.com/user-attachments/assets/93560ef9-a105-43aa-b72b-37f871d4db8c" height="500">

It is important to understand that all panels are based on FreeCAD toolbars. (Except for custom panels)
This tab will show a list of panelss which can be excluded from being used for the ribbon.

<ins>Filter area</ins>  
The filter area can be used to shorten the list of panelss. This can be helpful when searching for a command.  

<ins>Exclude panels</ins>  
You can exclude panels by selecting one or more panels from the list on the left.  
Click on the right arrow, to exclude the selected panel(s).
Select an excluded panel and click on the left arrow, to include the toolbar again.

### Include workbenches
<img src="https://github.com/user-attachments/assets/9bcafc02-c11f-491b-b792-a279873595f0" height="500">

<ins>Include workbenches</ins>  
You can include workbenches by selecting one or more workbenches from the list on the left. Click on the right arrow, to include the selected workbench(s).
Select an included workbench and click on the left arrow, to exclude the workbench again.

### Combine panels
<img height="500" alt="Screenshot_20251230_202328" src="https://github.com/user-attachments/assets/8b8dd4e6-6380-4628-8322-a1ac6fa8150b" />


This is one of two methods to create custom panels. With this method you can create your own custom panels by combining panels. This can be useful when a workbench has a few panels with only one or two buttons.  
Combined panels are workbench specific. It is not possible to mix panels from different workbenches into one panel.
However, custom made panels are included. So you can create a custom panel with the normal FreeCAD toolbar UI. This toolbar is then also included in the ribbon as a panel.  
  
<ins>Combine panels</ins>  
To combine panels, take the following steps:
1. In the top dropdown select "new". The left and right list will be cleared.
1. Select a workbench in the second dropdown. On the left the toolbars of this workbench well be shown.
1. Now select one or more panels and click on the arrow pointing to the right. On the right all the commands of these toolbar will be shown.
1. On the right you can select a command and use the up/down arrows to change the position of the command. (This can also be done in the Ribbon design tab)
1. In the input box, enter a name for your panel. Click on the "add" button to add your panel.
The panels which are replaced by this combined will not be used by the ribbon.
  
<ins>remove a panel</ins>  
You can remove a panel, by selecting it in the top dropdown and click on the "remove" button.
  
### Create dropdown buttons  
<img src="https://github.com/user-attachments/assets/5e535cef-6b13-45c4-9565-6433e421df90" height="500">  
  
From version 1.5.0 onwards it is possible to create your own dropdown buttons.  
The dropdown buttons can be used with the quickaccess toolbar and with the custom panels based on commands
  
<ins>Create a dropdown button</ins>  
To create dropdown button, take the following steps:
1. On the top right corner select "New". The list with commands for the dropdown command will be cleared.
1. Select any command from the left list and click on the arrow pointing to the right. 
   On the right all the commands for the dropdown button will be shown.
1. Enter a name for the dropdown command in the field above the list with the commands
1. Press "Create/update dropdown button". The dropdown button is now stored and added to every list with commands across the dialog.  
  
<ins>remove a dropdown button</ins>  
You can remove a dropdown button, by selecting it in the top right dropdown and click on the "remove" button.
  
### Create new panels  
<img src="https://github.com/user-attachments/assets/0f1ee480-7db1-4106-89d7-ca82ae71313a" height="500">  
  
This is the second method to create a custom panel. This method is very similar to the first method. Only instead of adding panels, you can add a command from a list of commands. These panels can mix command from any workbench and can be used globally.
  
<ins>Combine panels</ins>  
To create a panel, take the following steps:
1. In the top dropdown select "new". The right list will be cleared.
1. Select a workbench in the second dropdown. The panel will be added this workbench. 
   If you select the global workbench, the panel will be added to all workbenches.
1. Now select one or more commands and click on the arrow pointing to the right. On the right the commands will be shown.
1. On the right you can select a command and use the up/down arrows to change the position of the command. 
   (This can also be done in the Ribbon design tab)
1. In the input box, enter a name for your panel. Click on the "add" button to add your panel.
  
<ins>remove a panel</ins>  
You can remove a panel, by selecting it in the top dropdown and click on the "remove" button.
  
### Ribbon design
<img src="https://github.com/user-attachments/assets/9ed6f3cf-6e83-4030-beef-a48681d59383" height="500"> 

Here you can design your ribbon for each workbench that you have installed. On the left part of the dialog, you can change per panel the following:  
- Set the size of the command button to small, medium or large  
- Enable or disable a command button  
- Change the text for the command  
- change the position of the command  
- add separators to organize your commands  

On the right part of the dialog, you can change the order of the panels.
When selecting a toolbar in the second dropdown, you can also check "Icon only". This toolbar/panel will then show commands with icons only. despite what setting is set in the preference dialog.  
Important to understand is that is function is based on the name of the toolbar/panel. This means that a panel with the same name in another workbench will also show commands with icons only.
