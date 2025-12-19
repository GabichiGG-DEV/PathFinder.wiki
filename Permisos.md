<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔐 Permisos</h1>
<p>PathFinder utiliza un sistema de permisos granular que te permite controlar exactamente qué pueden hacer los jugadores.</p>
<h2>Permisos Principales</h2>
<h3>pathfinder.*</h3>
<pre><code class="language-yaml">pathfinder.*
</code></pre>
<p><strong>Descripción</strong>: Acceso completo a todas las funciones del plugin.</p>
<p><strong>Por defecto</strong>: Solo OPs</p>
<p><strong>Incluye todos los permisos</strong>:</p>
<ul>
<li><code>pathfinder.set</code></li>
<li><code>pathfinder.create</code></li>
<li><code>pathfinder.use</code></li>
<li><code>pathfinder.list</code></li>
<li><code>pathfinder.delete</code></li>
<li><code>pathfinder.admin</code></li>
</ul>
<hr>
<h2>Permisos Individuales</h2>
<h3>pathfinder.set</h3>
<pre><code class="language-yaml">pathfinder.set
</code></pre>
<p><strong>Descripción</strong>: Permite obtener la herramienta GPS (Pala de Diamante) para marcar destinos.</p>
<p><strong>Comandos permitidos</strong>:</p>
<ul>
<li><code>/path set</code></li>
</ul>
<p><strong>Por defecto</strong>: Solo OPs</p>
<p><strong>Uso típico</strong>: Administradores y builders que crean destinos.</p>
<hr>
<h3>pathfinder.create</h3>
<pre><code class="language-yaml">pathfinder.create
</code></pre>
<p><strong>Descripción</strong>: Permite crear destinos y rutas.</p>
<p><strong>Comandos permitidos</strong>:</p>
<ul>
<li><code>/path create &lt;nombre&gt;</code></li>
<li><code>/path ways create &lt;destino&gt;</code></li>
<li><code>/path ways &lt;destino&gt; save &lt;ruta&gt;</code></li>
<li><code>/path ways undo</code></li>
</ul>
<p><strong>Por defecto</strong>: Solo OPs</p>
<p><strong>Uso típico</strong>: Staff que configura el servidor.</p>
<hr>
<h3>pathfinder.use</h3>
<pre><code class="language-yaml">pathfinder.use
</code></pre>
<p><strong>Descripción</strong>: Permite usar las rutas para navegación.</p>
<p><strong>Comandos permitidos</strong>:</p>
<ul>
<li><code>/path go &lt;destino&gt;</code></li>
<li><code>/path go &lt;destino&gt; follow</code></li>
<li><code>/path go &lt;destino&gt; nofollow</code></li>
<li><code>/path go &lt;destino&gt; mix</code></li>
<li><code>/path ways stop</code></li>
</ul>
<p><strong>Por defecto</strong>: Todos los jugadores (<code>true</code>)</p>
<p><strong>Uso típico</strong>: Jugadores regulares que navegan por el servidor.</p>
<hr>
<h3>pathfinder.list</h3>
<pre><code class="language-yaml">pathfinder.list
</code></pre>
<p><strong>Descripción</strong>: Permite ver la lista de destinos disponibles.</p>
<p><strong>Comandos permitidos</strong>:</p>
<ul>
<li><code>/path list</code></li>
</ul>
<p><strong>Por defecto</strong>: Todos los jugadores (<code>true</code>)</p>
<p><strong>Uso típico</strong>: Cualquier jugador que quiera ver destinos disponibles.</p>
<hr>
<h3>pathfinder.delete</h3>
<pre><code class="language-yaml">pathfinder.delete
</code></pre>
<p><strong>Descripción</strong>: Permite eliminar destinos y rutas.</p>
<p><strong>Comandos permitidos</strong>:</p>
<ul>
<li><code>/path delete &lt;destino&gt;</code></li>
<li><code>/path remove &lt;destino&gt;</code></li>
</ul>
<p><strong>Por defecto</strong>: Solo OPs</p>
<p><strong>Uso típico</strong>: Administradores que mantienen el servidor.</p>
<hr>
<h3>pathfinder.admin</h3>
<pre><code class="language-yaml">pathfinder.admin
</code></pre>
<p><strong>Descripción</strong>: Permite gestionar el plugin y controlar la navegación de otros jugadores.</p>
<p><strong>Comandos permitidos</strong>:</p>
<ul>
<li><code>/path reload</code></li>
<li><code>/path lang &lt;idioma&gt;</code></li>
<li><code>/path language &lt;idioma&gt;</code></li>
<li><code>/path go &lt;destino&gt; &lt;modo&gt; &lt;jugador&gt; [ruta]</code></li>
<li><code>/path ways &lt;destino&gt; view &lt;ruta&gt;</code></li>
</ul>
<p><strong>Por defecto</strong>: Solo OPs</p>
<p><strong>Uso típico</strong>: Administradores y moderadores senior.</p>
<hr>
<h2>Configuración con Plugins de Permisos</h2>
<h3>LuckPerms</h3>
<h4>Dar permiso a un jugador</h4>
<pre><code>/lp user Steve permission set pathfinder.use true
</code></pre>
<h4>Dar permiso a un grupo</h4>
<pre><code>/lp group default permission set pathfinder.use true
/lp group moderator permission set pathfinder.create true
/lp group admin permission set pathfinder.* true
</code></pre>
<h4>Quitar permiso</h4>
<pre><code>/lp user Steve permission unset pathfinder.create
</code></pre>
<hr>
<h3>PermissionsEx (PEX)</h3>
<h4>Dar permiso a un jugador</h4>
<pre><code>/pex user Steve add pathfinder.use
</code></pre>
<h4>Dar permiso a un grupo</h4>
<pre><code>/pex group default add pathfinder.use
/pex group moderator add pathfinder.create
/pex group admin add pathfinder.*
</code></pre>
<h4>Quitar permiso</h4>
<pre><code>/pex user Steve remove pathfinder.create
</code></pre>
<hr>
<h3>GroupManager</h3>
<h4>Dar permiso a un grupo</h4>
<pre><code>/manuadd default pathfinder.use
/manuadd moderator pathfinder.create
/manuadd admin pathfinder.*
</code></pre>
<h4>Quitar permiso</h4>
<pre><code>/manudel default pathfinder.create
</code></pre>
<hr>
<h2>Configuraciones Recomendadas</h2>
<h3>Servidor Público</h3>
<p><strong>Jugadores normales</strong> (grupo <code>default</code>):</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.use
  - pathfinder.list
