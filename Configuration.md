# ⚙️ Configuración

PathFinder es altamente personalizable a través del archivo `config.yml` ubicado en `plugins/PathFinder/`.

## Archivo config.yml Completo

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

## Secciones Detalladas

### 🎯 Waypoints

```yaml
waypoints:
  max_waypoints: 30
```

**Descripción**: Número máximo de waypoints que se pueden crear por ruta.

**Valores recomendados**:
- Mínimo: 10
- Por defecto: 30
- Máximo recomendado: 100

**⚠️ Nota**: Valores muy altos (200+) pueden afectar el rendimiento del jugador.

---

### ✨ Partículas

#### Tipos de Partículas

```yaml
particles:
  waypoint_particle: "DUST"
  session_line_particle: "DUST"
  navigation_line_particle: "DUST"
  particle_density: 3
```

**waypoint_particle**: Partícula usada para marcar waypoints.

**session_line_particle**: Partícula de las líneas durante la creación de rutas.

**navigation_line_particle**: Partícula de las líneas durante la navegación.

**particle_density**: Densidad de partículas (1-10). Mayor valor = más partículas.

#### Partículas Disponibles

**Con Soporte de Color** (recomendadas):
- `DUST`
- `DUST_COLOR_TRANSITION`

**Sin Soporte de Color** (usan apariencia por defecto):
- `FLAME`
- `HEART`
- `VILLAGER_HAPPY`
- `ENCHANTED_HIT`
- `PORTAL`
- `END_ROD`
- `FIREWORK`
- `CLOUD`

[[Lista completa de partículas](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)

#### Ejemplos de Configuración

**Efecto de Fuego**:
```yaml
particles:
  waypoint_particle: "FLAME"
  session_line_particle: "FLAME"
  navigation_line_particle: "FLAME"
```

**Efecto Mágico**:
```yaml
particles:
  waypoint_particle: "ENCHANTED_HIT"
  session_line_particle: "PORTAL"
  navigation_line_particle: "END_ROD"
```

---

### 🔊 Sonidos

```yaml
sounds:
  waypoint_sound: "BLOCK_NOTE_BLOCK_HARP"
  waypoint_sound_volume: 1.0
  waypoint_sound_pitch: 1.0
```

**waypoint_sound**: Sonido que se reproduce al marcar un waypoint.

**waypoint_sound_volume**: Volumen del sonido (0.0 - 2.0).

**waypoint_sound_pitch**: Tono del sonido (0.5 - 2.0).

#### Sonidos Populares

```yaml
# Sonido de campana
waypoint_sound: "BLOCK_NOTE_BLOCK_BELL"

# Sonido de éxito
waypoint_sound: "ENTITY_PLAYER_LEVELUP"

# Sonido de click
waypoint_sound: "UI_BUTTON_CLICK"

# Sonido de portal
waypoint_sound: "BLOCK_PORTAL_TRIGGER"
```

[[Lista completa de sonidos](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)

---

### 🎨 Colores

```yaml
colors:
  distance_colors:
    close: [255, 85, 85]      # Rojo
    medium: [255, 255, 85]    # Amarillo
    far: [85, 255, 85]        # Verde
    very_far: [85, 85, 255]   # Azul
```

**Formato**: `[R, G, B]` donde cada valor es 0-255.

**⚠️ Importante**: Los colores solo funcionan con partículas `DUST` y `DUST_COLOR_TRANSITION`.

#### Ejemplos de Colores

**Rojo**: `[255, 0, 0]`  
**Verde**: `[0, 255, 0]`  
**Azul**: `[0, 0, 255]`  
**Blanco**: `[255, 255, 255]`  
**Negro**: `[0, 0, 0]`  
**Morado**: `[128, 0, 128]`  
**Naranja**: `[255, 165, 0]`  
**Rosa**: `[255, 192, 203]`  
**Cyan**: `[0, 255, 255]`

#### Esquemas de Color Personalizados

**Tema Fuego**:
```yaml
close: [255, 0, 0]        # Rojo brillante
medium: [255, 100, 0]     # Naranja
far: [255, 200, 0]        # Amarillo
very_far: [255, 255, 100] # Amarillo claro
```

**Tema Océano**:
```yaml
close: [0, 100, 255]      # Azul claro
medium: [0, 150, 255]     # Azul medio
far: [0, 200, 255]        # Azul cyan
very_far: [100, 255, 255] # Cyan claro
```

**Tema Noche**:
```yaml
close: [100, 0, 255]      # Morado
medium: [150, 0, 200]     # Morado oscuro
far: [50, 0, 100]         # Morado muy oscuro
very_far: [200, 200, 255] # Azul claro
```

---

### 📏 Distancias

```yaml
distances:
  close: 5.0
  medium: 15.0
  far: 30.0
```

**Descripción**: Define los umbrales de distancia (en bloques) para cambiar el color de las partículas.

**Cómo funciona**:
- 0 - 5 bloques → Color `close`
- 5 - 15 bloques → Color `medium`
- 15 - 30 bloques → Color `far`
- 30+ bloques → Color `very_far`

#### Ajustes Sugeridos

**Distancias Cortas** (edificios pequeños):
```yaml
close: 3.0
medium: 8.0
far: 15.0
```

**Distancias Largas** (mundos grandes):
```yaml
close: 10.0
medium: 30.0
far: 60.0
```

---

### 🌐 Idioma

```yaml
default_language: "en"
```

**Opciones disponibles**:
- `en` - English
- `es` - Español
- `pt` - Português
- `fr` - Français
- `it` - Italiano

También puedes crear tu propio archivo de idioma personalizado.

---

## Aplicar Cambios

Después de modificar `config.yml`, usa:

```
/path reload
```

Esto recargará la configuración sin necesidad de reiniciar el servidor.

---

## Configuraciones Preestablecidas

### Configuración Mínima (Rendimiento)

```yaml
waypoints:
  max_waypoints: 20

particles:
  waypoint_particle: "DUST"
  session_line_particle: "DUST"
  navigation_line_particle: "DUST"
  particle_density: 2
```

### Configuración Máxima (Visual)

```yaml
waypoints:
  max_waypoints: 50

particles:
  waypoint_particle: "DUST"
  session_line_particle: "DUST"
  navigation_line_particle: "DUST"
  particle_density: 7
```

### Configuración Fuego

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

### Configuración Mágica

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

## Solución de Problemas

### Los colores no cambian
- Verifica que estés usando `DUST` o `DUST_COLOR_TRANSITION`
- Confirma el formato RGB: `[R, G, B]`
- Usa `/path reload` después de cambios

### Demasiadas/Pocas partículas
- Ajusta `particle_density` (1-10)
- Valores bajos (1-3): Menos partículas
- Valores altos (7-10): Más partículas

### No se escucha el sonido
- Verifica que el nombre del sonido sea correcto
- Ajusta `waypoint_sound_volume` (prueba con 2.0)
- Confirma que los sonidos estén habilitados en tu cliente

---

**Siguiente**: [[Idiomas](https://claude.ai/chat/Languages)](Languages)