# A native Rust client (GPUI) over the existing backends

Status: plan agreed, no code yet. Goal is a **Rust-native desktop client** — no
WASM, no JS engine — that reuses the existing `sable-core` backends unchanged
wherever possible, and reaches for crates rather than hand-rolled code.

Decisions locked for implementation (details in the sections cited):

- Fork maintained out-of-tree, no upstream contributions; "Sable" branding may
  stay; machine identities (identifier/data dir/keyring/URL schemes) stay
  **shared with the official client** for now — change only if behaviour
  diverges (§6a). Fork repo: `github.com/adammw/sable-gpui`.
- **Windows is the first test target** (§7); macOS/Linux later.
- New workspace member `crates/sable-gpui`, in-process `Core`, no JSON
  round-trip for the happy path (§2).
- Event pump and tray are owned by the GPUI `App`, not a window — the client
  is a background app; tray via `tray-icon` (§5.1, §5.1a).
- Media uses gpui's `img()` with `Image::from_bytes` fed from
  `Core::fetch_media`; no custom protocol; animation pausing is free (§5.2).
- `gpui-webview` only as an off-by-default escape hatch, and only after the
  `wry` version-patch conflict is resolved (§4).

## First task (milestone 1, in order)

1. **Verify the toolchain builds GPUI before designing anything**: add
   `gpui`/`gpui_platform` `=0.3.0` to a scratch or real `crates/sable-gpui`
   crate and `cargo check` it on Windows with the pinned toolchain
   (1.100.1, `rust-toolchain.toml`). GPUI has no MSRV guarantee; a failure
   here changes the plan (toolchain bump vs different crate versions).
2. Add `crates/sable-gpui` to the workspace, respecting `default-members`
   (gotcha 12) and the strict lints (gotcha 8 — no `unwrap`, no indexing).
3. Wire `Core::new` + the `EVENT_BATCH_LIMIT` event pump into an `App`-owned
   entity (§5.1); open a window; sign-in via `Core::call("session.*")`.
4. Room list from `RoomListItemView`, read-only timeline from the view/diff
   stream; close-to-tray via `tray-icon` (§5.1a).

---

## 1. How the current separation actually works

There are four frontends and four carriers over one core. The core is the seam;
every shell is thin.

```mermaid
graph LR
  UI[SvelteKit UI<br/>src/]
  T["Tauri invoke + Channel<br/>src-tauri"]
  E["napi SableCore<br/>crates/sable-node"]
  W["wasm-bindgen<br/>crates/sable-wasm"]
  S["WebSocket /_sable/ws<br/>crates/sable-server"]
  C["sable-core::Core<br/>call(method, params_json)"]
  UI --> T & E & W & S
  T & E & W & S --> C
```

### 1.1 The contract is two verbs plus a byte side-channel

Everything a shell must implement is the `Transport` interface in
[transport/index.ts](../src/transport/index.ts):

- `call(method, params) -> Result<unknown, RpcError>` — a JSON RPC over
  `"<domain>.<method>"`.
- `subscribe(onEvent)` — a stream of `CoreEvent`.
- A handful of byte commands that are *not* RPC: `fetch_media`, `media_url`,
  `forget_media`, `send_attachment`, `send_gallery`, `upload_media`, `rtc_data`.

The Rust side of the RPC is a single method:
[`Core::call`](../crates/sable-core/src/api/mod.rs) (~line 190), which runs
`"<domain>.<method>"` over JSON params and returns `Box<RawValue>`. Routes are
registered by the `domains!`/`methods!` macros in the same file, with
`Handler`/`SessionHandler` traits so a handler can demand a signed-in session.
[`Core::run`](../crates/sable-core/src/api/mod.rs) (~line 219) is the typed
entry point for calling a handler struct directly.

The byte side-channel is public on `Core` in
[media.rs](../crates/sable-core/src/media.rs) and [rtc.rs](../crates/sable-core/src/rtc.rs):

| Method | Shape |
| --- | --- |
| `fetch_media(source, width, height, background)` | `String -> Vec<u8>` |
| `forget_media(source)` | `String -> ()` |
| `upload_media(mime, bytes)` | `-> mxc:` URI |
| `send_attachment(SendAttachmentRequest, payload)` | queue an upload; progress arrives as `send_state` on the local echo |
| `send_gallery(SendGalleryRequest, bytes)` | ditto |
| `rtc_data(session_id, frame)` | one data-channel frame in, reply out |
| `served_media` handle | bytes served to a shell by URL, so they never become blobs |

`SendAttachmentRequest`, `SendGalleryRequest`, `GalleryAttachmentView`,
`CoreEvent`, `RpcError` and every `*View` type already live in
[protocol.rs](../crates/sable-core/src/protocol.rs) and are plain serde. **A
Rust client does not need to re-derive any of these.**

### 1.2 The wire types are generated, not hand-written

