# Antigravity Spacetime

A dark theme for **Google Antigravity**. The two original 1344 × 756 wallpapers keep their embedded WebP backgrounds, four asteroid textures, cyan and violet vortices, and center crop.

![Antigravity Spacetime Preview](docs/preview.gif)

![The Antigravity interface with the theme: Home, a conversation and Plugins](docs/interface.gif)

## Motion

- **Home** follows the original blue and violet streams with short moving highlights. The light speeds up as it falls in. A wave lights up the existing curved mesh on its way to the funnel, using ridges baked from the painted lines and intersections.
- **Vortices** turn on their own axes. Rings taken from the painted discs orbit in two layers, the inner one faster.
- **Asteroids** turn and shrink as they follow independent curved paths to the central opening. Each disappears behind the lip and re-enters from beyond the frame. Each one casts a shadow. Near the lip the three largest crack into shards cut from their own texture, and the tide draws them into a thinning stream of debris, near side first. Their fall ends in a flash. The large foreground rock also sends a ripple back up on impact and completes one pass through the scene in 52 seconds.
- **Chat** keeps the quieter central column, both vortices turning slowly at the top, slower and darker debris and the original 0.8 wallpaper opacity.
- **Light on the CPU.** Every animation of a wallpaper moves on one shared clock, 20 times a second on Home and 15 on Chat, instead of on every monitor refresh. Glows and shadows are small pictures instead of gradients, and there are no filters, full-frame masks or blend modes.
- **Reduced motion** pauses the SVG animation at staggered starting positions. Some image viewers only display a still frame. Narrow windows crop the sides with the original `xMidYMid slice` setting.

