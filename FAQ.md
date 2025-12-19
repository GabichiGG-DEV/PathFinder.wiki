# ❓ Frequently Asked Questions (FAQ)

## General

### What is PathFinder GPS?

PathFinder GPS is a navigation plugin for Minecraft servers that allows you to create destinations and visual routes using particles to guide players through your world.

### What Minecraft versions does it work on?

PathFinder is designed for Spigot and Paper servers. Check the documentation for your specific version for compatibility.

### Is it compatible with Bukkit/Spigot/Paper?

Yes, PathFinder works on:
- ✅ Spigot
- ✅ Paper (recommended)
- ✅ Purpur
- ❓ Vanilla Bukkit (may work, but not officially supported)

### Does it affect server performance?

PathFinder is optimized to minimize impact:
- Particles are generated only for active players
- You can adjust `particle_density` to control performance
- Limiting waypoints per route helps performance

---

## Installation and Configuration

### How do I install PathFinder?

1. Download the `.jar` file
2. Place it in `plugins/`
3. Restart the server
4. Configure in `config.yml` (optional)

[See complete installation guide](https://github.com/GabichiGG-DEV/PathFinder/wiki/Installation)

### Where is the configuration file?

In `plugins/PathFinder/config.yml`

### Changes in config.yml are not applied

After editing `config.yml`, use:
```
/path reload
```

### Can I change the plugin language?

Yes, PathFinder supports 5 languages:
```
/path lang en    # English
/path lang es    # Spanish
/path lang pt    # Portuguese
/path lang fr    # French
/path lang it    # Italian
```

[See languages guide](https://github.com/GabichiGG-DEV/PathFinder/wiki/Languages)

---

## Creating Destinations

### How do I create a destination?

```
/path set              # Get tool
[Right-click]          # Mark location
/path create Spawn     # Create destination
```

[See complete guide](https://github.com/GabichiGG-DEV/PathFinder/wiki/Creating-Destinations)

### Can I create destinations without routes?

Yes, destinations work without routes. PathFinder will automatically generate a straight line.

### How many destinations can I create?

There is no set limit. You can create as many as you need.

### Do destinations work in all worlds?

Yes, but you can only navigate to destinations in the same world you are currently in.

### How do I delete a destination?

```
/path delete <name>
```

**Warning**: This will delete the destination and all its routes.

---

## Creating Routes

### Why should I create routes?

Routes are optional but useful when:
- The direct path has obstacles
- You want to show a specific safe path
- You need to guide through stairs or tunnels

### What is the correct direction to mark waypoints?

**From back to front**: From where the route starts towards the destination.

```
✅ Correct: [Start] → WP1 → WP2 → WP3 → [Destination]
```

[See detailed routes guide](https://github.com/GabichiGG-DEV/PathFinder/wiki/Creating-Routes)

### How many waypoints can I use?

Default: 30 waypoints per route.

You can change this in `config.yml`:
```yaml
waypoints:
  max_waypoints: 50
```

### Can I have multiple routes to the same destination?

Yes! You can create different routes for the same destination (example: north_route, south_route).

### I made a mistake marking waypoints, how do I undo it?

During the creation session:
```
/path ways undo
```

If you already saved the route, you'll need to recreate it.

### How do I visualize a route without navigating it?

```
/path ways <destination> view <route_name>
```

To stop visualization:
```
/path ways stop
```

---

## Navigation

### How do I start navigation?

```
/path go <destination>
```

This will use the route closest to your location or a straight line if there are no routes.

### What are the navigation modes?

- **Follow**: Follows the route with waypoints
- **NoFollow**: Straight line ignoring routes
- **Mix**: Straight line to first waypoint, then follows the route

[See complete navigation guide](https://github.com/GabichiGG-DEV/PathFinder/wiki/Navigation)

### How do I stop navigation?

Navigation stops automatically when:
- You reach the destination
- You change worlds
- You disconnect

### Why can't I navigate to a destination?

Possible causes:
- You're in a different world than the destination
- The destination doesn't exist (check with `/path list`)
- You don't have `pathfinder.use` permission

### Can I start navigation for another player?

Yes, if you have `pathfinder.admin` permission:
```
/path go <destination> follow <player>
```

---

## Particles and Visuals

### How do I change particle colors?

In `config.yml`:
```yaml
colors:
  distance_colors:
    close: [255, 0, 0]    # Red
    medium: [0, 255, 0]   # Green
    far: [0, 0, 255]      # Blue
```

**Note**: Only works with `DUST` particles.

### Can I use different particles?

Yes, in `config.yml`:
```yaml
particles:
  navigation_line_particle: "FLAME"  # Fire
```

[List of available particles](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)(https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)

### There are too many/too few particles

Adjust the density:
```yaml
particles:
  particle_density: 5  # 1-10
```

### Why don't I see colored particles?

Particles with custom color only work with:
- `DUST`
- `DUST_COLOR_TRANSITION`

Other particles like `FLAME`, `HEART`, etc. use their default appearance.

---

## Permissions

### What permissions do I need to use PathFinder?

**Normal players**:
- `pathfinder.use` - Navigate
- `pathfinder.list` - View destinations

**Administrators**:
- `pathfinder.*` - Full access

[See complete permissions guide](https://github.com/GabichiGG-DEV/PathFinder/wiki/Permissions)

### Players can't use commands

Check that they have permissions:
```
/lp user <player> permission check pathfinder.use
```

### Do OPs have all permissions?

Yes, by default OPs have full access.

---

## Integration

### Can I use PathFinder with other plugins?

Yes! PathFinder works with:
- DeluxeMenus
- Citizens (NPCs)
- ChestCommands
- MyCommand
- And many more

Use the `%player%` placeholder:
```
path go Spawn follow %player%
```

[See integration guide](https://github.com/GabichiGG-DEV/PathFinder/wiki/Integration-with-Other-Plugins)

### How do I create a GUI menu for navigation?

Use plugins like DeluxeMenus or ChestCommands. Example:
```yaml
spawn_button:
  command: 'console: path go Spawn follow %player%'
```

### Can I make an NPC start navigation?

Yes, with Citizens:
```
/npc command add path go Spawn follow %player%
```

---

## Troubleshooting

### The plugin doesn't load

1. Check server version (Spigot/Paper)
2. Review server logs
3. Confirm the `.jar` file is not corrupted
4. Try reinstalling

### Commands don't work

1. Check permissions: `/lp user <player> permission check pathfinder.use`
2. Confirm the plugin is active: `/plugins`
3. Try aliases: `/pf` or `/pathfinder`

### Routes look wrong

Possible causes:
- Waypoints marked in wrong order (must be back to front)
- Too many/too few waypoints
- Particle density too low

**Solution**: Recreate the route with the correct order.

### Error saving route

Check that:
- The destination exists
- You've marked at least 1 waypoint
- You have `pathfinder.create` permission

### Strange characters in messages

Save the language file in **UTF-8**:
```yaml
# In your editor: Save with encoding → UTF-8
```

### The config.yml file doesn't load

YAML file is format-sensitive:
- Use spaces, NOT tabs
- Check indentation (2 spaces)
- Validate at: [[YAML Lint](http://www.yamllint.com/)](http://www.yamllint.com/)

---

## Performance and Optimization

### Does PathFinder cause lag?

If configured correctly, no. Tips to optimize:

1. **Reduce particle density**:
```yaml
particle_density: 2
```

2. **Limit waypoints**:
```yaml
max_waypoints: 30
```

3. **Use routes strategically** instead of very long straight lines

### How many players can navigate simultaneously?

Hundreds of players can navigate simultaneously without significant issues if the server has good resources.

### Is Paper better than Spigot?

Yes, Paper offers better performance and optimizations that benefit PathFinder.

---

## Advanced Features

### Can I execute commands from console?

Yes, all commands work from console:
```
path go Spawn follow Steve
path create Arena
```

### Is there an API for developers?

Currently you can execute commands programmatically:
```java
Bukkit.dispatchCommand(player, "path go Spawn");
```

### Does it support PlaceholderAPI?

PathFinder can use placeholders from other plugins, but currently doesn't offer its own PAPI placeholders.

---

## Contact and Support

### Where do I report bugs?

Report bugs on the project's GitHub issues page or the corresponding support channel.

### How do I suggest new features?

Open a "Feature Request" issue on GitHub or contact the developer.

### Can I contribute translations?

Yes! Create your custom language file and share it with the community.

[See language creation guide](https://github.com/GabichiGG-DEV/PathFinder/wiki/Languages)

---

## Tips and Tricks

### Best practices for naming destinations

✅ Good names:
- `Spawn`
- `MainShop`
- `PvP_Arena`

❌ Avoid:
- Names with spaces
- Special characters
- Very long names

### How many waypoints should I use?

- **Straight zones**: 1 waypoint every 10-20 blocks
- **Complex zones**: More frequent waypoints
- **Average**: 5-15 waypoints per route

### Create routes from multiple points

For a popular destination like "Spawn", create:
- `north_route` - From north entrance
- `south_route` - From south entrance
- `mine_route` - From the mine
- `fast_route` - Shortest path

### Use Mix mode for time saving

```
/path go <destination> mix
```

Combines initial speed (straight line) with safety (guided route).

---