[generate-types.rs](../crates/sable-core/examples/generate-types.rs) uses Specta
to emit [src/generated/protocol.ts](../src/generated/protocol.ts), including a
`createRpc(call)` client and a `Rpc` type keyed by domain. Per
[CONTRIBUTING.md](../CONTRIBUTING.md), after touching `protocol.rs` you run
`mise run generate:types` and commit the TS; `mise run check:types` catches
drift. **That TS output is web-only.** A GPUI client consumes the same Rust
types natively, so it needs no codegen — but any protocol change still has to
keep the TS export in step for the other frontends.

### 1.3 Shell differences are only where the process differs

- [transport/tauri.ts](../src/transport/tauri.ts) — core runs in the Tauri
  process. `invoke('call')` for RPC, `Channel<Vec<CoreEvent>>` for events,
  `convertFileSrc(handle, 'sable-media')` for media URLs.
- [transport/electron.ts](../src/transport/electron.ts) — reuses the *web*
  transport, pointed at the napi core in
  [electron/src/core-host.ts](../electron/src/core-host.ts) over a
  `MessagePort`. The same web worker code runs; only the port differs.
- [transport/web.ts](../src/transport/web.ts) — core in a SharedWorker via
  `sable-wasm`, IndexedDB/OPFS store, search in its own worker over `sable-sql`.
- [transport/ws.ts](../src/transport/ws.ts) — core lives in `sable-server`
  (`/_sable/ws`, see [sable-server/src/lib.rs](../crates/sable-server/src/lib.rs)
  ~line 414).

Selection is three lines in [transport/create.ts](../src/transport/create.ts).

### 1.4 Shared Rust glue already exists

[sable-core/src/binding.rs](../crates/sable-core/src/binding.rs) is explicitly
"glue shared by the JS bindings and the Tauri app":

- `EVENT_BATCH_LIMIT = 256` — most events one crossing carries.
- `DEFAULT_LOG_FILTER`, `REPORTED_LOG_MARK`, `is_reported_event`.
- `encode_event_batch` — serialises a batch, dropping only the events that fail.
- `rpc_error_json`.

The napi crate [sable-node](../crates/sable-node/src/lib.rs) is essentially that
plus a keyring install, log capture and the Linux/macOS helpers. **A GPUI crate
is the same shape: `binding` + a `SessionStore` + an event pump.** It should
reuse all of it rather than reinvent it.

### 1.5 The Tauri shell is already desktop-capable

[src-tauri](../src-tauri/src/lib.rs) is not mobile-only in code: it has
`#[cfg(desktop)]` theme files, desktop notification paths, and
[tauri.conf.json](../src-tauri/tauri.conf.json) points `frontendDist` at
`../dist`. Electron and Tauri are two shells over the same web UI; only the
release targets differ. This matters because **`src-tauri` is the closest
existing template for the new crate** — same `Core` construction, same event
sink, same command surface — minus the Tauri runtime.

### 1.6 OS integration is currently spread across three places

For the "what must be replaced" list, note where each capability lives today:

| Capability | Tauri (mobile+desktop) | Electron | Web |
| --- | --- | --- | --- |
| Notifications | `src-tauri/src/notifications/*` + `tauri-plugin-notifications` fork | `electron/src/desktop-notifications.ts` | service worker |
| Keyring | `keyring-core` + per-OS stores, **already in sable-core's deps** | `sable-node` `installKeyring` | n/a |
| Media by URL | `src-tauri/src/media_scheme.rs` (`sable-media`) | `electron/src/media-scheme.ts` | blobs |
| Map tiles | `src-tauri/src/map_tiles.rs` | port of the same | port |
| Deep links | `tauri-plugin-deep-link` | `electron/src/deep-links.ts` | URL |
| System time format | `src-tauri/src/system_time_format.rs` (iOS) | `electron/src/system-time-format.ts`, `sable-node` (macOS) | Intl |
| Loopback capture | — | `sable-loopback` + `sable-audiofox` | — |
| Tray, autostart, window state, updater | — | `electron/src/{tray,autostart,window-state,updater}.ts` | — |
| Sentry | `tauri-plugin-sentry` (vendored) | `electron/src/sentry.ts` | `@sentry/sveltekit` |

The keyring row is the important one: **`sable-core/Cargo.toml` already pulls
`keyring-core` plus `apple-native-keyring-store`, `windows-native-keyring-store`
and `zbus-secret-service-keyring-store` on native targets.** Session secrets
need no new work.

---

## 2. Target shape

A new workspace member, `crates/sable-gpui` (binary crate `sable-gpui`), which:

1. builds a `Core` exactly like `src-tauri` does, with a native
   `ExclusiveFileSessionStore`;
2. pumps `UnboundedReceiver<CoreEvent>` into the GPUI app via
   `cx.spawn` / an async channel and `cx.notify()`;
3. calls `Core::call` / `Core::run` / the `media.rs` methods directly — **no
   JSON round-trip for RPC**, since we are in-process;
4. renders with GPUI, using `gpui-component` for the widget kit.

Keep `src-tauri` and `electron/` untouched. The GPUI client is an additional
target, initially desktop-only.

