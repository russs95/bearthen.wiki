<html><head></head><body><h1></h1>
<p><strong>EarthReader Project — Internal Development Documentation</strong>
Version 0.1 | February 2026</p>
<hr>
<h2>Overview</h2>
<p>Bearthen follows a <strong>local-first, server-sync-second</strong> architecture. The app is fully functional without any internet connection or account. A Buwana account and the EarthReader backend unlock sync, backup, and multi-device features — but they are always optional enhancements, never requirements.</p>
<p>This document describes the data model, the two-phase storage strategy (JSON → PostgreSQL), and the migration path between them.</p>
<hr>
<h2>Core Principle: Local First</h2>
<p>A user should be able to:</p>
<ul>
<li>Download the app</li>
<li>Import or download EPUBs</li>
<li>Read, bookmark, and annotate</li>
<li>Track their reading history</li>
</ul>
<p>All without ever creating an account or connecting to the internet. This is both a privacy commitment and a practical design decision — reading should never be dependent on network availability or server uptime.</p>
<p>Server sync, when enabled, pushes local state to the cloud. The local database is always the source of truth. The server is a mirror.</p>
<hr>
<h2>Phase 1: JSON Library File (Current)</h2>
<h3>Why JSON First</h3>
<p>For the shell phase of Bearthen, the library is stored as a single JSON file on disk. This approach is chosen because:</p>
<ul>
<li>It requires zero dependencies — no C++ bindings, no database engine</li>
<li>It is fully accessible from QML JavaScript</li>
<li>It is human-readable and easy to debug</li>
<li>It is sufficient for libraries of thousands of books</li>
<li>The data model can be designed now to match the future database schema exactly, making migration a drop-in replacement of the storage layer only</li>
</ul>
<h3>File Location</h3>
<p>The JSON library file is stored in the app's confined writable data directory:</p>
<pre><code>/home/phablet/.local/share/bearthen.russs95/library.json
</code></pre>
<p>This path survives app updates and is private to Bearthen. It is not accessible to other apps on Ubuntu Touch.</p>
<h3>JSON Structure</h3>
<p>The library file is a JSON object with a <code>books</code> array and a <code>meta</code> object:</p>
<pre><code class="language-json">{
  "meta": {
    "version": 1,
    "last_modified": 1708560000,
    "device_id": "pixel3xl-abc123"
  },
  "books": [
    {
      "id": "gutenberg-1342",
      "title": "Pride and Prejudice",
      "author": "Austen, Jane",
      "cover_url": "https://www.gutenberg.org/cache/epub/1342/pg1342.cover.medium.jpg",
      "epub_url": "https://www.gutenberg.org/ebooks/1342.epub.images",
      "file_path": "/home/phablet/.local/share/bearthen.russs95/books/1342.epub",
      "source": "gutenberg",
      "source_id": "1342",
      "date_added": 1708560000,
      "last_read": 1708600000,
      "read_percent": 34,
      "read_position": "epubcfi(/6/4[chap01ref]!/4[body01]/10[para05]/3:10)",
      "is_finished": false,
      "tags": [],
      "notes": ""
    }
  ]
}
</code></pre>
<h3>Field Reference</h3>

Field | Type | Description
-- | -- | --
id | string | Stable unique identifier. Format: {source}-{source_id} for remote books, local-{uuid} for imported files
title | string | Book title
author | string | Author name in Last, First format for sorting
cover_url | string | Remote URL of cover image (may be empty)
epub_url | string | Remote URL of EPUB file (empty for locally imported books)
file_path | string | Absolute path to the local EPUB file
source | string | One of: gutenberg, openlibrary, local
source_id | string | The ID in the source system (e.g. Gutenberg book number)
date_added | integer | Unix timestamp when added to library
last_read | integer | Unix timestamp of last reading session (0 if never read)
read_percent | integer | 0–100, calculated from CFI position
read_position | string | EPUB CFI string for Readium — empty until first opened
is_finished | boolean | User has marked as finished
tags | array | User-defined tags (empty array by default)
notes | string | User notes about the book


<hr>
<p><em>This document should be updated as the architecture evolves. Keep it in the project wiki alongside the API documentation.</em></p></body></html>