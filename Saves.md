# Saves

**Saves** is a checkpoint library for practice. Instead of replaying an entire level, archive useful checkpoints and return to them when you want to repeat a section.

## Before using Saves

1. Leave **Steam** running.
2. Disable **Steam Cloud** for DOOM Eternal.
3. Start DOOM Eternal using **Launch game** in LAB Plus.
4. Open a campaign save slot in the game.
5. If requested, use **Choose Steam save folder** near the top of the Saves tab.

Some in-game checkpoint operations require **Meathook**, which is enabled through **DESRU → Cheats**. Saves works with Collision Viewer turned off.

## Save a practice checkpoint

![Choosing a Steam save folder and archiving a checkpoint](images/19-saves-library.png)

*Click the folder button **(1)** to select your Steam save folder. Enter an optional checkpoint name **(2)** and click **Save** **(3)**. The **Created** header **(4)** sorts by date, and the grip below the list **(5)** changes its height.*

1. Play until the game has completed a checkpoint/autosave.
2. Open **Saves** in LAB Plus.
3. Type a name such as *Mars Core — bridge jump* (optional).
4. Select the category where you want it stored.
5. Click **Save**.

LAB Plus archives the **latest completed checkpoint**, including the ammo, health and armor recorded there. If a level has no working checkpoint when it starts or resets, ammo may restore incorrectly.

You can also archive a completed checkpoint when the game is at the loading prompt before entering a level.

## Load a checkpoint

![Selecting an existing checkpoint and loading it into the open slot](images/20-saves-load.png)

*Select one checkpoint using its row or checkbox **(1)**. Use **Search checkpoints** or **Categories** **(2)** to find it. Click **Load** **(3)** above the list to load it into the current campaign slot.*

1. Enter the campaign save slot that should receive the checkpoint.
2. Open **Saves** and select **one** saved checkpoint.
3. Click **Load** above the list.
4. Return to the game, and continue when the loading screen reaches **100%**.

Loading replaces the current campaign slot's checkpoint with the selected archive. Be sure you want to load it into that slot. You can load a compatible archive before reaching a new checkpoint in the session. The archive must match your Steam account, game patch and campaign. If the game is at its initial loading prompt, enter the level so the queued load can start.

To repeat a successful load from the game, use [`labplus_load_last_save`](Console-Commands#research-hud-and-saves-commands).

## Organize checkpoints

![Category menu with custom categories and their trash buttons](images/21-saves-categories.png)

*Click **Categories** **(1)** and select a category **(2)**. Its trash button **(3)** removes the category and moves its checkpoints to **Uncategorized**. Enter a name and click **+** **(4)** to create a category.*

| Control | What it does |
| --- | --- |
| **Categories** | Keep checkpoints grouped by level or practice goal. |
| **Move to…** | Move one or several selected archives into a category. |
| **Up / Down** | Arrange checkpoints while the list is in manual order. |
| **Search** | Find checkpoints by their names. |
| **Delete** | Remove selected archives from LAB Plus without deleting the active game's save. |

Use the action buttons above the list. You can select multiple items for **Move to…** or **Delete**. **Load** requires one selected checkpoint. To remove a custom category, click its trash button in **Categories**. Its checkpoints move to **Uncategorized**.

Click **Checkpoint**, **Campaign** or **Created** to cycle through ascending, descending and manual order. Choose **Created** in ascending order to put new saves at the bottom. Drag the bottom edge of the list to resize it. LAB Plus remembers the height and sort order. Use the mouse wheel to scroll the page, or hold **Shift** to scroll inside the list.

## Example: practicing one difficult jump

Save the checkpoint just before the jump as *Practice start*. Try the jump in-game, then load *Practice start* to attempt it again. Put several checkpoint variations under a single *Jump practice* category to switch between them.

## Tips

- Choose descriptive names: *Level — section — goal* is easy to search.
- Save only after the game's checkpoint finishes.
- If loading is unavailable, confirm you're inside a campaign slot.
- If you switch Steam accounts or game installations, select the correct save folder.

For loading problems, see [Troubleshooting](Troubleshooting).
