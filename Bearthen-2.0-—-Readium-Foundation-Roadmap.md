

> **Status:** Planning  
> **Current:** v1.x — epub.js embedded in Morph.Web WebView  
> **Target:** v2.0 — Readium Web + r2-streamer-go serving EPUB over localhost HTTP  

---

## Why Upgrade? The Case for Readium

epub.js is a capable single-developer library that serves v1.x well — especially for Project Gutenberg's EPUB 2 catalogue. But it has real ceiling:

| Limitation | Impact |
|---|---|
| EPUB 3 support is partial | Audio, video, MathML, complex layouts break |
| Fixed-layout books unsupported | Illustrated books, manga, comics don't work |
| RTL / vertical text fragile | Arabic, Hebrew, Japanese readers underserved |
| No Media Overlays | Read-aloud / accessibility features impossible |
| Single developer, MIT | No guarantee of long-term maintenance |
| CSS injection unreliable | Some EPUBs fight the dark theme |

Readium is the **W3C reference implementation** of the EPUB 3 spec — backed by EDRLab, a consortium of publishers and library systems. It handles everything the spec describes because it *wrote* the spec tests.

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
│  │ Morph.Web    │     │  - exec() r2-streamer     │  │
│  │ WebView      │     │  - returns PORT to QML    │  │
│  │              │     └──────────────────────────┘  │
│  │ loads:       │                │                  │
│  │ localhost:   │                ▼                  │
│  │ PORT/...     │     ┌──────────────────────────┐  │
│  └──────────────┘     │  r2-streamer-go binary   │  │
│                       │  (bundled in click pkg)  │  │
│                       │  - unpacks EPUB zip      │  │
│                       │  - serves over HTTP      │  │
│                       │  - OPDS API              │  │
│                       └──────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

The Go binary serves EPUB content over `http://localhost:PORT`. The WebView loads Readium Web JS (also bundled) pointed at that server. No internet required. No cross-origin issues.

---

## Precedent: This Is Proven Possible

Before investing development time, it's worth noting this architecture is **already proven** on Ubuntu Touch:

- **Syncthing** — Go binary bundled in click, background server, web UI on `localhost:8384`  
- **Transmission-CLI** — C++ binary exec'd via Python subprocess from click package  
- **SOTY** — compiled binary at `/opt/click.ubuntu.com/kl.soty/current/`

Key findings from community research:
- Binaries **can** be exec'd from `DATAPATH` (`/opt/click.ubuntu.com/<appid>/current/`)  
- Localhost TCP binding is permitted under the `networking` policy group  
- PyOtherSide is the standard pattern for subprocess launch from QML  
- OpenStore manual review has approved apps using this pattern  

---

## Development Stages

### Stage 1 — PyOtherSide Integration
**Goal:** Python subprocess execution working from QML  
**Estimated effort:** 1–2 days  

Add `pyotherside` as a QML dependency. Create `qml/py/reader_launcher.py`:

```python
import pyotherside
import subprocess
import socket
import os

def find_free_port():
    with socket.socket() as s:
        s.bind(('', 0))
        return s.getsockname()[1]

def launch_streamer(epub_path, app_dir):
    port = find_free_port()
    binary = os.path.join(app_dir, 'bin', 'r2-streamer')
    proc = subprocess.Popen(
        [binary, '--port', str(port), '--epub', epub_path],
        stdout=subprocess.DEVNULL,
        stderr=subprocess.DEVNULL
    )
    pyotherside.send('streamer_ready', port, proc.pid)
```

QML side:
```qml
import io.thp.pyotherside 1.4

Python {
    id: py
    Component.onCompleted: importModule('reader_launcher', function() {})
    onReceived: {
        if (data[0] === 'streamer_ready') {
            var port = data[1]
            webView.url = "http://localhost:" + port + "/readium/"
        }
    }
}
```

**Challenges:**
- `pyotherside` must be declared in `clickable.json` dependencies
- Python 3 must be available on device (it is — Lomiri uses it)
- Process cleanup on app suspend/resume needs care

