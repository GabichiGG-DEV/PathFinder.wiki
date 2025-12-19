<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌐 Languages</h1>
<p>PathFinder supports multiple languages and allows you to create custom translations thanks to its language file system.</p>
<h2>Included Languages</h2>
<p>PathFinder comes with 5 pre-installed languages:</p>

Code | Language | File
-- | -- | --
en | English | en.yml
es | Español | es.yml
pt | Português | pt.yml
fr | Français | fr.yml
it | Italiano | it.yml


<p><strong>Special formats</strong>:</p>
<ul>
<li><code>&amp;l</code> - Bold</li>
<li><code>&amp;m</code> - Strikethrough</li>
<li><code>&amp;n</code> - Underline</li>
<li><code>&amp;o</code> - Italic</li>
<li><code>&amp;r</code> - Reset</li>
</ul>
<h2>Customization Examples</h2>
<h3>Minimalist Style</h3>
<pre><code class="language-yaml">messages:
  prefix: "&amp;7» "
  destination_created: "&amp;a{destination} created"
  route_saved: "&amp;a{route} saved"
  navigation_started: "&amp;7→ {destination}"
</code></pre>
<h3>Detailed Style</h3>
<pre><code class="language-yaml">messages:
  prefix: "&amp;8[&amp;b⚡ &amp;6PathFinder GPS &amp;b⚡&amp;8] &amp;f"
  destination_created: "&amp;a✔ &amp;fDestination &amp;e{destination} &amp;fhas been created successfully in &amp;e{world}"
  route_saved: "&amp;a✔ &amp;fRoute &amp;e{route} &amp;fsaved for destination &amp;e{destination}"
  navigation_started: "&amp;b➜ &amp;fStarting navigation to &amp;e{destination}&amp;f. Follow the particles!"
</code></pre>
<h3>RPG Style</h3>
<pre><code class="language-yaml">messages:
  prefix: "&amp;8[&amp;6⚔ &amp;eQuest GPS &amp;6⚔&amp;8] &amp;7"
  destination_created: "&amp;a⭐ New point of interest: &amp;e{destination} &amp;aadded to the map"
  route_saved: "&amp;a📜 Path '{route}' recorded in your travel journal"
  navigation_started: "&amp;b🧭 Following the path to &amp;e{destination}"
</code></pre>
<h2>Multilingual Messages</h2>
<h3>Example: International Server</h3>
<p>You can create different files for each region:</p>
<pre><code>languages/
├── en_us.yml  (English United States)
├── en_uk.yml  (English United Kingdom)
├── es_es.yml  (Spanish Spain)
├── es_mx.yml  (Spanish Mexico)
├── pt_br.yml  (Portuguese Brazil)
└── pt_pt.yml  (Portuguese Portugal)
</code></pre>
<p>Then let players choose their preference.</p>
<h2>YAML File Validation</h2>
<h3>Online Tools</h3>
<p>To verify your YAML file is valid:</p>
<ul>
<li><a href="http://www.yamllint.com/">YAML Lint</a></li>
<li><a href="https://codebeautify.org/yaml-validator">YAML Validator</a></li>
</ul>
<h3>Common Errors</h3>
<p>❌ <strong>Incorrect</strong> (tabs):</p>
<pre><code class="language-yaml">messages:
	prefix: "value"
</code></pre>
<p>✅ <strong>Correct</strong> (2 spaces):</p>
<pre><code class="language-yaml">messages:
  prefix: "value"
