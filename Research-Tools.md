# Research Tools

The **Research** tab opens individual windows for exploring movement, levels and gameplay information. You can use one tool at a time or combine them when practicing a route.

Some research features require **Meathook**, which you can enable in **DESRU → Cheats** before launching the game through LAB Plus. These requirements concern the tools' data, not the ability to toggle their settings while playing.

![Research tab in LAB Plus](images/04-research-tools.png)

*Open **Movement lab (1)** to compare attempts, **Research timeline (2)** to review recordings, **Entity links (3)** to explore references, or **Level comparison (4)** to compare snapshots. **Active encounters (5)** lists encounter managers; **Finisher Visualizer (6)** previews finisher zones; **Invisible numbers (7)** controls gameplay HUDs; **Research points (8)** stores named observations.*

## Movement lab

![Movement Lab attempt comparison](images/12-movement-compare.png)

*Name and start an attempt **(1)**, then choose its **Result** **(2)**. Use the projection selector **(3)** and **Align starts (plot)** **(4)** to compare attempts. **Surface projections…** **(5)** opens the support-plane view. The two checkboxes **(6)** show player coordinates and view angles in-game.*

Use **Movement lab** to record attempts, compare different routes, and understand how you moved.

### Record an attempt

1. Open **Research → Movement lab**.
2. Give the attempt a name.
3. Click **Start attempt**, then perform the movement in-game.
4. Click the button again to stop the attempt.
5. Select attempts in the list to compare them.

You can compare **up to six attempts** at once. The route plot supports different views, and you can align starting positions to make comparisons clearer.

### Useful options

- **Show player collider:** Visualizes your player's collision shape.
- **Show compared paths in game:** Places selected attempts in the level.
- **Follow aimed volume:** Keeps track of the object you're aiming at.
- **Show coordinates in game / Show angles in game:** Display player coordinates or view angles in the Debug HUD.
- **Align starts (plot):** Makes comparison plots easier to read.
- **Export CSV:** Saves the attempt data for later analysis.

The tool also displays movement measurements. Open **Surface projections…** to examine the support plane and its angles. 

![Support plane projections and angle options](images/13-surface-projections.png)

*Choose **Live / last gameplay sample** or **Selected attempt time** **(1)**. Use **Hold this sample** **(2)** to keep the current sample and **Show angles in game HUD** **(3)** to display the surface angles in-game. The panels **(4)** show the XY, XZ and YZ projections.*

## Research timeline

![Starting a research timeline and adding a marker](images/10-timeline-record.png)

*Click **Start recording** **(1)**. To mark an observation, enter a note **(2)** and click **Add marker** **(3)**. **New session** **(4)** begins a separate timeline.*

**Research timeline** records events and player movement as you explore a level. It helps answer questions such as “what changed after I pressed this?” or “where did I go during this attempt?”

1. Open **Research → Research timeline**.
2. Click **Start recording**.
3. Play normally. Add a marker when you want to remember an event.
4. Click **Stop recording** to finish.
5. Search the event list, show the path in-game or choose **Export CSV**.

Use **New session** to begin with a fresh timeline. Turning off recording doesn't erase the session.

![Research timeline filtered to the Lift gate marker, with the Export CSV button highlighted](images/11-timeline-review.png)

*Use the search field **(1)** to filter the on-screen list. **Include position samples** **(2)** also shows recorded positions in that list. **Export CSV** **(3)** saves the full session, including events outside the current filter.*

## Entity links

![Entity links window showing observed connections](images/14-entity-links.png)

*Search by entity, class or ID **(1)**. **Follow crosshair (2)** follows the aimed volume. Choose **Adjacent links** or **Full logic chain (3)**, use **Export JSON… (4)** to save observations, and click **Entity file (5)** to open the source. **Fit graph (6)** fits the displayed graph; the **reference table (7)** shows the selected entity’s links and fields.*

**Entity links** lets you explore relationships between objects observed in a level. Select an object from the list or graph, inspect its references in the table, and export the observations as JSON if you want to keep them.

