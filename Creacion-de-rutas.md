# 🛤️ Creación de Rutas

Las rutas son caminos visuales que guían a los jugadores desde su ubicación actual hasta un destino usando waypoints (puntos de control).

## ¿Por qué Crear Rutas?

Las rutas son útiles cuando:
- El camino directo pasa por obstáculos (montañas, lava, océanos)
- Quieres mostrar un camino seguro y específico
- Deseas evitar zonas peligrosas
- Necesitas guiar por escaleras, puentes o túneles

## Conceptos Básicos

### Waypoints
Un **waypoint** es un punto de control en tu ruta. Las rutas se construyen conectando múltiples waypoints.

### Dirección de los Waypoints
**⚠️ MUY IMPORTANTE**: Los waypoints deben marcarse **de atrás hacia adelante**, es decir, desde donde empieza la ruta hacia el destino.

#### ✅ Correcto
```
[Destino] ←── (Waypoint 3) ←── (Waypoint 2) ←── (Waypoint 1) ←── [Inicio]
```

#### ❌ Incorrecto
```
[Destino] ───→ (Waypoint 1) ───→ (Waypoint 2) ───→ (Waypoint 3) ───→ [Inicio]
```

Marcar en orden incorrecto provocará errores en la visualización.

## Proceso de Creación

### Paso 1: Iniciar Sesión de Waypoints

```
/path ways create <destino>
```

**Ejemplo**:
```
/path ways create Spawn
```

Recibirás una **Brújula** como herramienta para marcar waypoints.

**Nota**: El destino debe existir previamente (creado con `/path create`).

### Paso 2: Marcar Waypoints

1. Colócate donde quieres el **primer waypoint** (más cercano al inicio de la ruta)
2. Haz **click derecho** con la brújula
3. Verás una **previsualización con partículas** de la ruta
4. Repite el proceso para cada waypoint adicional

**Visualización**:
- Después de marcar el **Waypoint 1**, verás partículas conectando al destino
- Cada waypoint adicional mostrará la ruta completa con partículas

### Paso 3: Deshacer Waypoints (Opcional)

Si cometiste un error durante la sesión:

```
/path ways undo
```

Este comando elimina el último waypoint marcado. Solo funciona **durante la sesión activa**.

### Paso 4: Guardar la Ruta

```
/path ways <destino> save <nombre_ruta>
```

**Ejemplo**:
```
/path ways Spawn save ruta_norte
/path ways TiendaPrincipal save camino_seguro
```

¡Tu ruta ha sido guardada!

## Configuración de Waypoints

### Límite de Waypoints

Por defecto, puedes crear hasta **30 waypoints** por ruta.

Para cambiar este límite, edita `config.yml`:

```yaml
waypoints:
  max_waypoints: 30  # Cambia este valor
```

**Recomendación**: No exceder los 100 waypoints para mantener buen rendimiento.

### Aplicar Cambios

Después de modificar `config.yml`:
```
/path reload
```

## Múltiples Rutas por Destino

Puedes crear **varias rutas** para el mismo destino. Esto es útil para:
- Diferentes puntos de entrada (norte, sur, este, oeste)
- Rutas alternativas (ruta rápida vs ruta escénica)
- Accesos desde diferentes zonas

### Ejemplo Práctico

Para el destino "Spawn":
```
/path ways create Spawn
[Marca waypoints desde el norte]
/path ways Spawn save ruta_norte

/path ways create Spawn
[Marca waypoints desde el sur]
/path ways Spawn save ruta_sur

/path ways create Spawn
[Marca waypoints desde la mina]
/path ways Spawn save desde_mina
```

## Selección Automática de Rutas

Cuando un jugador usa navegación, PathFinder automáticamente selecciona la **ruta más cercana** a su ubicación actual.

**Ejemplo**:
Si el destino "Spawn" tiene 3 rutas:
- Ruta 1: a 10 bloques del jugador
- Ruta 2: a 4 bloques del jugador ← **Se usará esta**
- Ruta 3: a 6 bloques del jugador

## Visualizar Rutas

### Ver una Ruta Específica

```
/path ways <destino> view <nombre_ruta>
```

**Ejemplo**:
```
/path ways Spawn view ruta_norte
```

Esto mostrará la ruta completa con partículas para que puedas verificarla.

### Detener Visualización

```
/path ways stop
```

**Nota**: Estos comandos solo funcionan si hay rutas creadas previamente.

## Consejos y Mejores Prácticas

### 1. Planifica tu Ruta
Antes de empezar, camina la ruta completa para identificar los puntos clave.

### 2. Waypoints Estratégicos
Coloca waypoints en:
- ✅ Cambios de dirección
- ✅ Inicio/fin de escaleras
- ✅ Entradas/salidas de túneles
- ✅ Puntos antes de obstáculos
- ❌ No cada bloque (innecesario)

### 3. Espaciado
- **Zonas rectas**: Waypoints cada 10-20 bloques
- **Zonas complejas**: Waypoints más frecuentes
- **Curvas cerradas**: Un waypoint en cada giro

### 4. Altura
Los waypoints guardan coordenadas Y (altura). Asegúrate de estar a la altura correcta al marcarlos.

### 5. Nombres Descriptivos
```
✅ ruta_norte, camino_rapido, acceso_principal
❌ ruta1, r, asdf
```

## Solución de Problemas

### La ruta se ve mal
- Verifica que marcaste los waypoints de **atrás hacia adelante**
- Usa `/path ways undo` para corregir durante la sesión
- Recrea la ruta si es necesario

### Demasiados waypoints
- Alcanzaste el límite configurado
- Aumenta `max_waypoints` en `config.yml`
- O usa menos waypoints en zonas rectas

### No puedo guardar la ruta
- Verifica que el destino exista
- Asegúrate de haber marcado al menos 1 waypoint
- Comprueba que tienes permisos

## Ejemplos Completos

### Ruta Simple (Spawn desde entrada norte)
```
/path ways create Spawn
[Te posicionas en la entrada norte]
[Click derecho - Waypoint 1]
[Avanzas hacia el spawn]
[Click derecho - Waypoint 2]
[Avanzas más]
[Click derecho - Waypoint 3]
/path ways Spawn save desde_norte
```

### Ruta Compleja (Mina con escaleras)
```
/path ways create Mina
[Superficie - Waypoint 1]
[Inicio escalera - Waypoint 2]
[Mitad escalera - Waypoint 3]
[Final escalera - Waypoint 4]
[Túnel - Waypoint 5]
[Entrada mina - Waypoint 6]
/path ways Mina save entrada_principal
```

---

**Siguiente**: [[Navegación](https://claude.ai/chat/Navigation)](Navigation)