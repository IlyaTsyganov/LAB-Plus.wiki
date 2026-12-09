# Troubleshooting

Check these common issues before changing or reinstalling anything.

## DOOM Eternal won't launch

- Check **Viewer → Game version** and confirm that its path under **Other → Game installations** points to `DOOMEternalx64vk.exe`.
- In DESRU, verify that the **outbound firewall blocking rule** is enabled for the selected game executable.
- Close any already running instance of DOOM Eternal, then try **Launch game** again.

## SteamAPI error with a separate Downpatcher installation

LAB Plus starts Steam when needed, including when launching a separate Downpatcher installation. If a SteamAPI error appears, check that Steam has finished starting and that you're signed in, then try **Launch game** again.

## LAB Plus says “Restart game”

The game was started outside LAB Plus. Close it and use **Launch game** from the Viewer tab. Simply opening LAB Plus after starting the game is not enough.

## I changed a setting but nothing happened

You should be able to toggle settings while playing. Check that the game was launched through LAB Plus, that the relevant master switch is enabled, and that you're inside a loaded level rather than at a menu.

If the missing information belongs to an advanced research tool, make sure Meathook was enabled through **DESRU → Cheats** before the game started.

## The collision overlay is empty

1. Enable the main **Collision Viewer** switch.
2. Turn on the geometry category you're looking for.
3. Check that trigger **Types** filters aren't hiding the objects.
4. Increase **View distance** or try **Outlines**.
5. Return to a loaded level and check again.

## OBS captures the game but the LAB Plus overlay is missing

Use your existing **Game Capture** source and launch DOOM Eternal through LAB Plus. Fullscreen is supported. LAB Plus draws before OBS captures the frame when the OBS Vulkan layer is enabled and Vulkan Loader 1.3.295 or newer is available. Restart DOOM Eternal through LAB Plus after changing the setup so the game picks up the layer order.

## Research tools don't show live data

Some research tools need Meathook. Enable it in **DESRU → Cheats**, then restart the game through LAB Plus. Data may be unavailable in menus or before the level finishes loading.

## Speedometers aren't visible

Make sure **LAB → Speedometers → Enabled** is on and at least one individual meter is visible. Confirm the meter isn't positioned off-screen and that you are actively playing.

## Save or Load is disabled

- Keep Steam open and disable **Steam Cloud** for DOOM Eternal.
- Check your **Steam save folder** in the Saves tab.
- Enter a campaign save slot in the game first.
- Select exactly one checkpoint when loading.
- If the operation still fails, check that the checkpoint belongs to the same Steam account and suitable game installation.

## Entity file is empty or has no highlight

Load a level, verify the selected installation and read the source-status message. The entity may be runtime-spawned, or its name/class may not match one unique declaration. Use **Open extracted .entities…** with the correct map and installation when automatic loading is unavailable.

## Tab still fails after Alt-Tab

The optional workaround is under **Other → Input**, defaults off and is inactive on Windows 10. Windows 11 in-game effectiveness is not yet verified. If it does not help, disable it and report the game version, Alt/AltGr key used and reproduction steps, with relevant `logs/labplus.log` diagnostics.

## Need more help?

Visit the [MDSR Discord community](https://discord.gg/dtDa9VZ). Describe the problem, the app version shown at the top of LAB Plus, and what you were doing when it happened.
