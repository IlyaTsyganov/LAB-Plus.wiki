# Installation & First Launch

This guide walks you through the first setup. Once the game is running through LAB Plus, you can turn features on and off without restarting DOOM Eternal.

## 1. Install LAB Plus

1. Visit [LAB Plus Releases](https://github.com/IlyaTsyganov/LAB-Plus/releases/latest).
2. Download the **Windows x64 ZIP** archive from the latest release.
3. Extract **everything** from the archive into a folder.
4. Run `LABPlus.exe` from that folder.

Keep the included files and subfolders together. Don't copy the EXE to a different location on its own.

LAB Plus requires **Windows x64**, **.NET 10 Desktop Runtime (x64)** and **Microsoft Edge WebView2 Runtime**. If Windows reports a missing runtime, install it and start LAB Plus again.

## 2. Select a game installation

1. Open **Other → Game installations**.
2. Click **Add executable** and select `DOOMEternalx64vk.exe` from the installation you want to use.
3. Check the detected version and optionally edit **Display name**.
4. In **Viewer → Game version**, select the installation to launch.

![Adding and naming game installations in Other](images/24-other.png)

*Choose a profile under **Installation (1)**, use **Add executable (2)** to add a game path, and edit **Display name (3)** to rename it. **Remove (4)** removes the profile without deleting game files. The optional **Windows 11 Alt-Tab / dossier workaround (5)** is under Input.*

LAB Plus remembers your installations and selection. See [Other](Other#game-installations) for profile management and save-data considerations.

## 3. Set up the firewall rule in DESRU

LAB Plus checks that an enabled **outbound firewall block** exists for the selected DOOM Eternal executable. It won't change your firewall settings automatically.

Use [DESRU](https://github.com/bowsr/DESRU/releases/latest) to configure the firewall rule for your selected game installation. If the rule is missing or disabled, LAB Plus will block the game launch and show a message explaining what to fix.

## Using Meathook with DESRU

**Meathook is enabled through DESRU, not through a separate LAB Plus installer.** In DESRU, open **Cheats** and install/enable Meathook for the game you plan to use.

You only need Meathook for **certain research features, in-game information and console controls**. The basic LAB speedometers and their settings are separate from those research integrations.

For the smoothest setup, enable Meathook in DESRU **before** starting DOOM Eternal through LAB Plus. If you don't use those advanced tools, you can leave Meathook off.

## 4. Launch the game

Select the required installation in **Viewer → Game version**, enable Collision Viewer if wanted, then click **Launch game**.

![Selecting the game executable and launching through LAB Plus](images/01-install-launch.png)

*Select the installation in **Game version (1)**. Manage executable profiles under **Other (2)**. Enable **Collision Viewer (3)** if wanted, then click **Launch game (4)**.*

1. Keep LAB Plus open.
2. Click **Launch game** on the **Viewer** tab. LAB Plus starts Steam if needed, including for separate game installations.
3. Once the game starts, use the **Viewer**, **Research**, **Saves**, **LAB** and **Other** tabs as needed.

**Important:** Start the game using LAB Plus, not directly from Steam. If DOOM Eternal was already running outside LAB Plus, close it and relaunch through the app.

You can enable or disable features, change colors, adjust speedometers and show or hide HUD elements **while the game is running**. Turning an option off removes that feature's on-screen output.

Selecting another installation does not replace an already-running game. Close it and launch the desired installation through LAB Plus.

## What next?

Start with [Collision Viewer](Collision-Viewer), or explore the [LAB tab](LAB-Features) for speedometers. Check [Troubleshooting](Troubleshooting) if a feature doesn't appear.
