<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔐 Permissions</h1>
<p>PathFinder uses a granular permission system that lets you control exactly what players can do.</p>
<h2>Main Permissions</h2>
<h3>pathfinder.*</h3>
<pre><code class="language-yaml">pathfinder.*
</code></pre>
<p><strong>Description</strong>: Full access to all plugin features.</p>
<p><strong>Default</strong>: OPs only</p>
<p><strong>Includes all permissions</strong>:</p>
<ul>
<li><code>pathfinder.set</code></li>
<li><code>pathfinder.create</code></li>
<li><code>pathfinder.use</code></li>
<li><code>pathfinder.list</code></li>
<li><code>pathfinder.delete</code></li>
<li><code>pathfinder.admin</code></li>
</ul>
<hr>
<h2>Individual Permissions</h2>
<h3>pathfinder.set</h3>
<pre><code class="language-yaml">pathfinder.set
</code></pre>
<p><strong>Description</strong>: Allows obtaining the GPS tool (Diamond Shovel) to mark destinations.</p>
<p><strong>Allowed commands</strong>:</p>
<ul>
<li><code>/path set</code></li>
</ul>
<p><strong>Default</strong>: OPs only</p>
<p><strong>Typical use</strong>: Administrators and builders who create destinations.</p>
<hr>
<h3>pathfinder.create</h3>
<pre><code class="language-yaml">pathfinder.create
</code></pre>
<p><strong>Description</strong>: Allows creating destinations and routes.</p>
<p><strong>Allowed commands</strong>:</p>
<ul>
<li><code>/path create &lt;n&gt;</code></li>
<li><code>/path ways create &lt;destination&gt;</code></li>
<li><code>/path ways &lt;destination&gt; save &lt;route&gt;</code></li>
<li><code>/path ways undo</code></li>
</ul>
<p><strong>Default</strong>: OPs only</p>
<p><strong>Typical use</strong>: Staff configuring the server.</p>
<hr>
<h3>pathfinder.use</h3>
<pre><code class="language-yaml">pathfinder.use
</code></pre>
<p><strong>Description</strong>: Allows using routes for navigation.</p>
<p><strong>Allowed commands</strong>:</p>
<ul>
<li><code>/path go &lt;destination&gt;</code></li>
<li><code>/path go &lt;destination&gt; follow</code></li>
<li><code>/path go &lt;destination&gt; nofollow</code></li>
<li><code>/path go &lt;destination&gt; mix</code></li>
<li><code>/path ways stop</code></li>
</ul>
<p><strong>Default</strong>: All players (<code>true</code>)</p>
<p><strong>Typical use</strong>: Regular players navigating through the server.</p>
<hr>
<h3>pathfinder.list</h3>
<pre><code class="language-yaml">pathfinder.list
</code></pre>
<p><strong>Description</strong>: Allows viewing the list of available destinations.</p>
<p><strong>Allowed commands</strong>:</p>
<ul>
<li><code>/path list</code></li>
</ul>
<p><strong>Default</strong>: All players (<code>true</code>)</p>
<p><strong>Typical use</strong>: Any player who wants to see available destinations.</p>
<hr>
<h3>pathfinder.delete</h3>
<pre><code class="language-yaml">pathfinder.delete
</code></pre>
<p><strong>Description</strong>: Allows deleting destinations and routes.</p>
<p><strong>Allowed commands</strong>:</p>
<ul>
<li><code>/path delete &lt;destination&gt;</code></li>
<li><code>/path remove &lt;destination&gt;</code></li>
</ul>
<p><strong>Default</strong>: OPs only</p>
<p><strong>Typical use</strong>: Administrators maintaining the server.</p>
<hr>
<h3>pathfinder.admin</h3>
<pre><code class="language-yaml">pathfinder.admin
</code></pre>
<p><strong>Description</strong>: Allows managing the plugin and controlling navigation for other players.</p>
<p><strong>Allowed commands</strong>:</p>
<ul>
<li><code>/path reload</code></li>
<li><code>/path lang &lt;language&gt;</code></li>
<li><code>/path language &lt;language&gt;</code></li>
<li><code>/path go &lt;destination&gt; &lt;mode&gt; &lt;player&gt; [route]</code></li>
<li><code>/path ways &lt;destination&gt; view &lt;route&gt;</code></li>
</ul>
<p><strong>Default</strong>: OPs only</p>
<p><strong>Typical use</strong>: Administrators and senior moderators.</p>
<hr>
<h2>Configuration with Permission Plugins</h2>
<h3>LuckPerms</h3>
<h4>Give permission to a player</h4>
<pre><code>/lp user Steve permission set pathfinder.use true
</code></pre>
<h4>Give permission to a group</h4>
<pre><code>/lp group default permission set pathfinder.use true
/lp group moderator permission set pathfinder.create true
/lp group admin permission set pathfinder.* true
</code></pre>
<h4>Remove permission</h4>
<pre><code>/lp user Steve permission unset pathfinder.create
</code></pre>
<hr>
<h3>PermissionsEx (PEX)</h3>
<h4>Give permission to a player</h4>
<pre><code>/pex user Steve add pathfinder.use
</code></pre>
<h4>Give permission to a group</h4>
<pre><code>/pex group default add pathfinder.use
/pex group moderator add pathfinder.create
/pex group admin add pathfinder.*
</code></pre>
<h4>Remove permission</h4>
<pre><code>/pex user Steve remove pathfinder.create
</code></pre>
<hr>
<h3>GroupManager</h3>
<h4>Give permission to a group</h4>
<pre><code>/manuadd default pathfinder.use
/manuadd moderator pathfinder.create
/manuadd admin pathfinder.*
</code></pre>
<h4>Remove permission</h4>
<pre><code>/manudel default pathfinder.create
</code></pre>
<hr>
<h2>Recommended Configurations</h2>
<h3>Public Server</h3>
<p><strong>Normal players</strong> (<code>default</code> group):</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.use
  - pathfinder.list
