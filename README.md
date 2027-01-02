# Screen Snap

Capture and annotate screenshots in Chrome. Pick a capture mode, mark up the result, then copy it or save it as PNG, JPEG, WebP, or PDF. Runs locally with no telemetry.

## Features

- **Five capture modes:** Normal Viewport (`Alt+Shift+S`), Select Area (`Alt+Shift+R`), Full Page (`Alt+Shift+F`), Include DevTools (`Alt+Shift+W`), and Delayed Capture (`3s`, `5s`, `10s`).
- **Delayed capture:** on-page countdown badge with a progress ring. Click it or press `Esc` to cancel. The last delay is remembered.
- **Select area:** dimmed frozen preview. Drag a region to crop.
- **Full page:** scrolls and stitches slices, hides sticky headers after the first slice, and restores scroll position.
- **Include DevTools:** captures the full Chrome window with the DevTools panel.
- **Annotation tools:** Select (`V`), Eraser (`E`), Rectangle (`R`), Ellipse (`O`), Line (`L`), Arrow (`A`), Step marker (`N`), Highlighter (`H`), Blur / Redact (`B`, pixelate or Gaussian blur), Text (`T`), Sticker (`S`). Select mode supports move, resize, nudge, color and stroke changes, and delete. `Shift` constrains squares, circles, and 45° angles.
- **Color and stroke:** seven preset colors plus a custom picker, and four stroke and font weights.
- **Beautify:** solid or gradient background, padding, rounded corners, drop shadow, and six presets.
- **Zoom and pan:** `Ctrl` + wheel, Fit (`Ctrl+0`), 1:1 (`Ctrl+1`), and `Space` + drag.
- **Export:** Copy to Clipboard (`Ctrl+C` or `Enter`, closes the tab) or Save (`Ctrl+S`) as PNG, JPEG, WebP, or PDF with a quality slider and filename templates.
- **URL and timestamp header:** optional top banner with the source page URL and capture time.
- **Undo and redo:** `Ctrl+Z`, `Ctrl+Y`, `Ctrl+Shift+Z`.
- **Local only:** no external servers, telemetry, or tracking.

## Installation

1. Clone or download this repository:

   ```bash
   git clone https://github.com/rifkykurniawan/my-screenshot-app.git
   ```

2. Open `chrome://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked** and select the project root (the folder with `manifest.json`).
5. Pin the extension from the toolbar puzzle menu for quick access.

Works in Chrome, Edge, Brave, and other Chromium browsers on Windows, macOS, and Linux.

## Usage

1. Click the Screen Snap icon and choose a capture mode, or use a shortcut.
2. Annotate the screenshot. Use **Export settings** for format, filename, and Beautify.
3. Click **Copy to Clipboard** or **Save**.

For **Include DevTools**, pick your Chrome window from the screen picker and click **Share**.

## Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Alt + Shift + S` | Normal viewport capture |
| `Alt + Shift + R` | Select area |
| `Alt + Shift + F` | Full page |
| `Alt + Shift + W` | Window with DevTools |
| `V` | Select tool |
| `E` | Eraser |
| `R` | Rectangle |
| `O` | Ellipse |
| `L` | Line |
| `A` | Arrow |
| `N` | Step marker |
| `H` | Highlighter |
| `B` | Blur / Redact |
| `T` | Text |
| `S` | Sticker |
| `Delete` / `Backspace` | Delete selected annotation |
| `Arrow keys` (`Shift` for 10px) | Nudge selected annotation |
| `Enter` | Copy and close the tab |
| `Ctrl + S` | Save |
| `Ctrl + C` | Copy to clipboard |
| `Ctrl + Z` / `Ctrl + Y` / `Ctrl + Shift + Z` | Undo / redo |
| `Ctrl + Wheel` / `Ctrl + =` / `Ctrl + -` | Zoom |
| `Ctrl + 0` / `Ctrl + 1` | Fit / 1:1 |
| `Space + drag` | Pan |
| `Escape` | Cancel drawing, deselect, dismiss text, or close Export settings |

On macOS, use `Cmd` instead of `Ctrl` and `Option` instead of `Alt`.

Capture shortcuts can be customized at `chrome://extensions/shortcuts`.

## Filename Templates

Open **Export settings** and edit **Filename template**. Available tokens: `{domain}`, `{title}`, `{date}`, `{time}`, `{datetime}`, `{timestamp}`, `{width}`, `{height}`, `{ext}`, and `{format}`.

The default is `screen-snap_{date}_{time}`. The extension is appended automatically. Unknown tokens stay as typed so typos are visible in the preview. Invalid filename characters are replaced with `-`, and names are capped at 120 characters.

## Permissions

| Permission | Reason |
| :--- | :--- |
| `activeTab`, `scripting` | Capture and annotate the current tab |
| `storage`, `unlimitedStorage` | Store settings and editor state locally |
| `windows` | Capture the full window with DevTools |
| `downloads` | Save the exported image |

## Project Structure

```text
my-screenshot-app/
├── manifest.json       # Manifest V3 config
├── background.js       # Capture and tab orchestration
├── popup/              # Toolbar menu
├── content/            # Area select, delayed countdown, full-page stitch
├── capture/            # Window capture helper
├── editor/             # Annotation editor
├── styles/             # Shared tokens, base styles, components
├── fonts/              # Self-hosted Plus Jakarta Sans
├── icons/              # Extension icons
└── Plan/               # Roadmap, progress tracker, design direction
```

## License

MIT.
