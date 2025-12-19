<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌐 Idiomas</h1>
<p>PathFinder soporta múltiples idiomas y permite crear traducciones personalizadas gracias a su sistema de archivos de idioma.</p>
<h2>Idiomas Incluidos</h2>
<p>PathFinder viene con 5 idiomas preinstalados:</p>

Código | Idioma | Archivo
-- | -- | --
en | English (Inglés) | en.yml
es | Español | es.yml
pt | Português (Portugués) | pt.yml
fr | Français (Francés) | fr.yml
it | Italiano | it.yml


<p><strong>Formatos especiales</strong>:</p>
<ul>
<li><code>&amp;l</code> - Negrita</li>
<li><code>&amp;m</code> - Tachado</li>
<li><code>&amp;n</code> - Subrayado</li>
<li><code>&amp;o</code> - Cursiva</li>
<li><code>&amp;r</code> - Reset</li>
</ul>
<h2>Ejemplos de Personalización</h2>
<h3>Estilo Minimalista</h3>
<pre><code class="language-yaml">messages:
  prefix: "&amp;7» "
  destination_created: "&amp;a{destination} creado"
  route_saved: "&amp;a{route} guardada"
  navigation_started: "&amp;7→ {destination}"
</code></pre>
<h3>Estilo Detallado</h3>
<pre><code class="language-yaml">messages:
  prefix: "&amp;8[&amp;b⚡ &amp;6PathFinder GPS &amp;b⚡&amp;8] &amp;f"
  destination_created: "&amp;a✔ &amp;fDestino &amp;e{destination} &amp;fha sido creado con éxito en &amp;e{world}"
  route_saved: "&amp;a✔ &amp;fRuta &amp;e{route} &amp;fguardada para el destino &amp;e{destination}"
  navigation_started: "&amp;b➜ &amp;fIniciando navegación hacia &amp;e{destination}&amp;f. ¡Sigue las partículas!"
</code></pre>
<h3>Estilo RPG</h3>
<pre><code class="language-yaml">messages:
  prefix: "&amp;8[&amp;6⚔ &amp;eQuest GPS &amp;6⚔&amp;8] &amp;7"
  destination_created: "&amp;a⭐ Nuevo punto de interés: &amp;e{destination} &amp;aagregado al mapa"
  route_saved: "&amp;a📜 Camino '{route}' registrado en tu diario de viaje"
  navigation_started: "&amp;b🧭 Siguiendo el camino hacia &amp;e{destination}"
</code></pre>
<h2>Mensajes Multilingües</h2>
<h3>Ejemplo: Servidor Internacional</h3>
<p>Puedes crear diferentes archivos para cada región:</p>
<pre><code>languages/
├── en_us.yml  (Inglés Estados Unidos)
├── en_uk.yml  (Inglés Reino Unido)
├── es_es.yml  (Español España)
├── es_mx.yml  (Español México)
├── pt_br.yml  (Portugués Brasil)
└── pt_pt.yml  (Portugués Portugal)
</code></pre>
<p>Luego deja que los jugadores elijan su preferencia.</p>
<h2>Validación de Archivos YAML</h2>
<h3>Herramientas Online</h3>
<p>Para verificar que tu archivo YAML sea válido:</p>
<ul>
<li><a href="http://www.yamllint.com/">YAML Lint</a></li>
<li><a href="https://codebeautify.org/yaml-validator">YAML Validator</a></li>
</ul>
<h3>Errores Comunes</h3>
<p>❌ <strong>Incorrecto</strong> (tabulaciones):</p>
<pre><code class="language-yaml">messages:
	prefix: "valor"
</code></pre>
<p>✅ <strong>Correcto</strong> (2 espacios):</p>
<pre><code class="language-yaml">messages:
  prefix: "valor"
