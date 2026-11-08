# Research Tools

The **Research** tab opens individual windows for exploring movement, levels and gameplay information. You can use one tool at a time or combine them when practicing a route.

Some research features require **Meathook**, which you can enable in **DESRU → Cheats** before launching the game through LAB Plus. These requirements concern the tools' data, not the ability to toggle their settings while playing.

![Research tools with Finisher Visualizer highlighted](images/04-research-tools.png)

*The **Finisher Visualizer** card **(1)** opens the Glory Kill and Chainsaw controls.*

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

*Search by entity, class or ID **(1)**. **Follow crosshair** **(2)** follows the volume you aim at, **Fit graph** **(3)** fits the current graph to the view, and **Export JSON…** **(4)** saves the observed entity links.*

**Entity links** lets you explore relationships between objects observed in a level.

Select an object from the list, follow its connections in the graph, and use zoom and pan to navigate. You can inspect links to other objects and export a graph as JSON if you want to keep the observations.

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
