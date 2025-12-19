<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧭 Navigation</h1>
<p>Navigation is the process of using PathFinder to guide a player to a destination with visual particle lines.</p>
<h2>Main Command</h2>
<pre><code>/path go &lt;destination&gt; [mode] [player] [specific_route]
</code></pre>
<h2>Navigation Modes</h2>
<p>PathFinder offers three different navigation modes:</p>
<h3>1. Follow (Follow Route)</h3>
<pre><code>/path go &lt;destination&gt;
/path go &lt;destination&gt; follow
</code></pre>
<p><strong>Behavior</strong>:</p>
<ul>
<li>Uses the route closest to the player</li>
<li>If no routes are created, generates a straight line to the destination</li>
<li>Follows previously marked waypoints</li>
</ul>
<p><strong>Example</strong>:</p>
<pre><code>/path go Spawn
/path go Spawn follow
</code></pre>
<h3>2. NoFollow (Straight Line)</h3>
<pre><code>/path go &lt;destination&gt; nofollow
</code></pre>
<p><strong>Behavior</strong>:</p>
<ul>
<li>Ignores all existing routes</li>
<li>Generates a direct straight line to the destination</li>
<li>Useful when you want the shortest path regardless of obstacles</li>
</ul>
<p><strong>Example</strong>:</p>
<pre><code>/path go Spawn nofollow
</code></pre>
<h3>3. Mix (Hybrid)</h3>
<pre><code>/path go &lt;destination&gt; mix
</code></pre>
<p><strong>Behavior</strong>:</p>
<ul>
<li>Shows a straight line to the <strong>first waypoint</strong> (Waypoint 1) of the nearest route</li>
<li>Once the player reaches Waypoint 1, follows the complete visual route</li>
<li>Combines initial speed with guided navigation</li>
</ul>
<p><strong>Example</strong>:</p>
<pre><code>/path go Spawn mix
</code></pre>
<h2>Force Specific Route</h2>
<p>You can force the system to use a specific route instead of the nearest one:</p>
<h3>Follow with Specific Route</h3>
<pre><code>/path go &lt;destination&gt; follow &lt;route_name&gt;
</code></pre>
<p><strong>Example</strong>:</p>
<pre><code>/path go HUB follow north_route
</code></pre>
<p>Uses the "north_route" route regardless of distance.</p>
<h3>Mix with Specific Route</h3>
<pre><code>/path go &lt;destination&gt; mix &lt;route_name&gt;
</code></pre>
<p><strong>Example</strong>:</p>
<pre><code>/path go HUB mix south_route
</code></pre>
<p>Straight line to Waypoint 1 of "south_route", then follows that route.</p>
<h2>Navigation for Other Players</h2>
<p>Administrators can start navigation for other players:</p>
<pre><code>/path go &lt;destination&gt; [mode] &lt;player&gt; [route]
</code></pre>
<h3>Practical Examples</h3>
<p><strong>Basic navigation for Steve07</strong>:</p>
<pre><code>/path go HUB Steve07
</code></pre>
<p><strong>Follow mode for Steve07</strong>:</p>
<pre><code>/path go HUB follow Steve07
</code></pre>
<p><strong>Force specific route for Steve07</strong>:</p>
<pre><code>/path go HUB follow Steve07 south_route
</code></pre>
<p><strong>NoFollow mode for Steve07</strong>:</p>
<pre><code>/path go HUB nofollow Steve07
</code></pre>
<p><strong>Mix mode for Steve07</strong>:</p>
<pre><code>/path go HUB mix Steve07
</code></pre>
<p><strong>Mix with specific route for Steve07</strong>:</p>
<pre><code>/path go HUB mix Steve07 north_route
</code></pre>
<h2>Mode Comparison Table</h2>

Mode | Uses Routes | Path | Best For
-- | -- | -- | --
Follow | ✅ Yes | Follows waypoints | Complex paths, safety
NoFollow | ❌ No | Straight line | Short distances, no obstacles
Mix | ⚡ Hybrid | Straight → Waypoints | Time saving + safety