</code></pre>
<p>❌ <strong>Incorrecto</strong> (sin comillas en valores especiales):</p>
<pre><code class="language-yaml">message: &amp;aHola: mundo
</code></pre>
<p>✅ <strong>Correcto</strong>:</p>
<pre><code class="language-yaml">message: "&amp;aHola: mundo"
</code></pre>
<h2>Contribuir Traducciones</h2>
<p>Si has creado una traducción de calidad y quieres compartirla:</p>
<ol>
<li>Verifica que todos los mensajes estén traducidos</li>
<li>Prueba el archivo en un servidor</li>
<li>Compártelo con la comunidad de PathFinder</li>
</ol>
<h3>Checklist de Traducción</h3>
<ul>
<li>[ ] Todos los mensajes traducidos</li>
<li>[ ] Placeholders preservados</li>
<li>[ ] Códigos de color funcionando</li>
<li>[ ] Probado en servidor</li>
<li>[ ] Sin errores YAML</li>
<li>[ ] Gramática correcta</li>
</ul>
<h2>Comandos Relacionados</h2>
<pre><code>/path lang &lt;idioma&gt;        # Cambiar idioma
/path language &lt;idioma&gt;    # Alias
/path reload               # Recargar archivos de idioma
</code></pre>
<h2>Solución de Problemas</h2>
<h3>El idioma no cambia</h3>
<ol>
<li>Verifica que el archivo existe en <code>languages/</code></li>
<li>Confirma el nombre correcto (sin <code>.yml</code> en el comando)</li>
<li>Usa <code>/path reload</code></li>
<li>Revisa los logs del servidor</li>
</ol>
<h3>Caracteres extraños</h3>
<ul>
<li>Asegúrate de guardar el archivo en <strong>UTF-8</strong></li>
<li>Usa comillas para caracteres especiales: <code>"Olá, mundo!"</code></li>
</ul>
<h3>El plugin no carga después de editar</h3>
<ul>
<li>Valida tu YAML en línea</li>
<li>Verifica la indentación (usa espacios, no tabulaciones)</li>
<li>Revisa los logs para mensajes de error específicos</li>
<li>Restaura el archivo original si es necesario</li>
</ul>
<hr>
<p><strong>Siguiente</strong>: <a href="https://claude.ai/chat/Permissions">Permisos</a></p></body></html><!--EndFragment-->
</body>
</html># 🌐 Idiomas

PathFinder soporta múltiples idiomas y permite crear traducciones personalizadas gracias a su sistema de archivos de idioma.

## Idiomas Incluidos

PathFinder viene con 5 idiomas preinstalados:

| Código | Idioma | Archivo |
|--------|--------|---------|
| `en` | English (Inglés) | `en.yml` |
| `es` | Español | `es.yml` |
| `pt` | Português (Portugués) | `pt.yml` |
| `fr` | Français (Francés) | `fr.yml` |
| `it` | Italiano | `it.yml` |

## Cambiar Idioma

### Método 1: Comando en el Juego

```
/path lang <idioma>
/path language <idioma>
```

**Ejemplos**:
```
/path lang es          # Cambiar a español
/path language en      # Cambiar a inglés
/path lang pt          # Cambiar a portugués
```

**Permiso requerido**: `pathfinder.admin`

### Método 2: Configuración Permanente

Edita `config.yml`:

```yaml
# Default language (must match a file in languages folder)
default_language: "es"
```

Luego recarga:
```
/path reload
```

## Ubicación de Archivos

Los archivos de idioma se encuentran en:
```
plugins/PathFinder/languages/
├── en.yml
├── es.yml
├── pt.yml
├── fr.yml
└── it.yml
```

## Crear Idioma Personalizado

### Paso 1: Copiar Archivo Base

1. Navega a `plugins/PathFinder/languages/`
2. Copia cualquier archivo existente (ej: `en.yml`)
3. Renómbralo (ej: `custom.yml`, `de.yml`, `ru.yml`)

### Paso 2: Editar Traducciones

Abre el archivo con un editor de texto y modifica los mensajes:

```yaml
# Ejemplo de estructura
messages:
  prefix: "&8[&6PathFinder&8] &7"
  destination_created: "&aTu mensaje personalizado"
  no_permission: "&cTu mensaje de error"
```

**⚠️ Importante**:
- Mantén el formato YAML correcto
- Respeta la indentación (2 espacios)
- Conserva los placeholders como `{destination}`, `{player}`, etc.

### Paso 3: Activar el Nuevo Idioma

**Opción A: Con reload**
```
/path reload
/path lang custom
```

**Opción B: Desde config.yml**
```yaml
default_language: "custom"
```

## Estructura de Archivo de Idioma

### Ejemplo Básico

```yaml
messages:
  # Prefijo general
  prefix: "&8[&6PathFinder&8] &7"
  
  # Mensajes de éxito
  destination_created: "&aDestino '{destination}' creado exitosamente"
  route_saved: "&aRuta '{route}' guardada para {destination}"
  
  # Mensajes de error
  no_permission: "&cNo tienes permiso para usar este comando"
  destination_not_found: "&cDestino '{destination}' no encontrado"
  
  # Mensajes informativos
  waypoint_added: "&eWaypoint añadido. Total: {count}/{max}"
  navigation_started: "&aNavegación iniciada hacia {destination}"
```

### Placeholders Comunes

Los siguientes placeholders son reemplazados automáticamente:

| Placeholder | Descripción |
|-------------|-------------|
| `{destination}` | Nombre del destino |
| `{route}` | Nombre de la ruta |
| `{player}` | Nombre del jugador |
| `{count}` | Contador actual |
| `{max}` | Valor máximo |
| `{x}` `{y}` `{z}` | Coordenadas |
| `{world}` | Nombre del mundo |

