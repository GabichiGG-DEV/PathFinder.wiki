# 🔗 Integration with Other Plugins

PathFinder can easily integrate with other Minecraft plugins using the `%player%` placeholder and console commands.

## Universal Placeholder

PathFinder supports the `%player%` placeholder which is automatically replaced by the name of the player executing the command.

### Basic Format
```
/path go <destination> [mode] %player% [route]
```

---

## Compatible Plugins

### DeluxeMenus

Create GUI menus for quick navigation.

**Configuration example**:
```yaml
menu_title: 'GPS Navigation'
size: 27
items:
  spawn:
    material: COMPASS
    slot: 11
    display_name: '&a&lSpawn'
    lore:
      - '&7Click to navigate to spawn'
    left_click_commands:
      - '[console] path go Spawn follow %player%'
  
  shop:
    material: EMERALD
    slot: 13
    display_name: '&e&lShop'
    lore:
      - '&7Click to go to the shop'
    left_click_commands:
      - '[console] path go MainShop mix %player% main_access'
  
  arena:
    material: DIAMOND_SWORD
    slot: 15
    display_name: '&c&lPvP Arena'
    lore:
      - '&7Click to go to the arena'
    left_click_commands:
      - '[console] path go Arena nofollow %player%'
```

---

### ChestCommands

Similar to DeluxeMenus, but simpler.

**Configuration example**:
```yaml
menu-settings:
  name: 'GPS Navigator'
  rows: 3

spawn-button:
  ID: compass
  COMMAND: 'console: path go Spawn follow %player%'
  NAME: '&aSpawn'
  LORE:
    - '&7Navigate to main spawn'
  POSITION-X: 2
  POSITION-Y: 2

shop-button:
  ID: emerald
  COMMAND: 'console: path go MainShop mix %player%'
  NAME: '&eShop'
  LORE:
    - '&7Visit the server shop'
  POSITION-X: 4
  POSITION-Y: 2
```

---

### Citizens (NPCs)

Create NPCs that start navigation when clicked.

**Basic commands**:
```
/npc create SpawnGuide
/npc select
/trait commandtrait
/npc command add path go Spawn follow %player%
```

**For multiple destinations**:
```
/npc create Guide
/npc command add path go Spawn follow %player% -p 1
/npc command add path go Shop follow %player% -p 2
/npc command add path go Arena follow %player% -p 3
```

**With interactive menu**:
```yaml
# Using Citizens + DeluxeMenus
/npc command add dmenu open navigation %player%
```

---

### CommandPanels

Create command panels with buttons.

**Example**:
```yaml
navigation:
  panel-name: '&6Navigation Panel'
  rows: 3
  commands:
    spawn:
      material: COMPASS
      name: '&aGo to Spawn'
      command: 'cpc path go Spawn follow %player%'
      slot: 11
    
    shop:
      material: EMERALD
      name: '&eGo to Shop'
      command: 'cpc path go MainShop mix %player%'
      slot: 13
```

---

### MyCommand

Create custom commands that execute PathFinder.

**Example**:
```yaml
# /mycommand spawn
commands:
  spawn:
    type: RUN_CONSOLE
    command: 
      - 'path go Spawn follow %player%'
    
  shop:
    type: RUN_CONSOLE
    command:
      - 'path go MainShop mix %player% from_spawn'
```

---

### CommandSigns

Create signs that execute commands.

**Steps**:
1. Place a sign
2. Write on the lines:
```
[Command]
path go Spawn
follow %player%
```

---

### BossShopPro

Integrate navigation into GUI shops.

**Example**:
```yaml
shop:
  - 'type:command'
  - 'name:&aNavigate to Spawn'
  - 'item:compass'
  - 'command:[console]path go Spawn follow %player%'
  - 'slot:10'
```

---

### Quests / BetonQuest

Use PathFinder to guide in quests.

**BetonQuest example**:
```yaml
events:
  navigate_to_dungeon: 'command path go Dungeon follow %player%'
  
conversations:
  elder:
    quester: 'Elder'
    first: 'start'
    NPC_options:
      start:
        text: 'Do you need to go to the dungeon?'
        pointer: 'yes,no'
    player_options:
      yes:
        text: 'Yes, please guide me'
        event: 'navigate_to_dungeon'
```

---

### PlaceholderAPI (PAPI)

**Note**: PathFinder currently doesn't offer its own PAPI placeholders, but can use PAPI placeholders in destination names and messages.

**Future example**:
```
%pathfinder_nearest_destination%
%pathfinder_destination_count%
%pathfinder_current_navigation%
```

