# RuneLite API Reference — Custom Task Router

## Key Imports

```java
// Core plugin
import net.runelite.client.plugins.Plugin;
import net.runelite.client.plugins.PluginDescriptor;

// Client
import net.runelite.api.Client;
import net.runelite.api.Player;
import net.runelite.api.coords.WorldPoint;
import net.runelite.api.coords.LocalPoint;
import net.runelite.api.NPC;
import net.runelite.api.GameObject;
import net.runelite.api.WallObject;
import net.runelite.api.Tile;
import net.runelite.api.Scene;
import net.runelite.api.events.GameTick;
import net.runelite.api.events.GameStateChanged;
import net.runelite.api.events.NpcSpawned;
import net.runelite.api.events.NpcDespawned;
import net.runelite.api.GameState;

// Overlays
import net.runelite.client.ui.overlay.Overlay;
import net.runelite.client.ui.overlay.OverlayLayer;
import net.runelite.client.ui.overlay.OverlayPosition;
import net.runelite.client.ui.overlay.OverlayManager;
import net.runelite.client.ui.overlay.OverlayUtil;
import net.runelite.client.ui.overlay.components.PanelComponent;
import net.runelite.client.ui.overlay.components.TitleComponent;
import net.runelite.client.ui.overlay.components.LineComponent;
import net.runelite.client.ui.overlay.worldmap.WorldMapPoint;
import net.runelite.client.ui.overlay.worldmap.WorldMapPointManager;

// Config
import net.runelite.client.config.Config;
import net.runelite.client.config.ConfigGroup;
import net.runelite.client.config.ConfigItem;
import net.runelite.client.config.ConfigManager;

// UI
import net.runelite.client.ui.ClientToolbar;
import net.runelite.client.ui.NavigationButton;
import net.runelite.client.ui.PluginPanel;
import net.runelite.client.ui.ColorScheme;
import net.runelite.client.ui.FontManager;
import net.runelite.client.callback.ClientThread;

// Events
import net.runelite.client.eventbus.Subscribe;

// Util
import net.runelite.client.util.ImageUtil;
import net.runelite.client.util.SwingUtil;

// Guice (DI)
import com.google.inject.Inject;
import com.google.inject.Provides;
import com.google.inject.Singleton;

// Gson
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.TypeAdapter;
import com.google.gson.reflect.TypeToken;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonWriter;

// Lombok
import lombok.extern.slf4j.Slf4j;
import lombok.Data;
import lombok.Builder;
import lombok.NoArgsConstructor;
import lombok.AllArgsConstructor;
```

---

## Plugin Class Template

```java
@Slf4j
@PluginDescriptor(
    name = "Custom Task Router",
    description = "Create and follow custom task routes with visual guidance",
    tags = {"task", "route", "guide", "custom"}
)
public class CustomTaskRouterPlugin extends Plugin {

    @Inject private Client client;
    @Inject private ClientThread clientThread;
    @Inject private ConfigManager configManager;
    @Inject private OverlayManager overlayManager;
    @Inject private ClientToolbar clientToolbar;
    @Inject private WorldMapPointManager worldMapPointManager;

    @Provides
    CustomTaskRouterConfig provideConfig(ConfigManager configManager) {
        return configManager.getConfig(CustomTaskRouterConfig.class);
    }

    @Override
    protected void startUp() throws Exception { ... }

    @Override
    protected void shutDown() throws Exception { ... }

    @Subscribe
    public void onGameTick(GameTick event) { ... }
}
```

---

## Config Interface Template

```java
@ConfigGroup("customtaskrouter")
public interface CustomTaskRouterConfig extends Config {

    @ConfigItem(keyName = "showOverlay", name = "Show HUD", description = "Show step overlay on screen")
    default boolean showOverlay() { return true; }

    @ConfigItem(keyName = "showMinimap", name = "Show Minimap Marker", description = "")
    default boolean showMinimap() { return true; }

    @Alpha  // allows alpha channel in color picker
    @ConfigItem(keyName = "highlightColor", name = "Highlight Color", description = "")
    default Color highlightColor() { return new Color(0, 255, 0, 100); }
}
```

---

## Overlay Templates

### HUD (on-screen text panel)
```java
@Singleton
public class TaskStepOverlay extends Overlay {
    private final PanelComponent panelComponent = new PanelComponent();

    @Inject
    public TaskStepOverlay(RouteManager routeManager) {
        setPosition(OverlayPosition.BOTTOM_LEFT);
        setLayer(OverlayLayer.ABOVE_SCENE);
        this.routeManager = routeManager;
    }

    @Override
    public Dimension render(Graphics2D graphics) {
        TaskStep step = routeManager.getCurrentStep();
        if (step == null) return null;

        panelComponent.getChildren().clear();
        panelComponent.getChildren().add(TitleComponent.builder()
            .text(step.getName()).color(Color.WHITE).build());
        if (step.getDescription() != null) {
            panelComponent.getChildren().add(LineComponent.builder()
                .left(step.getDescription()).leftColor(Color.LIGHT_GRAY).build());
        }
        return panelComponent.render(graphics);
    }
}
```

