# ❓ Preguntas Frecuentes (FAQ)

## General

### ¿Qué es PathFinder GPS?

PathFinder GPS es un plugin de navegación para servidores Minecraft que permite crear destinos y rutas visuales usando partículas para guiar a los jugadores por tu mundo.

### ¿En qué versiones de Minecraft funciona?

PathFinder está diseñado para servidores Spigot y Paper. Consulta la documentación de tu versión específica para compatibilidad.

### ¿Es compatible con Bukkit/Spigot/Paper?

Sí, PathFinder funciona en:
- ✅ Spigot
- ✅ Paper (recomendado)
- ✅ Purpur
- ❓ Bukkit vanilla (puede funcionar, pero no está oficialmente soportado)

### ¿Afecta el rendimiento del servidor?

PathFinder está optimizado para minimizar el impacto:
- Las partículas se generan solo para jugadores activos
- Puedes ajustar `particle_density` para controlar el rendimiento
- Limitar waypoints por ruta ayuda al rendimiento

---

## Instalación y Configuración

### ¿Cómo instalo PathFinder?

1. Descarga el archivo `.jar`
2. Colócalo en `plugins/`
3. Reinicia el servidor
4. Configura en `config.yml` (opcional)

[[Ver guía completa de instalación](https://claude.ai/chat/Installation)](Installation)

### ¿Dónde está el archivo de configuración?

En `plugins/PathFinder/config.yml`

### Los cambios en config.yml no se aplican

Después de editar `config.yml`, usa:
```
/path reload
```

### ¿Puedo cambiar el idioma del plugin?

Sí, PathFinder soporta 5 idiomas:
```
/path lang es    # Español
/path lang en    # Inglés
/path lang pt    # Portugués
/path lang fr    # Francés
/path lang it    # Italiano
```

[[Ver guía de idiomas](https://claude.ai/chat/Languages)](Languages)

---

## Creación de Destinos

### ¿Cómo creo un destino?

```
/path set              # Obtener herramienta
[Click derecho]        # Marcar ubicación
/path create Spawn     # Crear destino
```

[[Ver guía completa](https://claude.ai/chat/Creating-Destinations)](Creating-Destinations)

### ¿Puedo crear destinos sin rutas?

Sí, los destinos funcionan sin rutas. PathFinder generará una línea recta automáticamente.

### ¿Cuántos destinos puedo crear?

No hay límite establecido. Puedes crear tantos como necesites.

### ¿Los destinos funcionan en todos los mundos?

Sí, pero solo puedes navegar a destinos del mismo mundo donde te encuentras actualmente.

### ¿Cómo elimino un destino?

```
/path delete <nombre>
```

**Advertencia**: Esto eliminará el destino y todas sus rutas.

---

## Creación de Rutas

### ¿Por qué debo crear rutas?

Las rutas son opcionales pero útiles cuando:
- El camino directo tiene obstáculos
- Quieres mostrar un camino específico y seguro
- Necesitas guiar por escaleras o túneles

### ¿Cuál es la dirección correcta para marcar waypoints?

**De atrás hacia adelante**: Desde donde empieza la ruta hacia el destino.

```
✅ Correcto: [Inicio] → WP1 → WP2 → WP3 → [Destino]
```

[[Ver guía detallada de rutas](https://claude.ai/chat/Creating-Routes)](Creating-Routes)

### ¿Cuántos waypoints puedo usar?

Por defecto: 30 waypoints por ruta.

Puedes cambiar esto en `config.yml`:
```yaml
waypoints:
  max_waypoints: 50
```

### ¿Puedo tener múltiples rutas al mismo destino?

¡Sí! Puedes crear diferentes rutas para el mismo destino (ejemplo: ruta_norte, ruta_sur).

### Cometí un error al marcar waypoints, ¿cómo lo deshago?

Durante la sesión de creación:
```
/path ways undo
```

Si ya guardaste la ruta, deberás recrearla.

### ¿Cómo visualizo una ruta sin navegarla?

```
/path ways <destino> view <nombre_ruta>
```

Para detener la visualización:
```
/path ways stop
```

---

## Navegación

### ¿Cómo inicio la navegación?

```
/path go <destino>
```

Esto usará la ruta más cercana a tu ubicación o una línea recta si no hay rutas.

### ¿Cuáles son los modos de navegación?

- **Follow**: Sigue la ruta con waypoints
- **NoFollow**: Línea recta ignorando rutas
- **Mix**: Línea recta al primer waypoint, luego sigue la ruta

[[Ver guía completa de navegación](https://claude.ai/chat/Navigation)](Navigation)

### ¿Cómo detengo la navegación?

La navegación se detiene automáticamente cuando:
- Llegas al destino
- Cambias de mundo
- Te desconectas

### ¿Por qué no puedo navegar a un destino?

Posibles causas:
- Estás en un mundo diferente al del destino
- El destino no existe (verifica con `/path list`)
- No tienes permiso `pathfinder.use`

### ¿Puedo iniciar navegación para otro jugador?

Sí, si tienes permiso `pathfinder.admin`:
```
/path go <destino> follow <jugador>
```

---

## Partículas y Visuales

### ¿Cómo cambio el color de las partículas?

En `config.yml`:
```yaml
colors:
  distance_colors:
    close: [255, 0, 0]    # Rojo
    medium: [0, 255, 0]   # Verde
    far: [0, 0, 255]      # Azul
```

**Nota**: Solo funciona con partículas `DUST`.

### ¿Puedo usar partículas diferentes?

Sí, en `config.yml`:
```yaml
particles:
  navigation_line_particle: "FLAME"  # Fuego
```

[[Lista de partículas disponibles](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)

### Las partículas son demasiadas/muy pocas

Ajusta la densidad:
```yaml
particles:
  particle_density: 5  # 1-10
```

### ¿Por qué no veo partículas de color?

Las partículas con color personalizado solo funcionan con:
- `DUST`
- `DUST_COLOR_TRANSITION`

Otras partículas como `FLAME`, `HEART`, etc. usan su apariencia por defecto.

---

## Permisos

### ¿Qué permisos necesito para usar PathFinder?

**Jugadores normales**:
- `pathfinder.use` - Navegar
- `pathfinder.list` - Ver destinos

**Administradores**:
- `pathfinder.*` - Acceso completo

[[Ver guía completa de permisos](https://claude.ai/chat/Permissions)](Permissions)

### Los jugadores no pueden usar comandos

Verifica que tengan los permisos:
```
/lp user <jugador> permission check pathfinder.use
```

### ¿Los OPs tienen todos los permisos?

Sí, por defecto los OPs tienen acceso completo.

---

## Integración

### ¿Puedo usar PathFinder con otros plugins?

¡Sí! PathFinder funciona con:
- DeluxeMenus
- Citizens (NPCs)
- ChestCommands
- MyCommand
- Y muchos más

Usa el placeholder `%player%`:
```
path go Spawn follow %player%
```

[[Ver guía de integración](https://claude.ai/chat/Integration)](Integration)

### ¿Cómo creo un menú GUI para navegación?

Usa plugins como DeluxeMenus o ChestCommands. Ejemplo:
```yaml
spawn_button:
  command: 'console: path go Spawn follow %player%'
```

### ¿Puedo hacer que un NPC inicie navegación?

Sí, con Citizens:
```
/npc command add path go Spawn follow %player%
```

---

## Solución de Problemas

### El plugin no carga

1. Verifica versión de servidor (Spigot/Paper)
2. Revisa logs del servidor
3. Confirma que el archivo `.jar` no está corrupto
4. Intenta reinstalar

### Los comandos no funcionan

1. Verifica permisos: `/lp user <player> permission check pathfinder.use`
2. Confirma que el plugin está activo: `/plugins`
3. Prueba los alias: `/pf` o `/pathfinder`

### Las rutas se ven mal

Posibles causas:
- Waypoints marcados en orden incorrecto (debe ser de atrás hacia adelante)
- Demasiados/muy pocos waypoints
- Densidad de partículas muy baja

**Solución**: Recrea la ruta con el orden correcto.

### Error al guardar ruta

Verifica que:
- El destino exista
- Hayas marcado al menos 1 waypoint
- Tengas permiso `pathfinder.create`

### Caracteres extraños en mensajes

Guarda el archivo de idioma en **UTF-8**:
```yaml
# En tu editor: Save with encoding → UTF-8
```

### El archivo config.yml no carga

El archivo YAML es sensible a formato:
- Usa espacios, NO tabulaciones
- Verifica indentación (2 espacios)
- Valida en: [[YAML Lint](http://www.yamllint.com/)](http://www.yamllint.com/)

---

## Rendimiento y Optimización

### ¿PathFinder causa lag?

Si está configurado correctamente, no. Tips para optimizar:

1. **Reduce densidad de partículas**:
```yaml
particle_density: 2
```

2. **Limita waypoints**:
```yaml
max_waypoints: 30
```

3. **Usa rutas estratégicamente** en lugar de líneas rectas muy largas

### ¿Cuántos jugadores pueden navegar simultáneamente?

Cientos de jugadores pueden navegar simultáneamente sin problemas significativos si el servidor tiene buenos recursos.

### ¿Es mejor usar Paper que Spigot?

Sí, Paper ofrece mejor rendimiento y optimizaciones que benefician a PathFinder.

---

## Características Avanzadas

### ¿Puedo ejecutar comandos desde la consola?

Sí, todos los comandos funcionan desde consola:
```
path go Spawn follow Steve
path create Arena
```

### ¿Hay una API para desarrolladores?

Actualmente puedes ejecutar comandos programáticamente:
```java
Bukkit.dispatchCommand(player, "path go Spawn");
```

### ¿Soporta PlaceholderAPI?

PathFinder puede usar placeholders de otros plugins, pero actualmente no ofrece sus propios placeholders PAPI.

---

## Contacto y Soporte

### ¿Dónde reporto bugs?

Reporta bugs en la página de issues del proyecto en GitHub o el canal de soporte correspondiente.

### ¿Cómo sugiero nuevas características?

Abre un issue de "Feature Request" en GitHub o contacta al desarrollador.

### ¿Puedo contribuir traducciones?

¡Sí! Crea tu archivo de idioma personalizado y compártelo con la comunidad.

[[Ver guía de creación de idiomas](https://claude.ai/chat/Languages)](Languages)

---

## Tips y Trucos

### Mejores prácticas para nombrar destinos

✅ Buenos nombres:
- `Spawn`
- `TiendaPrincipal`
- `Arena_PvP`

❌ Evitar:
- Nombres con espacios
- Caracteres especiales
- Nombres muy largos

### ¿Cuántos waypoints debería usar?

- **Zonas rectas**: 1 waypoint cada 10-20 bloques
- **Zonas complejas**: Más waypoints frecuentes
- **Promedio**: 5-15 waypoints por ruta

### Crea rutas desde múltiples puntos

Para un destino popular como "Spawn", crea:
- `ruta_norte` - Desde entrada norte
- `ruta_sur` - Desde entrada sur
- `ruta_mina` - Desde la mina
- `ruta_rapida` - Camino más corto

### Usa modo Mix para ahorro de tiempo

```
/path go <destino> mix
```

Combina velocidad inicial (línea recta) con seguridad (ruta guiada).

---

**¿No encontraste tu respuesta?** Consulta las otras páginas de la wiki:
- [[Comandos Básicos](https://claude.ai/chat/Basic-Commands)](Basic-Commands)
- [[Creación de Destinos](https://claude.ai/chat/Creating-Destinations)](Creating-Destinations)
- [[Creación de Rutas](https://claude.ai/chat/Creating-Routes)](Creating-Routes)
- [[Navegación](https://claude.ai/chat/Navigation)](Navigation)
- [[Configuración](https://claude.ai/chat/Configuration)](Configuration)