# Other

The **Other** tab contains **Game installations** and **Input** settings.

![Game installation profiles and input settings](images/24-other.png)

*Choose a profile under **Installation (1)**, use **Add executable (2)** to add a game path, and edit **Display name (3)** to rename it. **Remove (4)** removes the profile without deleting game files. The optional **Windows 11 Alt-Tab / dossier workaround (5)** is under Input.*

## Game installations

Save several executable paths and select the required installation from **Viewer → Game version** before launching.

1. Click **Add executable** and select `DOOMEternalx64vk.exe`.
2. Check the detected version and edit **Display name** if wanted.
3. Select the profile in **Viewer → Game version**, then click **Launch game**.

**Add executable** detects the selected executable's version and uses it as the initial display name. Edit **Display name** to use your own label; leave it empty to return to the detected version name. Installations and the current selection are saved between app restarts.

**Remove** removes the profile from LAB Plus without deleting game files.

Launch and attachment use the selected installation. Selecting another profile does not replace an already-running game; close it and launch the desired installation. Renaming a profile changes its label, not its executable or game version. Recognizing an executable does not replace feature-specific compatibility checks.

**Installation profiles do not isolate Steam saves.** Different installations may use the same save data. Check account, patch and campaign compatibility before loading a checkpoint.

## Windows 11 Alt-Tab / dossier workaround

Find this experimental option under **Other → Input**. It is **off by default** and applies only on Windows 11, build 22000 or newer, to the selected game launched through LAB Plus.

It targets the problem where returning after Alt-Tab leaves the game behaving as if Alt is held, preventing Tab from opening the dossier normally. After observing the focus transition, LAB Plus waits for released shortcut keys and a quiet interval, rechecks focus and input, then sends one Alt-release message to the game window.

It does not press keys, intercept Tab or reset other applications' keyboard state. Held Alt/AltGr combinations, changed focus and expired transitions are skipped. Failed or timed-out delivery is not automatically repeated.

The option is inactive on Windows 10. **Real Windows 11 in-game effectiveness remains unverified.** Diagnostics in `logs/labplus.log` describe observation, skipping and delivery; delivery alone does not prove that the dossier issue was fixed.