---

## Advanced Integration Examples

### Complete Quest System

Combine Citizens + DeluxeMenus + PathFinder:

**1. NPC that opens menu**:
```
/npc create Guide
/npc command add dmenu open quests %player%
```

**2. Quest menu (DeluxeMenus)**:
```yaml
quests:
  menu_title: 'Available Quests'
  size: 27
  items:
    quest1:
      material: BOOK
      slot: 11
      display_name: '&6The Treasure Hunt'
      lore:
        - '&7Go to the mysterious cave'
        - ''
        - '&eClick to navigate'
      left_click_commands:
        - '[console] path go MysteriousCave follow %player% safe_route'
        - '[message] &aRoute activated! Follow the particles'
```

---

### Public Transport System

**1. Signs at "bus" stops**:
```
[Command]
path go Plaza
mix %player%
bus_route
```

**2. Driver NPCs**:
```
/npc create Plaza_Driver
/npc command add path go Plaza mix %player% bus_route
```

---

### Tutorial for New Players

**With Citizens + Script**:
```yaml
# Tutorial NPC script
npc_tutorial:
  interact:
    - 'npcsay Welcome! I'll show you the server'
    - 'wait 2'
    - 'npcsay First, let's go to the main spawn'
    - 'execute path go Spawn follow %player%'
    - 'wait 30'
    - 'npcsay Now, let's visit the shop'
    - 'execute path go Shop follow %player%'
```

---

### Teleport System with Cooldown

**With EssentialsX + PathFinder**:
```yaml
# Custom command
/command spawn
  - If on cooldown: path go Spawn follow %player%
  - If not: tp spawn
```

---

## Console Commands

All PathFinder commands can be executed from the server console or from other plugins.

### Syntax
```
path go <destination> [mode] <player> [route]
```

### Examples
```bash
# From console
path go Spawn follow Steve
path go Arena mix Alex north_route
path go Shop nofollow Bob

# From scripts
screen -S minecraft -p 0 -X stuff "path go Spawn follow %player%^M"
```

---

## Environment Variables

Some server management plugins can use variables:

```bash
# Example with AMP
path go Spawn follow ${PLAYER_NAME}

# Example with Pterodactyl
path go Spawn follow {{SERVER_PLAYER}}
```

---

## Discord Integration

### DiscordSRV
Execute PathFinder commands from Discord:

```yaml
# DiscordSRV config
commands:
  - alias: navigate
    command: 'path go {destination} follow {player}'
    permission: 'pathfinder.use'
```

**Usage in Discord**:
```
!navigate Spawn Steve
```

---

## Web Integration

### WebConsole / Rcon
Execute PathFinder from web pages:

```javascript
// Example with WebSocket
ws.send('path go Spawn follow ' + playerName);

// Example with REST API
fetch('/api/command', {
  method: 'POST',
  body: JSON.stringify({
    command: `path go Spawn follow ${playerName}`
  })
});
```

---

## API for Developers

If you're developing a plugin, you can execute PathFinder commands programmatically:

```java
// As player
player.performCommand("path go Spawn follow");

// As console
Bukkit.dispatchCommand(Bukkit.getConsoleSender(), 
    "path go Spawn follow " + player.getName());

// With specific permissions
if (player.hasPermission("pathfinder.use")) {
    Bukkit.dispatchCommand(player, "path go Spawn");
}
```

---

## Best Practices

### 1. Use Console for Automated Commands
```
[console] path go Spawn follow %player%
```
More reliable than having the player execute the command.

### 2. Specify Routes When Important
```
path go Shop mix %player% from_spawn
```
Guarantees the correct route is used.

### 3. Combine with Messages
```yaml
commands:
  - '[console] path go Spawn follow %player%'
  - '[message] &aNavigation activated! Follow the golden particles'
```

### 4. Check Permissions
```yaml
requirements:
  permission: 'pathfinder.use'
deny_commands:
  - '[message] &cYou don't have permission to navigate'
```

---

## Troubleshooting

### %player% doesn't work
- Check the syntax of the plugin you're using
- Some plugins use `{player}` or `$player` instead of `%player%`
- Execute as console: `[console]` instead of `[player]`

### Command doesn't execute
- Confirm PathFinder is loaded: `/plugins`
- Verify player permissions
- Test the command manually first

### Conflicts between plugins
- Check command execution priority
- Use aliases: `/pf` or `/pathfinder` instead of `/path`
- Check server logs for errors

---

**Next**: [FAQ](https://github.com/GabichiGG-DEV/PathFinder/wiki/FAQ)