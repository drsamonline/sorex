# Decision: Flash — no embedded player; a `.swf` opens in Ruffle's own application

**Recorded 2026-12-16 by the fleet's integration plan (P2-12). Owner: DR SOHIL MOMIN.**
**Status: decided. Re-open only with a corpus that needs it.**

## The question

The plan asked: adopt **Ruffle** for sorex, so the browser can play Flash content?

## The decision

**No embedded player.** A `.swf` link is handed to Ruffle's **desktop application**, which the
reader installs if they want it — a handler, not an engine.

## Why not embed it

| Fact | Consequence |
|---|---|
| Ruffle is written in **Rust** and ships three ways: a **desktop application** (`wgpu`), a **browser extension**, and a **web package** that is a `.wasm` module driven by JavaScript | None of those is a C library. There is no `libruffle.so` to link against |
| Its `core` is a Rust crate; the web build is `wasm-bindgen` output | Embedding means either a **WASM runtime inside a C browser** (a second virtual machine, in the process that renders pages) or an **IPC** to the desktop app — which is the handler this decision chooses, with more code |
| Ruffle is a **second rendering engine**: SWF shapes, a video decoder (`flv`), a font system, its own string type (`wstr`) | sorex's design is a small core plus protocol plugins behind `dpid`; a Flash renderer is a second renderer in the window, with its own failure modes |
| Flash reached end of life at the end of **2020** | The corpus that needs it is archival. Archival content is exactly what a separate application is for |
| sorex has **no plugin interface at all** — no NPAPI, no PPAPI | There is nowhere to put a player even if one existed as a shared object |

**Ruffle is the right tool.** It is the best answer to "I have a `.swf`"; it is not an answer to
"my C browser should render Flash".

## What this commits us to

1. **A link handler, not an embed.** When a navigation resolves to `application/x-shockwave-flash`
   (or a `.swf` path), offer to open it in the Ruffle desktop application if it is installed, and
   otherwise say what it is and where to get it. Ten lines in the download path, no new engine.
2. **No NPAPI, ever.** It is a dead API with a security history, and it would be the only reason
   to add one.
3. **If the handler is built, it is tested with a fixture `.swf`** and the test asserts that a
   missing Ruffle produces a sentence, not a blank window.

## What would change this decision

A corpus of real pages the fleet needs that carry `.swf` and cannot be served by the handler —
that is, content where Flash is *inline in the page* rather than the thing being navigated to.
That would be a different problem (an inline renderer), and it would come back here with the
corpus written down and the WASM-runtime cost measured.

## Sources read for this decision

- `drsamonline/sorex` — `DESIGN.md` (core + `dpid` + protocol plugins, one `.so` each),
  `PLAN.md`, and the absence of any plugin interface.
- [ruffle.rs/downloads](https://ruffle.rs/downloads) — desktop application, browser extension and
  self-hosted web package, 0.8.0.
- [ruffle-rs/ruffle](https://github.com/ruffle-rs/ruffle) — "an Adobe Flash Player emulator written
  in the Rust programming language… targets both the desktop and the web using WebAssembly"; crate
  layout `core`, `swf`, `desktop`, `web`, `render`, `video`, `flv`, `wstr`.