```mermaid
graph TD
  subgraph "crates/sable-gpui (new)"
    MAIN[main.rs<br/>gpui_platform::application]
    APP[App entity<br/>state + cx.notify]
    PUMP[event pump<br/>CoreEvent -> app]
    OS[os/*<br/>notifications, deep links,<br/>clipboard, dialogs]
    VIEWS[views/*<br/>room list, timeline, composer]
  end
  CORE[sable-core::Core]
  MAIN --> APP --> PUMP --> CORE
  VIEWS --> CORE
  OS --> CORE
```

### 2.1 Crate choices — prefer crates, do not build

Verified against crates.io on 2026-12-22.

| Need | Crate | Notes |
| --- | --- | --- |
| UI framework | `gpui` =0.3.0 + `gpui_platform` =0.3.0 | Apache-2.0, Zed's framework. `gpui_platform` "selects the GPUI platform backend for the current target" and re-exports per-OS backends (`gpui_platform_macos`, `_windows`, `_linux`, `_ios`, `_web`, `gpui_renderer_wgpu`). **Upgrade both together** — `gpui_platform` pins `gpui` with `=0.3.0`. |
| Platform features | `gpui_platform/{font-kit, wayland, x11}` | `font-kit` is required on macOS to draw glyphs; Linux needs `wayland`, `x11`, or both. Windows needs none (Win32 + DirectWrite). Optional: `inspector`, `test-support`, `screen-capture`. |
| Widget kit (60+ components) | `gpui-component` =1.1.0 | Buttons, inputs, tabs, popovers, lists, scroll, modals. Avoids hand-rolling a control library. |
| Behaviour foundations | `gpui-base` =1.1.0 | Optional companion from the same project. |
| **WebView fallback** | `gpui-webview` =1.1.0 | Wry-based, see §4. |
| i18n | `fluent-bundle` + `unic-langid` | Read the existing `src/locales/*.json`-shaped catalogues, or convert to `.ftl` once. Do not hand-roll message lookup. |
| Markdown | already `sable-model` + `comrak` | Reuse; do not add a second markdown stack. |
| Image decode / avatar pipeline | `image`, `resvg` or `usvg` for SVG | GPUI has native image support for common formats; SVG likely needs `usvg`. |
| HTML sanitising | already `ammonia` in sable-core | Reuse. |
| Notifications | `notify-rust` | Already used by the Tauri plugin fork's `notify-rust` feature on Linux/macOS desktop. |
| System tray | `tray-icon` | The crate Tauri uses internally. gpui core has no tray API and `gpui-component` has no tray component, so this is new code; needed for the background/hide-to-tray model (§5.1a). Events must be bridged back to the GPUI `App`, never touched from the tray thread. |
| Deep links / single instance | `rusty-cheddar`-style handler or GPUI window events; else `tauri-plugin-deep-link` is not reusable | Decide per-OS; Windows needs a registered scheme + single-instance mutex. |
| Secrets | **already in sable-core** | Nothing to add. |
| Sentry | `sentry` crate | `src-tauri` already depends on it with `ureq`/`rustls`, no async runtime. Reuse those features. |
| Auto-update | `self_update` or ship-per-channel + manual | Electron uses `electron-updater` + Forgejo manifests. A native client can reuse the same Forgejo release feed; decide later, not on the critical path. |

**Not** to be used: `sable-wasm`, `sable-model-wasm`, anything under `src/worker`,
or the WASM `matrix-sdk-indexeddb` path. `sable-core` already has native
`rusqlite` (with sqlcipher) and native store implementations gated on
`cfg(not(target_family = "wasm"))`.

### 2.2 Cargo integration gotchas

- **Workspace lints are strict.** `[workspace.lints]` in the root `Cargo.toml`
  denies `unwrap`, `expect`, `panic`, `todo`, `indexing_slicing`,
  `string_slice`, `get_unwrap`, `allow_attributes`, and the whole clippy
  `pedantic` group. GPUI example code is written in a style that violates
  several of these. Plan for `Result`-returning helpers everywhere and explicit
  bounds checks; do not add crate-level `#![allow]` — the lint
  `allow_attributes_without_reason` denies bare allows anyway.
- **`default-members`** is `["crates/sable-core", "src-tauri"]`. Add
  `crates/sable-gpui` only once it builds on all three desktop OSes, or CI
  defaults will start pulling a GUI dependency tree into every job.
- **`[patch.crates-io]` already pins `wry` and `tauri-plugin-sentry`** to
  `vendor/`. `gpui-webview` depends on `wry = "^0.57.3"` while the vendored
  copy is `0.58.2` — check whether the patch resolves for both before enabling
  the webview feature, or scope the webview crate behind an optional member.
- **GPUI's optional dependency patches.** GPUI's README lists four
  `[patch.crates-io]` entries apps may need (`calloop`, `khronos-egl`,
  `windows-capture`, `wasm_thread`). Cargo ignores `[patch]` from dependencies,
  so any we need must go in the root `Cargo.toml` — which already has a
  `[patch.crates-io]` section, so add to it rather than creating a second.
- **MSRV.** `rust-toolchain.toml` pins 1.100.1 and the workspace declares
  `rust-version = "1.97.1"`. GPUI "makes no guarantees about a minimum
  supported Rust version and tracks the latest stable". Verify 1.100.1 builds
  GPUI 0.3.0 before committing to the dependency; if it does not, this is a
  toolchain bump discussion, not a silent one.