### Tile Highlight
```java
// In TaskWorldOverlay.render():
WorldPoint target = step.getTargetLocation();
if (target != null) {
    LocalPoint lp = LocalPoint.fromWorld(client, target);
    if (lp != null) {
        Tile tile = client.getScene()
            .getTiles()[client.getPlane()][lp.getSceneX()][lp.getSceneY()];
        if (tile != null) {
            OverlayUtil.renderTileOverlay(graphics, tile, HIGHLIGHT_COLOR);
        }
    }
}
```

### NPC Outline
```java
// In TaskWorldOverlay.render():
for (NPC npc : npcObjectTracker.getTrackedNpcs()) {
    Shape hull = npc.getConvexHull();
    if (hull != null) {
        graphics.setColor(NPC_COLOR);
        graphics.draw(hull);
    }
}
```

### Object Outline
```java
// In TaskWorldOverlay.render():
for (TileObject obj : npcObjectTracker.getTrackedObjects()) {
    Shape box = obj.getClickbox();
    if (box != null) {
        graphics.setColor(OBJECT_COLOR);
        graphics.draw(box);
    }
}
```

### Minimap Dot (in-scene)
```java
// In TaskMinimapOverlay.render():
setLayer(OverlayLayer.ABOVE_WIDGETS);
LocalPoint lp = LocalPoint.fromWorld(client, target);
if (lp != null) {
    // target is in the loaded scene
    OverlayUtil.renderMinimapLocation(graphics, client, lp, MARKER_COLOR);
}
```

### Minimap Directional Arrow (off-scene, Phase 7)
```java
// Compute bearing from player to target, draw arrow on minimap edge
Widget minimapWidget = client.getWidget(WidgetInfo.RESIZABLE_MINIMAP_DRAW_AREA);
if (minimapWidget == null) return null;

Rectangle minimapBounds = minimapWidget.getBounds();
Point center = new Point(
    minimapBounds.x + minimapBounds.width / 2,
    minimapBounds.y + minimapBounds.height / 2
);
double radius = Math.min(minimapBounds.width, minimapBounds.height) / 2.0 - 10;

WorldPoint player = client.getLocalPlayer().getWorldLocation();
double dx = target.getX() - player.getX();
double dy = target.getY() - player.getY();
double angle = Math.atan2(-dy, dx);  // OSRS Y-axis is inverted

int arrowX = (int) (center.x + radius * Math.cos(angle));
int arrowY = (int) (center.y + radius * Math.sin(angle));
// Draw arrow head at (arrowX, arrowY) pointing in direction of angle
```

---

## WorldMapPoint

```java
import net.runelite.client.ui.overlay.worldmap.WorldMapPoint;

public class TaskWorldMapPoint extends WorldMapPoint {
    public TaskWorldMapPoint(WorldPoint point, BufferedImage image) {
        super(point, image);
        setJumpOnClick(true);
        setName("Current Task Target");
        setSnapToEdge(true);      // shows indicator when off-map area
        setTooltipVisible(true);
    }
}

// In plugin:
worldMapPointManager.removeIf(TaskWorldMapPoint.class::isInstance);
if (step.getTargetLocation() != null) {
    worldMapPointManager.add(new TaskWorldMapPoint(step.getTargetLocation(), pinImage));
}
```

---

## Sidebar Panel

```java
// In plugin startUp():
final BufferedImage icon = ImageUtil.loadImageResource(getClass(), "/icon.png");
navButton = NavigationButton.builder()
    .tooltip("Custom Task Router")
    .icon(icon)
    .priority(7)
    .panel(panel)
    .build();
clientToolbar.addNavigation(navButton);

// In plugin shutDown():
clientToolbar.removeNavigation(navButton);
```

```java
// PluginPanel subclass - use RuneLite's dark theme colors
public class CustomTaskRouterPanel extends PluginPanel {
    public CustomTaskRouterPanel() {
        super(false);  // false = don't wrap in scroll pane
        setBackground(ColorScheme.DARK_GRAY_COLOR);
        setLayout(new BorderLayout());
    }
}
```