</code></pre>
<p><strong>Helpers/Moderadores</strong> (grupo <code>helper</code>):</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.use
  - pathfinder.list
  - pathfinder.create
  - pathfinder.set
</code></pre>
<p><strong>Administradores</strong> (grupo <code>admin</code>):</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.*
</code></pre>
<hr>
<h3>Servidor Semi-Vanilla</h3>
<p><strong>Todos los jugadores</strong>:</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.use
  - pathfinder.list
  - pathfinder.create
  - pathfinder.set
</code></pre>
<p><em>Permite que todos creen sus propios destinos</em></p>
<hr>
<h3>Servidor Roleplay</h3>
<p><strong>Ciudadanos</strong> (grupo <code>citizen</code>):</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.use
  - pathfinder.list
</code></pre>
<p><strong>Cartógrafos</strong> (grupo <code>cartographer</code>):</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.use
  - pathfinder.list
  - pathfinder.create
  - pathfinder.set
</code></pre>
<p><em>Solo los cartógrafos pueden crear rutas</em></p>
<p><strong>Staff</strong>:</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.*
</code></pre>
<hr>
<h3>Servidor de Construcción</h3>
<p><strong>Builders</strong>:</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.use
  - pathfinder.list
  - pathfinder.create
  - pathfinder.set