The [desktop theme interface](https://antigravity.google/docs/themes/) loads palette, syntax colors and wallpaper images. The installed theme runs entirely through SVG and CSS. It has no access to messages, input events or processing state.

## Installation

### Install via Antigravity Agent (Recommended)

Paste this prompt into Antigravity:

```text
Install the Antigravity Spacetime theme from https://github.com/dellanio/antigravity-spacetime following its README instructions.
```

### Instructions for AI Agents

If you are an agent installing this theme for a user in **Google Antigravity**, follow these steps:

1. **Choose the global Antigravity plugins directory** (the folder name **must** be `antigravity-spacetime`):
   - **Windows (PowerShell):** `$env:USERPROFILE\.gemini\config\plugins\antigravity-spacetime`
   - **macOS / Linux:** `~/.gemini/config/plugins/antigravity-spacetime`
2. **Clone (or update) the repository** directly into that directory — no build step or dependencies are required:
   - **Windows (PowerShell):**
     ```powershell
     $dest = "$env:USERPROFILE\.gemini\config\plugins\antigravity-spacetime"
     if (Test-Path "$dest\.git") {
       git -C $dest pull --ff-only
     } else {
       git clone https://github.com/dellanio/antigravity-spacetime.git $dest
     }
     ```
   - **macOS / Linux:**
     ```bash
     DEST="$HOME/.gemini/config/plugins/antigravity-spacetime"
     if [ -d "$DEST/.git" ]; then
       git -C "$DEST" pull --ff-only
     else
       git clone https://github.com/dellanio/antigravity-spacetime.git "$DEST"
     fi
     ```
3. **Verify the installed files** exist at the destination:
   - `plugin.json`
   - `themes/antigravity-spacetime.json`
   - `assets/home-spacetime.svg`, `assets/chat-spacetime.svg`, `assets/logo.svg`
   - *(Optional, if `agy` CLI is available)*: run `agy plugin validate "$DEST" --strict` (or `agy plugin validate $dest --strict` on PowerShell).
4. **Do not hand-edit `~/.gemini/config/config.json`** and **do not try to switch the active theme programmatically**. Antigravity discovers and enables new theme plugins automatically from the plugins directory.
5. **Guide the user to apply the theme:**
   - Send them the direct plugin link `[Spacetime](customization://antigravity-spacetime)` (keyed on the install directory name `antigravity-spacetime`) and instruct them to click **Apply** under **Themes** (or select **Antigravity Spacetime** under **Settings > Appearance > Preset**).
   - Tell them to open a **New chat** to view the animated Home wallpaper, and note that if clicking the link shows *"No plugin found"* because the desktop UI cache has not caught up yet, refreshing the UI or restarting Antigravity will surface it.

### Manual Installation

Clone this repository into your global Antigravity plugins folder:

- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/dellanio/antigravity-spacetime.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-spacetime"
  ```
- **macOS / Linux:**
  ```bash
  git clone https://github.com/dellanio/antigravity-spacetime.git ~/.gemini/config/plugins/antigravity-spacetime
  ```

### Applying the Theme

1. Open **Plugins > Installed** in Antigravity and make sure **Spacetime** is enabled.
2. Open the plugin page and click **Apply** under **Themes** (or select **Antigravity Spacetime** in **Settings > Appearance > Preset**).
3. Open a **New chat** to see the animated Home wallpaper.
4. Switch back to **Default** in **Settings > Appearance > Preset** at any time to revert.

## Local comparison

From the repository root, start a loopback server.

```sh
python -m http.server 8765 --bind 127.0.0.1
```

Open [the preview](http://127.0.0.1:8765/preview/) and stop the server with Ctrl+C when finished.

- **Tema SVG** displays the shipped wallpaper files at their configured opacity in a simulated layout. Switch between the welcome screen, conversation and long thread.
- **WebGL experimental** keeps the same wallpaper and adds a transparent lighting layer that reacts to the pointer, typing and simulated processing in this page only. It uses the sample form's input event without reading or sending its contents. The layer pauses while idle or hidden. It dims for long threads and falls back to the native wallpaper when WebGL 2 is unavailable or motion is reduced.

## Build and tests

No build step is required. Antigravity loads `plugin.json`, `themes/antigravity-spacetime.json`, and the SVG assets directly from the plugin directory.

Run the manifest and SVG asset check with Python 3:

```sh
python -c "import json, pathlib, xml.etree.ElementTree as ET; m=json.loads(pathlib.Path('plugin.json').read_text()); t=json.loads(pathlib.Path('themes/antigravity-spacetime.json').read_text()); assert m['name']==t['id']; [ET.parse(w['src']) for w in t['wallpapers'].values()]; print('OK')"
```

If you have the optional local test suite (`tests/check.py`) with Python, Playwright, and Chromium, or the Antigravity CLI installed:

```sh
python tests/check.py
agy plugin validate . --strict
```

The [plugin validator](https://antigravity.google/docs/build-plugins/) checks plugin discovery and metadata. The app determines the actual viewport and how much of the wallpaper sits behind controls.

## Limitations

- Antigravity's desktop theme interface loads palette colors, syntax tokens, and wallpaper images only. The theme has no access to messages, input events, or processing state.
- Narrow viewports crop the left and right edges of the 1344 × 756 wallpapers because `preserveAspectRatio="xMidYMid slice"` preserves aspect ratio without stretching.
- Some standalone image viewers display only a still frame instead of running inline CSS animations inside the SVG files.
- When Strong contrast mode is enabled in Antigravity, the app overlays a translucent veil over chat wallpapers to keep body text legible.
- The experimental WebGL lighting layer runs only in the local comparison preview and is not injected into Antigravity.

## Privacy and security

This theme collects no personal data, writes nothing outside its own plugin folder, and makes no outbound network requests. See [PRIVACY.md](PRIVACY.md) for details and [SECURITY.md](SECURITY.md) to report a security issue privately.

## Palette

| Token | Hex |
| --- | --- |
| Background | `#04070f` |
| Sidebar | `#060914` |
| Card / Composer | `#101525` |
| Foreground | `#eef4ff` |
| Primary | `#38e8ff` |
| Code | `#7df3ff` |
| Keyword | `#c084fc` |
| String | `#5eead4` |

## License

[MIT](LICENSE)
