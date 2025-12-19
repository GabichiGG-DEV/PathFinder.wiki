# ⚙️ Configuration

PathFinder is highly customizable through the `config.yml` file located in `plugins/PathFinder/`.

## Complete config.yml File

```yaml
# PathfinderGPS Configuration File
# All particle names: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html
# All sound names: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html

# Waypoint Settings
waypoints:
  # Maximum number of waypoints per route
  max_waypoints: 30

# Particle Settings
particles:
  # Particle for waypoint markers
  # Note: Only DUST and DUST_COLOR_TRANSITION support custom colors
  # Other particles (FLAME, HEART, VILLAGER_HAPPY, etc.) will use their default appearance
  waypoint_particle: "DUST"

  # Particle for lines during waypoint session
  # Note: Only DUST and DUST_COLOR_TRANSITION support custom colors
  session_line_particle: "DUST"

  # Particle for navigation lines
  # Note: Only DUST and DUST_COLOR_TRANSITION support custom colors
  # Examples that DON'T support colors: FLAME, HEART, VILLAGER_HAPPY, ENCHANTED_HIT, etc.
  navigation_line_particle: "DUST"

  # Particle density (1-10, higher = more particles)
  particle_density: 3

# Sound Settings
sounds:
  # Sound when marking a waypoint
  waypoint_sound: "BLOCK_NOTE_BLOCK_HARP"

  # Sound volume (0.0-2.0)
  waypoint_sound_volume: 1.0

  # Sound pitch (0.5-2.0)
  waypoint_sound_pitch: 1.0

# Color Settings (RGB values 0-255)
# Note: Colors only apply to DUST and DUST_COLOR_TRANSITION particles
# If you use other particles, these color settings will be ignored
colors:
  distance_colors:
    # Close distance color (default: red)
    close: [255, 85, 85]

    # Medium distance color (default: yellow)
    medium: [255, 255, 85]

    # Far distance color (default: green)
    far: [85, 255, 85]

    # Very far distance color (default: blue)
    very_far: [85, 85, 255]

# Distance Thresholds (in blocks)
distances:
  # Distance for "close" color (0-100)
  close: 5.0

  # Distance for "medium" color (0-100)
  medium: 15.0

  # Distance for "far" color (0-100)
  far: 30.0

# Default language (must match a file in languages folder)
default_language: "en"
```

## Detailed Sections

### 🎯 Waypoints

```yaml
waypoints:
  max_waypoints: 30
```

**Description**: Maximum number of waypoints that can be created per route.

**Recommended values**:
- Minimum: 10
- Default: 30
- Recommended maximum: 100

**⚠️ Note**: Very high values (200+) may affect player performance.

---

### ✨ Particles

#### Particle Types

```yaml
particles:
  waypoint_particle: "DUST"
  session_line_particle: "DUST"
  navigation_line_particle: "DUST"
  particle_density: 3
```

**waypoint_particle**: Particle used to mark waypoints.

**session_line_particle**: Particle for lines during route creation.

**navigation_line_particle**: Particle for lines during navigation.

**particle_density**: Particle density (1-10). Higher value = more particles.

#### Available Particles

**With Color Support** (recommended):
- `DUST`
- `DUST_COLOR_TRANSITION`

**Without Color Support** (use default appearance):
- `FLAME`
- `HEART`
- `VILLAGER_HAPPY`
- `ENCHANTED_HIT`
- `PORTAL`
- `END_ROD`
- `FIREWORK`
- `CLOUD`

[Complete particle list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)

#### Configuration Examples

**Fire Effect**:
```yaml
particles:
  waypoint_particle: "FLAME"
  session_line_particle: "FLAME"
  navigation_line_particle: "FLAME"
```

**Magic Effect**:
```yaml
particles:
  waypoint_particle: "ENCHANTED_HIT"
  session_line_particle: "PORTAL"
  navigation_line_particle: "END_ROD"
```

---

### 🔊 Sounds

```yaml
sounds:
  waypoint_sound: "BLOCK_NOTE_BLOCK_HARP"
  waypoint_sound_volume: 1.0
  waypoint_sound_pitch: 1.0
```

**waypoint_sound**: Sound played when marking a waypoint.

**waypoint_sound_volume**: Sound volume (0.0 - 2.0).

**waypoint_sound_pitch**: Sound pitch (0.5 - 2.0).

#### Popular Sounds

```yaml
# Bell sound
waypoint_sound: "BLOCK_NOTE_BLOCK_BELL"

# Success sound
waypoint_sound: "ENTITY_PLAYER_LEVELUP"

# Click sound
waypoint_sound: "UI_BUTTON_CLICK"

# Portal sound
waypoint_sound: "BLOCK_PORTAL_TRIGGER"
```