</code></pre>
<p><strong>Arquitectos Senior</strong>:</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.*
</code></pre>
<p><em>Control total para gestión avanzada</em></p>
<hr>
<h2>Matriz de Permisos por Rol</h2>

Permiso | Jugador | Helper | Moderador | Admin
-- | -- | -- | -- | --
use | ✅ | ✅ | ✅ | ✅
list | ✅ | ✅ | ✅ | ✅
set | ❌ | ✅ | ✅ | ✅
create | ❌ | ✅ | ✅ | ✅
delete | ❌ | ❌ | ✅ | ✅
admin | ❌ | ❌ | ❌ | ✅


<hr>
<h2>Permisos Negativos</h2>
<p>Puedes negar permisos específicos usando el prefijo <code>-</code>:</p>
<h3>LuckPerms</h3>
<pre><code>/lp group griefers permission set pathfinder.use false
</code></pre>
<h3>PermissionsEx</h3>
<pre><code>/pex group banned add -pathfinder.use
</code></pre>
<hr>
<h2>Verificar Permisos</h2>
<h3>Comando para verificar permisos de un jugador</h3>
<p><strong>LuckPerms</strong>:</p>
<pre><code>/lp user Steve permission check pathfinder.use
</code></pre>
<p><strong>PermissionsEx</strong>:</p>
<pre><code>/pex user Steve has pathfinder.use
</code></pre>
<hr>
<h2>Solución de Problemas</h2>
<h3>El jugador no puede usar comandos</h3>
<ol>
<li>
<p>Verifica que tenga el permiso correcto:</p>
<pre><code>/lp user &lt;jugador&gt; permission check pathfinder.&lt;permiso&gt;
</code></pre>
</li>
<li>
<p>Confirma que el plugin de permisos está cargado:</p>
<pre><code>/plugins
</code></pre>
</li>
<li>
<p>Verifica que PathFinder está activo:</p>
<pre><code>/path help
</code></pre>
</li>
</ol>
<h3>Los OPs no tienen permisos</h3>
<p>Esto es raro, pero puede ocurrir si:</p>
<ul>
<li>El servidor tiene <code>op-permission-level</code> muy bajo en <code>server.properties</code></li>
<li>Un plugin de permisos está sobrescribiendo los permisos de OP</li>
</ul>
<p><strong>Solución</strong>: Da el permiso <code>pathfinder.*</code> manualmente al grupo de admins.</p>
<h3>Todos tienen permisos de admin</h3>
<p>Revisa tu configuración de permisos:</p>
<ul>
<li>No des <code>pathfinder.*</code> al grupo <code>default</code></li>
<li>Usa permisos específicos como <code>pathfinder.use</code> y <code>pathfinder.list</code></li>
</ul>
<hr>
<h2>Permisos desde plugin.yml</h2>
<p>Para desarrolladores o administradores avanzados, aquí está la definición completa:</p>
<pre><code class="language-yaml">permissions:
  pathfinder.*:
    description: Full access to the plugin
    default: op
    children:
      pathfinder.set: true
      pathfinder.create: true
      pathfinder.use: true
      pathfinder.list: true
      pathfinder.delete: true
      pathfinder.admin: true

  pathfinder.set:
    description: Allows obtaining the GPS tool
    default: op

  pathfinder.create:
    description: Allows creating routes
    default: op

  pathfinder.use:
    description: Allows using routes for navigation
    default: true

  pathfinder.list:
    description: Allows viewing the route list
    default: true

  pathfinder.delete:
    description: Allows deleting routes
    default: op

  pathfinder.admin:
    description: Allows starting navigation for other players and managing the plugin
    default: op
</code></pre>
<hr>
<p><strong>Siguiente</strong>: <a href="https://claude.ai/chat/Integration">Integración con Otros Plugins</a></p></body></html><!--EndFragment-->
</body>
</html>