### Códigos de Color

PathFinder usa códigos de color de Minecraft:

| Código | Color |
|--------|-------|
| `&0` | Negro |
| `&1` | Azul oscuro |
| `&2` | Verde oscuro |
| `&3` | Cyan oscuro |
| `&4` | Rojo oscuro |
| `&5` | Morado |
| `&6` | Dorado |
| `&7` | Gris |
| `&8` | Gris oscuro |
| `&9` | Azul |
| `&a` | Verde |
| `&b` | Cyan |
| `&c` | Rojo |
| `&d` | Rosa |
| `&e` | Amarillo |
| `&f` | Blanco |

**Formatos especiales**:
- `&l` - Negrita
- `&m` - Tachado
- `&n` - Subrayado
- `&o` - Cursiva
- `&r` - Reset

## Ejemplos de Personalización

### Estilo Minimalista

```yaml
messages:
  prefix: "&7» "
  destination_created: "&a{destination} creado"
  route_saved: "&a{route} guardada"
  navigation_started: "&7→ {destination}"
```

### Estilo Detallado

```yaml
messages:
  prefix: "&8[&b⚡ &6PathFinder GPS &b⚡&8] &f"
  destination_created: "&a✔ &fDestino &e{destination} &fha sido creado con éxito en &e{world}"
  route_saved: "&a✔ &fRuta &e{route} &fguardada para el destino &e{destination}"
  navigation_started: "&b➜ &fIniciando navegación hacia &e{destination}&f. ¡Sigue las partículas!"
```

### Estilo RPG

```yaml
messages:
  prefix: "&8[&6⚔ &eQuest GPS &6⚔&8] &7"
  destination_created: "&a⭐ Nuevo punto de interés: &e{destination} &aagregado al mapa"
  route_saved: "&a📜 Camino '{route}' registrado en tu diario de viaje"
  navigation_started: "&b🧭 Siguiendo el camino hacia &e{destination}"
```

## Mensajes Multilingües

### Ejemplo: Servidor Internacional

Puedes crear diferentes archivos para cada región:

```
languages/
├── en_us.yml  (Inglés Estados Unidos)
├── en_uk.yml  (Inglés Reino Unido)
├── es_es.yml  (Español España)
├── es_mx.yml  (Español México)
├── pt_br.yml  (Portugués Brasil)
└── pt_pt.yml  (Portugués Portugal)
```

Luego deja que los jugadores elijan su preferencia.

## Validación de Archivos YAML

### Herramientas Online

Para verificar que tu archivo YAML sea válido:
- [[YAML Lint](http://www.yamllint.com/)](http://www.yamllint.com/)
- [[YAML Validator](https://codebeautify.org/yaml-validator)](https://codebeautify.org/yaml-validator)

### Errores Comunes

❌ **Incorrecto** (tabulaciones):
```yaml
messages:
	prefix: "valor"
```

✅ **Correcto** (2 espacios):
```yaml
messages:
  prefix: "valor"
```

❌ **Incorrecto** (sin comillas en valores especiales):
```yaml
message: &aHola: mundo
```

✅ **Correcto**:
```yaml
message: "&aHola: mundo"
```

## Contribuir Traducciones

Si has creado una traducción de calidad y quieres compartirla:

1. Verifica que todos los mensajes estén traducidos
2. Prueba el archivo en un servidor
3. Compártelo con la comunidad de PathFinder

### Checklist de Traducción

- [ ] Todos los mensajes traducidos
- [ ] Placeholders preservados
- [ ] Códigos de color funcionando
- [ ] Probado en servidor
- [ ] Sin errores YAML
- [ ] Gramática correcta

## Comandos Relacionados

```
/path lang <idioma>        # Cambiar idioma
/path language <idioma>    # Alias
/path reload               # Recargar archivos de idioma
```

## Solución de Problemas

### El idioma no cambia
1. Verifica que el archivo existe en `languages/`
2. Confirma el nombre correcto (sin `.yml` en el comando)
3. Usa `/path reload`
4. Revisa los logs del servidor

### Caracteres extraños
- Asegúrate de guardar el archivo en **UTF-8**
- Usa comillas para caracteres especiales: `"Olá, mundo!"`

### El plugin no carga después de editar
- Valida tu YAML en línea
- Verifica la indentación (usa espacios, no tabulaciones)
- Revisa los logs para mensajes de error específicos
- Restaura el archivo original si es necesario

---

**Siguiente**: [[Permisos](https://claude.ai/chat/Permissions)](Permissions)