# Troubleshooting

Check these common issues before changing or reinstalling anything.

## DOOM Eternal won't launch

- Confirm that **Game executable** points to `DOOMEternalx64vk.exe`.
- In DESRU, verify that the **outbound firewall blocking rule** is enabled for the selected game executable.
- Close any already running instance of DOOM Eternal, then try **Launch game** again.

## SteamAPI error with a separate Downpatcher installation

If you downloaded a **separate copy of DOOM Eternal using Downpatcher** instead of replacing the game files in your original Steam installation, **start Steam and keep it running** before launching that copy through LAB Plus. This prevents the SteamAPI initialization error that can occur with standalone downpatched copies.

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

## Need more help?

Visit the [MDSR Discord community](https://discord.gg/dtDa9VZ). Describe the problem, the app version shown at the top of LAB Plus, and what you were doing when it happened.
