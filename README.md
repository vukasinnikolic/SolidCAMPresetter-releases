# SolidCAM Presetter

Internal tool for SolidCAM support: switch SolidCAM between setups in one
click. It points a SolidCAM version at a main folder (CAM-Parts,
post-processors, machine simulation), makes SOLIDWORKS load that SolidCAM
version and restarts SOLIDWORKS.

Built by Vukasin Nikolic - SolidCAM International Support Serbia.

![The SolidCAM Presetter window: presets on the left, what GO will change on the right, and the GO button](screenshot.png)

**Download the latest version** (now 1.7.4):
[SolidCAMPresetter.zip](https://github.com/vukasinnikolic/SolidCAMPresetter-releases/raw/main/SolidCAMPresetter.zip)
or the exe on its own:
[SolidCAMPresetter.exe](https://github.com/vukasinnikolic/SolidCAMPresetter-releases/raw/main/SolidCAMPresetter.exe).
The zip gets through mail, chat and browsers that block a bare `.exe`.

1. Right-click the downloaded file -> Properties -> tick **Unblock** -> OK (the
   app is not code-signed yet). For the zip, then unzip it.
2. Run `SolidCAMPresetter.exe` (Windows 10/11, nothing else to install).
   "Install for you" adds a Start menu shortcut and the Explorer right-click
   entry, with no administrator rights. A newer version run the same way
   asks to update the installed copy.
3. From 1.7.4 on the app updates itself: *Help → Check for updates*, or
   **New version** at the right of the menu bar when one is out.

## Features

**Switching setups**

- **GO** (Ctrl+Enter) does the whole switch: kills SOLIDWORKS, Inventor and
  SolidCAM, sets the CAM-Parts, post-processor and machine simulation
  folders, registers the SolidCAM add-in and starts SOLIDWORKS. It asks
  before killing; it can also close them politely, so SOLIDWORKS asks to save.
- **Now / After GO**: a table shows what each setting is and what GO will
  make it. **Run** next to a step runs only that step.
- **Undo folders** puts SolidCAM's previous folders back (last 50 changes).
- **Kill all** force-closes SOLIDWORKS, Inventor and SolidCAM without GO.
- **Unregister SolidCAM** disconnects every SolidCAM version from
  SOLIDWORKS. An option in *Tools* keeps only the selected version in the
  SOLIDWORKS Add-Ins list.
- **InventorCAM**: with an InventorCAM install selected, the steps register
  the add-in in Inventor and start Inventor.

**Opening customer folders**

- **Drag and drop** a folder, file or zip / 7z / rar on the window, or
  **right-click** a folder or zip in Explorer. Archives are extracted next to
  themselves and opened (7z and rar need 7-Zip installed).
- **Finds the folders for you**: post-processors, machine simulation and
  CAM-Parts, also inside per-version folders such as `SC2025SP2`.
- **Selects the matching versions**: reads `SendTo.info` (Send To packages)
  and `Version.info` (CAM-Parts, `.prt` or `.prz`) and selects the SolidCAM
  install with the same service pack and hotfix, or the nearest one. Can be
  turned off in *Tools*.

**Presets**

- Save setups as presets, then search and sort them; double-click one to run it.
- The last 10 folders you opened but did not save stay under **Recent**.
- Imports the presets of SolidCamSettings 3.02.

**For post-processor developers** (*Tools → Advanced*)

- Load the version folder of the selected service pack and hotfix.
- Open the post-processors in VS Code.
- Check out the git tag of the selected SolidCAM version and open VS Code
  (needs Git; stops if there are uncommitted changes).

**The app**

- Updates itself (*Help → Check for updates*).
- Light and dark mode, or like Windows (*View*).
- Installs without administrator rights; keyboard shortcuts are listed in
  *Help → Keyboard shortcuts*.

## Administrator rights

Switching between installs of the same SolidCAM
version (e.g. 2026 and 2026 DV) needs none. Switching to another version
(e.g. 2026 → 2025) registers it for the computer, because SOLIDWORKS only
loads a version registered for the computer: Windows asks once per switch.

- With the default UAC setting, an administrator account sees "Do you want
  to allow this app to make changes to your device?" (*Publisher: Unknown*,
  the app is not code-signed yet): Yes. A standard account is asked for an
  administrator's user name and password.
- With UAC on "Never notify", an administrator account is not asked at all;
  a standard account cannot switch versions.
- No, or Cancel: SOLIDWORKS stays as it was, and the app says so.

**Unregister SolidCAM** disconnects every SolidCAM version from SOLIDWORKS
(the same Windows prompt when one is registered for the computer); Register
add-in connects one again. **Dark mode** is in the *View* menu.

Do not run the app as administrator to skip this: dragging folders and zips
from Explorer onto it stops working, and mapped drive letters may be missing.

## Bugs and ideas

Found a bug or have an idea? *Help → Report a bug or request a feature* in
the app, or [open an issue here](https://github.com/vukasinnikolic/SolidCAMPresetter-releases/issues/new/choose) (needs a GitHub
account). This repository is public: leave out customer names, case numbers
and paths you cannot share.

## Earlier versions

Earlier versions are in [versions](versions). This repository only holds the
downloads; the source code is private.
