# Research Tools

The **Research** tab opens individual windows for exploring movement, levels and gameplay information. You can use one tool at a time or combine them when practicing a route.

Some research features require **Meathook**, which you can enable in **DESRU → Cheats** before launching the game through LAB Plus. These requirements concern the tools' data, not the ability to toggle their settings while playing.

![The seven research tools available in LAB Plus](images/04-research-tools.png)

*Open the tool you need from the Research tab. Each tool has its own window and settings.*

## Movement lab

![Movement Lab attempt comparison](images/12-movement-compare.png)

*For a movement attempt, **1** enter its name and start recording, **2** set the outcome, **3** choose the plot projection, **4** align starts for comparison, or **5** open Surface projections.*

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
- **Align starts (plot):** Makes comparison plots easier to read.
- **Export CSV:** Saves the attempt data for later analysis.

The tool also displays movement measurements. Open **Surface projections…** to examine the support plane and its angles. 

![Support plane projections and angle options](images/13-surface-projections.png)

*Inspect a support plane by **1** choosing a live or recorded sample, **2** holding the sample if needed, and **3** showing its angles in the game. **4** displays the XY, XZ and YZ projections.*

## Research timeline

![Starting a research timeline and adding a marker](images/10-timeline-record.png)

*To record an observation, **1** start recording, **2** enter a marker note and **3** add the marker. Use **4** New session when you want a fresh timeline.*

**Research timeline** records events and player movement as you explore a level. It helps answer questions such as “what changed after I pressed this?” or “where did I go during this attempt?”

1. Open **Research → Research timeline**.
2. Click **Start recording**.
3. Play normally. Add a marker when you want to remember an event.
4. Click **Stop recording** to finish.
5. Search the event list, show the path in-game or choose **Export CSV**.

Use **New session** to begin with a fresh timeline. Turning off recording doesn't erase the session.

![Searching the research timeline and exporting results](images/11-timeline-review.png)

*To review your recording, **1** search events, **2** choose whether to include position samples, and **3** export the results to CSV.*

## Entity links

![Entity links window showing observed connections](images/14-entity-links.png)

*Find relationships by **1** searching for an entity, **2** enabling Follow crosshair if useful, **3** fitting the graph to the window, and **4** exporting the result as JSON.*

**Entity links** lets you explore relationships between objects observed in a level.

Select an object from the list, follow its connections in the graph, and use zoom and pan to navigate. You can inspect links to other objects and export a graph as JSON if you want to keep the observations.

## Level comparison

![Comparing before and after level states](images/15-level-comparison.png)

*Compare an action by **1** capturing Before, **2** capturing After, and **3** choosing the outline/highlight options. Use **4** to export the changes.*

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

## Invisible numbers

![Invisible numbers HUD options and observations](images/17-invisible-numbers.png)

*Select the information you want to see: **1** Enemy HUD, **2** Enemy HP bars, **3** Timer HUD and **4** Speedrun tech HUD.*

**Invisible numbers** gives you useful gameplay information that DOOM Eternal normally keeps hidden. Each HUD has its own switch, so you can display only what you need.

| Option | What appears |
| --- | --- |
| **Enemy HUD** | Living enemies grouped by encounter and their health values. |
| **Enemy HP bars** | Health bars above enemies, including current and maximum HP information. |
| **Timer HUD** | Countdown information for equipment, powerups, weapon mods and animations. |
| **Speedrun tech HUD** | Status indicators for techniques such as BATS and Fast DBlade. |

Timer information can include grenades, flamethrower, Sticky Bomb charges, powerups and player interaction animations. The display distinguishes **ready**, **active**, **cooldown** and **not yet acquired** states when those states are available.

A stagger / glory-kill timer may appear for enemies when available. In-game timer and encounter displays can be enabled or disabled during the same game session.

## Research points

![Research point capture, editing and copied location information](images/18-research-points.png)

*To keep a location, **1** capture a new point, **2** edit its name, category or notes, and **3** save your changes. **4** copies a return command for the selected point.*

Use **Research points** to save a particular position and viewing direction with your own notes.

1. Open **Research → Research points**.
2. Enter a name and click **Capture new point**.
3. Choose a category, add notes and click **Save edits**.
4. Find the point later using the search field.

You can also **Attach recent aim**, import or export a point, copy its position or return command, and link it to a checkpoint from your Saves library.

**Important:** A return command changes your position and viewing direction. It does **not** reload enemies, equipment, scripts or level progress. For replaying a section with game progress, use [Saves](Saves) instead.
