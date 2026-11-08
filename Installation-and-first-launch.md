# Installation & First Launch

This guide walks you through the first setup. Once the game is running through LAB Plus, you can turn features on and off without restarting DOOM Eternal.

## 1. Install LAB Plus

1. Visit [LAB Plus Releases](https://github.com/IlyaTsyganov/LAB-Plus/releases/latest).
2. Download the **Windows x64 ZIP** archive from the latest release.
3. Extract **everything** from the archive into a folder.
4. Run `LABPlus.exe` from that folder.

Keep the included files and subfolders together. Don't copy the EXE to a different location on its own.

LAB Plus requires **Windows x64**, **.NET 10 Desktop Runtime (x64)** and **Microsoft Edge WebView2 Runtime**. If Windows reports a missing runtime, install it and start LAB Plus again.

## 2. Select DOOM Eternal

1. Open the **Viewer** tab.
2. Next to **Game executable**, click the folder button.
3. Select `DOOMEternalx64vk.exe` in your DOOM Eternal installation folder.
4. Verify that the selected path is the version you want to launch.

## 3. Set up the firewall rule in DESRU

LAB Plus checks that an enabled **outbound firewall block** exists for the selected DOOM Eternal executable. It won't change your firewall settings automatically.

Use [DESRU](https://github.com/bowsr/DESRU/releases/latest) to configure the firewall rule for your selected game installation. If the rule is missing or disabled, LAB Plus will block the game launch and show a message explaining what to fix.

## Using Meathook with DESRU

**Meathook is enabled through DESRU, not through a separate LAB Plus installer.** In DESRU, open **Cheats** and install/enable Meathook for the game you plan to use.

You only need Meathook for **certain research features, in-game information and console controls**. The basic LAB speedometers and their settings are separate from those research integrations.

For the smoothest setup, enable Meathook in DESRU **before** starting DOOM Eternal through LAB Plus. If you don't use those advanced tools, you can leave Meathook off.

## 4. Launch the game

The highlighted controls below are the four settings you use most often on your first launch.

![Selecting the game executable and launching through LAB Plus](images/01-install-launch.png)

*Click the folder button **(1)** and select the game executable. Verify the path **(2)**, enable Collision Viewer **(3)** if you want to see geometry, and click **Launch game** **(4)**.*

1. Keep LAB Plus open.
2. Click **Launch game** on the **Viewer** tab. LAB Plus starts Steam if needed, including for separate game installations.
3. Once the game starts, use the **Viewer**, **Research**, **Saves** and **LAB** tabs as needed.

**Important:** Start the game using LAB Plus, not directly from Steam. If DOOM Eternal was already running outside LAB Plus, close it and relaunch through the app.

You can enable or disable features, change colors, adjust speedometers and show or hide HUD elements **while the game is running**. Turning an option off removes that feature's on-screen output.

## What next?

Start with [Collision Viewer](Collision-Viewer), or explore the [LAB tab](LAB-Features) for speedometers. Check [Troubleshooting](Troubleshooting) if a feature doesn't appear.
