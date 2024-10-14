## Installation
There are three options for installing this addon:
### Via the Addon manager
Go to 'Tools/Addon-Manager' and search for 'FreeCAD-Ribbon'). Click on 'Install'.
  
With certain versions of linux or when using AppImage, it can be that the addon-manager cannot install the package "PyQtRibbon".  
For that reason, a version of "PyQtRibbon" is shipped with the FreeCAD-Ribbon. If the addon-manager gives an error, continue with the installation. The FreeCAD-Ribbon will use the shipped version of PyQtRibbon. Please keep in mind that this version of pyqtribbon won't be updated reguraly.  

### Custom Repository for Addon Manager
Go to `Edit/Preferences/Addon-Manager` and add the custom repository `https://github.com/APEbbers/FreeCAD-Ribbon.git` with the branch `main`. Now you can go to the Addon Manager (`Tools/Addon-Manager`) and install "FreeCAD Ribbon" (it can be that you have to update your local cache first). Now restart FreeCAD and you will see a ribbon interface :)

### Manual Installation
Download this repository, extract the folder and copy it to the `Mod` folder of FreeCAD, detailed information can be found at the [FreeCAD Wiki](https://wiki.freecad.org/Installing_more_workbenches). Now restart FreeCAD and you will see a ribbon interface :)

## Uninstallation
1. Remove the folder of this in the `Mod` folder of your FreeCAD installation
1. Restart FreeCAD.
1. When you restarted you don't see any toolbar.
1. Create a new macro (Macro menu -> macros...-> create macro)
1. Paste this code in to macro.
    ```python
    from PySide import QtCore, QtGui, QtWidgets
    mw = FreeCADGui.getMainWindow()
    mw.menuBar().show()

    WBList = FreeCADGui.listWorkbenches()
    for WB in WBList:
        FreeCADGui.activateWorkbench(WB)
        for tb in mw.findChildren(QtWidgets.QToolBar):
            tb.show()
    ```
1. Execute the macro
1. Restart FreeCAD.