---

## 3. What is common (reuse, zero work)

| Piece | Why it just works |
| --- | --- |
| All of `sable-core` | sessions, sync, E2E encryption, room list, timelines, search, calls signalling, push rules, notifications, widgets |
| `sable-core::protocol` | `CoreEvent`, `RpcError`, all `*View` types are serde and target-agnostic |
| `sable-core::api::*` routes | the entire RPC surface, via `Core::call` or typed `Core::run` |
| `sable-model` | pure logic: markdown, MFM, power levels, spaces, sidebar, calendar, bot commands. No I/O, no SDK |
| `sable-search`, `sable-sql` | local search engine and its database, native-gated already |
| `sable-time-format` | exists as a crate; there is a `sable-node` and an iOS variant to copy the pattern from |
| `sable-frostbite` | RTC signalling types (SDP, ICE candidates, to-device events) |
| `sable-core::store::{File,ExclusiveFile}SessionStore` | native session persistence, no IndexedDB |
| Keyring stores | per-OS, already dependencies of `sable-core` |
| `sable-core::binding` | event batching, log filter, error encoding |
| `sable-core::media` / `served_media` | media fetch, upload, and handle-based serving |
| `network_proxy`, `tls`, reqwest + rustls config | shared, native targets already configured |
| `matrix-sdk` / `matrix-sdk-ui` / `ruma` | workspace-pinned fork |

## 4. WebView fallback: `gpui-webview`

`gpui-webview` (longbridge/gpui-kit, Apache-2.0, v1.1.0, ~38k downloads) embeds
a Wry `WebView` as a GPUI element: `WebView::new(wry::WebView, window, cx)`,
`WebView::build()` for platform setup, plus `set_bounds()`/`set_visible()` to
keep the managed container and the Wry child synchronised.

**Supported platforms and their caveats, from the crate README:**

| Platform | Engine | GPUI overlays above the page |
| --- | --- | --- |
| macOS | WKWebView | With `gpui-fast` |
| Windows | WebView2 | **Not yet** — the WebView covers overlays |
| Linux X11 / XWayland | WebKitGTK | With `gpui-fast` |
| Linux Wayland | — | **Not supported**; must run on XWayland |

Two hard constraints fall out of this:

1. The `gpui-fast` feature must be enabled on **both** `gpui-kit` and
   `gpui-webview`, or the crate fails to compile with an assert that names the
   missing feature.
2. On Wayland the webview cannot be used at all. Since `gpui_platform` supports
   Wayland natively, enabling the webview would force the whole app onto XWayland
   on Linux.

**What "overlays above the page" means.** A Wry webview is a *native child
window* (an HWND on Windows) composited into the GPUI window. GPUI draws
everything else itself. When a GPUI-drawn popover, menu, dialog, or tooltip
lands on top of the webview's bounds, whether it is visible depends on the
platform: with `gpui-fast` (macOS, Linux X11) the native view is registered
with the window's compositing so GPUI chrome draws above it; without it the
native view simply covers whatever the GPU drew in that rectangle. Windows is
the worst case and will stay so — the README suggests a separate window or the
Popup layer instead.

**Windows first, updated.** This fork targets Windows before anything else, so
the overlay question matters more than the Wayland one. Two mitigations:

- The current `gpui-kit` main-branch Windows backend clips the child HWND with
  `SetWindowRgn` (`crates/webview/src/windows.rs`). That does not make GPUI
  overlays draw above the page, but it means GPUI content *around* the webview
  region — not covered by it — is no longer obscured or mis-clipped, which
  removes a class of visual bugs. If adopting it, build against gpui-kit main
  or a release that includes this, not the tag the README table describes.
- The WebView2 engine itself works fine on Windows (it ships with the OS on
  Win 10/11); only the z-order limitation applies.

On the GPUI side, Windows needs no extra `gpui_platform` features at all: the
Windows backend uses Win32 + DirectWrite + wgpu, so the feature dance from the
crate README (font-kit on macOS, x11/wayland on Linux) does not apply to the
first target.

### Recommendation: use it narrowly and behind a flag

Treat `gpui-webview` as an **escape hatch for content that is genuinely a
document**, not as a migration shortcut for UI:

Good candidates (rich, mostly-static, already HTML-shaped):
- Widget/iframe content — `sable-core::room_widgets` and `widgets.rs`.
- Link previews and rich HTML message bodies, initially — `matrix_html.rs`
  already emits HTML and `ammonia` sanitises.
- The settings/help pages, if any are long-form documentation.
- Anything with an unbounded DOM (a long thread of formatted HTML) during
  milestone 1–2 while native rendering is unfinished.

Bad candidates:
- The timeline, composer, room list, settings forms. A webview there is the
  whole app again and defeats the point.
- Anything that must overlay GPUI chrome on Windows (no overlay support yet) or
  run on Wayland.

Practical rule: gate it behind a `webview` cargo feature that is **off by
default**, and confine each use to a dedicated region or a separate window. On
Windows prefer a separate window or popup layer, per the README.

