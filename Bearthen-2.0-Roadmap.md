# Version 2.0 — Readium Foundation Roadmap

> **Status:** Planning  
> **Current:** v1.x — epub.js embedded in Morph.Web WebView  
> **Target:** v2.0 — Readium Web + r2-streamer-go serving EPUB over localhost HTTP  

---

## Why Upgrade? The Case for Readium

epub.js is a capable library that serves v1.x well — especially for Project Gutenberg's EPUB 2 catalogue. But it has a real ceiling:

| Limitation | Impact |
|---|---|
| EPUB 3 support is partial | Audio, video, MathML, complex layouts break |
| Fixed-layout books unsupported | Illustrated books, manga, comics don't work |
| RTL / vertical text fragile | Arabic, Hebrew, Japanese readers underserved |
| No Media Overlays | Read-aloud / accessibility features impossible |
| CSS injection unreliable | Some EPUBs fight the dark theme via `!important` wars |
| Single developer, MIT | No guarantee of long-term maintenance |

Readium is the **W3C reference implementation** of the EPUB 3 spec — backed by EDRLab, a consortium of publishers and library systems. It handles everything the spec describes because it helped *write* the spec tests.

---

## Precedent: This Architecture Is Proven on Ubuntu Touch

This is not speculative. The exact pattern — compiled binary serving content over localhost, consumed by a WebView — has already shipped in the Ubuntu Touch store:

- **Syncthing** — Go binary bundled in click, background HTTP server, WebView on `localhost:8384`
- **Transmission-CLI** — C++ binary exec'd via Python subprocess from a click package
- **Beru / Sturmreader** — the most direct precedent: a C++ QHttpServer plugin unzips EPUBs and serves them over `localhost:5000`, with a WebView loading the JS reader shell (Monocle). Shipped in the Ubuntu Touch store. **This is exactly our v2 architecture, just with Go and Readium instead of C++ and Monocle.**

Sturmreader, which is currently the only other working EPUB reader on Ubuntu Touch, proved the localhost-server approach works within click confinement. Our v2 is its natural successor: same architecture, more modern components, better spec compliance.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                  Bearthen QML App                   │
│                                                     │
│  ┌──────────────┐     ┌──────────────────────────┐  │
│  │ ReaderPage   │     │  PyOtherSide bridge       │  │
│  │ .qml         │────▶│  reader_launcher.py       │  │
│  │              │     │  - finds free port        │  │
│  │ Morph.Web    │     │  - exec() r2-streamer-go  │  │
│  │ WebView      │     │  - health-checks port     │  │
│  │              │     │  - returns PORT to QML    │  │
│  │ loads:       │     └──────────────────────────┘  │
│  │ localhost:   │                │                  │
│  │ PORT/readium │                ▼                  │
│  └──────────────┘     ┌──────────────────────────┐  │
│                       │  r2-streamer-go binary   │  │
│                       │  (bundled in click pkg)  │  │
│                       │  - unpacks EPUB zip      │  │
│                       │  - streams resources     │  │
│                       │  - no cross-origin issue │  │
│                       └──────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

The Go binary serves EPUB content over `http://localhost:PORT`. The WebView loads the Readium Web JS shell (also bundled locally) pointed at that server. No internet required. No cross-origin issues — everything is `localhost`.

### Why Go Over C++

Sturmreader's C++ QHttpServer approach works but comes with significant friction: it must be compiled per-architecture, the `.so` plugin must match the Qt version on device, and the EPUB parsing (QuaZip + custom OPF parser) is hundreds of lines of C++ to maintain. By contrast:

- `r2-streamer-go` cross-compiles to a static ARM binary with one command
- No shared library dependencies — the binary runs on any Ubuntu Touch device
- The streamer is actively maintained by the Readium Foundation
- Binary is ~15MB; a comparable C++ solution would be similar size with far more build complexity

---

## Why Not Fork Sturmreader?

A reasonable question. Sturmreader works, it's open source (GPL-3), and it already has the localhost-server architecture. But there are strong reasons to stay on our own path:

**Monocle is a dead end.** The JS renderer Sturmreader uses (Monocle) had its last meaningful commit around 2014. It supports EPUB 2 only, has no active maintenance, and can't be updated without rewriting the C++ API bridge that talks to it. Sturmreader is permanently stuck on 2014-era rendering.

**The C++ coupling is tight.** The QHttpServer plugin and the epubreader plugin are intertwined with Monocle's specific URL expectations. Swapping Monocle for Readium would require rewriting the server layer too — at which point you've essentially built a new app.

**GPL-3 licensing.** Incorporating Sturmreader code would require Bearthen to be GPL-3. That's not necessarily a problem, but it's a constraint worth noting before forking.

