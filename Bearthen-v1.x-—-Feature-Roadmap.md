

> **Status:** Active development  
> **Stack:** QML + epub.js + Morph.Web WebView  
> **Goal:** A polished, featureful EPUB reader using the current stack before v2 begins

---

## What v1.x Already Has

- Gutenberg book discovery and download
- Local library with cover art, progress tracking, SQLite persistence
- epub.js reader with dark theme, swipe navigation, auto-hide UI
- Progress saving via `document.title` → QML `onTitleChanged` bridge
- Font size control in the reader bottom bar

---

## v1 Feature 1 — Reader Settings Panel

**Inspired by:** Sturmreader's settings toolbar  
**How Sturmreader does it:** QML calls `webView.runJavaScript(...)` to manipulate the Monocle renderer's API directly from native code  
**How we do it:** Same pattern, epub.js API instead of Monocle

The key insight from studying Sturmreader is that `runJavaScript` is the bridge between the native QML settings UI and the JS renderer — no need for any additional communication channel. We already use `onTitleChanged` for data flowing *out* of the WebView; `runJavaScript` handles data flowing *in*.

### What the Settings Panel Controls

| Setting | epub.js call | Notes |
|---|---|---|
| Font size | `rendition.themes.override('font-size', N + '%')` | Already wired in bottom bar; move to panel |
| Font family | `rendition.themes.override('font-family', '...')` | 3 bundled options (see Feature 2) |
| Line spacing | `rendition.themes.override('line-height', N)` | 1.4 / 1.7 / 2.0 |
| Margins | `rendition.themes.override('padding', '...')` | Narrow / Normal / Wide |
| Theme | `rendition.themes.select('bearthen-dark/sepia/light')` | Requires pre-registered themes |

### Implementation

**reader.html** — expose a global `readerSettings` object that QML can call into:

```javascript
// In reader.html — global API for QML to call via runJavaScript
window.readerSettings = {
  setFontSize:   function(pct) { rendition.themes.override('font-size',   pct + '%') },
  setFontFamily: function(f)   { rendition.themes.override('font-family', f) },
  setLineHeight: function(n)   { rendition.themes.override('line-height', n) },
  setMargins:    function(px)  { rendition.themes.override('padding',     '0 ' + px + 'px') },
  setTheme:      function(t)   { rendition.themes.select(t) }
};
```

**ReaderPage.qml** — a slide-up settings sheet triggered by a gear icon:

```qml
Rectangle {
    id: settingsPanel
    anchors { left: parent.left; right: parent.right; bottom: parent.bottom }
    height: units.gu(28)
    color: "#0D0D0D"
    transform: Translate { y: settingsPanel.visible ? 0 : settingsPanel.height }
    Behavior on transform.y { NumberAnimation { duration: 250 } }

    // Font size row, font family row, theme row...
    // Each control calls:
    onFontSizeChanged: webView.runJavaScript("readerSettings.setFontSize(" + val + ")")
    onFontFamilyChanged: webView.runJavaScript("readerSettings.setFontFamily('" + val + "')")
}
```

**Persistence** — settings saved to a `reader_prefs` table in SQLite (or as simple QSettings keys). Loaded and applied on every book open via the `?fontsize=N&fontfamily=Georgia&theme=dark` URL params we already support.

---

## v1 Feature 2 — Font Selection

**Inspired by:** Sturmreader's fontlister C++ plugin (system font enumeration)  
**Our approach:** Curated bundle of 3 reading-optimised fonts — no C++ required, no system font enumeration needed, consistent experience across all devices

### The Three Fonts

| Name | Style | Best for |
|---|---|---|
| **Georgia** | Serif (system) | Default — already works, no download needed |
| **Literata** | Serif, reading-optimised | Google's Kindle-competitor font; excellent on small screens |
| **Source Sans 3** | Humanist sans-serif | Non-fiction, technical, clean prose |

Both Literata and Source Sans 3 are open-source (SIL OFL) and can be bundled in the click package. Combined WOFF2 size: approximately 400KB for the weight subset we need (Regular + Italic only).

### Implementation

**Bundle fonts** in `assets/fonts/`:
```
assets/fonts/
  Literata-Regular.woff2
  Literata-Italic.woff2
  SourceSans3-Regular.woff2
  SourceSans3-Italic.woff2
```

**reader.html** — declare `@font-face` rules pointing at local file paths (resolved the same way as reader.html itself):

```javascript
// In openBook(), before theme registration:
var appRoot = /* same regex we already use for reader.html path */
var fontBase = appRoot + 'assets/fonts/'

var style = document.createElement('style')
style.textContent = `
  @font-face {
    font-family: 'Literata';
    src: url('${fontBase}Literata-Regular.woff2') format('woff2');
    font-weight: normal; font-style: normal;
  }
  @font-face {
    font-family: 'Literata';
    src: url('${fontBase}Literata-Italic.woff2') format('woff2');
    font-weight: normal; font-style: italic;
  }
  /* ... Source Sans similarly ... */
`
document.head.appendChild(style)
```

**Settings panel** shows three buttons — Georgia / Literata / Source Sans — each calling `readerSettings.setFontFamily(...)`. The selection is persisted in SQLite and restored on next open.

### Why Not System Fonts (Sturmreader's Approach)

Sturmreader's C++ fontlister exposes all fonts installed on the device. This sounds better but in practice causes problems: fonts vary wildly between devices and Ubuntu Touch versions, many system fonts don't have italic variants, and presenting 50+ fonts to the user is overwhelming. Three carefully chosen options optimised for long-form reading is a better UX decision than a full system font picker.

---

## v1 Feature 3 — User EPUB Upload (Content Hub)