[Complete sound list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)

---

### 🎨 Colors

```yaml
colors:
  distance_colors:
    close: [255, 85, 85]      # Red
    medium: [255, 255, 85]    # Yellow
    far: [85, 255, 85]        # Green
    very_far: [85, 85, 255]   # Blue
```

**Format**: `[R, G, B]` where each value is 0-255.

**⚠️ Important**: Colors only work with `DUST` and `DUST_COLOR_TRANSITION` particles.

#### Color Examples

**Red**: `[255, 0, 0]`  
**Green**: `[0, 255, 0]`  
**Blue**: `[0, 0, 255]`  
**White**: `[255, 255, 255]`  
**Black**: `[0, 0, 0]`  
**Purple**: `[128, 0, 128]`  
**Orange**: `[255, 165, 0]`  
**Pink**: `[255, 192, 203]`  
**Cyan**: `[0, 255, 255]`

#### Custom Color Schemes

**Fire Theme**:
```yaml
close: [255, 0, 0]        # Bright red
medium: [255, 100, 0]     # Orange
far: [255, 200, 0]        # Yellow
very_far: [255, 255, 100] # Light yellow
```

**Ocean Theme**:
```yaml
close: [0, 100, 255]      # Light blue
medium: [0, 150, 255]     # Medium blue
far: [0, 200, 255]        # Cyan blue
very_far: [100, 255, 255] # Light cyan
```

**Night Theme**:
```yaml
close: [100, 0, 255]      # Purple
medium: [150, 0, 200]     # Dark purple
far: [50, 0, 100]         # Very dark purple
very_far: [200, 200, 255] # Light blue
```

---

### 📏 Distances

```yaml
distances:
  close: 5.0
  medium: 15.0
  far: 30.0
```

**Description**: Defines distance thresholds (in blocks) to change particle color.

**How it works**:
- 0 - 5 blocks → `close` color
- 5 - 15 blocks → `medium` color
- 15 - 30 blocks → `far` color
- 30+ blocks → `very_far` color

#### Suggested Adjustments

**Short Distances** (small buildings):
```yaml
close: 3.0
medium: 8.0
far: 15.0
```

**Long Distances** (large worlds):
```yaml
close: 10.0
medium: 30.0
far: 60.0
```

---

### 🌐 Language

```yaml
default_language: "en"
```

**Available options**:
- `en` - English
- `es` - Español
- `pt` - Português
- `fr` - Français
- `it` - Italiano

You can also create your own custom language file.

---

## Apply Changes

After modifying `config.yml`, use:

```
/path reload
```

This will reload the configuration without needing to restart the server.

---

## Preset Configurations

### Minimal Configuration (Performance)

```yaml
waypoints:
  max_waypoints: 20

particles:
  waypoint_particle: "DUST"
  session_line_particle: "DUST"
  navigation_line_particle: "DUST"
  particle_density: 2
```

### Maximum Configuration (Visual)

```yaml
waypoints:
  max_waypoints: 50

particles:
  waypoint_particle: "DUST"
  session_line_particle: "DUST"
  navigation_line_particle: "DUST"
  particle_density: 7
```

### Fire Configuration

```yaml
particles:
  waypoint_particle: "FLAME"
  session_line_particle: "FLAME"
  navigation_line_particle: "FLAME"
  particle_density: 4

sounds:
  waypoint_sound: "BLOCK_FIRE_AMBIENT"
  waypoint_sound_volume: 0.8
```

### Magic Configuration

```yaml
particles:
  waypoint_particle: "ENCHANTED_HIT"
  session_line_particle: "PORTAL"
  navigation_line_particle: "END_ROD"
  particle_density: 5

sounds:
  waypoint_sound: "BLOCK_PORTAL_TRIGGER"
  waypoint_sound_pitch: 1.5
```

---

## Troubleshooting

### Colors don't change
- Verify you're using `DUST` or `DUST_COLOR_TRANSITION`
- Confirm RGB format: `[R, G, B]`
- Use `/path reload` after changes

### Too many/few particles
- Adjust `particle_density` (1-10)
- Low values (1-3): Fewer particles
- High values (7-10): More particles

### No sound is heard
- Verify the sound name is correct
- Adjust `waypoint_sound_volume` (try 2.0)
- Confirm sounds are enabled in your client

---

**Next**: [Languages](https://github.com/GabichiGG-DEV/PathFinder/wiki/Languages)