### ColorScheme Constants
```java
ColorScheme.DARK_GRAY_COLOR       // #3C3F41 — panel background
ColorScheme.DARKER_GRAY_COLOR     // #313335 — darker panel sections
ColorScheme.DARKER_GRAY_HOVER_COLOR
ColorScheme.MEDIUM_GRAY_COLOR     // #6E6E6E — secondary text
ColorScheme.LIGHT_GRAY_COLOR      // #ADADAD — primary text
ColorScheme.BRAND_ORANGE          // RuneLite orange accent
ColorScheme.GRAND_EXCHANGE_LIMIT  // red
ColorScheme.PROGRESS_COMPLETE_COLOR // green
```

---

## ConfigManager Persistence

```java
private static final String CONFIG_GROUP = "customtaskrouter";
private static final String ROUTES_KEY = "routes";

// Save all routes
void saveAll(List<TaskRoute> routes) {
    String json = gson.toJson(routes);
    configManager.setConfiguration(CONFIG_GROUP, ROUTES_KEY, json);
}

// Load all routes
List<TaskRoute> loadAll() {
    String json = configManager.getConfiguration(CONFIG_GROUP, ROUTES_KEY);
    if (json == null || json.isEmpty()) return new ArrayList<>();
    try {
        return gson.fromJson(json, new TypeToken<List<TaskRoute>>(){}.getType());
    } catch (JsonSyntaxException e) {
        log.warn("Failed to load routes", e);
        return new ArrayList<>();
    }
}

// Per-route keys (for large datasets)
void saveRoute(TaskRoute route) {
    configManager.setConfiguration(CONFIG_GROUP, "route." + route.getId(), gson.toJson(route));
    // Also maintain an index of all IDs
    ...
}
```

---

## WorldPoint TypeAdapter (for Gson)

```java
public class WorldPointTypeAdapter extends TypeAdapter<WorldPoint> {
    @Override
    public void write(JsonWriter out, WorldPoint value) throws IOException {
        if (value == null) { out.nullValue(); return; }
        out.beginObject();
        out.name("x").value(value.getX());
        out.name("y").value(value.getY());
        out.name("plane").value(value.getPlane());
        out.endObject();
    }

    @Override
    public WorldPoint read(JsonReader in) throws IOException {
        if (in.peek() == JsonToken.NULL) { in.nextNull(); return null; }
        int x = 0, y = 0, plane = 0;
        in.beginObject();
        while (in.hasNext()) {
            switch (in.nextName()) {
                case "x": x = in.nextInt(); break;
                case "y": y = in.nextInt(); break;
                case "plane": plane = in.nextInt(); break;
                default: in.skipValue();
            }
        }
        in.endObject();
        return new WorldPoint(x, y, plane);
    }
}
```

---

## Thread Safety Rules

| Operation | Thread |
|---|---|
| Read `client.*` (scene, player, NPCs) | Client thread only |
| Update Swing components | EDT only |
| `@Subscribe` event handlers | Client thread |
| `Overlay.render()` | Client thread |
| Panel button click handlers | EDT |
| `clientThread.invokeLater(...)` | Schedules on client thread |
| `SwingUtilities.invokeLater(...)` | Schedules on EDT |

### Common Pattern: Button click that needs client data
```java
// In panel button ActionListener (runs on EDT):
clientThread.invokeLater(() -> {
    WorldPoint location = client.getLocalPlayer().getWorldLocation();
    SwingUtilities.invokeLater(() -> {
        xField.setValue(location.getX());
        yField.setValue(location.getY());
        planeField.setValue(location.getPlane());
    });
});
```

---

## NPC Tracking Pattern

