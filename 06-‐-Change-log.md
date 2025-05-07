## Version v1.9.x:
- The "Save and restore" add-on is added as an option to the install of this add-on.  
  This "Save and restore" add-on can be used to restore toolbars after disabling the ribbon  
  ![image](https://github.com/user-attachments/assets/beb2701b-be5f-404a-a691-69e15f2dd6d4)  
  See [https://github.com/APEbbers/SaveAndRestore](url) for more details.
- It is now possible to set toolbars to the left, right and bottom.
- a helpbutton is added to the preferences dialog 

  
<details>
<summary>Previous versions </summary>  

## Version v1.8.x:  
- The quickaccess toolbar and right toolbar are now placed above the tabbar as standard.  
  This results in more space for the tabbar. The titlebar is disabled, giving the Ribbon a modern look.  
  ![image](https://github.com/user-attachments/assets/b7c93bdb-e7e8-4e8b-a0b7-440e4963e411)  
  This design is similar to other programs with a ribbon design. It is possible to switch back to the previous arrangement in the preference menu.
- Shortcut keys are now set with FreeCAD's own customize menu. This way, all shortcuts can be set in one place. 
  For convenience, the customize button is added to the preference dropdown:  
  ![image](https://github.com/user-attachments/assets/53350207-990b-4798-b589-a0043d09557f)  
- Extra Ribbon commands are added to FreeCAD:  
  ![image](https://github.com/user-attachments/assets/6bdf8810-891c-4115-97bd-f4564457f5d3)  
  - Ribbon_Menu          -> Shows the application menu (default: Alt+A)
  - Ribbon_Layout        -> Opens the Ribbon layout dialog (default: Alt+L)
  - Ribbon_Preferences   -> Opens the Ribbon preferences dialog (default: Alt+P)
  - Ribbon_Pin           -> Toggles autohide Ribbon (default Alt+T)
- Commands from FreeCAD's own dropdown buttons are now included as separate commands. (A reload of workbenches is needed from the layout menu)  
  These commands can be used for new panels and custom dropdown buttons.  
  ![image](https://github.com/user-attachments/assets/fd86e3d7-f8ef-4506-8875-640d0e0adc9d)  
- When autohide is enabled for the ribbon, you have now the option to show the ribbon when hovering over the tabbar.  
- When Autohide is enabled for the ribbon, now the ribbon remains visible while clicking on a dropdown button.  
- The layout menu is updated for the combine panels and new panel tabs. These are now inline with the dropdown tab.  
  The "Add" button is now changed to "Create/Update panel" and is moved below the right list widget for a more logical order.   
  ![image](https://github.com/user-attachments/assets/eb881c3d-9b24-4d4c-a1bd-810dea61a3bb)
- The filter functions in the layout menu have been improved.  
- When an update is available, this will be shown in the menu. Clicking on the update button opens the add-on manager.  
- The loading dialog for workbenches is adapted from the SearchBar. Now when you click reload, you'll see a dialog with a counter.
  This makes it clearer, what is happening.  
- A notification is added to the menu, when you are using the develop branch.  
- The "about Ribbon UI" dialog has been updated:  
  - Text with version, branch and commit id is added. along with a "Copy to clipboard" button.  
  - a contributor's section is added._(Git needs to be installed)_  
- It is now possible to set the text size for:  
  - Menus
  - Buttons
  - Tabs
  - Panels
  
## Version v1.7.x:
- It is now possible to set the initial position for custom panels to left or right
- When hovering over tabs, the tabs will be highlighted similar as with buttons
- Tabs are now highlighted when activated.
- Tabs have now tooltips. especially useful when tabs are set to icon only  
  ![image](https://github.com/user-attachments/assets/3d84acd9-3d76-4127-bb3e-47688baaca9a)  
- The help menu is relocated to the right toolbar and extended with the Ribbon menus  
  ![image](https://github.com/user-attachments/assets/ffcf2f9d-6657-450b-ab8d-2bf6c8ebe027)  
- a preference button is added to the right toolbar with:
  - a button for FreeCAD preferences
  - a preference menu with the Ribbon setting menus  
    ![image](https://github.com/user-attachments/assets/40607a47-6209-449d-bd90-a68e0360f879)  
  - When using the ribbon overlay function, a button is added to the right toolbar  
    ![image](https://github.com/user-attachments/assets/2441ba1e-7f87-4fc0-9dfc-1eeb9ff2a3d5)  
- On macOS, the ribbon setting menus are added to the menubar.
- Font sizes are corrected. On certain screen sizes, the text was shown with the wrong font size.
- The ribbons overlay function is improved. Now the positions of the panels remain when overlay is toggled.
  
## Version v1.6.x: 
- It is now possible to set custom icons for:
  - Scroll buttons
  - Overflow menu button
  - Pin button
- It is now possible to set custom colors for:
  - Application button background
  - Button borders
  - Button color when hovering over
- Borders can now be disabled for buttons (except the application button).
- The application button is redesigned, simplified and has the same height as the other buttons on the quick acces toolbar.
  ![image](https://github.com/user-attachments/assets/e03bf78a-3ea1-471e-9d78-85e093098e39)
- The size for quick access toolbar buttons, tab bar and right toolbar buttons are now set by one setting.
- A shortcut key is added to the application menu. The shortcut key can be changed in the preference menu.
- Buttons can now be excluded by disabling them in the layout dialog under the ribbon design tab
- Text for large and medium size buttons can now be set to two lines by enabling wrapping.  
  ![image](https://github.com/user-attachments/assets/5074647c-091e-49f8-a6a6-7524327927c1)
- Large buttons with dropdown menus have now the arrow at the bottom:  
  ![image](https://github.com/user-attachments/assets/c9caaceb-a79a-481f-8f15-c1fbf02f0d70)  
- It is now possible to import a layout for a specific workbench. This can be used to share layouts or try out various different layouts  
- The pinbutton now shows different icons depending on the state. (Pinned or not pinned.)
- Tabs can now be set to icon only:  
  ![image](https://github.com/user-attachments/assets/184c9347-df8f-4c38-b9a7-7b7ee8431820)
  
UI improvements:  
- The click area for dropdown menus is slightly enlarged. This makes it easier to click on a menu and improves user experience.    
  ![image](https://github.com/user-attachments/assets/396f01cb-bbdb-463b-934f-4c6bdeabf4d7)
![image](https://github.com/user-attachments/assets/b3d9105a-b444-4c01-adac-652750ec285f)
- When text is enabled, the click area for menus is enlarged by including the text.  
  This makes it easier to click on a menu and improves user experience.   
  ![image](https://github.com/user-attachments/assets/2a08f217-3fcc-442b-8f43-2bd228f2bc71)
- For dropdown buttons, the click areas for the first command and the menu highlighted separately. 
  This makes it better visual that you are clicking on the menu.  
  ![image](https://github.com/user-attachments/assets/1fbfb4c1-a26c-4a75-b47d-005fedaac9a3)
![image](https://github.com/user-attachments/assets/11fde5a1-d54f-4be3-bfc5-124bdf93922e)


## Version v1.5.x 

- New import/export functions for:
  - Ribbon layout
  - Custom panels
  - Dropdown buttons
- It is now possible to create new panels from commands. 
  This makes it possible to combine functions from multiple workbenches.
- It is now possible to create your own dropdown buttons which can be used for the quick access toolbar and the new panels.
  These panels can be created for a specific workbench or globally.
- It is now possible to set the button size to small, medium and large for:
  - All workbenches
  - Specific workbenches
  - Specific toolbars
- It is now possible to set the size for all buttons in a panel.
- A new overlay function is created to exclude the ribbon. 
  This solves issues with the ribbon being difficult to bring back after the overlay function was toggled
- The original Overlay Function can be enabled on your own risk. _(from 1.5.1 onwards)_
- The icon data is now stored in a data file. This results in a faster loading time of the Layout menu. (After the first time generating the data file).
- The titles of the panels are shortened by removing the workbench name from the panel title.
- The spacing between buttons is reduced. This improves the overal look and feel of the ribbon.
- The layout- and preference menu can now be stretched and after closing the size will be remembered for the next time.
- Several bugfixes (e.g., the help buttons didn't always open the correct page)

## Version v1.4.x

New features and improvements:
- MacOS is now supported (from version 1.4.16 onwards)
- After an overlay toggle, just restarting FreeCAD restores the ribbon
- Global toolbars are now imported as panels as default
- Toolbars can now be placed in the statusbar. For example the "individual views toolbar"
- SearchBar add-on is implemented in the right toolbar. (Requires the SearchBar add-on to be installed)
- New panel for tools like measurement, selection, etc.
- New view panel.
- Besides the new view panel, under preferences you can select the standard "view" panel or  
  "individual views" panel as preferred view panel
- Improved scroll function for tab bar
- The scroll speed can be adjusted for both the tab bar and ribbon
- The amount of scroll per click can be adjusted for the scroll buttons of the ribbon.
- The preferences dialog has now a reset button.

UI changes:
- New design for application button
- New icons added for scroll buttons and overflow menus
- Icon sizes for quick access toolbar, tab bar, right toolbar and application button can now be set independently
- Tabbar tabs can be set with or without icons
- The button size for the large buttons can now also be set, like with small and medium buttons
- vertical spacing between buttons is reduces. (v1.4.5.3)
- Ribbon height is no longer fixed but is determined by icon size. (v1.4.5.3)
- "Help Ribbon" button added to the application menu
- "What's new?" button added to the application menu
- "About" button now launches a dialog with the license

Scripts:
- "CreateDefaultRibbonStructure.py" is improved. At the top of the file users can now:
  - disable customization import
  - Set the size for every first icon in each panel
  - set the size for all other icons in each panel
- "OrderPanels.py" is added to sort specific toolbars for all workbenches
- "SetIconSize_ToolbarSpecific.py" is added to set the icon size for commands in specific panels

Fixes:
- Fixed issue where the overlay toggle function in FreeCAD 1.0 causes the ribbon to disappear
- Fixed issue where font color for tabs was not according FreeCAD theme
- Fixed transparant scroll buttons in FreeCAD 0.21