### Graph modes and navigation

Entity Links uses vector graphics, keeping text and connections sharp when zooming. Node frames fit the complete entity name and class.

| Mode | What it shows |
| --- | --- |
| **Adjacent links** | The selected entity's immediate incoming and outgoing references. |
| **Full logic chain** | Its connected component of observed references, including relays, cycles, shared nodes, structural links and owner references. |

Arrows show reference direction, not execution order or which script is running. Full logic chain displays at most **200 nodes and 800 reference fields**. **LIMITED** indicates a partial view.

Use the mouse wheel to zoom, hold the right mouse button to pan, and click a node to select it. Double-clicking a reference-table row selects the related entity. Manual selection turns **Follow crosshair** off.

Clicking a displayed node in **Full logic chain** preserves zoom, pan and node positions. **Fit graph** explicitly fits the graph to the view. Resizing the window or graph viewport preserves graph scale and node dimensions.

The left list fills the workspace height and scrolls independently. Drag its vertical separator to change its width. The graph has a height grip; the reference table fills the remaining space beneath it. Very small windows scroll when minimum panel sizes are reached.

### Following the last observed volume

Enable **Viewer → Volume inspector**, open Entity Links and turn on **Follow crosshair**. Aim at a volume in the game.

While that Entity Links window remains open, switching away from the game or looking away from volumes keeps the last observed object, graph and matching source selection. Temporarily unavailable data is labelled as the last known observation. Confirmed entity disappearance or a known map, world, process or installation change clears obsolete selection.

This selection history is not saved across closing and reopening Entity Links.

### Entity file

![Entity File with the selected declaration and search matches](images/23-entity-file.png)

*Use **Reload source (1)** to reread the file, **Open extracted .entities… (2)** to choose a file manually, **Go to selected entity (3)** to return to the declaration, and **Use installation source (4)** to restore automatic loading. Enter a query in **search (5)**, set **Match case (6)**, and navigate with **Previous / Next (7)**. The selected declaration is highlighted as a **block (8)**; search matches have separate highlights. The **DOOM Eternal Modding Wiki link (9)** opens the class reference site.*

Click **Entity file** to open or activate one separate source window. Graph or volume-inspector selection highlights and scrolls to the unique matching entity declaration when available.

The source text area fills the remaining width and height of the Entity File window. Resize that window to change the visible text area; the source has no separate height grip.

Use the always-visible search field, **Match case**, **Previous** and **Next** to search the whole file and wrap between matches. Search does not require a keyboard shortcut. Search highlights remain separate from the selected-entity highlight. **Go to selected entity** returns to the graph selection after scrolling or searching elsewhere.

**Reload source** rereads the source. If automatic loading is unavailable, **Open extracted .entities…** provides a manual fallback. Select the current map's file from the correct installation: a matching filename alone does not verify its origin. **Use installation source** returns to automatic loading.

This is the installation's authored entity text, not a live game-state dump. Runtime-spawned entities may be absent. Duplicate names or class mismatches are not highlighted, and missing or unsupported data is reported explicitly. Map and installation changes replace or clear the source context.