One version check before adopting it: `gpui-webview` depends on `wry ^0.57`,
while this workspace pins the patched `wry 0.58.2` (root `Cargo.toml`
`[patch.crates-io]` → `vendor/wry`). A `^0.57` requirement will not match a
`0.58.2` patch pin, so either gpui-webview moves to 0.58 in a later release,
or the vendor patch has to be reconciled. Verify `cargo tree` resolves one
`wry` version before committing to this fallback on Windows.

---

## 5. What must be written or ported

Ordered by risk, not by size.

### 5.1 Event pump and app state — small, do first

`Core::new(store_id, sessions)` returns `(Arc<Core>, mpsc::UnboundedReceiver<CoreEvent>)`.
Spawn a task that batches by `binding::EVENT_BATCH_LIMIT` and pushes into a GPUI
entity, waking it with `cx.notify()`. `src-tauri`'s `EventSink` (with its
`EVENT_BACKLOG_LIMIT = 4096` backlog and `replace`/`detach`/`send` trio) is the
reference implementation.

**Correction (earlier draft assumed "the window lives as long as the app").**
That was wrong for the product: the Electron client is a **tray/background
app** — [tray.ts](../../electron/src/tray.ts) builds a `Tray`, and
[main.ts](../../electron/src/main.ts:781) intercepts `close` to *hide to tray*
(or `app.hide()` on macOS) rather than quit, and `minimize` hides to tray when
`minimizeToTray` is set. The window is created and destroyed independently of
the process; the `Core`, the event loop, and the tray icon outlive every window.
The GPUI client must do the same, which changes the event-pump design:

- **The `Core` + event loop + tray icon are owned by the `App`, not a window.**
  Keep the `mpsc::UnboundedReceiver<CoreEvent>` pump alive for the whole
  process, independent of any window. Pushing events into a *window-scoped*
  entity is the bug to avoid — when the window is hidden/closed there is no
  window to `notify`. Buffer into an `App`-owned entity (or a plain
  `Arc<Mutex<…>>`/`Entity` registered on the `App`) and let windows observe it.
- **Windows are openable and closable repeatedly.** Tray "Show" re-opens (or
  un-minimises and focuses) the window; closing the window hides it, it does
  not tear down the `Core`. State that must survive window close — unread
  counts, the room list, the last-selected room, scroll positions — belongs in
  `App`-level entities, not in a window's root view.
- **A quit path must be explicit.** Since `close` no longer quits, only the
  tray "Quit" item (and the platform quit routine) calls `App::quit`/
  `App::shutdown`. On Windows also make sure the process does not linger after
  the last window hides.
- **GIF/animation already respects this**: `img()` only advances frames while
  `window.is_window_active()`, so a hidden window costs no animation work —
  consistent with a background app.

Watch the threading model: `Core` is `Send + Sync` and `call` is async, so it
can be driven from a GPUI async task. Do not hold a GPUI `Context` across an
`.await` — collect results and notify.

### 5.1a Tray / background operation

The Electron client is a background app (see above); the GPUI client needs an
equivalent. gpui core has **no tray API** — `gpui::App` offers `shutdown`,
`quit`, `request_windowing` (headless ↔ windowed), and `activate`, but no
system-tray primitive. So tray integration is new code, and the crate choice
matters:

- **`tray-icon`** (the crate Tauri uses internally; Apache-2.0/MIT) is the
  natural pick. It manages the OS tray icon (Windows `Shell_NotifyIcon`, macOS
  `NSStatusItem`, Linux/AppIndicator) and delivers click/menu events. Run it on
  its own thread or via its event-loop API and bridge events back to the GPUI
  `App` with `cx.update`/a channel — do **not** touch GPUI state from the tray
  thread.
- **`gpui-component` has no tray component**, so this cannot be delegated; it
  is genuine port work. It is small and Windows-first, which suits our target.
- Wire the behaviour to match Electron: a `closeToTray`/`minimizeToTray`
  setting (the Electron defaults are `showSystemTrayIcon: true`), a tray
  context menu with **Show** and **Quit**, double-click-to-toggle on Windows
  (`tray.ts` uses `double-click` on `win32`, single `click` elsewhere), and an
  **unread badge** — Electron repaints the icon with a coloured dot
  (`withUnreadDot`); `tray-icon` supports `set_icon`, so regenerate a badged
  bitmap the same way, or ship two icon variants.
- **macOS caveat:** the Electron tray only enables on `win32`/`linux`/`freebsd`
  and uses `app.hide()` on `darwin` (no tray). Mirror that: on macOS, closing
  hides the app and there is no tray icon, so the GPUI client should not force
  one. This keeps the Windows/Linux tray path the primary one.
- **Deep links and notifications while hidden**: because the `Core` stays
  alive with no window, incoming `CoreEvent`s (new message, notification)
  still arrive and can raise a notification or update the tray badge with the
  window closed — the whole point of the background model. Ensure the
  notification path (§5.7) does not assume a focused window.
- **Interaction with `request_windowing`**: on Linux, headless mode means no
  display server. A tray-only background mode on Linux would want
  `WindowingModes::Headless`, but that also disables the webview fallback
  (§4, X11-only). Keep windowed mode as the default and treat headless as a
  later option, not a milestone-1 requirement.