**We already have the better v1.** Bearthen's v1 epub.js implementation already provides a better UX than Sturmreader for Gutenberg books: dark theme, swipe navigation, auto-hide controls, progress saving. We're building v2 on top of a stronger v1 foundation.

What we *should* borrow is their **`runJavaScript` settings control pattern** (documented in the v1 roadmap) and their **content hub integration** for user EPUB uploads. Both of these can be cleanly adopted without taking on their codebase.

---

## Development Stages

### Stage 1 — PyOtherSide Integration
**Goal:** Python subprocess launch working from QML  
**Estimated effort:** 1–2 days

Add `pyotherside` as a QML dependency. Create `qml/py/reader_launcher.py`:

```python
import pyotherside, subprocess, socket, os, time

_proc = None

def find_free_port():
    with socket.socket() as s:
        s.bind(('', 0))
        return s.getsockname()[1]

def launch_streamer(epub_path, app_dir):
    global _proc
    ensure_stopped()
    port = find_free_port()
    arch = __import__('platform').machine()
    binary = os.path.join(app_dir, 'bin',
        'r2-streamer-arm64' if arch == 'aarch64' else 'r2-streamer-armhf')
    _proc = subprocess.Popen(
        [binary, '--port', str(port), '--epub', epub_path],
        stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
    # Poll until ready (max 5s)
    for _ in range(50):
        try:
            __import__('urllib.request').urlopen(
                f'http://127.0.0.1:{port}/ping', timeout=0.1)
            break
        except: time.sleep(0.1)
    pyotherside.send('streamer_ready', port)

def ensure_stopped():
    global _proc
    if _proc and _proc.poll() is None:
        _proc.terminate()
        try: _proc.wait(timeout=3)
        except: _proc.kill()
    _proc = None
```

QML side:
```qml
import io.thp.pyotherside 1.4

Python {
    id: py
    Component.onCompleted: importModule('reader_launcher', function() {})
    onReceived: {
        if (data[0] === 'streamer_ready')
            webView.url = "http://localhost:" + data[1] + "/readium/"
    }
}
```

**Challenges:** pyotherside must be in clickable.json dependencies; process cleanup on app suspend needs QML lifecycle hooks.

---

### Stage 2 — Cross-Compile r2-streamer-go
**Goal:** Working ARM binaries of the Readium streamer  
**Estimated effort:** 0.5–1 day

```bash
# aarch64 (Nexus 5, most modern UT devices)
GOOS=linux GOARCH=arm64 go build \
  -o bin/r2-streamer-arm64 \
  github.com/readium/r2-streamer-go/...

# armhf (older devices)
GOOS=linux GOARCH=arm GOARM=7 go build \
  -o bin/r2-streamer-armhf \
  github.com/readium/r2-streamer-go/...
```

The launcher selects the correct binary at runtime based on `platform.machine()`. Binary size is approximately 12–18MB per architecture. Both can ship in one click package.

**Challenges:** Pin to a specific r2-streamer-go release tag — the API must match what the Readium Web JS shell expects; confirm the `/ping` health-check endpoint exists in the chosen version.

---

### Stage 3 — Bundle Readium Web JS
**Goal:** Readium's JS reader shell bundled locally alongside the Go binary  
**Estimated effort:** 1 day

```bash
git clone https://github.com/d-i-t-a/R2D2BC
cd R2D2BC && npm install && npm run build
cp -r dist/ ../assets/readium/
```

The WebView loads `http://localhost:PORT/readium/index.html?epub=<streamer-epub-url>`. All assets served over localhost — no cross-origin issue, no file:// restrictions, no CDN dependencies.

Readium Web uses CSS custom properties for theming — a clean alternative to epub.js's `!important` injection approach:

```css
:root {
  --RS__backgroundColor: #111111;
  --RS__textColor: #DDD8CC;
  --RS__baseFontFamily: Georgia, serif;
  --RS__colCount: 1;
}
```

**Challenges:** R2D2BC bundles can be 2–4MB; total package size needs monitoring against OpenStore's ~50MB soft limit.

---

### Stage 4 — AppArmor & Click Policy
**Goal:** Confirmed working confined package on device  
**Estimated effort:** 0.5–1 day

No new policy groups are required beyond what v1.x already uses. The `networking` group (already in `bearthen.apparmor`) covers localhost TCP binding — this is directly proven by Syncthing and Sturmreader. The `webview` group (also already present) covers the WebView rendering subprocess.

The key difference from Sturmreader's approach: they needed a compiled `.so` plugin with AppArmor exec permission for the C++ server. Our Go binary exec'd via PyOtherSide follows the same path Syncthing uses — simpler from a policy standpoint.

**Challenges:** If AppArmor blocks exec of the Go binary, the fallback is to run it as a Python `ctypes` FFI call instead of a subprocess; test on device early in this stage.

