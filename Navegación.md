<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧭 Navegación</h1>
<p>La navegación es el proceso de usar PathFinder para guiar a un jugador hasta un destino con líneas de partículas visuales.</p>
<h2>Comando Principal</h2>
<pre><code>/path go &lt;destino&gt; [modo] [jugador] [ruta_especifica]
</code></pre>
<h2>Modos de Navegación</h2>
<p>PathFinder ofrece tres modos diferentes de navegación:</p>
<h3>1. Follow (Seguir Ruta)</h3>
<pre><code>/path go &lt;destino&gt;
/path go &lt;destino&gt; follow
</code></pre>
<p><strong>Comportamiento</strong>:</p>
<ul>
<li>Usa la ruta más cercana al jugador</li>
<li>Si no hay rutas creadas, genera una línea recta al destino</li>
<li>Sigue los waypoints marcados previamente</li>
</ul>
<p><strong>Ejemplo</strong>:</p>
<pre><code>/path go Spawn
/path go Spawn follow
</code></pre>
<h3>2. NoFollow (Línea Recta)</h3>
<pre><code>/path go &lt;destino&gt; nofollow
</code></pre>
<p><strong>Comportamiento</strong>:</p>
<ul>
<li>Ignora todas las rutas existentes</li>
<li>Genera una línea recta directa al destino</li>
<li>Útil cuando quieres el camino más corto sin importar obstáculos</li>
</ul>
<p><strong>Ejemplo</strong>:</p>
<pre><code>/path go Spawn nofollow
</code></pre>
<h3>3. Mix (Híbrido)</h3>
<pre><code>/path go &lt;destino&gt; mix
</code></pre>
<p><strong>Comportamiento</strong>:</p>
<ul>
<li>Muestra una línea recta hasta el <strong>primer waypoint</strong> (Waypoint 1) de la ruta más cercana</li>
<li>Una vez que el jugador llega al Waypoint 1, sigue la ruta visual completa</li>
<li>Combina velocidad inicial con navegación guiada</li>
</ul>
<p><strong>Ejemplo</strong>:</p>
<pre><code>/path go Spawn mix
</code></pre>
<h2>Forzar Ruta Específica</h2>
<p>Puedes obligar al sistema a usar una ruta específica en lugar de la más cercana:</p>
<h3>Follow con Ruta Específica</h3>
<pre><code>/path go &lt;destino&gt; follow &lt;nombre_ruta&gt;
</code></pre>
<p><strong>Ejemplo</strong>:</p>
<pre><code>/path go HUB follow ruta_norte
</code></pre>
<p>Usa la ruta "ruta_norte" independientemente de la distancia.</p>
<h3>Mix con Ruta Específica</h3>
<pre><code>/path go &lt;destino&gt; mix &lt;nombre_ruta&gt;
</code></pre>
<p><strong>Ejemplo</strong>:</p>
<pre><code>/path go HUB mix ruta_sur
</code></pre>
<p>Línea recta al Waypoint 1 de "ruta_sur", luego sigue esa ruta.</p>
<h2>Navegación para Otros Jugadores</h2>
<p>Los administradores pueden iniciar navegación para otros jugadores:</p>
<pre><code>/path go &lt;destino&gt; [modo] &lt;jugador&gt; [ruta]
</code></pre>
<h3>Ejemplos Prácticos</h3>
<p><strong>Navegación básica para Steve07</strong>:</p>
<pre><code>/path go HUB Steve07
</code></pre>
<p><strong>Modo follow para Steve07</strong>:</p>
<pre><code>/path go HUB follow Steve07
</code></pre>
<p><strong>Forzar ruta específica para Steve07</strong>:</p>
<pre><code>/path go HUB follow Steve07 ruta_sur
</code></pre>
<p><strong>Modo nofollow para Steve07</strong>:</p>
<pre><code>/path go HUB nofollow Steve07
</code></pre>
<p><strong>Modo mix para Steve07</strong>:</p>
<pre><code>/path go HUB mix Steve07
</code></pre>
<p><strong>Mix con ruta específica para Steve07</strong>:</p>
<pre><code>/path go HUB mix Steve07 ruta_norte
</code></pre>
<h2>Tabla de Comparación de Modos</h2>

Modo | Usa Rutas | Camino | Mejor Para
-- | -- | -- | --
Follow | ✅ Sí | Sigue waypoints | Caminos complejos, seguridad
NoFollow | ❌ No | Línea recta | Distancias cortas, sin obstáculos
Mix | ⚡ Híbrido | Recta → Waypoints | Ahorro tiempo + seguridad