### 5.2 Media rendering — moderate, and mostly built-in

**Correction (earlier draft said "the largest single UI item" — it is not).**
GPUI has a first-class `img()` element, and gpui 0.3 already ships the exact
seam we need. Verified against the gpui 0.3.0 API and the upstream
`gif_viewer` example:

- `img(source)` accepts an `ImageSource`; besides URLs/asset keys/files it has
  an **`Image(Arc<Image>)` variant, and `Image::from_bytes(format, bytes)`
  takes raw bytes we already hold**. So `Core::fetch_media(source, …) →
  Vec<u8>` plugs straight in: `img(Arc::new(Image::from_bytes(format, bytes)))`
  renders through the same pipeline as any asset. `fetch_media` is already
  `async` and takes `&Arc<Core>`, so it can be spawned from a GPUI task, with
  `with_loading`/`with_fallback` covering the pending and error states
  (placeholder appears after a 200 ms delay, requires `.id(...)`).
- **Animated GIF/WebP is native**: decoding yields a `RenderImage` with a frame
  list and per-frame delays; `img()` advances frames in element state,
  requests animation frames only while the window is active, and stops under
  reduce-motion. That is the web client's "pause offscreen/inactive GIFs"
  behaviour for free. `RenderImage::new(frames)` also exists in 0.3.0 if we
  ever decode ahead of time.
- Format detection is by bytes, not extension; the `image` crate covers PNG,
  JPEG, WebP, GIF, BMP, TIFF, ICO; unknown raster bytes fall back to SVG
  rasterisation (sharp at 2× intrinsic, blurry when enlarged much further).
- The custom-protocol idea (`served_media` + a registered scheme) is
  **unnecessary** — do not build it.

Caching is the real design work, and the pieces are documented (gpui-kit
"Images" doc):

- The default asset cache is keyed by source string, process-lifetime, and
  **caches failures too** — a failed `fetch_media` must be evicted with
  `remove_asset` before retry, which is what `media_health.rs`'s retry
  behaviour needs.
- For an LRU/bounded timeline cache, implement `ImageCache` (the gpui-kit doc
  has a complete `RecentImageCache` reference implementation, including GPU
  texture release via `cx.drop_image`).
- Disk persistence across launches is *not* built in and mostly not needed:
  `fetch_media`'s media cache is core-side; only the decoded-image tier is
  process-lifetime. If a persistent decoded cache becomes worthwhile later,
  `http-cache-reqwest` behind a `set_http_client` is the documented pattern —
  but note on native the default `HttpClient` fails every request, and a
  shared HTTP cache must not store authenticated responses, so the
  `fetch_media`-bytes path is preferred for authenticated Matrix media.
- `gpui_kit`'s re-exports and `with_loading`/`with_fallback`/`image_cache`
  conveniences all live in `gpui` core; `gpui-component`/`gpui-kit` is not
  required for media.

Remaining real work here: the **media viewer** (lightbox/gallery interaction,
keyboard nav, zoom) and video posters (GPUI has no video decoding — show the
poster frame via the same `img()` path, open externally or defer playback).
Affected surface: avatars, emoji, stickers, thumbnails, the media viewer,
`media_health.rs` retry behaviour.

### 5.3 Timeline virtualisation

`view::diff` and the diff ops already produce append/push_front/insert/set/remove/
truncate/reset batches — that logic ports to Rust trivially (it is already Rust,
just consumed by TS `applyDiffs`). GPUI ships virtualised-list examples
(`crates/gpui/examples`), and `gpui-component` has list/scroll primitives. The
new work is the scroll-position policy: stick-to-bottom, jump-to-latest, read-marker
placement, pagination triggers. Those are behaviour specs in the existing client;
re-read them rather than guessing.

### 5.4 Composer

`sable-model::markdown` (comrak-based, with the Sable flavour: tables, `~~strike~~`,
`$math$`, `||spoiler||`, `$[fn …]`, MFM, pills, slash commands, bot commands) is
**already Rust and fully reusable**. What is new is an editable text view
producing `ComposerContent`. GPUI has a text-input example and an editor-ish
model; `gpui-component` has input primitives. Reply/edit quoting, upload
progress, and draft persistence need porting.

### 5.5 HTML → attributed spans

`matrix_html.rs` produces HTML today for the web view. A native client wants
`matrix_html`'s AST → GPUI text attributes directly. That is cleaner than a
webview and avoids a second parser, but it is real work across every message
decoration (mentions, pills, code blocks, quotes, spoilers, formatting).

### 5.6 RTC / calls — biggest backend port, defer

`rtc.rs` and `sable-frostbite` handle signalling, SDP negotiation and E2EE of
the channel. The actual WebRTC stack today is `livekit-client` (JS, patched in
`patches/livekit-client.patch`) or `tauri-plugin-livekit-mobile`. There is no
Rust equivalent wired up. Options, in order of preference:
1. LiveKit's Rust SDK / `livekit` server-side crates, if the backend allows it;
2. `webrtc-rs` / `str0m`;
3. keep calls out of scope for the native client initially, behind a feature flag.