---

### Stage 2 — Cross-Compile r2-streamer-go
**Goal:** A working ARM binary of the Readium streamer  
**Estimated effort:** 0.5–1 day  

`r2-streamer-go` is the Go implementation of the Readium streamer. Cross-compilation from a Linux desktop:

```bash
# Install Go (if not already)
# Cross-compile for Ubuntu Touch (aarch64)
GOOS=linux GOARCH=arm64 go build \
  -o bin/r2-streamer-arm64 \
  github.com/readium/r2-streamer-go/...

# For older armhf devices
GOOS=linux GOARCH=arm GOARM=7 go build \
  -o bin/r2-streamer-armhf \
  github.com/readium/r2-streamer-go/...
```

Launcher selects correct binary at runtime:
```python
import platform
arch = platform.machine()  # 'aarch64' or 'armv7l'
binary_name = 'r2-streamer-arm64' if arch == 'aarch64' else 'r2-streamer-armhf'
```

**Binary size:** approximately 12–18MB. Acceptable for a click package.

**Challenges:**
- r2-streamer-go's HTTP API must be confirmed stable (check release tags)
- Binary must land in `DATAPATH` — not cache or home — for AppArmor exec to work
- OpenStore has a ~50MB package size soft limit; total click size should be monitored

---

### Stage 3 — Bundle Readium Web JS
**Goal:** Readium's JavaScript reader shell bundled locally  
**Estimated effort:** 1 day  

Readium Web (formerly R2D2BC) is a TypeScript reader that talks to the streamer over HTTP. It needs to be built and bundled:

```bash
git clone https://github.com/d-i-t-a/R2D2BC
cd R2D2BC
npm install
npm run build
# Copy dist/ → assets/readium/
```

The WebView then loads:
```
http://localhost:PORT/readium/index.html?epub=<streamer-epub-url>
```

All assets (HTML, JS, CSS) served from localhost — no file:// cross-origin issues at all.

**Challenges:**
- R2D2BC bundles can be 2–4MB — monitor total package size
- The Readium Web UI is designed for desktop; needs mobile CSS overrides
- Theme injection is cleaner than epub.js (proper CSS custom properties)

---

### Stage 4 — AppArmor & Click Policy
**Goal:** Confirmed working confined package on device  
**Estimated effort:** 0.5–1 day  

Updated `bearthen.apparmor`:
```json
{
    "policy_version": 2404.1,
    "policy_groups": [
        "networking",
        "webview",
        "audio",
        "video",
        "content_exchange",
        "content_exchange_source"
    ]
}
```

The `networking` group covers localhost TCP binding — proven by Syncthing. No additional policy group should be needed.

**Challenges:**
- AppArmor may block exec of binaries in edge cases — test on device early
- If exec fails: fallback path is to use a compiled C extension via Python `ctypes` instead
- OpenStore review will require manual approval; Syncthing precedent helps

---

### Stage 5 — Process Lifecycle Management
**Goal:** Streamer starts, stays running, cleans up correctly  
**Estimated effort:** 1–2 days  

This is the most operationally complex stage. The streamer process needs to:

- Start when the reader opens (lazy, not at app launch)
- Stay alive while reading (even if QML suspends briefly)
- Restart cleanly if it crashes
- Terminate when the app backgrounds or closes
- Not accumulate zombie processes across sessions

```python
import signal, atexit

_streamer_proc = None

def ensure_stopped():
    global _streamer_proc
    if _streamer_proc and _streamer_proc.poll() is None:
        _streamer_proc.send_signal(signal.SIGTERM)
        _streamer_proc.wait(timeout=3)
    _streamer_proc = None

atexit.register(ensure_stopped)
```

QML connects to Lomiri's `applicationSuspended` signal to stop the process when the app backgrounds.