<h2>Stop Navigation</h2>
<p>Currently, navigation stops automatically when:</p>
<ul>
<li>The player reaches the destination</li>
<li>The player changes worlds</li>
<li>The player disconnects</li>
</ul>
<h2>Navigation System Features</h2>
<h3>Automatic Selection</h3>
<p>If you don't specify a route, PathFinder automatically selects the one closest to the player's position.</p>
<h3>Colors by Distance</h3>
<p>Particles change color based on distance to destination (configurable):</p>
<ul>
<li>🔴 <strong>Red</strong>: Very close (0-5 blocks)</li>
<li>🟡 <strong>Yellow</strong>: Close (5-15 blocks)</li>
<li>🟢 <strong>Green</strong>: Far (15-30 blocks)</li>
<li>🔵 <strong>Blue</strong>: Very far (30+ blocks)</li>
</ul>
<h3>Multi-World</h3>
<p>You can only navigate to destinations in the <strong>same world</strong> you're in.</p>
<h2>Console Usage</h2>
<p>All navigation commands can be executed from the server console:</p>
<pre><code>path go Spawn follow Steve07
path go Arena nofollow Alex
path go HUB mix Steve07 north_route
</code></pre>
<h2>Use Case Examples</h2>
<h3>Survival Server</h3>
<p><strong>New player looking for Spawn</strong>:</p>
<pre><code>/path go Spawn follow
</code></pre>
<p>Will show them the safe path marked by admins.</p>
<p><strong>Experienced player who wants to go direct</strong>:</p>
<pre><code>/path go Spawn nofollow
</code></pre>
<p>Straight line regardless of obstacles.</p>
<h3>PvP Server</h3>
<p><strong>Player goes to Arena from lobby</strong>:</p>
<pre><code>/path go Arena1 mix
</code></pre>
<p>Quickly reaches the first waypoint, then follows the guided route.</p>
<h3>Custom Teleport System</h3>
<p><strong>Admin creates menu with commands</strong>:</p>
<pre><code>/path go HUB follow %player%
/path go MainShop mix %player% main_access
</code></pre>
<h2>Integration with Other Plugins</h2>
<p>PathFinder supports the <code>%player%</code> placeholder to integrate with plugins like:</p>
<ul>
<li>CommandPanels</li>
<li>DeluxeMenus</li>
<li>CustomCommands</li>
<li>Citizens (NPCs)</li>
</ul>
<p><strong>Example with NPC</strong>:</p>
<pre><code class="language-yaml">Commands:
  - path go Spawn follow %player%
  - path go Shop mix %player% from_spawn
</code></pre>
<h2>Required Permissions</h2>
<ul>
<li><strong>Basic navigation</strong>: <code>pathfinder.use</code></li>
<li><strong>Start navigation for others</strong>: <code>pathfinder.admin</code></li>
</ul>
<h2>Tips and Tricks</h2>
<h3>1. Choose the Right Mode</h3>
<ul>
<li>Use <strong>follow</strong> in dangerous or complex zones</li>
<li>Use <strong>nofollow</strong> for short distances without obstacles</li>
<li>Use <strong>mix</strong> for balance between speed and safety</li>
</ul>
<h3>2. Create Multiple Routes</h3>
<p>Having routes from different points makes navigation smarter and more useful.</p>
<h3>3. Descriptive Route Names</h3>
<pre><code>north_route, south_route, main_access, fast_path
</code></pre>
<p>Makes it easier to force specific routes when necessary.</p>
<h3>4. Test Routes</h3>
<p>After creating a route, use <code>/path go</code> to test it from different points.</p>
<h2>Troubleshooting</h2>
<h3>Navigation doesn't work</h3>
<ul>
<li>Verify you're in the same world as the destination</li>
<li>Confirm the destination exists with <code>/path list</code></li>
<li>Make sure you have <code>pathfinder.use</code> permission</li>
</ul>
<h3>Particles don't look right</h3>
<ul>
<li>Adjust density in <code>config.yml</code></li>
<li>Change the particle type</li>
<li>Verify particles are enabled in your client</li>
</ul>
<h3>Wrong route is chosen</h3>
<ul>
<li>Use route forcing: <code>/path go &lt;destination&gt; follow &lt;route&gt;</code></li>
<li>Check route distances with <code>/path list</code></li>
<li>Consider creating a route closer to the common starting point</li>
</ul>
<hr>
<p><strong>Next</strong>: <a href="https://github.com/GabichiGG-DEV/PathFinder/wiki/Configuration">Configuration</a></p></body></html><!--EndFragment-->
</body>
</html>