Also note `rtc_data(session_id, frame)` is a synchronous request/reply per frame
— any Rust stack must be driven from that pump or the call needs restructuring.

### 5.7 OS integration replacing the Tauri plugins

Each of these needs a crate choice or a small amount of platform code:

- **Notifications** — `notify-rust` for show/dismiss; the read/unread and
  "open conversation" bookkeeping in `src-tauri/src/notifications/*` is the
  behavioural spec. `sable-core::notifications` already computes what to show;
  the shell only displays.
- **Deep links** — `moe.sable.app` and `sable` schemes (unchanged by app
  renames per `electron/README.md`); macOS needs URL handler registration,
  Windows a registry entry plus single-instance handoff.
- **Clipboard** — GPUI has clipboard APIs; rich HTML paste is the hard part.
- **File dialogs, drag-and-drop upload** — GPUI native dialogs; check
  `gpui-component` before hand-rolling.
- **Tray, autostart, window state, taskbar progress** — no GPUI equivalent
  found; `electron/src/{tray,autostart,window-state}.ts` and
  `tray-host.ts` are the specs. `tao`/`tray-icon` or platform crates would be
  the route. Not on the critical path.
- **Updater** — reuse the Forgejo release feed and channel manifests
  (`latest.yml`, `latest-linux.yml`, `latest-mac.yml`) that
  `electron/publish-updates.mjs` already produces.
- **Sentry** — the `sentry` crate with `src-tauri`'s existing feature set, plus
  `binding::is_reported_event` for the "what becomes an issue" policy.
- **Spellcheck, system time format, theme files, map tiles, geolocation** —
  each has an existing implementation in `src-tauri` or `sable-node` to port;
  all are droppable from a first milestone.

### 5.8 Styling and theming

[docs/theming.md](theming.md) and `src/styles.css` describe a CSS + PostCSS
system. GPUI styling is method-chained on elements. There is no CSS engine and
none should be added. Reimplement the theme as a Rust `Theme` struct with
light/dark variants driven by `window.appearance()`; treat the existing tokens
as the source of truth for values.

### 5.9 Accessibility

GPUI speaks AccessKit natively (roles, labels, `tab_stop`). The web client has
screen-reader message summaries (see `.changeset/screen-reader-message-summaries.md`).
Native a11y is *better* here than the web, but it is not free: every interactive
element needs a role and label. Budget for it rather than bolting it on.

---

## 6. Gotchas

1. **Two frontends share one protocol.** Any `protocol.rs` change must still
   pass `mise run check:types` for the web client. A GPUI-only field addition
   breaks the TS export or forces `Option`s everywhere.
2. **The byte side-channel is not RPC.** `send_attachment` and friends take a
   request struct *plus* raw bytes. Do not try to fold them into `call` — the
   JSON path would copy every attachment through serde.
3. **`EVENT_BATCH_LIMIT` is 256 for a reason.** On Android each in-flight send
   pins a JNI global reference; 51200 aborts the app. Desktop GPUI has no such
   constraint, but batching still matters for wake-up cost. Keep the constant
   shared via `binding` rather than redefining it.
4. **GPUI is pre-1.0.** Releases include breaking API changes, and `gpui` /
   `gpui_platform` must be upgraded in lockstep (`=0.3.0` exact pins). Pin
   exactly, and expect periodic migration PRs.
5. **`gpui-webview`'s `gpui-fast` coupling.** Enabling it on one crate and not
   the other is a compile error by design. And it is experimental — file and
   expect bugs.
6. **Wayland vs webview is mutually exclusive** on Linux. If the webview
   feature is ever enabled by default, the app must force XWayland, which is a
   user-visible regression. Keep the feature off and document the trade-off.
7. **Vendor patches.** `[patch.crates-io]` for `wry` (0.58.2) and
   `tauri-plugin-sentry` already exist. `gpui-webview` wants `wry ^0.57.3`.
   Verify resolution before adding the dependency; a `[patch]` that satisfies
   one consumer can break the other.
8. **Strict workspace lints.** No `unwrap`, no indexing, no `allow` without a
   reason. This will bite on any copied example code.
9. **The `sable-core` build script refuses opt-level 0** (see the comment on
   `[profile.dev.package.sable-core]` in the root `Cargo.toml`). A new dev
   profile for the GUI crate must not accidentally set it to 0.
10. **Session-store exclusivity.** `ExclusiveFileSessionStore` exists so two
    processes cannot open the same store. Running the GPUI client alongside an
    Electron or Tauri install with the same data directory will contend. Either
    use a distinct `SABLE_DATA_DIR`/store id or accept that only one client may
    run per account directory.
11. **Keyring service names are per-channel.** Stable keeps `moe.sable.client`,
    nightly `moe.sable.next.nightly`, and `electron/src/tauri-import.ts` copies
    grants across on first launch. A new native client needs its own identifier
    decision before it can store credentials.
12. **`default-members`** affects every plain `cargo build`/`cargo test`. Add
    the new crate deliberately.