**Challenges:**
- Ubuntu Touch's app lifecycle (suspend/resume) needs testing
- Port conflicts if a previous instance didn't clean up — handle gracefully
- Health-check polling to detect and restart crashed streamer

---

### Stage 6 — Readium Theme & Mobile UX
**Goal:** The reader looks and feels as good as v1.x  
**Estimated effort:** 2–3 days  

Readium Web uses CSS custom properties for theming — much cleaner than epub.js `!important` injection:

```css
:root {
  --RS__backgroundColor: #111111;
  --RS__textColor: #DDD8CC;
  --RS__baseFontFamily: Georgia, serif;
  --RS__baseLineHeight: 1.75;
  --RS__colCount: 1;  /* single column on phone */
}
```

Mobile UX work: swipe navigation, touch targets, auto-hide UI, font size controls — largely the same as v1.x reader.html but in the Readium Web JS shell.

---

## Migration Strategy: v1 → v2

The transition should be invisible to users:

1. **v1.x ships** — epub.js reader working, position saving, good UX for Gutenberg books
2. **v2.0 branch** — Readium development in parallel, behind a feature flag
3. **Staged rollout** — v2.0 activates Readium for EPUB 3 books; falls back to epub.js for EPUB 2 (detection via `epub.opf` version attribute)
4. **v2.1** — epub.js retired, Readium handles everything

The fallback means no regression risk during the transition.

```javascript
// Library.js — detect EPUB version
function getEpubVersion(opfXml) {
    var m = opfXml.match(/version="([^"]+)"/)
    return m ? parseFloat(m[1]) : 2.0
}
// ReaderPage.qml
var useReadium = (book.epub_version || 2.0) >= 3.0
```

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

Realistic calendar time with weekends and part-time work: **4–8 weeks**.

---

## Advantages of v2 Architecture

**Full EPUB 3 spec compliance** — every publisher EPUB works, not just Gutenberg plain text. Illustrated novels, textbooks with MathML, manga, comics, academic papers with complex layouts.

**W3C reference implementation** — when the spec says X should happen, Readium does X. No workarounds, no quirks to paper over.

**Clean theming** — CSS custom properties mean themes apply correctly without fighting EPUB stylesheets. Dark mode, sepia, high-contrast all work reliably.

**Media Overlays** — EPUB 3 read-aloud with text highlighting. Accessibility. Audiobook-style narration for public domain titles.

**Foundation backing** — EDRLab, Jellybooks, De Marque and others actively maintain Readium. Not a single developer's side project.

**Fully offline** — everything served from localhost, nothing phoning home.

---

## Risks & Mitigations

| Risk | Likelihood | Mitigation |
|---|---|---|
| AppArmor blocks exec | Low | Syncthing precedent; test early in Stage 4 |
| r2-streamer API breaks | Medium | Pin to a specific release tag |
| Package too large for OpenStore | Medium | Audit size at each stage; compress binaries |
| PyOtherSide not available on device | Low | It ships with Ubuntu Touch as a standard QML module |
| Process lifecycle complexity | High | Stage 5 is the hardest; allocate extra time |
| Readium Web mobile UX needs work | Medium | Stage 6 budget covers this; v1 UX is the target |
| OpenStore review delay | Low | Manual review takes days; Syncthing precedent helps |

---

## References

- [r2-streamer-go](https://github.com/readium/r2-streamer-go) — Go EPUB streamer  
- [R2D2BC / Readium Web](https://github.com/d-i-t-a/R2D2BC) — JS reader shell  
- [Readium Foundation](https://readium.org) — consortium and spec work  
- [PyOtherSide docs](https://thp.io/2011/pyotherside/) — QML/Python bridge  
- [Syncthing click](https://open-store.io/app/syncthing.catfriend1) — Go binary in click precedent  
- [UBports AppArmor docs](https://docs.ubports.com/en/latest/appdev/platform/apparmor.html)  
- [Clickable docs](https://clickable-ut.dev/en/dev/)  

---

*This document is part of the Bearthen wiki. Last updated during v1.x development.*