---

### Stage 5 — Process Lifecycle Management
**Goal:** Streamer starts, stays running, and cleans up correctly  
**Estimated effort:** 1–2 days

This is the most operationally complex stage. Key requirements:

- Start lazily on first book open (not at app launch)
- Restart if the process crashes mid-read
- Terminate cleanly when app backgrounds or closes
- Handle port conflicts from previous crashed instances

```python
import atexit, signal

atexit.register(ensure_stopped)

def check_health(port):
    try:
        __import__('urllib.request').urlopen(
            f'http://127.0.0.1:{port}/ping', timeout=1)
        return True
    except: return False
```

QML connects to Lomiri's app lifecycle signals (`applicationSuspended`, `applicationActivated`) to suspend and restart the streamer as needed.

**Challenges:** Ubuntu Touch suspends background apps aggressively; the streamer will be killed on suspend and must restart transparently on resume. Sturmreader has this same problem with their C++ server — their solution is to restart on every book open, which is acceptable given Go startup time (~200ms).

---

### Stage 6 — Readium Theme & Mobile UX
**Goal:** Reader looks and feels as polished as v1.x  
**Estimated effort:** 2–3 days

The QML settings panel built in v1.x (font size, family, theme — see v1 roadmap) carries forward unchanged. The only difference is the JS calls: instead of `runJavaScript("rendition.themes.override(...)")`, we call Readium's CSS custom property API.

The swipe navigation, auto-hide controls, and progress reporting patterns from v1.x reader.html also carry forward — Readium Web exposes equivalent JS events.

---

## Migration Strategy: v1 → v2

The transition should be invisible to users and carry zero regression risk:

1. **v1.x ships** — epub.js reader working, settings panel, font selection, content hub upload
2. **v2.0 branch** — Readium development in parallel behind a `useReadium` flag
3. **Staged rollout** — v2.0 activates Readium for EPUB 3 books; falls back to epub.js for EPUB 2

```javascript
// Library.js — detect EPUB version from OPF
function getEpubVersion(opfXml) {
    var m = opfXml.match(/version="([^"]+)"/)
    return m ? parseFloat(m[1]) : 2.0
}
```

```qml
// ReaderPage.qml
var useReadium = (book.epub_version || 2.0) >= 3.0
if (useReadium) py.call('reader_launcher.launch_streamer', [...])
else webView.url = epubJsUrl
```

4. **v2.1** — epub.js retired, Readium handles everything, Go binary ships for both architectures

---

## Effort Summary

| Stage | Description | Effort |
|---|---|---|
| 1 | PyOtherSide integration | 1–2 days |
| 2 | Cross-compile r2-streamer-go | 0.5–1 day |
| 3 | Bundle Readium Web JS | 1 day |
| 4 | AppArmor & click policy | 0.5–1 day |
| 5 | Process lifecycle management | 1–2 days |
| 6 | Readium theme & mobile UX | 2–3 days |
| — | Testing & OpenStore submission | 1–3 days |
| **Total** | | **~8–13 days** |

Realistic calendar time with part-time work: **4–8 weeks** after v1.x is stable.

---

## Risks & Mitigations

| Risk | Likelihood | Mitigation |
|---|---|---|
| AppArmor blocks Go binary exec | Low | Syncthing + Sturmreader precedent; ctypes fallback |
| r2-streamer API breaks between versions | Medium | Pin to a specific release tag; vendor the dependency |
| Package size exceeds OpenStore soft limit | Medium | Audit at each stage; consider shipping one arch per click |
| Process lifecycle on UT suspend/resume | High | Stage 5 priority; Sturmreader's "restart per book-open" pattern is acceptable fallback |
| Readium Web mobile UX needs significant work | Medium | Stage 6 budget; v1.x UX is the reference target |
| OpenStore manual review delay | Low | Syncthing and Sturmreader precedent helps the case considerably |

---

## References

- [r2-streamer-go](https://github.com/readium/r2-streamer-go) — Go EPUB streamer by Readium Foundation
- [R2D2BC / Readium Web](https://github.com/d-i-t-a/R2D2BC) — JS reader shell
- [Sturmreader source](https://gitlab.com/TronFortyTwo/sturmreader) — direct architectural precedent on Ubuntu Touch
- [Beru devlog](https://rschroll.github.io/beru/) — original localhost-server pattern, 2013
- [PyOtherSide docs](https://thp.io/2011/pyotherside/) — QML/Python bridge
- [Syncthing click](https://open-store.io/app/syncthing.catfriend1) — Go binary in click package, live in store
- [UBports AppArmor docs](https://docs.ubports.com/en/latest/appdev/platform/apparmor.html)

---

*Bearthen wiki — v2 roadmap. See also: [v1 roadmap](bearthen-v1-roadmap.md)*