13. **Licensing.** GPUI, `gpui-component` and `gpui-webview` are all Apache-2.0;
    the project is AGPL-3.0-or-later with an MPL 2.0 exception for App Store
    executables. Apache-2.0 dependencies are compatible, but check
    [TRADEMARKS.md](../TRADEMARKS.md) if the native client is ever a separate
    published product.
14. **Contributing policy.** [CONTRIBUTING.md](../CONTRIBUTING.md) states Sable
    declines contributions believed to include or derive from AI-generated
    content. Whatever gets built here will need to be written and signed off by
    a human contributor under the DCO. Flag this before starting, not at PR time.

---

## 6a. Fork, identity, and branding

Decision: this is a **fork maintained out-of-tree** — no upstream PRs, so the
CONTRIBUTING.md decline of AI-generated contributions does not apply. That
leaves one question: does the fork need to rebrand, or can it keep the Sable
name and logo?

**Legally, no rebrand is required.** `TRADEMARKS.md` is unusually permissive:

- The logo is CC0 (public domain) — usable without restriction.
- Explicitly permitted under "Requirements for Forks and Modifications":
  using the Sable name in project identity ("Sable-Enterprise", "Sable for
  Android", "Sable-Lite"-style names), derivative logos, and "distribute or
  package the software for platforms not officially supported by us using the
  Sable name" — which describes this project exactly.
- Only two restrictions: no impersonation or malware distribution, and no
  false claims of endorsement.

So the product may be called e.g. **Sable for Windows** or **Sable (GPUI)**
with the existing logo, provided nothing implies it is an official Zarf/Sable
release. A one-line "based on Sable, not affiliated with the official
releases" in the about box covers the endorsement rule.

**Machine identities: shared for now, diverge only if behaviour differs.**
The fork currently **shares** the official client's machine identities —
app identifier, data dir, keyring service, and deep-link schemes. That is a
deliberate starting point while the fork keeps the same content and
behaviour: same store, same credentials, same links.

| Identity | Current (shared) value |
| --- | --- |
| App identifier / data dir | `moe.sable.next` (Tauri), `moe.sable.next.electron` / `moe.sable.client` (Electron) |
| Keyring service | the identifier itself (`install_os_keyring_or_files(identifier, data_dir)`) |
| Deep-link URL schemes | stable: `moe.sable.app`, `sable`, `matrix`; nightly: `moe.sable.next` |
 
**If the fork's content or behaviour diverges from the official client**,
these identities must be changed, because sharing them creates collisions on
a machine that also runs an official install:
 
- *Data dir / store*: `ExclusiveFileSessionStore` means two clients on one
  dir contend (gotcha 10); divergent schema or protocol handling against a
  shared store risks corrupting the official client's data.
- *Keyring service*: a divergent token format written under the same service
  name would replace the official client's credentials.
- *Deep-link schemes*: Windows registration is per-user, last-writer-wins;
  a fork registering `sable://` / `matrix://` steals those links from the
  official install.

When that day comes, the change is cheap — a distinct identifier (e.g.
`moe.sable.gpui`) drives a separate `%APPDATA%` data dir and keyring service
with no code work beyond the constant, mirroring how
[main.ts](../../electron/src/main.ts) keys everything off `SABLE_IDENTIFIER`,
plus a fork-specific scheme such as `sable-gpui://` if deep links are wanted.

For the new crate today:

- `productName`: "Sable" is fine; a suffix like "Sable (GPUI)" aids
  Windows Start-menu disambiguation if both are installed.
- Keep the shared identifier and schemes unless/until behaviour diverges
  (see above). If the GPUI client is run alongside an official install
  *before* any divergence, give it a distinct `SABLE_DATA_DIR` to avoid the
  store contention in gotcha 10 — that override needs no code change.
- Note the store reanchoring in `sable-core` (`reanchors_a_store_id_left_under_an_old_data_dir`
  test) only re-anchors within one app's data dir tree; it will not migrate
  sessions across data dirs.

## 7. Milestones

Windows is the **first test target**; each milestone ends with something
runnable there, and later milestones extend to macOS and Linux once the
Windows path is stable (GPUI's Windows backend needs no extra crate features,
so nothing gates the first target).

1. **Skeleton.** `crates/sable-gpui` builds on Windows; window opens; sign-in
   screen via `Core::call("session.*")`; room list renders from
   `RoomListItemView`; read-only timeline from the view/diff stream. The
   `Core` + event pump are owned by the `App`, and closing the window hides it
   to a `tray-icon` tray entry (Show / Quit) instead of quitting — proving the
   background-app seam end to end, not just a window.
2. **Compose and see.** Text composer producing `ComposerContent` through
   `sable-model`; send; `fetch_media` image rendering; upload progress.
3. **Search and settings.** Reuse `sable-search`/`sable-sql` in-process;
   settings screens driven by the existing settings schema; notifications via
   `notify-rust`; deep links.
4. **Polish.** Spaces, threads, read markers, theming, accessibility, tray
   unread badge + `closeToTray`/`minimizeToTray` settings, updater.
5. **Calls.** Behind a feature flag, last, after the Rust WebRTC stack is chosen.

`gpui-webview` is available at any milestone for content that stalls (widget
embeds, long formatted HTML) — as a flagged, off-by-default crate feature.