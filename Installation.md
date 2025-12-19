# 📦 Instalación

## Requisitos

- Servidor Minecraft (Spigot/Paper)
- Java 8 o superior
- Permisos de administrador en el servidor

## Proceso de Instalación

### 1. Descargar el Plugin

Descarga la última versión de PathFinder GPS desde la página de releases.

### 2. Instalar en el Servidor

1. Detén tu servidor Minecraft
2. Copia el archivo `PathFinder.jar` a la carpeta `plugins/`
3. Inicia el servidor

### 3. Verificar la Instalación

Una vez iniciado el servidor, verifica que PathFinder se haya cargado correctamente:

```
[Server] INFO PathFinder GPS has been enabled!
```

## Estructura de Archivos

Después de la primera carga, PathFinder creará la siguiente estructura de carpetas:

```
plugins/
└── PathFinder/
    ├── config.yml
    ├── languages/
    │   ├── en.yml (Inglés)
    │   ├── es.yml (Español)
    │   ├── pt.yml (Portugués)
    │   ├── fr.yml (Francés)
    │   └── it.yml (Italiano)
    └── data/
        └── (archivos de destinos y rutas)
```

## Configuración Inicial

### Cambiar el Idioma

Por defecto, el plugin está en inglés. Para cambiar al español:

**Opción 1: En el juego (requiere reload)**
```
/path lang es
```

**Opción 2: Desde config.yml**
```yaml
default_language: "es"
```

Luego usa `/path reload` para aplicar los cambios.

### Verificar [Permisos](https://claude.ai/chat/Permissions)

Asegúrate de que los administradores tengan los permisos necesarios. Por defecto, los OPs tienen todos los permisos.

Para dar permisos a grupos específicos, consulta la página de [Permisos](Permissions).

## Primer Uso

Una vez instalado, prueba estos comandos para familiarizarte:

```
/path help         - Ver ayuda
/path set          - Obtener herramienta de destino
```

## Actualización

Para actualizar PathFinder a una nueva versión:

1. Detén el servidor
2. Haz una copia de seguridad de la carpeta `plugins/PathFinder/`
3. Reemplaza el archivo `PathFinder.jar` con la nueva versión
4. Inicia el servidor

**Nota**: Tus configuraciones y rutas se mantendrán intactas.

## Solución de Problemas

### El plugin no carga

- Verifica que estés usando una versión compatible de Spigot/Paper
- Revisa la consola del servidor para mensajes de error
- Asegúrate de que el archivo `.jar` no esté corrupto

### Los comandos no funcionan

- Verifica que tengas los permisos necesarios
- Usa `/path help` para ver los comandos disponibles
- Revisa que el plugin esté habilitado con `/plugins`

---

**Siguiente**: [[Comandos Básicos](https://claude.ai/chat/Basic-Commands)](Basic-Commands)