</code></pre>
<p>❌ <strong>Incorrect</strong> (no quotes on special values):</p>
<pre><code class="language-yaml">message: &amp;aHello: world
</code></pre>
<p>✅ <strong>Correct</strong>:</p>
<pre><code class="language-yaml">message: "&amp;aHello: world"
</code></pre>
<h2>Contributing Translations</h2>
<p>If you've created a quality translation and want to share it:</p>
<ol>
<li>Verify all messages are translated</li>
<li>Test the file on a server</li>
<li>Share it with the PathFinder community</li>
</ol>
<h3>Translation Checklist</h3>
<ul>
<li>[ ] All messages translated</li>
<li>[ ] Placeholders preserved</li>
<li>[ ] Color codes working</li>
<li>[ ] Tested on server</li>
<li>[ ] No YAML errors</li>
<li>[ ] Correct grammar</li>
</ul>
<h2>Related Commands</h2>
<pre><code>/path lang &lt;language&gt;        # Change language
/path language &lt;language&gt;    # Alias
/path reload                 # Reload language files
</code></pre>
<h2>Troubleshooting</h2>
<h3>Language doesn't change</h3>
<ol>
<li>Verify the file exists in <code>languages/</code></li>
<li>Confirm correct name (without <code>.yml</code> in command)</li>
<li>Use <code>/path reload</code></li>
<li>Check server logs</li>
</ol>
<h3>Strange characters</h3>
<ul>
<li>Make sure to save the file in <strong>UTF-8</strong></li>
<li>Use quotes for special characters: <code>"Hello, world!"</code></li>
</ul>
<h3>Plugin doesn't load after editing</h3>
<ul>
<li>Validate your YAML online</li>
<li>Check indentation (use spaces, not tabs)</li>
<li>Review logs for specific error messages</li>
<li>Restore original file if necessary</li>
</ul>
<hr>
<p><strong>Next</strong>: <a href="https://github.com/GabichiGG-DEV/PathFinder/wiki/Permissions">Permissions</a></p></body></html><!--EndFragment-->
</body>
</html># 🌐 Languages

PathFinder supports multiple languages and allows you to create custom translations thanks to its language file system.

## Included Languages

PathFinder comes with 5 pre-installed languages:

| Code | Language | File |
|------|----------|------|
| `en` | English | `en.yml` |
| `es` | Español | `es.yml` |
| `pt` | Português | `pt.yml` |
| `fr` | Français | `fr.yml` |
| `it` | Italiano | `it.yml` |

## Change Language

### Method 1: In-Game Command

```
/path lang <language>
/path language <language>
```

**Examples**:
```
/path lang en          # Change to English
/path language es      # Change to Spanish
/path lang pt          # Change to Portuguese
```

**Required permission**: `pathfinder.admin`

### Method 2: Permanent Configuration

Edit `config.yml`:

```yaml
# Default language (must match a file in languages folder)
default_language: "en"
```

Then reload:
```
/path reload
```

## File Location

Language files are located in:
```
plugins/PathFinder/languages/
├── en.yml
├── es.yml
├── pt.yml
├── fr.yml
└── it.yml
```

## Create Custom Language

### Step 1: Copy Base File

1. Navigate to `plugins/PathFinder/languages/`
2. Copy any existing file (e.g., `en.yml`)
3. Rename it (e.g., `custom.yml`, `de.yml`, `ru.yml`)

### Step 2: Edit Translations

Open the file with a text editor and modify the messages:

```yaml
# Example structure
messages:
  prefix: "&8[&6PathFinder&8] &7"
  destination_created: "&aYour custom message"
  no_permission: "&cYour error message"
```

**⚠️ Important**:
- Maintain correct YAML format
- Respect indentation (2 spaces)
- Keep placeholders like `{destination}`, `{player}`, etc.

### Step 3: Activate the New Language

**Option A: With reload**
```
/path reload
/path lang custom
```

**Option B: From config.yml**
```yaml
default_language: "custom"
```

## Language File Structure

### Basic Example

```yaml
messages:
  # General prefix
  prefix: "&8[&6PathFinder&8] &7"
  
  # Success messages
  destination_created: "&aDestination '{destination}' created successfully"
  route_saved: "&aRoute '{route}' saved for {destination}"
  
  # Error messages
  no_permission: "&cYou don't have permission to use this command"
  destination_not_found: "&cDestination '{destination}' not found"
  
  # Informational messages
  waypoint_added: "&eWaypoint added. Total: {count}/{max}"
  navigation_started: "&aNavigation started to {destination}"
```

### Common Placeholders

The following placeholders are automatically replaced:

| Placeholder | Description |
|-------------|-------------|
| `{destination}` | Destination name |
| `{route}` | Route name |
| `{player}` | Player name |
| `{count}` | Current counter |
| `{max}` | Maximum value |
| `{x}` `{y}` `{z}` | Coordinates |
| `{world}` | World name |

### Color Codes

PathFinder uses Minecraft color codes:

| Code | Color |
|------|-------|
| `&0` | Black |
| `&1` | Dark Blue |
| `&2` | Dark Green |
| `&3` | Dark Cyan |
| `&4` | Dark Red |
| `&5` | Purple |
| `&6` | Gold |
| `&7` | Gray |
| `&8` | Dark Gray |
| `&9` | Blue |
| `&a` | Green |
| `&b` | Cyan |
| `&c` | Red |
| `&d` | Pink |
| `&e` | Yellow |
| `&f` | White |

**Special formats**:
- `&l` - Bold
- `&m` - Strikethrough
- `&n` - Underline
- `&o` - Italic
- `&r` - Reset

## Customization Examples

### Minimalist Style

```yaml
messages:
  prefix: "&7» "
  destination_created: "&a{destination} created"
  route_saved: "&a{route} saved"
  navigation_started: "&7→ {destination}"
```

### Detailed Style

```yaml
messages:
  prefix: "&8[&b⚡ &6PathFinder GPS &b⚡&8] &f"
  destination_created: "&a✔ &fDestination &e{destination} &fhas been created successfully in &e{world}"
  route_saved: "&a✔ &fRoute &e{route} &fsaved for destination &e{destination}"
  navigation_started: "&b➜ &fStarting navigation to &e{destination}&f. Follow the particles!"
```

### RPG Style

```yaml
messages:
  prefix: "&8[&6⚔ &eQuest GPS &6⚔&8] &7"
  destination_created: "&a⭐ New point of interest: &e{destination} &aadded to the map"
  route_saved: "&a📜 Path '{route}' recorded in your travel journal"
  navigation_started: "&b🧭 Following the path to &e{destination}"
```

## Multilingual Messages

### Example: International Server

You can create different files for each region:

```
languages/
├── en_us.yml  (English United States)
├── en_uk.yml  (English United Kingdom)
├── es_es.yml  (Spanish Spain)
├── es_mx.yml  (Spanish Mexico)
├── pt_br.yml  (Portuguese Brazil)
└── pt_pt.yml  (Portuguese Portugal)
```

Then let players choose their preference.

## YAML File Validation

### Online Tools

To verify your YAML file is valid:
- [YAML Lint](http://www.yamllint.com/)
- [YAML Validator](https://codebeautify.org/yaml-validator)

### Common Errors

❌ **Incorrect** (tabs):
```yaml
messages:
	prefix: "value"
```

✅ **Correct** (2 spaces):
```yaml
messages:
  prefix: "value"
```

❌ **Incorrect** (no quotes on special values):
```yaml
message: &aHello: world
```

✅ **Correct**:
```yaml
message: "&aHello: world"
```

## Contributing Translations

If you've created a quality translation and want to share it:

1. Verify all messages are translated
2. Test the file on a server
3. Share it with the PathFinder community

### Translation Checklist

- [ ] All messages translated
- [ ] Placeholders preserved
- [ ] Color codes working
- [ ] Tested on server
- [ ] No YAML errors
- [ ] Correct grammar

## Related Commands

```
/path lang <language>        # Change language
/path language <language>    # Alias
/path reload                 # Reload language files
```

## Troubleshooting

### Language doesn't change
1. Verify the file exists in `languages/`
2. Confirm correct name (without `.yml` in command)
3. Use `/path reload`
4. Check server logs

### Strange characters
- Make sure to save the file in **UTF-8**
- Use quotes for special characters: `"Hello, world!"`

### Plugin doesn't load after editing
- Validate your YAML online
- Check indentation (use spaces, not tabs)
- Review logs for specific error messages
- Restore original file if necessary

---

**Next**: [Permissions](https://github.com/GabichiGG-DEV/PathFinder/wiki/Permissions)