```java
@Singleton
public class NpcObjectTracker {
    @Inject private Client client;

    private final Set<Integer> trackedNpcIds = new HashSet<>();
    private final List<NPC> trackedNpcs = new ArrayList<>();
    private final List<TileObject> trackedObjects = new ArrayList<>();
    private final Set<Integer> trackedObjectIds = new HashSet<>();

    @Subscribe
    public void onNpcSpawned(NpcSpawned event) {
        NPC npc = event.getNpc();
        if (trackedNpcIds.contains(npc.getId())) {
            trackedNpcs.add(npc);
        }
    }

    @Subscribe
    public void onNpcDespawned(NpcDespawned event) {
        trackedNpcs.remove(event.getNpc());
    }

    // Call this when the current step changes
    public void updateStep(TaskStep step) {
        trackedNpcIds.clear();
        trackedNpcs.clear();
        trackedObjects.clear();
        trackedObjectIds.clear();

        if (step == null) return;

        if (step.getTargetNpcIds() != null) {
            trackedNpcIds.addAll(step.getTargetNpcIds());
            // Populate from currently visible NPCs
            client.getNpcs().stream()
                .filter(n -> trackedNpcIds.contains(n.getId()))
                .forEach(trackedNpcs::add);
        }

        if (step.getTargetObjectIds() != null) {
            trackedObjectIds.addAll(step.getTargetObjectIds());
            scanSceneForObjects();
        }
    }

    // Call on GameStateChanged(LOGGED_IN) and step changes
    public void scanSceneForObjects() {
        trackedObjects.clear();
        if (trackedObjectIds.isEmpty()) return;

        Tile[][] tiles = client.getScene().getTiles()[client.getPlane()];
        for (Tile[] row : tiles) {
            for (Tile tile : row) {
                if (tile == null) continue;
                for (GameObject obj : tile.getGameObjects()) {
                    if (obj != null && trackedObjectIds.contains(obj.getId())) {
                        trackedObjects.add(obj);
                    }
                }
                WallObject wall = tile.getWallObject();
                if (wall != null && trackedObjectIds.contains(wall.getId())) {
                    trackedObjects.add(wall);
                }
                DecorativeObject deco = tile.getDecorativeObject();
                if (deco != null && trackedObjectIds.contains(deco.getId())) {
                    trackedObjects.add(deco);
                }
                GroundObject ground = tile.getGroundObject();
                if (ground != null && trackedObjectIds.contains(ground.getId())) {
                    trackedObjects.add(ground);
                }
            }
        }
    }

    public List<NPC> getTrackedNpcs() { return Collections.unmodifiableList(trackedNpcs); }
    public List<TileObject> getTrackedObjects() { return Collections.unmodifiableList(trackedObjects); }
}
```

---

## Build File (build.gradle)

```groovy
plugins {
    id 'java'
    id 'com.github.johnrengelman.shadow' version '7.1.2'
}

group = 'com.customtaskrouter'
version = '1.0-SNAPSHOT'

repositories {
    mavenLocal()
    maven { url = 'https://repo.runelite.net' }
    mavenCentral()
}

def runeLiteVersion = 'latest.release'

dependencies {
    compileOnly group: 'net.runelite', name: 'client', version: runeLiteVersion
    compileOnly 'org.projectlombok:lombok:1.18.30'
    annotationProcessor 'org.projectlombok:lombok:1.18.30'

    testImplementation 'junit:junit:4.13.2'
    testImplementation group: 'net.runelite', name: 'client', version: runeLiteVersion
    testImplementation group: 'net.runelite', name: 'jshell', version: runeLiteVersion
}

group = 'com.customtaskrouter'
version = '1.0'

compileJava {
    options.encoding = 'UTF-8'
    options.release = 11
}

shadowJar {
    archiveClassifier.set('')
}
```

---

## settings.gradle

```groovy
rootProject.name = 'custom-task-router'
```

---

## Gradle Wrapper Setup Command

Run once to initialize wrapper:
```
gradle wrapper --gradle-version 7.6
```

---

## Key Gotchas

1. **WorldMapPointManager** — Always call `worldMapPointManager.removeIf(TaskWorldMapPoint.class::isInstance)` in `shutDown()`. Ghost pins persist across sessions.

2. **`LocalPoint.fromWorld()` returns null** when the WorldPoint is outside the currently loaded scene (~104x104 tiles). Always null-check before using.

3. **Scene tile scan is expensive** — Never scan all 104x104 tiles every game tick. Cache on step activation; invalidate on `GameStateChanged(LOGGED_IN)` only.

4. **`OverlayUtil.renderTileOverlay`** expects a `Tile`, not a `LocalPoint`. Get the tile via `client.getScene().getTiles()[plane][sceneX][sceneY]`.

5. **`@ConfigGroup` must match** the string used in `configManager.setConfiguration(group, key, value)` calls.

6. **Panel construction** — RuneLite panels must be constructed on the EDT. Use `@Inject` with Guice (which handles this) or `SwingUtilities.invokeAndWait` in `startUp()`.

7. **`PluginPanel` scroll** — Pass `false` to `super(false)` if you want to manage your own scroll panes. Pass `true` (default) to get a wrapping scroll pane automatically.

8. **ImageUtil.loadImageResource** — Image must be in `src/main/resources` under the plugin's package path. E.g., `/com/customtaskrouter/icon.png`.

9. **`WorldPoint.distanceTo`** only computes horizontal (Chebyshev) distance ignoring plane. For cross-plane tasks, also check `player.getPlane() == target.getPlane()`.

10. **NPC IDs shift** — Some NPCs have multiple IDs depending on animation state. Use `npc.getId()` which returns the current composite ID. Check the OSRS Wiki for all variant IDs.
