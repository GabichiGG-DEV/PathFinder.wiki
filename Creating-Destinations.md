# 🎯 Creación de Destinos

Los destinos son ubicaciones marcadas en tu mundo que los jugadores pueden usar para navegar. Esta guía te enseñará cómo crear y gestionar destinos.

## ¿Qué es un Destino?

Un destino es un punto de referencia en tu mundo de Minecraft que puede ser:
- Spawn del servidor
- Tiendas
- Arenas PvP
- Mazmorras
- Ciudades
- Cualquier ubicación importante

## Proceso de Creación

### Paso 1: Obtener la Herramienta

```
/path set
```

Recibirás una **Pala de Diamante** que funciona como herramienta GPS.

### Paso 2: Marcar la Ubicación

1. Ve al lugar exacto donde quieres crear el destino
2. Haz **click derecho** en un bloque con la Pala de Diamante
3. Verás **partículas** aparecer en el bloque, confirmando que la ubicación fue marcada
4. Las coordenadas quedan guardadas temporalmente

### Paso 3: Crear el Destino

```
/path create <nombre>
```

**Ejemplo**:
```
/path create Spawn
```

¡Listo! Tu destino ha sido creado y guardado.

## Consejos para Nombrar Destinos

### ✅ Buenos Nombres
- `Spawn`
- `TiendaPrincipal`
- `Arena_PvP`
- `Mina_Norte`
- `Ciudad_Capital`

### ❌ Evita
- Nombres con espacios: `Mi Tienda` (usa `MiTienda` o `Mi_Tienda`)
- Nombres muy largos
- Caracteres especiales: `#Spawn!`

## Gestión de Destinos

### Ver Todos los Destinos

```
/path list
```

Este comando muestra:
- 📍 Nombre del destino
- 🌍 Mundo
- 📊 Coordenadas (X, Y, Z)
- 🛤️ Número de rutas

**Ejemplo de salida**:
```
Destinos disponibles:
━━━━━━━━━━━━━━━━━━━━━━
🎯 Spawn
   Mundo: world
   Coordenadas: 100, 64, -200
   Rutas: 3

🎯 TiendaPrincipal
   Mundo: world
   Coordenadas: 250, 70, 150
   Rutas: 1
```

### Eliminar un Destino

```
/path delete <nombre>
```

**Ejemplo**:
```
/path delete Spawn
```

**⚠️ Advertencia**: Esto eliminará el destino y **todas sus rutas** de forma permanente.

## Destinos Multi-Mundo

PathFinder soporta múltiples mundos. Puedes crear destinos en:
- `world` (Overworld)
- `world_nether` (Nether)
- `world_the_end` (The End)
- Cualquier mundo personalizado

### Importante sobre Multi-Mundo

- Solo puedes navegar a destinos del **mismo mundo** donde te encuentras
- No puedes iniciar navegación de un mundo a otro
- El comando `/path list` muestra destinos de todos los mundos
- Cada mundo gestiona sus destinos independientemente

## Casos de Uso

### Servidor de Supervivencia
```
/path create Spawn
/path create TiendaComunal
/path create GranjaPublica
/path create MesaEncantar
```

### Servidor PvP
```
/path create Arena1
/path create Arena2
/path create LobbyPvP
/path create TiendaArmas
```

### Servidor Roleplay
```
/path create PlazaCentral
/path create Ayuntamiento
/path create Puerto
/path create Mercado
```

## Mejores Prácticas

1. **Ubicación Precisa**: Marca el destino exactamente donde quieres que lleguen los jugadores
2. **Nombres Descriptivos**: Usa nombres que sean fáciles de recordar y escribir
3. **Organización**: Mantén una convención de nombres consistente
4. **Documentación**: Lleva un registro de tus destinos importantes

## Siguiente Paso

Una vez creados los destinos, puedes:
- Crear **rutas personalizadas** con waypoints → [[Creación de Rutas](https://claude.ai/chat/Creating-Routes)](Creating-Routes)
- Usar **navegación directa** sin rutas → [[Navegación](https://claude.ai/chat/Navigation)](Navigation)

---

**Siguiente**: [[Creación de Rutas](https://claude.ai/chat/Creating-Routes)](Creating-Routes)