<h2>Detener Navegación</h2>
<p>Actualmente, la navegación se detiene automáticamente cuando:</p>
<ul>
<li>El jugador llega al destino</li>
<li>El jugador cambia de mundo</li>
<li>El jugador se desconecta</li>
</ul>
<h2>Características del Sistema de Navegación</h2>
<h3>Selección Automática</h3>
<p>Si no especificas una ruta, PathFinder selecciona automáticamente la más cercana a la posición del jugador.</p>
<h3>Colores por Distancia</h3>
<p>Las partículas cambian de color según la distancia al destino (configurable):</p>
<ul>
<li>🔴 <strong>Rojo</strong>: Muy cerca (0-5 bloques)</li>
<li>🟡 <strong>Amarillo</strong>: Cerca (5-15 bloques)</li>
<li>🟢 <strong>Verde</strong>: Lejos (15-30 bloques)</li>
<li>🔵 <strong>Azul</strong>: Muy lejos (30+ bloques)</li>
</ul>
<h3>Multi-Mundo</h3>
<p>Solo puedes navegar a destinos en el <strong>mismo mundo</strong> donde te encuentras.</p>
<h2>Uso desde Consola</h2>
<p>Todos los comandos de navegación pueden ejecutarse desde la consola del servidor:</p>
<pre><code>path go Spawn follow Steve07
path go Arena nofollow Alex
path go HUB mix Steve07 ruta_norte
</code></pre>
<h2>Ejemplos de Casos de Uso</h2>
<h3>Servidor de Supervivencia</h3>
<p><strong>Jugador nuevo que busca Spawn</strong>:</p>
<pre><code>/path go Spawn follow
</code></pre>
<p>Le mostrará el camino seguro marcado por los admins.</p>
<p><strong>Jugador experto que quiere ir directo</strong>:</p>
<pre><code>/path go Spawn nofollow
</code></pre>
<p>Línea recta sin importar obstáculos.</p>
<h3>Servidor PvP</h3>
<p><strong>Jugador va a Arena desde lobby</strong>:</p>
<pre><code>/path go Arena1 mix
</code></pre>
<p>Rápidamente llega al primer waypoint, luego sigue la ruta guiada.</p>
<h3>Sistema de Teleport Customizado</h3>
<p><strong>Admin crea menú con comandos</strong>:</p>
<pre><code>/path go HUB follow %player%
/path go TiendaPrincipal mix %player% acceso_principal
</code></pre>
<h2>Integración con Otros Plugins</h2>
<p>PathFinder soporta el placeholder <code>%player%</code> para integrarse con plugins como:</p>
<ul>
<li>CommandPanels</li>
<li>DeluxeMenus</li>
<li>CustomCommands</li>
<li>Citizens (NPCs)</li>
</ul>
<p><strong>Ejemplo con NPC</strong>:</p>
<pre><code class="language-yaml">Commands:
  - path go Spawn follow %player%
  - path go Tienda mix %player% desde_spawn
</code></pre>
<h2>Permisos Necesarios</h2>
<ul>
<li><strong>Navegación básica</strong>: <code>pathfinder.use</code></li>
<li><strong>Iniciar navegación para otros</strong>: <code>pathfinder.admin</code></li>
</ul>
<h2>Consejos y Trucos</h2>
<h3>1. Elige el Modo Correcto</h3>
<ul>
<li>Usa <strong>follow</strong> en zonas peligrosas o complejas</li>
<li>Usa <strong>nofollow</strong> para distancias cortas sin obstáculos</li>
<li>Usa <strong>mix</strong> para balance entre rapidez y seguridad</li>
</ul>
<h3>2. Crea Múltiples Rutas</h3>
<p>Tener rutas desde diferentes puntos hace que la navegación sea más inteligente y útil.</p>
<h3>3. Nombres de Rutas Descriptivos</h3>
<pre><code>ruta_norte, ruta_sur, acceso_principal, camino_rapido
</code></pre>
<p>Facilita forzar rutas específicas cuando es necesario.</p>
<h3>4. Prueba las Rutas</h3>
<p>Después de crear una ruta, usa <code>/path go</code> para probarla desde diferentes puntos.</p>
<h2>Solución de Problemas</h2>
<h3>La navegación no funciona</h3>
<ul>
<li>Verifica que estés en el mismo mundo que el destino</li>
<li>Confirma que el destino existe con <code>/path list</code></li>
<li>Asegúrate de tener permiso <code>pathfinder.use</code></li>
</ul>
<h3>Las partículas no se ven bien</h3>
<ul>
<li>Ajusta la densidad en <code>config.yml</code></li>
<li>Cambia el tipo de partícula</li>
<li>Verifica que las partículas estén habilitadas en tu cliente</li>
</ul>
<h3>La ruta elegida no es la correcta</h3>
<ul>
<li>Usa forzado de ruta: <code>/path go &lt;destino&gt; follow &lt;ruta&gt;</code></li>
<li>Revisa las distancias de las rutas con <code>/path list</code></li>
<li>Considera crear una ruta más cercana al punto de inicio común</li>
</ul>
<hr>
<p><strong>Siguiente</strong>: <a href="https://claude.ai/chat/Configuration">Configuración</a></p></body></html><!--EndFragment-->
</body>
</html>