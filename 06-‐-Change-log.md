## Version v1.4.x:

### New features and improvements:
- MacOS is now supported (from version 1.4.16 onwards)
- After an overlay toggle, just restarting FreeCAD restores the ribbon
- Global toolbars are now imported as panels as default
- Toolbars can now be placed in the statusbar. For example the "individual views toolbar"
- SearchBar add-on is implemented in the right toolbar. (Requires the SearchBar add-on to be installed)
- New panel for tools like measurement, selection, etc.
- New view panel.
- Besides the new view panel, under preferences you can select the standard "view" panel or  
  "individual views" panel as preferred view panel
- Improved scroll function for tabbar
- The scroll speed can be adjusted for both the tabbar and ribbon
- The amount of scroll per click can be adjusted for the scroll buttons of the ribbon.
- The preferences dialog has now a reset button.

### UI changes:
- New design for application button
- New icons added for scroll buttons and overflow menus
- Icon sizes for quickaccess toolbar, tabbar, right toolbar and application button can now be set independently
- Tabbar tabs can be set with or without icons
- The button size for the large buttons can now also be set, like with small and medium buttons
- vertical spacing between buttons is reduces. (v1.4.5.3)
- Ribbon height is no longer fixed but is determined by icon size. (v1.4.5.3)
- "Help Ribbon" button added to the application menu
- "What's new?" button added to the application menu
- "About" button now launches a dialog with the license

### Scripts:
- "CreateDefaultRibbonStructure.py" is improved. At the top of the file users can now:
  - disable customization import
  - Set the size for every first icon in each panel
  - set the size for all other icons in each panel
- "OrderPanels.py" is added to sort specific toolbars for all workbenches
- "SetIconSize_ToolbarSpecific.py" is added to set the icon size for commands in specific panels

### Fixes:
- Fixed issue where the overlay toggle function in FreeCAD 1.0 causes the ribbon to dissapear
- Fixed issue where font color for tabs was not according FreeCAD theme
- Fixed transparant scrollbuttons in FreeCAD 0.21

