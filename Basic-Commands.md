# 📝 Comandos Básicos

## Alias del Comando Principal

El comando principal `/path` tiene los siguientes alias para facilitar su uso:

- `/path`
- `/pathfinder`
- `/pf`

Todos funcionan de la misma manera.

## Comandos Esenciales

### Ayuda

```
/path help
```
Muestra información de ayuda sobre los comandos del plugin.

---

### Obtener Herramienta de Destino

```
/path set
```

**Descripción**: Otorga una Pala de Diamante que sirve como herramienta para marcar destinos.

**Uso**:
1. Ejecuta el comando
2. Recibirás una Pala de Diamante
3. Haz click derecho en cualquier bloque para marcar esa ubicación como destino
4. Aparecerán partículas en el bloque marcado

**Permiso requerido**: `pathfinder.set`

---

### Crear Destino

```
/path create <nombre>
```

**Descripción**: Crea un destino con el nombre especificado en la ubicación marcada previamente con `/path set`.

**Ejemplo**:
```
/path create Spawn
/path create TiendaPrincipal
/path create Arena_PvP
```

**Permiso requerido**: `pathfinder.create`

**Nota**: Debes haber marcado una ubicación con la herramienta antes de usar este comando.

---

### Listar Destinos

```
/path list
```

**Descripción**: Muestra una lista de todos los destinos creados en todos los mundos del servidor.

**Información mostrada**:
- Nombre del destino
- Mundo donde se encuentra
- Coordenadas (X, Y, Z)
- Número de rutas creadas

**Permiso requerido**: `pathfinder.list`

---

### Eliminar Destino

```
/path delete <destino>
/path remove <destino>
```

**Descripción**: Elimina un destino y todas sus rutas asociadas.

**Ejemplo**:
```
/path delete Spawn
/path remove TiendaPrincipal
```

**Permiso requerido**: `pathfinder.delete`

**Advertencia**: Esta acción es permanente y eliminará todas las rutas creadas para ese destino.

---

### Cambiar Idioma

```
/path lang <idioma>
/path language <idioma>
```

**Descripción**: Cambia el idioma del plugin.

**Idiomas disponibles**:
- `en` - Inglés
- `es` - Español
- `pt` - Portugués
- `fr` - Francés
- `it` - Italiano

**Ejemplo**:
```
/path lang es
/path language en
```

**Permiso requerido**: `pathfinder.admin`

---

### Recargar Configuración

```
/path reload
```

**Descripción**: Recarga todos los archivos de configuración del plugin sin necesidad de reiniciar el servidor.

**Archivos recargados**:
- `config.yml`
- Archivos de idioma (`languages/*.yml`)
- Datos de destinos y rutas

**Permiso requerido**: `pathfinder.admin`

---

## Comandos Avanzados

Para comandos más avanzados, consulta estas páginas:

- **[[Creación de Rutas](https://claude.ai/chat/Creating-Routes)](Creating-Routes)** - Comandos para crear rutas con waypoints
- **[[Navegación](https://claude.ai/chat/Navigation)](Navigation)** - Comandos para usar las rutas
- **[[Permisos](https://claude.ai/chat/Permissions)](Permissions)** - Lista completa de permisos

## Uso desde Consola

Todos los comandos pueden ejecutarse desde la consola del servidor. Para comandos que requieren un jugador objetivo, añade el nombre del jugador al final:

```
path set Steve
path create Spawn
path go HUB follow Steve
```

---

**Siguiente**: [[Creación de Destinos](https://claude.ai/chat/Creating-Destinations)](Creating-Destinations)