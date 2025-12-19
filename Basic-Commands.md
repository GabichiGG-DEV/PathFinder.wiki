# 📝 Basic Commands

## Main Command Aliases

The main `/path` command has the following aliases for ease of use:
- `/path`
- `/pathfinder`
- `/pf`

All work the same way.

## Essential Commands

### Help
```
/path help
```
Shows help information about the plugin commands.

---

### Get Destination Tool
```
/path set
```

**Description**: Gives you a Diamond Shovel that serves as a tool to mark destinations.

**Usage**:
1. Execute the command
2. You will receive a Diamond Shovel
3. Right-click on any block to mark that location as a destination
4. Particles will appear on the marked block

**Required permission**: `pathfinder.set`

---

### Create Destination
```
/path create <name>
```

**Description**: Creates a destination with the specified name at the location previously marked with `/path set`.

**Example**:
```
/path create Spawn
/path create MainShop
/path create PvP_Arena
```

**Required permission**: `pathfinder.create`

**Note**: You must have marked a location with the tool before using this command.

---

### List Destinations
```
/path list
```

**Description**: Shows a list of all destinations created in all server worlds.

**Information shown**:
- Destination name
- World where it's located
- Coordinates (X, Y, Z)
- Number of routes created

**Required permission**: `pathfinder.list`

---

### Delete Destination
```
/path delete <destination>
/path remove <destination>
```

**Description**: Deletes a destination and all its associated routes.

**Example**:
```
/path delete Spawn
/path remove MainShop
```

**Required permission**: `pathfinder.delete`

**Warning**: This action is permanent and will delete all routes created for that destination.

---

### Change Language
```
/path lang <language>
/path language <language>
```

**Description**: Changes the plugin language.

**Available languages**:
- `en` - English
- `es` - Spanish
- `pt` - Portuguese
- `fr` - French
- `it` - Italian

**Example**:
```
/path lang en
/path language es
```

**Required permission**: `pathfinder.admin`

---

### Reload Configuration
```
/path reload
```

**Description**: Reloads all plugin configuration files without needing to restart the server.

**Files reloaded**:
- `config.yml`
- Language files (`languages/*.yml`)
- Destination and route data

**Required permission**: `pathfinder.admin`

---

## Advanced Commands

For more advanced commands, check these pages:
- [Creating Routes](https://github.com/GabichiGG-DEV/PathFinder/wiki/Creating-Routes)- Commands to create routes with waypoints
- [Navigation](https://github.com/GabichiGG-DEV/PathFinder/wiki/Navigation)- Commands to use routes
- [Permissions](https://github.com/GabichiGG-DEV/PathFinder/wiki/Permissions) - Complete list of permissions

## Console Usage

All commands can be executed from the server console. For commands that require a target player, add the player name at the end:

```
path set Steve
path create Spawn
path go HUB follow Steve
```

---

**Next**: [Creating Destinations](https://github.com/GabichiGG-DEV/PathFinder/wiki/Creating-Destinations)