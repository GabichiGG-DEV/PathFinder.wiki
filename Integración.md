# 🔗 Integración con Otros Plugins

PathFinder puede integrarse fácilmente con otros plugins de Minecraft usando el placeholder `%player%` y comandos desde consola.

## Placeholder Universal

PathFinder soporta el placeholder `%player%` que es reemplazado automáticamente por el nombre del jugador que ejecuta el comando.

### Formato Básico
```
/path go <destino> [modo] %player% [ruta]
```

---

## Plugins Compatibles

### DeluxeMenus

Crea menús GUI para navegación rápida.

**Ejemplo de configuración**:
```yaml
menu_title: 'Navegación GPS'
size: 27
items:
  spawn:
    material: COMPASS
    slot: 11
    display_name: '&a&lSpawn'
    lore:
      - '&7Click para navegar al spawn'
    left_click_commands:
      - '[console] path go Spawn follow %player%'
  
  shop:
    material: EMERALD
    slot: 13
    display_name: '&e&lTienda'
    lore:
      - '&7Click para ir a la tienda'
    left_click_commands:
      - '[console] path go TiendaPrincipal mix %player% acceso_principal'
  
  arena:
    material: DIAMOND_SWORD
    slot: 15
    display_name: '&c&lArena PvP'
    lore:
      - '&7Click para ir a la arena'
    left_click_commands:
      - '[console] path go Arena nofollow %player%'
```

---

### ChestCommands

Similar a DeluxeMenus, pero más simple.

**Ejemplo de configuración**:
```yaml
menu-settings:
  name: 'GPS Navigator'
  rows: 3

spawn-button:
  ID: compass
  COMMAND: 'console: path go Spawn follow %player%'
  NAME: '&aSpawn'
  LORE:
    - '&7Navega al spawn principal'
  POSITION-X: 2
  POSITION-Y: 2

shop-button:
  ID: emerald
  COMMAND: 'console: path go TiendaPrincipal mix %player%'
  NAME: '&eTienda'
  LORE:
    - '&7Visita la tienda del servidor'
  POSITION-X: 4
  POSITION-Y: 2
```

---

### Citizens (NPCs)

Crea NPCs que inicien navegación al hacer click.

**Comandos básicos**:
```
/npc create GuiaSpawn
/npc select
/trait commandtrait
/npc command add path go Spawn follow %player%
```

**Para múltiples destinos**:
```
/npc create Guia
/npc command add path go Spawn follow %player% -p 1
/npc command add path go Tienda follow %player% -p 2
/npc command add path go Arena follow %player% -p 3
```

**Con menú interactivo**:
```yaml
# Usando Citizens + DeluxeMenus
/npc command add dmenu open navegacion %player%
```

---

### CommandPanels

Crea paneles de comandos con botones.

**Ejemplo**:
```yaml
navegacion:
  panel-name: '&6Panel de Navegación'
  rows: 3
  commands:
    spawn:
      material: COMPASS
      name: '&aIr al Spawn'
      command: 'cpc path go Spawn follow %player%'
      slot: 11
    
    tienda:
      material: EMERALD
      name: '&eIr a la Tienda'
      command: 'cpc path go TiendaPrincipal mix %player%'
      slot: 13
```

---

### MyCommand

Crea comandos personalizados que ejecutan PathFinder.

**Ejemplo**:
```yaml
# /micomando spawn
commands:
  spawn:
    type: RUN_CONSOLE
    command: 
      - 'path go Spawn follow %player%'
    
  tienda:
    type: RUN_CONSOLE
    command:
      - 'path go TiendaPrincipal mix %player% desde_spawn'
```

---

### CommandSigns

Crea letreros que ejecutan comandos.

**Pasos**:
1. Coloca un letrero
2. Escribe en las líneas:
```
[Command]
path go Spawn
follow %player%
```

---

### BossShopPro

Integra navegación en tiendas GUI.

**Ejemplo**:
```yaml
shop:
  - 'type:command'
  - 'name:&aNavegar al Spawn'
  - 'item:compass'
  - 'command:[console]path go Spawn follow %player%'
  - 'slot:10'
```

---

### Quests / BetonQuest

Usa PathFinder para guiar en misiones.

**BetonQuest ejemplo**:
```yaml
events:
  navigate_to_dungeon: 'command path go Dungeon follow %player%'
  
conversations:
  elder:
    quester: 'Elder'
    first: 'start'
    NPC_options:
      start:
        text: '¿Necesitas ir a la mazmorra?'
        pointer: 'yes,no'
    player_options:
      yes:
        text: 'Sí, por favor guíame'
        event: 'navigate_to_dungeon'
```

---

### PlaceholderAPI (PAPI)

**Nota**: PathFinder actualmente no ofrece placeholders propios de PAPI, pero puede usar placeholders de PAPI en nombres de destinos y mensajes.

**Ejemplo futuro**:
```
%pathfinder_nearest_destination%
%pathfinder_destination_count%
%pathfinder_current_navigation%
```

---

## Ejemplos de Integración Avanzada

### Sistema de Misiones Completo

