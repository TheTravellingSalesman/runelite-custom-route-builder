# Custom Task Router — RuneLite Plugin Plan

## Context
A new RuneLite plugin that lets players build custom task routes and be guided through them with the same visual UX as the Quest Helper plugin (on-screen overlay, minimap arrow, world map pin, tile highlight, NPC/object outline). Unlike Quest Helper, every route is user-defined — no hardcoded quest data.

---

## Package Structure

```
com.customtaskrouter/
├── CustomTaskRouterPlugin.java        # Main plugin, event subscriptions, lifecycle
├── CustomTaskRouterConfig.java        # Config: overlay colors, default radius, toggles
│
├── model/
│   ├── TaskStep.java                  # id, name, description, WorldPoint, npcIds, objectIds, CompletionMode, radius
│   ├── TaskRoute.java                 # id, name, description, List<TaskStep>, createdAt
│   └── CompletionMode.java            # Enum: MANUAL | REACH_LOCATION | BOTH
│
├── manager/
│   ├── RouteManager.java              # Active route state, currentIndex, CRUD, saveAll/loadAll
│   └── NpcObjectTracker.java          # Tracks live NPCs by ID via NpcSpawned/NpcDespawned events
│
├── overlay/
│   ├── TaskStepOverlay.java           # HUD: step name + tooltip (ABOVE_SCENE, BOTTOM_LEFT)
│   ├── TaskMinimapOverlay.java        # Minimap dot (in-scene) or directional arrow (off-scene)
│   ├── TaskWorldOverlay.java          # Tile highlight + NPC/object outlines (ABOVE_SCENE)
│   └── TaskWorldMapPoint.java         # WorldMapPoint subclass for world map pin
│
├── panel/
│   ├── CustomTaskRouterPanel.java     # PluginPanel card-switcher
│   ├── RouteListPanel.java            # Saved routes list + Start/Edit/Delete/Export per row
│   ├── RouteEditorPanel.java          # Route name + step list with up/down/delete + "Add Step"
│   ├── StepEditorPanel.java           # Form: name, description, X/Y/plane, NPC IDs, object IDs, mode, radius
│   └── ActiveRoutePanel.java          # "Step N of M", step name+desc, Mark Complete, Abandon
│
└── io/
    ├── RouteSerializer.java           # Gson + WorldPointTypeAdapter; toJson/fromJson TaskRoute
    └── ClipboardUtil.java             # copyToClipboard / pasteFromClipboard helpers
```

---

## Data Model

```java
// TaskStep.java — all location/NPC/object fields nullable
String id;               // UUID
String name;
String description;
WorldPoint targetLocation;       // nullable
int completionRadius;            // default 0 (exact tile)
List<Integer> targetNpcIds;      // nullable/empty
List<Integer> targetObjectIds;   // nullable/empty
CompletionMode completionMode;   // MANUAL | REACH_LOCATION | BOTH

// TaskRoute.java
String id;               // UUID
String name;
String description;
List<TaskStep> steps;
long createdAt;          // epoch ms
```

`WorldPoint` is not Gson-serializable. Serialize as three ints (`x`, `y`, `plane`) via a custom `TypeAdapter<WorldPoint>` in `RouteSerializer`.

---

## Overlay Design

| Overlay | Layer | Mechanism |
|---|---|---|
| `TaskStepOverlay` | ABOVE_SCENE | `PanelComponent` with `TitleComponent` + `LineComponent` |
| `TaskMinimapOverlay` | ABOVE_WIDGETS | `OverlayUtil.renderMinimapLocation()` if target is in scene; else bearing arrow drawn on minimap circle edge |
| `TaskWorldOverlay` | ABOVE_SCENE | `OverlayUtil.renderTileOverlay()` for tile; `npc.getConvexHull()` / `tileObject.getClickbox()` outlines |
| `TaskWorldMapPoint` | N/A (not an Overlay) | Registered via `worldMapPointManager.add()` in plugin, removed on step change / shutdown |

**World map** points are NOT overlays — registered separately via `@Inject WorldMapPointManager`. Always call `worldMapPointManager.removeIf(TaskWorldMapPoint.class::isInstance)` in `shutDown()` and on route abandon.

---

## Completion Detection (`onGameTick`)

```
if step.completionMode == MANUAL: return
distance = player.getWorldLocation().distanceTo(step.targetLocation)
if distance <= step.completionRadius:
    routeManager.advanceStep()
```

`routeManager.advanceStep()`:
- Increments index
- If past last step: clear world map pin, set activeRoute = null, show route-complete message
- Otherwise: update world map pin for new step, `SwingUtilities.invokeLater(() -> panel.refresh())`

**Thread rule**: `onGameTick` runs on client thread — all client reads are safe there. Any Swing updates must go through `SwingUtilities.invokeLater`. Panel button clicks (EDT) that need client state must use `clientThread.invokeLater` → read → `SwingUtilities.invokeLater` → update UI.