</code></pre>
<p><strong>Helpers/Moderators</strong> (<code>helper</code> group):</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.use
  - pathfinder.list
  - pathfinder.create
  - pathfinder.set
</code></pre>
<p><strong>Administrators</strong> (<code>admin</code> group):</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.*
</code></pre>
<hr>
<h3>Semi-Vanilla Server</h3>
<p><strong>All players</strong>:</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.use
  - pathfinder.list
  - pathfinder.create
  - pathfinder.set
</code></pre>
<p><em>Allows everyone to create their own destinations</em></p>
<hr>
<h3>Roleplay Server</h3>
<p><strong>Citizens</strong> (<code>citizen</code> group):</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.use
  - pathfinder.list
</code></pre>
<p><strong>Cartographers</strong> (<code>cartographer</code> group):</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.use
  - pathfinder.list
  - pathfinder.create
  - pathfinder.set
</code></pre>
<p><em>Only cartographers can create routes</em></p>
<p><strong>Staff</strong>:</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.*
</code></pre>
<hr>
<h3>Build Server</h3>
<p><strong>Builders</strong>:</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.use
  - pathfinder.list
  - pathfinder.create
  - pathfinder.set
</code></pre>
<p><strong>Senior Architects</strong>:</p>
<pre><code class="language-yaml">permissions:
  - pathfinder.*
</code></pre>
<p><em>Full control for advanced management</em></p>
<hr>
<h2>Permission Matrix by Role</h2>

Permission | Player | Helper | Moderator | Admin
-- | -- | -- | -- | --
use | ✅ | ✅ | ✅ | ✅
list | ✅ | ✅ | ✅ | ✅
set | ❌ | ✅ | ✅ | ✅
create | ❌ | ✅ | ✅ | ✅
delete | ❌ | ❌ | ✅ | ✅
admin | ❌ | ❌ | ❌ | ✅


<hr>
<h2>Negative Permissions</h2>
<p>You can deny specific permissions using the <code>-</code> prefix:</p>
<h3>LuckPerms</h3>
<pre><code>/lp group griefers permission set pathfinder.use false
</code></pre>
<h3>PermissionsEx</h3>
<pre><code>/pex group banned add -pathfinder.use
</code></pre>
<hr>
<h2>Check Permissions</h2>
<h3>Command to check a player's permissions</h3>
<p><strong>LuckPerms</strong>:</p>
<pre><code>/lp user Steve permission check pathfinder.use
</code></pre>
<p><strong>PermissionsEx</strong>:</p>
<pre><code>/pex user Steve has pathfinder.use
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>Player can't use commands</h3>
<ol>
<li>Verify they have the correct permission:</li>
</ol>
<pre><code>/lp user &lt;player&gt; permission check pathfinder.&lt;permission&gt;
</code></pre>
<ol start="2">
<li>Confirm the permissions plugin is loaded:</li>
</ol>
<pre><code>/plugins
</code></pre>
<ol start="3">
<li>Verify PathFinder is active:</li>
</ol>
<pre><code>/path help
</code></pre>
<h3>OPs don't have permissions</h3>
<p>This is rare, but can occur if:</p>
<ul>
<li>The server has <code>op-permission-level</code> set very low in <code>server.properties</code></li>
<li>A permissions plugin is overriding OP permissions</li>
</ul>
<p><strong>Solution</strong>: Manually give the <code>pathfinder.*</code> permission to the admin group.</p>
<h3>Everyone has admin permissions</h3>
<p>Review your permission configuration:</p>
<ul>
<li>Don't give <code>pathfinder.*</code> to the <code>default</code> group</li>
<li>Use specific permissions like <code>pathfinder.use</code> and <code>pathfinder.list</code></li>
</ul>
<hr>
<h2>Permissions from plugin.yml</h2>
<p>For developers or advanced administrators, here's the complete definition:</p>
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
<p><strong>Next</strong>: <a href="https://github.com/GabichiGG-DEV/PathFinder/wiki/Integration">Integration with Other Plugins</a></p></body></html><!--EndFragment-->
</body>
</html>