**How Sturmreader does it:** Ubuntu Touch Content Hub integration — the system's standard mechanism for apps to receive files from other apps (file manager, email, browser downloads)  
**Our implementation:** The same — Content Hub is the correct, confinement-compatible approach

On Ubuntu Touch, apps run in confinement and cannot access arbitrary filesystem paths. The Content Hub is the sanctioned way to import files: the user opens a `.epub` from the file manager (or receives one in a browser download), selects "Open with Bearthen", and Ubuntu Touch hands us the file via a temporary Content Hub transfer.

### Implementation

**`contenthub.json`** (already referenced in manifest, just needs content):

```json
{
    "destination": [
        {
            "content-type": "documents"
        }
    ],
    "source": []
}
```

**`bearthen.apparmor`** — already has `content_exchange` and `content_exchange_source` policy groups.

**`Main.qml`** — handle incoming Content Hub transfer:

```qml
import Ubuntu.Content 1.3

ContentHub {
    id: contentHub
    onImportRequested: {
        var filePath = transfer.items[0].url.toString().replace("file://", "")
        console.log("Content Hub: received", filePath)
        importEpubFile(filePath)
    }
}

function importEpubFile(sourcePath) {
    // Copy from temp Content Hub location to our persistent storage
    var destPath = StandardPaths.writableLocation(StandardPaths.AppDataLocation)
                   + "/book_" + Date.now() + ".epub"
    if (FileUtils.copyFile(sourcePath, destPath)) {
        var book = Library.importLocalEpub(destPath)
        if (book) {
            pageStack.push(libBookDetailComponent, { book: book })
        }
    }
}
```

**`Library.js`** — new `importLocalEpub(path)` function that:
1. Reads the EPUB's `META-INF/container.xml` to find the OPF file
2. Parses title, author, cover from the OPF (epub.js can do this in-browser, or we do it in JS with DOMParser)
3. Inserts a new row into the `books` table with `source: 'local'`, `file_path: destPath`
4. Returns the new book object

### Reading the EPUB Metadata (No C++ Required)

Sturmreader needed C++ QuaZip to read the EPUB zip. We don't — epub.js itself can open an EPUB and extract its metadata. We can run it headlessly in a hidden WebView or use a small standalone JS ZIP reader (JSZip, which we already bundle):

```javascript
// In a metadata-extraction helper — runs once on import
JSZip.loadAsync(epubFileBlob).then(function(zip) {
    return zip.file('META-INF/container.xml').async('string')
}).then(function(containerXml) {
    var opfPath = containerXml.match(/full-path="([^"]+)"/)[1]
    return zip.file(opfPath).async('string')
}).then(function(opfXml) {
    var title  = opfXml.match(/<dc:title[^>]*>([^<]+)/)[1]
    var author = opfXml.match(/<dc:creator[^>]*>([^<]+)/)[1]
    // Extract cover image similarly...
    sendMetadataToLibrary(title, author, coverBase64)
})
```

### Discovery: Upload from Within the App

Beyond Content Hub (receiving files *from* other apps), we can also add a "Browse & Import" button directly in Bearthen that opens the Ubuntu Touch file picker:

```qml
import Ubuntu.Content 1.3

Button {
    text: "Import EPUB from Files"
    onClicked: {
        var picker = contentPickerComponent.createObject(root)
        picker.open()
    }
}

Component {
    id: contentPickerComponent
    ContentPeerPicker {
        contentType: ContentType.Documents
        handler: ContentHandler.Source
        onPeerSelected: {
            peer.request(contentStore)
        }
    }
}
```

This is cleaner UX than forcing the user to know they need to "open with" from the file manager.

---

## Priority Order & Effort

| Feature | Effort | Value | Do First? |
|---|---|---|---|
| Settings panel (font size, line height, margins) | 1–2 days | High — immediately improves readability | ✅ Yes |
| Theme switching (dark / sepia / light) in settings | 0.5 days | Medium — dark is already good | After panel |
| Font bundling (Literata + Source Sans) | 1 day | Medium-high — Literata especially good on phone | ✅ Yes |
| Font selection in settings panel | 0.5 days | High once fonts are bundled | With fonts |
| Content Hub receive (open EPUB from file manager) | 1 day | High — needed for non-Gutenberg books | ✅ Yes |
| In-app EPUB file picker | 0.5 days | Medium — nice to have | After Content Hub |
| EPUB metadata extraction on import | 1–2 days | High — clean library entries for user EPUBs | With file picker |
| Settings persistence in SQLite | 0.5 days | High — preferences should survive app restart | With settings panel |
| **Total** | **~7–9 days** | | |

### Suggested Sprint Order

**Sprint 1 (2–3 days):** Settings panel UI + persistence + epub.js API wiring. This has the highest immediate impact — the reader becomes genuinely configurable.

**Sprint 2 (2 days):** Font bundling + font selection in the panel. Literata at 135% is likely the nicest reading experience we can deliver in v1.

**Sprint 3 (2–3 days):** Content Hub integration + metadata extraction. Opens Bearthen to books beyond Gutenberg — the most significant feature addition for users who have their own EPUB collections.

---

## Notes on Sturmreader Compatibility

We don't want to read Sturmreader's library database — users shouldn't need to migrate manually. But it's worth knowing that Sturmreader stores books in `~/.local/share/sturmreader.emanuelesorce/`. If we detect that path exists on first launch, we could offer a one-time "Import from Sturmreader" option that copies their EPUBs into Bearthen's library. Low priority, but a nice touch for existing Sturmreader users switching to Bearthen.

---

*Bearthen wiki — v1 roadmap. See also: [v2 Readium roadmap](bearthen-v2-readium-roadmap.md)*