---

## Persistence

```java
// Save (called on every mutation in RouteManager)
String json = gson.toJson(allRoutes);
configManager.setConfiguration("customtaskrouter", "routes", json);

// Load (called in startUp())
String json = configManager.getConfiguration("customtaskrouter", "routes");
List<TaskRoute> routes = gson.fromJson(json, new TypeToken<List<TaskRoute>>(){}.getType());
```

For large route collections: split into one key per route (`routes.<uuid>`) plus a `routeIndex` key listing UUIDs, to avoid undocumented single-key size limits.

---

## Import/Export

- **Export**: `ClipboardUtil.copyToClipboard(routeSerializer.toJson(route))` — one button per route row, shows "Copied!" for 2s via `javax.swing.Timer`
- **Import**: "Import from clipboard" button reads clipboard, attempts `gson.fromJson`, catches `JsonSyntaxException` and shows inline error label
- **File I/O** (Phase 7): `JFileChooser` on EDT, `Files.writeString` / `Files.readString`

---

## NPC and Object Highlighting

**NPCs**: `NpcObjectTracker` subscribes to `NpcSpawned`/`NpcDespawned`. Maintains `Map<Integer, List<NPC>>` keyed by NPC ID. When step changes, the tracker is updated with the new step's `targetNpcIds`. `TaskWorldOverlay` draws `npc.getConvexHull()`.

**Objects**: No spawn/despawn events. On step activation (and on `GameStateChanged` to `LOGGED_IN`), scan `client.getScene().getTiles()[plane][x][y]` for tiles containing matching `GameObject`/`WallObject` IDs. Cache the references; re-scan only on region transitions. Draw `tileObject.getClickbox()` in `TaskWorldOverlay`.

---

## Implementation Phases

### Phase 1 — Skeleton
Plugin loads, sidebar panel appears, no crashes. `@PluginDescriptor`, stub panel with label, `NavigationButton` registration.

### Phase 2 — Data Model + Persistence
`TaskStep`, `TaskRoute`, `CompletionMode`, `RouteSerializer` (with `WorldPointTypeAdapter`), `RouteManager` with `saveAll`/`loadAll`. Routes survive restarts.

### Phase 3 — Panel UI
`RouteListPanel`, `RouteEditorPanel`, `StepEditorPanel` (with "Set to current location" via `clientThread.invokeLater`), `ActiveRoutePanel`. Full route lifecycle in UI, no overlays yet.

### Phase 4 — Overlays (location-based steps)
`TaskStepOverlay`, `TaskWorldOverlay` (tile highlight only), `TaskMinimapOverlay` (dot only), `TaskWorldMapPoint`. All deregister cleanly on `shutDown()` and route abandon.

### Phase 5 — Completion Detection
`onGameTick` handler, `routeManager.advanceStep()`, EDT dispatch, route-complete state. Test MANUAL / REACH_LOCATION / BOTH modes.

### Phase 6 — NPC + Object Highlighting
`NpcObjectTracker`, scene object scanning with caching, convex hull / clickbox drawing in `TaskWorldOverlay`.

### Phase 7 — Import/Export + Polish
`ClipboardUtil`, export/import buttons, file I/O, validation error labels, minimap directional arrow for off-scene targets (bearing math using `client.getMinimapZoom()` + minimap widget bounds), `CustomTaskRouterConfig` options (colors, default radius, toggle per visual element).

---

## Key Gotchas

1. **Minimap off-scene arrow**: No built-in API. Compute bearing from player to target, project onto minimap circle edge. Needs `client.getMinimapZoom()` and the minimap widget's screen bounds.
2. **Object scanning**: No spawn events. Cache on step activation; invalidate on `GameStateChanged(LOGGED_IN)`. Scanning all 104×104 tiles per tick is too expensive.
3. **Thread discipline**: Client reads → client thread only. Swing writes → EDT only. Use `clientThread.invokeLater` → read → `SwingUtilities.invokeLater` → write.
4. **WorldMapPointManager cleanup**: Call `removeIf(TaskWorldMapPoint.class::isInstance)` in `shutDown()` and abandon, or ghost pins persist until client restart.
5. **ConfigManager size**: Use per-route keys for large datasets.

---

## Verification

- Start a route; confirm overlay appears with step name and description
- Walk to target tile; confirm auto-advance fires (REACH_LOCATION / BOTH modes)
- Click "Mark Complete"; confirm manual advance works (MANUAL mode)
- Confirm minimap dot appears when target is in scene; directional arrow when off-scene
- Confirm world map pin appears and updates on step change
- Confirm tile highlight and NPC/object outlines appear for relevant steps
- Export a route → copy to clipboard → delete route → import → confirm restored
- Disable plugin; confirm all overlays gone, world map pins cleared
