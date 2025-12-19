# 🎯 Creating Destinations

Destinations are marked locations in your world that players can use to navigate. This guide will teach you how to create and manage destinations.

## What is a Destination?

A destination is a reference point in your Minecraft world that can be:
- Server spawn
- Shops
- PvP arenas
- Dungeons
- Cities
- Any important location

## Creation Process

### Step 1: Get the Tool

```
/path set
```

You will receive a **Diamond Shovel** that works as a GPS tool.

### Step 2: Mark the Location

1. Go to the exact place where you want to create the destination
2. **Right-click** on a block with the Diamond Shovel
3. You will see **particles** appear on the block, confirming the location was marked
4. The coordinates are temporarily saved

### Step 3: Create the Destination

```
/path create <name>
```

**Example**:
```
/path create Spawn
```

Done! Your destination has been created and saved.

## Tips for Naming Destinations

### ✅ Good Names
- `Spawn`
- `MainShop`
- `PvP_Arena`
- `North_Mine`
- `Capital_City`

### ❌ Avoid
- Names with spaces: `My Shop` (use `MyShop` or `My_Shop`)
- Very long names
- Special characters: `#Spawn!`

## Destination Management

### View All Destinations

```
/path list
```

This command shows:
- 📍 Destination name
- 🌍 World
- 📊 Coordinates (X, Y, Z)
- 🛤️ Number of routes

**Example output**:
```
Available destinations:
━━━━━━━━━━━━━━━━━━━━━━
🎯 Spawn
   World: world
   Coordinates: 100, 64, -200
   Routes: 3

🎯 MainShop
   World: world
   Coordinates: 250, 70, 150
   Routes: 1
```

### Delete a Destination

```
/path delete <name>
```

**Example**:
```
/path delete Spawn
```

**⚠️ Warning**: This will delete the destination and **all its routes** permanently.

## Multi-World Destinations

PathFinder supports multiple worlds. You can create destinations in:
- `world` (Overworld)
- `world_nether` (Nether)
- `world_the_end` (The End)
- Any custom world

### Important about Multi-World

- You can only navigate to destinations in the **same world** you're in
- You cannot start navigation from one world to another
- The `/path list` command shows destinations from all worlds
- Each world manages its destinations independently

## Use Cases

### Survival Server
```
/path create Spawn
/path create CommunityShop
/path create PublicFarm
/path create EnchantingTable
```

### PvP Server
```
/path create Arena1
/path create Arena2
/path create PvPLobby
/path create WeaponShop
```

### Roleplay Server
```
/path create CentralSquare
/path create CityHall
/path create Harbor
/path create Market
```

## Best Practices

1. **Precise Location**: Mark the destination exactly where you want players to arrive
2. **Descriptive Names**: Use names that are easy to remember and type
3. **Organization**: Maintain a consistent naming convention
4. **Documentation**: Keep a record of your important destinations

## Next Step

Once destinations are created, you can:
- Create **custom routes** with waypoints → [Creating Routes](https://github.com/GabichiGG-DEV/PathFinder/wiki/Creating-Routes)
- Use **direct navigation** without routes → [Navigation](https://github.com/GabichiGG-DEV/PathFinder/wiki/Navigation)

---

**Next**: [Creating Routes](https://github.com/GabichiGG-DEV/PathFinder/wiki/Creating-Routes)