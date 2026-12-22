# AGENTS.md — coding guide for this fork

This repository is a **fork** of Sable (Zarf/Sable Matrix client).
Upstream is `git.sable.moe/SableClient/sable-next`, with a GitHub mirror at
`github.com/SableClient/sable-next`. This fork lives at
`github.com/adammw/sable-gpui`. It is maintained **out-of-tree**: nothing in
this fork is contributed upstream, and no upstream PRs are opened from it.

Primary goal of this fork: a **native Rust desktop client built on GPUI**
(no WASM, no JS UI) reusing the existing `sable-core` backends. The plan,
architecture pointers, and gotchas live in
[`docs/gpui-native-client-plan.md`](docs/gpui-native-client-plan.md) — read it
before touching anything under `crates/` or designing new client work.

## Fork rules (override upstream policies)

- **No upstream contributions.** Do not prepare commits, branches, or PRs
  intended for the upstream repository. The upstream
  `CONTRIBUTING.md` policy on AI-generated content and its DCO/changeset
  workflows apply to *their* repo, not this fork.
- **Branding may stay "Sable"** — `TRADEMARKS.md` explicitly permits forks to
  keep the name and logo (the logo is CC0). The app identifier, data dir,
  keyring service, and deep-link schemes are currently **shared with the
  official client** (`moe.sable.next` and friends). That is acceptable while
  this fork keeps the same content and behaviour; if either diverges, these
  identities must be changed so data, credentials, and URL handling do not
  collide with official installs. See plan §6a.
- Changesets (`.changeset/`), Knope release automation, Forgejo release
  workflows, Flathub/AUR/Homebrew publishing, and the DCO sign-off check are
  upstream infrastructure. They are inert here; do not add changesets or
  release chores unless deliberately reviving a release pipeline.

## Repository map

| Area | What it is |
| --- | --- |
| `crates/sable-core` | The shared Matrix core (`Core::call`, event stream, byte side-channel). Everything desktop/mobile/web runs on. |
| `crates/sable-gpui` *(planned)* | The fork's native GPUI client. Not yet scaffolded — see the plan doc §2 and §7. |
| `src-tauri` | Tauri desktop shell; the closest existing template for a native shell (`AppState`/`EventSink`, data-dir + keyring setup). |
| `electron/` | Electron shell; the spec for tray/background behaviour, deep links, window state. |
| `src/` | SvelteKit + TypeScript web UI (upstream). Not part of the GPUI target, but the behavioural reference for what the client must do. |
| `src/transport/` | The four frontends' carriers into `sable-core`; `index.ts` defines the contract any client must satisfy conceptually. |
| `crates/sable-node`, `crates/sable-wasm`, `sable-server` | Other carriers (napi, WASM, WebSocket). Untouched by the GPUI work. |
| `vendor/` | Patched dependencies (`wry` 0.58.2, tauri sentry plugin) wired via root `Cargo.toml` `[patch.crates-io]`. Do not bump or remove casually — GPUI ecosystem crates pin wry versions (plan §2.2, §4). |
| `docs/gpui-native-client-plan.md` | The fork's design document. Update it when design decisions change. |

## Rust rules (workspace-enforced — CI will reject violations)

The root `Cargo.toml` sets workspace lints that **deny**: `unwrap`, `expect`,
`panic`, `todo`, indexing/slicing (`a[0]`, `a[..b]`), `get_unwrap`, and
`#[allow(...)]` attributes without a reason. Clippy pedantic is on. Write code
that passes these the first time — no blanket allows.

- Toolchain: **Rust 1.100.1** (`rust-toolchain.toml`). GPUI tracks latest
  stable with no MSRV guarantee; if a GPUI upgrade fails to build, that is the
  cause, not your code (plan §2.2).
- `sable-core`'s build script **refuses `opt-level = 0`** — debug builds must
  still use the workspace's release-ish profile tweaks.
- `cargo build`/`cargo test` at the root honours `default-members`
  (`sable-core`, `src-tauri`); pass `-p` explicitly for other crates.
- Byte payloads (media, RTC) travel over `Core`'s public side-channel
  methods, **never** through `call()` RPC JSON.
- After changing `crates/sable-core/src/protocol.rs`, the TypeScript export
  must stay valid: run `mise run generate:types` and commit the regenerated
  `src/generated/protocol.ts`; `mise run check:types` detects drift. (The GPUI
  client itself needs no codegen.)

## TypeScript / frontend rules (for changes to the existing web UI)

- Full check before finishing: `mise run ci` (what upstream CI runs).
- Targeted: `pnpm check` (svelte-check + tsc), `pnpm lint`, `pnpm fmt`,
  `pnpm stylelint`, `pnpm knip`.
- Tests: `pnpm test` (vitest); e2e needs a built WASM: `pnpm test:e2e`.
- `mise run check:types` after any protocol change (see above).

## First target platform

**Windows.** GPUI's Windows backend needs no extra crate features; the
webview fallback's overlay limitations and the Linux Wayland/X11 constraint
are second-order. Verify anything you add on Windows first; macOS/Linux come
later (plan §7).

## House style

- Only comment code that needs clarification; no narration comments.
- Keep changes surgical and focused; do not fix unrelated pre-existing issues
  in the same change.
- Do not commit secrets or tokens; reference environment variables.
- This fork's git history is its own; no sign-off, co-author, or upstream
  trailer conventions are required unless you choose them.