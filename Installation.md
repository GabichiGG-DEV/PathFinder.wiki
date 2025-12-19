# 📦 Installation

## Requirements

- Minecraft server (Spigot/Paper/Purpur)
- Administrator permissions on the server
- Tested on Minecraft Paper 1.21.8 - 1.21.10

## Installation Process

### 1. Download the Plugin

Download the latest version of PathFinder GPS from the releases page.

### 2. Install on Server

1. Stop your Minecraft server
2. Copy the `PathFinder.jar` file to the `plugins/` folder
3. Start the server

### 3. Verify Installation

Once the server has started, verify that PathFinder loaded correctly:

```
[Server] INFO PathFinder GPS has been enabled!
```

## File Structure

After the first load, PathFinder will create the following folder structure:

```
plugins/
└── PathFinder/
    ├── config.yml
    ├── languages/
    │   ├── en.yml (English)
    │   ├── es.yml (Spanish)
    │   ├── pt.yml (Portuguese)
    │   ├── fr.yml (French)
    │   └── it.yml (Italian)
    └── data/
        └── (destination and route files)
```

## Initial Configuration

### Change Language

By default, the plugin is in English. To change to Spanish:

**Option 1: In-game (requires reload)**
```
/path lang es
```

**Option 2: From config.yml**
```yaml
default_language: "es"
```

Then use `/path reload` to apply changes.

### Verify [Permissions](https://github.com/GabichiGG-DEV/PathFinder/wiki/Permissions)

Make sure administrators have the necessary permissions. By default, OPs have all permissions.

To give permissions to specific groups, check the [Permissions](https://github.com/GabichiGG-DEV/PathFinder/wiki/Permissions) page.

## First Use

Once installed, try these commands to get familiar:

```
/path help         - View help
/path set          - Get destination tool
```

## Updating

To update PathFinder to a new version:

1. Stop the server
2. Make a backup of the `plugins/PathFinder/` folder
3. Replace the `PathFinder.jar` file with the new version
4. Start the server

**Note**: Your configurations and routes will remain intact.

## Troubleshooting

### Plugin doesn't load

- Verify you're using a compatible version of Spigot/Paper/Purpur
- Check the server console for error messages
- Make sure the `.jar` file is not corrupted

### Commands don't work

- Verify you have the necessary permissions
- Use `/path help` to see available commands
- Check that the plugin is enabled with `/plugins`

---

**Next**: [Basic Commands](https://github.com/GabichiGG-DEV/PathFinder/wiki/Basic-Commands)