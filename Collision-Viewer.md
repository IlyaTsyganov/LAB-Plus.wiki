# Collision Viewer

Collision Viewer makes normally invisible objects visible inside DOOM Eternal. It's useful for understanding level boundaries, trigger areas and movement routes.

## Turn it on

1. Launch DOOM Eternal through LAB Plus.
2. Open **Viewer** and enable **Collision Viewer**.
3. Turn on the types of geometry you want to see.
4. Return to the game. Change any of these settings live until the view is useful.

You can turn the viewer and each category on or off without restarting the game.

## Geometry controls

![Geometry controls with the Projectile Collision mode set to All clips](images/02-viewer-geometry.png)

*Toggle **World collision** **(1)**. With **Projectile collision** enabled, choose a mode from its dropdown **(2)**. Toggle **Triggers** **(3)** or **Invisible walls** **(4)** as needed. Pick **Outlines** or **Filled** **(5)** and set the **View distance** **(6)**.*

| Setting | Purpose |
| --- | --- |
| **World collision** | Shows collision surfaces and shapes that affect player movement. |
| **Projectile collision** | Shows surfaces that block shots. Choose a mode beneath the toggle. |
| **Triggers** | Shows regions that can activate game events or interactions. |
| **Invisible walls** | Shows hidden boundaries and barriers. |
| **Disabled volumes** | Makes inactive volumes visible so you can inspect them. |
| **Recent changes** | Highlights volumes whose state has changed recently. |

World collision, Projectile collision, Triggers and Invisible walls have independent visibility and color controls. You can show them together, or isolate one category when the screen becomes crowded.

### Projectile collision modes

| Mode | What it shows |
| --- | --- |
| **SHOTCLIP only** | Surfaces that block shots and let the player through. |
| **Trim overlap** | Shot-only geometry with sections hidden where they lie inside verified solid world geometry. This mode is experimental. |
| **All clips** | Shot-only surfaces and static surfaces that block both shots and the player. With **World collision** enabled, shared surfaces have a fine dashed projectile outline. |

### Colors and transparency

Use the **Color** selector under a geometry category to make it easy to recognize. **Fill opacity** controls how transparent its filled surfaces appear. You can choose different colors for world collision, projectile collision, triggers and invisible walls.

For example, use a bright color for triggers and a less intense fill for collision surfaces to keep the playable route visible.

### Rendering

- **Outlines:** Draw wireframe edges. A good choice when there are many overlapping objects.
- **Filled:** Draw filled geometry with the selected opacity.
- **View distance:** Choose how far away geometry appears, from **20 to 200 metres**.

If the screen is too busy, switch to **Outlines** or reduce the viewing distance.

## Trigger filters

![Filtering trigger types by class](images/08-trigger-classes.png)

*Use the search field **(1)** to find a trigger class and its checkbox **(2)** to control visibility. **Show listed** **(3)** and **Hide listed** **(4)** apply to the filtered list.*

Click **Types** underneath **Triggers** to choose exactly which trigger classes and folders appear.

1. Open **Types**.
2. Use search to find a trigger type or folder.
3. Check or uncheck entries to show or hide them.
4. Close the window when finished.

Changes apply while the game runs and are saved automatically. **Show listed** and **Hide listed** work with the currently listed entries.

![Filtering nested trigger folders](images/09-trigger-paths.png)

*Search for a path such as `props` **(1)**. Expand the class **(2)** and its path branches to find the `props/` **(3)** and `weapons/` **(4)** checkboxes.*

## Volume inspector

![Volume inspector, disabled volumes and recent changes](images/03-volume-inspector.png)

*Enable **Volume inspector** **(1)**, then set its **Color** and **Fill opacity** **(2)**. **Disabled volumes** **(3)** and **Recent changes** **(4)** are separate overlay controls.*

**Volume inspector** helps identify what you're looking at:

1. Turn on **Volume inspector** in the Viewer tab.
2. Aim at a volume with your in-game crosshair.
3. See it highlighted and view any available information.

You can adjust the inspector's color and fill opacity independently. **Some detailed in-game inspector information needs Meathook enabled through DESRU.**

## Handy setups

**Route exploration:** World collision on, Outlines, moderate view distance.  
**Find interactions:** Triggers on, use Types to filter the list.  
**Understand barriers:** Invisible walls on, choose a contrasting color.  
**Inspect a specific object:** Volume inspector on, disable unnecessary categories.

If no geometry appears, see [Troubleshooting](Troubleshooting).
