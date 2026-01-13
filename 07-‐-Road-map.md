## Short term
### Version 1.11.x
- Add group function for tabs. Look into Workbench organizer add-on and MS Edge.
- Add béta functions to quickaccess toolbar
- Add separators to the quickaccess toolbar
- Expand béta functions with:
    - Combine panels
    - Drag new buttons from dialog on a panel
    - Create a new panel from context menu

### Version 1.10.x _(current)_
- Introduce béta functions in build-up to version 2.0.x
  - Reorder commands in a panel by drag
  - Reorder panels by drag
  - Change buttons via context menu
  - Change panel title via context menu
  - Disable panels via checkbox

### Older versions _(Done)_
<details>  

### Version 1.9.x
- Add a "Save and restore" add-on as an option to the install of this add-on. 
  This "Save and restore" add-on can be used to restore toolbars after disabling the ribbon
- Add the possibility to set toolbars to the left, right and bottom.

### Version 1.8.x 
- Improve and expand overlay function  _(Done)_
- Look into adding font settings to preferences _(Done)_
- Look for alternative for QTextEdit. (Must remain ready for user input) (_Postponed_)
- Implement KeyboardSSH(or equivalent) module for better keyboard input detection -> _Not working because of OS issues._
- Update About form with contributors and optionally the roadmap _(Done)_
- Look in possibility to place quick access toolbar and right toolbar above the tabbar. _(Done)_ _(Is set to default with option to revert back)_

### Version 1.7.x 
- Improve support for other stylesheets (Without manually adapt the ribbon for every possible stylesheet) _(Done)_
- Add Ribbon menu entries to global menu for MacOS _(Done)_
- Add option for specific initial positions for custom panels _(Done)_

### Version 1.6.x 
- Add an option to set custom icons and colors for:
  - Scrollbuttons _(Done)_
  - Applicationbutton _(Done)_
  - Button border colors _(Done)_
- Add shortcut key to application button _(Done)_
- Add option to exclude buttons _(Done)_
- Look into option to disable panel titles _(Decided not to implement)_
- Look into text on two rows for large buttons _(Done)_
- Import layout per workbench (for sharing ecosystem) _(Done)_
- Set different Icons for pin states _(Done)_

### Version 1.5.x 
- Add import/export function for:
  - Ribbon layout
  - Custom panels 
  - Dropdown buttons 
- Add option to create panels from commands instead of toolbars 
- Add option to create dropdown butons 
- Add a section that implement the functions from scripts with in the design menu
- Add custom Overlay function to exclude the ribbon from Overlay 
- Implement serialize function from SearchBar add-on to speedup loading time for Design menu 
- Shorten panel labels by removing workbench names 

### Version 1.4.x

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
</summary>

## Long term
### v2.x
- Implement drag and drop function
  - Add/remove buttons by drag/drop
  - Reorder tabs
  - Reorder panels
- Implement customization by context menus
  - Buttons:
    - Set size
    - Set label on/of
    - Set label text
    - Set shortcut
    - Set buttons on/of
  - Set tabs on/of
  - Set panels on/of
- Add predefined layouts/styles for the ribbon like SolidEdge
  - Find a way to create a good enough initial setup for external workbenches
  - Design proper layouts for the internal workbenches
- Move the wiki content to FreeCAD help
- custom names for panels (needs investigation)
- Change license to MIT or LGPL (After new WoW is working)
- Stop support for FreeCAD 0.21 and older
