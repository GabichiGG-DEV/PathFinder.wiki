# 🛤️ Creating Routes

Routes are visual paths that guide players from their current location to a destination using waypoints (checkpoints).

[Click here to watch the basic tutorial](https://www.youtube.com/watch?v=Nc2t7h-MOEg)

## Why Create Routes?

Routes are useful when:
- The direct path goes through obstacles (mountains, lava, oceans)
- You want to show a safe and specific path
- You need to avoid dangerous zones
- You need to guide through stairs, bridges, or tunnels

## Basic Concepts

### Waypoints
A **waypoint** is a checkpoint in your route. Routes are built by connecting multiple waypoints.

### Waypoint Direction
**⚠️ VERY IMPORTANT**: Waypoints must be marked **from back to front**, meaning from where the route starts towards the destination.

#### ✅ Correct
```
[Destination] ←── (Waypoint 3) ←── (Waypoint 2) ←── (Waypoint 1) ←── [Start]
```

#### ❌ Incorrect
```
[Destination] ───→ (Waypoint 1) ───→ (Waypoint 2) ───→ (Waypoint 3) ───→ [Start]
```

Marking in the wrong order will cause visualization errors.

## Creation Process

### Step 1: Start Waypoint Session

```
/path ways create <destination>
```

**Example**:
```
/path ways create Spawn
```

You will receive a **Compass** as a tool to mark waypoints.

**Note**: The destination must exist previously (created with `/path create`).

### Step 2: Mark Waypoints

1. Stand where you want the **first waypoint** (closest to the route start)
2. **Right-click** with the compass
3. You will see a **particle preview** of the route
4. Repeat the process for each additional waypoint

**Visualization**:
- After marking **Waypoint 1**, you'll see particles connecting to the destination
- Each additional waypoint will show the complete route with particles

### Step 3: Undo Waypoints (Optional)

If you made a mistake during the session:

```
/path ways undo
```

This command removes the last marked waypoint. It only works **during the active session**.

### Step 4: Save the Route

```
/path ways <destination> save <route_name>
```

**Example**:
```
/path ways Spawn save north_route
/path ways MainShop save safe_path
```

Your route has been saved!

## Waypoint Configuration

### Waypoint Limit

By default, you can create up to **30 waypoints** per route.

To change this limit, edit `config.yml`:

```yaml
waypoints:
  max_waypoints: 30  # Change this value
```

**Recommendation**: Don't exceed 100 waypoints to maintain good performance.

### Apply Changes

After modifying `config.yml`:
```
/path reload
```

## Multiple Routes per Destination

You can create **multiple routes** for the same destination. This is useful for:
- Different entry points (north, south, east, west)
- Alternative routes (fast route vs scenic route)
- Access from different zones

### Practical Example

For the "Spawn" destination:
```
/path ways create Spawn
[Mark waypoints from the north]
/path ways Spawn save north_route

/path ways create Spawn
[Mark waypoints from the south]
/path ways Spawn save south_route

/path ways create Spawn
[Mark waypoints from the mine]
/path ways Spawn save from_mine
```

## Automatic Route Selection

When a player uses navigation, PathFinder automatically selects the **closest route** to their current location.

**Example**:
If the "Spawn" destination has 3 routes:
- Route 1: 10 blocks from the player
- Route 2: 4 blocks from the player ← **This one will be used**
- Route 3: 6 blocks from the player

## Viewing Routes

### View a Specific Route

```
/path ways <destination> view <route_name>
```

**Example**:
```
/path ways Spawn view north_route
```

This will display the complete route with particles so you can verify it.

### Stop Visualization

```
/path ways stop
```

**Note**: These commands only work if routes have been created previously.

## Tips and Best Practices

### 1. Plan Your Route
Before starting, walk the complete route to identify key points.

### 2. Strategic Waypoints
Place waypoints at:
- ✅ Direction changes
- ✅ Start/end of stairs
- ✅ Tunnel entrances/exits
- ✅ Points before obstacles
- ❌ Not every block (unnecessary)

### 3. Spacing
- **Straight zones**: Waypoints every 10-20 blocks
- **Complex zones**: More frequent waypoints
- **Sharp turns**: One waypoint at each turn

### 4. Height
Waypoints save Y coordinates (height). Make sure you're at the correct height when marking them.

### 5. Descriptive Names
```
✅ north_route, fast_path, main_access
❌ route1, r, asdf
```

## Troubleshooting

### The route looks wrong
- Verify that you marked waypoints **from back to front**
- Use `/path ways undo` to correct during the session
- Recreate the route if necessary

### Too many waypoints
- You've reached the configured limit
- Increase `max_waypoints` in `config.yml`
- Or use fewer waypoints in straight zones

### Can't save the route
- Verify that the destination exists
- Make sure you've marked at least 1 waypoint
- Check that you have permissions

## Complete Examples

### Simple Route (Spawn from north entrance)
```
/path ways create Spawn
[Position yourself at the north entrance]
[Right-click - Waypoint 1]
[Move towards spawn]
[Right-click - Waypoint 2]
[Move further]
[Right-click - Waypoint 3]
/path ways Spawn save from_north
```

### Complex Route (Mine with stairs)
```
/path ways create Mine
[Surface - Waypoint 1]
[Stair start - Waypoint 2]
[Mid stairs - Waypoint 3]
[Stair end - Waypoint 4]
[Tunnel - Waypoint 5]
[Mine entrance - Waypoint 6]
/path ways Mine save main_entrance
```

---

**Next**: [Navigation](https://claude.ai/wiki/Navigation)