To learn about entity parameters, visit the [DOOM Eternal Modding Wiki](https://wiki.eternalmods.com/) and search for the entity's **class name**.

Closing Entity File leaves Entity Links open. Reopening creates a fresh view of the current selection; search and manual-file choices are not retained after closing. Closing Entity Links also closes its Entity File window.

## Level comparison

![Level Comparison controls before either snapshot has been captured](images/15-level-comparison.png)

*Click **Capture BEFORE** **(1)**, perform the action in-game, then click **Capture AFTER** **(2)**. The highlight and outline controls **(3)** display changed volumes in-game. **Export changes…** **(4)** saves the comparison.*

Use **Level comparison** to see what changed after a particular action. This is helpful when investigating switches, triggers or scripted sequences.

1. Open **Research → Level comparison**.
2. Capture the **Before** state.
3. Do something in the game.
4. Capture the **After** state.
5. Review the changes and select an item to highlight its volume.

You can search the results, highlight all changed volumes, save the pair and export the comparison.

## Active encounters

![Active encounters window](images/16-active-encounters.png)

*In Active encounters, **1** search by encounter or manager, **2** include inactive managers when needed, and **3** enable the in-game HUD.*

**Active encounters** shows which encounter managers are active, along with the names and states LAB Plus can read.

Use the search field to find an encounter, enable **Show inactive managers** if needed, and turn on **Show in-game HUD** to display the information while playing.

## Finisher Visualizer

![Finisher Visualizer controls set to Glory Kill with an automatic animation and both color legends](images/22-finisher-visualizer.png)

*Turn on **Enable visualizer** **(1)**, select a **Mode** **(2)**, and choose **Automatic** or a specific **Animation** **(3)**. The two legends **(4)** explain the body and standing-zone colors. Click **Read the full guide** **(5)** for the selection rules.*

Open **Research → Finisher Visualizer**, enable it and aim at a living enemy. The preview shows where to stand for **Glory Kill** or **Chainsaw**. In Glory Kill mode, body colors show which aim areas select an animation from your current position. Blue covers torso or general upper-body animations, orange marks separately selectable head or limb animations, and purple marks lower-body animations. Chainsaw mode shows standing zones. Use the separate zone legend to check whether a position fits the current choice.

Use **Automatic** to follow the game's current choice or select an animation to inspect its zone. Final selection depends on the game and the conditions at activation. Unequip **Seek and Destroy** when using the Glory Kill preview to stay within the supported range.

## Invisible numbers

![Invisible Numbers window with four HUD toggles and an example Multi Heat Blast count of 3](images/17-invisible-numbers.png)

*Use **Enemy HUD** **(1)**, **Enemy HP bars** **(2)**, **Timer HUD** **(3)** and **Speedrun tech HUD** **(4)** to control what appears in-game. The **Multi Heat Blast** row **(5)** shows three blasts in the example.*

**Invisible numbers** gives you useful gameplay information that DOOM Eternal normally keeps hidden. Each HUD has its own switch, so you can display only what you need.

| Option | What appears |
| --- | --- |
| **Enemy HUD** | Living enemies grouped by encounter and their health values. |
| **Enemy HP bars** | Current and maximum HP above enemies, with a Glory Kill stagger threshold where available. |
| **Timer HUD** | Countdown information for equipment, powerups, weapon mods and animations. |
| **Speedrun tech HUD** | Status indicators for techniques such as BATS, Combat Swap Chain and Fast DBlade, plus the Multi Heat Blast count. |

Timer information can include grenades, Flame Belch, Sticky Bomb charges, powerups and player interaction animations. The display distinguishes **ready**, **active**, **cooldown** and **not yet acquired** states when those states are available.

When a Glory Kill stagger threshold is available, the bar marks it and shows the HP value in parentheses after maximum HP. A stagger countdown may appear while a Glory Kill is available. Khan Maykr, Samur Maykr and the Dark Lord show HP for the active phase. The Icon of Sin displays separate bars for its body parts in both phases, visible through its body.

**Multi Heat Blast** shows the number of blasts from the most recent activation. The count stays visible when you switch weapons and resets when you reload a checkpoint. In-game timer and encounter displays can be enabled or disabled during the same game session.

## Research points

![Research point capture, editing and copied location information](images/18-research-points.png)

*Click **Capture new point** **(1)**, edit its name, category or notes **(2)**, then click **Save edits** **(3)**. **Copy return command** **(4)** copies the command for the selected point.*

Use **Research points** to save a particular position and viewing direction with your own notes.

1. Open **Research → Research points**.
2. Enter a name and click **Capture new point**.
3. Choose a category, add notes and click **Save edits**.
4. Find the point later using the search field.

You can also **Attach recent aim**, import or export a point, copy its position or return command, and link it to a checkpoint from your Saves library.

**Important:** A return command changes your position and viewing direction. It does **not** reload enemies, equipment, scripts or level progress. For replaying a section with game progress, use [Saves](Saves) instead.