Combina Citizens + DeluxeMenus + PathFinder:

**1. NPC que abre menú**:
```
/npc create Guia
/npc command add dmenu open misiones %player%
```

**2. Menú de misiones (DeluxeMenus)**:
```yaml
misiones:
  menu_title: 'Misiones Disponibles'
  size: 27
  items:
    mision1:
      material: BOOK
      slot: 11
      display_name: '&6La Búsqueda del Tesoro'
      lore:
        - '&7Ve a la cueva misteriosa'
        - ''
        - '&eClick para navegar'
      left_click_commands:
        - '[console] path go CuevaMisteriosa follow %player% ruta_segura'
        - '[message] &aRuta activada! Sigue las partículas'
```

---

### Sistema de Transporte Público

**1. Letreros en paradas de "autobús"**:
```
[Command]
path go Plaza
mix %player%
ruta_bus
```

**2. NPCs conductores**:
```
/npc create Conductor_Plaza
/npc command add path go Plaza mix %player% ruta_bus
```

---

### Tutorial para Nuevos Jugadores

**Con Citizens + Script**:
```yaml
# Script del NPC tutorial
npc_tutorial:
  interact:
    - 'npcsay ¡Bienvenido! Te mostraré el servidor'
    - 'wait 2'
    - 'npcsay Primero, vamos al spawn principal'
    - 'execute path go Spawn follow %player%'
    - 'wait 30'
    - 'npcsay Ahora, visitemos la tienda'
    - 'execute path go Tienda follow %player%'
```

---

### Sistema de Teletransporte con Cooldown

**Con EssentialsX + PathFinder**:
```yaml
# Comando personalizado
/comando spawn
  - Si tiene cooldown: path go Spawn follow %player%
  - Si no: tp spawn
```

---

## Comandos desde Consola

Todos los comandos de PathFinder pueden ejecutarse desde la consola del servidor o desde otros plugins.

### Sintaxis
```
path go <destino> [modo] <jugador> [ruta]
```

### Ejemplos
```bash
# Desde consola
path go Spawn follow Steve
path go Arena mix Alex ruta_norte
path go Tienda nofollow Bob

# Desde scripts
screen -S minecraft -p 0 -X stuff "path go Spawn follow %player%^M"
```

---

## Variables de Entorno

Algunos plugins de gestión de servidores pueden usar variables:

```bash
# Ejemplo con AMP
path go Spawn follow ${PLAYER_NAME}

# Ejemplo con Pterodactyl
path go Spawn follow {{SERVER_PLAYER}}
```

---

## Integración con Discord

### DiscordSRV
Ejecuta comandos de PathFinder desde Discord:

```yaml
# DiscordSRV config
commands:
  - alias: navigate
    command: 'path go {destination} follow {player}'
    permission: 'pathfinder.use'
```

**Uso en Discord**:
```
!navigate Spawn Steve
```

---

## Integración con Web

### WebConsole / Rcon
Ejecuta PathFinder desde páginas web:

```javascript
// Ejemplo con WebSocket
ws.send('path go Spawn follow ' + playerName);

// Ejemplo con API REST
fetch('/api/command', {
  method: 'POST',
  body: JSON.stringify({
    command: `path go Spawn follow ${playerName}`
  })
});
```

---

## API para Desarrolladores

Si estás desarrollando un plugin, puedes ejecutar comandos de PathFinder programáticamente:

```java
// Como jugador
player.performCommand("path go Spawn follow");

// Como consola
Bukkit.dispatchCommand(Bukkit.getConsoleSender(), 
    "path go Spawn follow " + player.getName());

// Con permisos específicos
if (player.hasPermission("pathfinder.use")) {
    Bukkit.dispatchCommand(player, "path go Spawn");
}
```

---

## Mejores Prácticas

### 1. Usa Consola para Comandos Automatizados
```
[console] path go Spawn follow %player%
```
Más confiable que hacer que el jugador ejecute el comando.

### 2. Especifica Rutas Cuando Sea Importante
```
path go Tienda mix %player% desde_spawn
```
Garantiza que se use la ruta correcta.

### 3. Combina con Mensajes
```yaml
commands:
  - '[console] path go Spawn follow %player%'
  - '[message] &aNavegación activada! Sigue las partículas doradas'
```

### 4. Verifica Permisos
```yaml
requirements:
  permission: 'pathfinder.use'
deny_commands:
  - '[message] &cNo tienes permiso para navegar'
```

---

## Solución de Problemas

### %player% no funciona
- Verifica la sintaxis del plugin que estás usando
- Algunos plugins usan `{player}` o `$player` en lugar de `%player%`
- Ejecuta como consola: `[console]` en lugar de `[player]`

### El comando no se ejecuta
- Confirma que PathFinder está cargado: `/plugins`
- Verifica permisos del jugador
- Prueba el comando manualmente primero

### Conflictos entre plugins
- Revisa prioridad de ejecución de comandos
- Usa alias: `/pf` o `/pathfinder` en lugar de `/path`
- Verifica logs del servidor para errores

---

**Siguiente**: [[FAQ](https://claude.ai/chat/FAQ)](FAQ)