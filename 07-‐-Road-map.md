## Short term
### Version 1.6.x
- Add an option to set custom icons and colors for:
  - Scrollbuttons
  - Applicationbutton
  - Button border colors
- Add shortcut key to application button
- Add option to exclude buttons
- Look into option to disable panel titles (decision needed)
- Look into text on two rows for large buttons
- Import layout per workbench (for sharing ecosystem)
- Set different Icons for pin states

### Version 1.5.x _(current)_
- Add import/export function for:
  - Ribbon layout _(Done)_
  - Custom panels _(Done)_
  - Dropdown buttons _(Done)_
- Add option to create panels from commands instead of toolbars _(Done)_
- Add option to create dropdown butons _(Done)_
- Add a section that implement the functions from scripts with in the design menu _(Done)_
- Add custom Overlay function to exclude the ribbon from Overlay _(Done)_
- Implement serialize function from SearchBar add-on to speedup loading time for Design menu _(Done)_
- Shorten panel labels by removing workbench names _(Done)_

### Already implemented
<details>
<summary>Version 1.4.x </summary>

- Fix issue with overlays causing the ribbon to disappear in FC 1.0
- Fix issue where buttons are transparant in FC 0.21
- Fix issue where toolbars and tabbar are not sizing correctly
- Support global toolbars in both ribbon and design menu. (previously only design menu)
- Allow toolbars to be placed in the status bar
- Implement the SearchBar add-on
- Add tools panel
- Improve scroll functions
- Make the application button better to identity
- Add customization options
  - Custom Icons
  - Custom colors
  - Icon sizes for all types
  - Include a size setting for large icons
- Make the existing of the Wiki page more clear
</details>

## Long term
### v2.x
- Implement drag and drop function
- Implement customization by context menus
- Move the wiki content to FreeCAD help
- Optimize PyQtRibbon package to: 
  - allow only icons for tabs
- custom names for panels (needs investigation)
- Change license to MIT or LGPL (After drag and drop function is working)
