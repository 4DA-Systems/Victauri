# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- **Dependency advisories published after 0.10.4** (lockfile only, semver-compatible; root and
  `examples/tauri3` lockfiles): `cookie` 0.18.2 → 0.18.3 (RUSTSEC-2026-0594, private-cookie
  nonces can repeat in processes that fork; Victauri does not fork), `serde_json` 1.0.154 →
  1.0.157 (RUSTSEC-2026-0649, RUSTSEC-2026-0650), `url` 2.5.8 → 2.5.9 (RUSTSEC-2026-0592),
  `rmcp` 3.8.0 → 3.9.0 (RUSTSEC-2026-0462, unbounded response buffering in Streamable HTTP
  *clients*; Victauri builds only rmcp's server side), `rusqlite` 0.32.1 → 0.41.1 so that
  `libsqlite3-sys` 0.30.1 → 0.39.1 (RUSTSEC-2026-0459, a CVE in the bundled C SQLite; reaches
  only builds with the `bundled-sqlite` feature or the example apps), and `pin-project-lite`
  0.2.17 → 0.2.19 (0.2.17 is yanked). `block-buffer` is held at 0.12.1, as 0.12.2 was inside a
  3-day release hold. The plugin's rusqlite range (`>=0.32, <0.42`) is unchanged: the lockfile
  now holds its newest end, and the `rusqlite-range` CI job proves the oldest (0.32.1) instead.
  `deny.toml` ignores RUSTSEC-2026-0543 (chrono unmaintained; no maintained release exists).

## [0.10.4] - 2026-11-08

A patch release: no public API is added or removed (`cargo semver-checks`, every library crate).
Consumers on `"0.10"` pick it up with `cargo update`.

### Fixed

- **victauri-plugin**: the server no longer fails to start when every port in 7373-7383 is
  unavailable. On Windows, Hyper-V/WinNAT reserve dynamic port blocks (100 at a time, different
  on every boot) that can cover the whole range, so every bind failed with `os error 10013` and the
  app had no Victauri at all. It now falls back to a port the OS assigns on 127.0.0.1 and records it
  in the discovery directory as before, so the CLI, bridge, `victauri-test` and the watchdog find
  it unchanged. The port recorded is always the one actually bound.

### Changed: release and CI

- The CI semver check now covers `victauri-plugin`. `cargo semver-checks --workspace` builds each
  crate against a fresh dependency resolution, where the plugin's Tauri range picks a Tauri 3
  pre-release that does not build. The step failed on the plugin with only a warning, so from Tauri
  3.0.0-alpha.5 (2026-10-14) on, the plugin was never checked. The new
  `scripts/semver-check-plugin.sh` compares the plugin's rustdoc built from each side's own
  `Cargo.lock`, against the last release tag.
- The weekly compatibility retest reads 0.10.3's page-tagged snapshot refs (`[v4abe0]`). Its smoke
  battery still looked for the old `[e12]` form, so all three apps failed that one check from 0.10.3 on.

## [0.10.3] - 2026-11-02

From a nine-lens adversarial audit. **Assertions that reported success without checking now tell the
truth, so a green test suite can go red.** See MIGRATION.md for every behaviour change.

### Fixed: assertions and tools that lied

- `assert_accessible` and `assert_no_a11y_violations` read a key the audit never produced and could not
  fail. A failed lookup could read as a met condition in locator matchers; negative matchers passed on a
  missing element; `no_ghost_commands` failed on the wrong list; `has_text` searched snapshot JSON;
  `ipc_was_not_called` passed on a log window that could not see the call.
- `wait_for expected` and `assert_semantic` disagreed on equality; both now share one rule, which no
  longer calls `null` and `"null"` equal.
- `explain` and `introspect coverage` turned an unreadable page into a clean "nothing happened".
- `recording events_between` hid events the ring buffer had evicted, and `checkpoint` missed what the page
  captured just before it.
- `window` ignored its target and acted on the default window. `resize` and `move_to` reported the request,
  not the outcome.
- `query_db` silently changed big numbers, `1.10` and duplicate keys in JSON text, and returned infinities
  as NULL. `select_option`, `fill` and `type_text` reported success for values that never applied.

### Fixed: crashes and hangs in the host app

- Deeply nested SQL or a crafted database schema could overflow the stack and kill the app. Both now return
  a clean error (64 MiB reserved stack, nesting and view-chain budgets, which read SQL the way SQLite tokenizes it
  and each schema entry the way SQLite loads it, so a UTF-16 BLOB counts). A check that runs out of time refuses.
- Windows process-memory reads leaked a handle per call. The event bus could retain hundreds of MiB.
- Logging: reading the log no longer stalls logging threads; a panic in a `Debug` impl, a value that logs
  while being recorded and two capture layers in one subscriber no longer panic or deadlock; symbolising a
  panic no longer blocks workers or another panic; `log_layer()` no longer lowers the global max level.
- `navigate go_to` out of the app left a dead page with no way back; a page stopped by `while(true)` now
  recovers through a detour on WebView2, and on Linux by ending the one web process whose main thread spun throughout,
  only if every other window that has answered still answers with that process paused; the result names it
  (`ended_web_process`). From a stopped page inside the app, `recovered` and `ok` for a page inside the app mean a new
  page answers there, where they used to mean a navigation was sent: WebKit's URL reads the new address while the old
  script still runs. The demo's sync window-building command deadlocked.
- A route regex that can hang the page is refused at `add`, by what a repeated group can match. Polynomial
  patterns still get through: no repeated group (`.*.*.*.*x`), or a chain of them (`(a)*(a)*(a)*(a)*y`).

### Fixed: JS bridge

- Refs carry a per-page-load tag, so a ref from another page or window can never resolve to the wrong element.
- A page could pollute prototypes or hook built-ins to forge or hide bridge results and logs, and could add
  route rules: closed. Bridge comments that overclaimed are corrected. Results and logs are evidence against
  a buggy page, not a hostile one (docs/src/security.md).
- `find_elements` computes accessible names and honest `visible`/`enabled`, returns deepest text matches, and
  gains `attribute`, `attribute_value`, `text_exact` and `include_hidden`.
- Actionability: SVG, `opacity:0` styled controls, MUI wrappers, labels, disabled fieldsets, shadow DOM events,
  contenteditable and same-origin iframes. Whether a click reaches an element is now the browser's answer at real
  points of it (centre, SVG outline, line boxes, a grid, descendants), not geometry: closed accordions, `.sr-only` and
  `::after` overlays are covered, and a control with a hole, a stroke-only circle and a link with no box of its own
  are clickable. A trusted click uses the point found, on a whole device pixel, and is refused where its point cannot
  be worked out: inside a scaled, rotated or zoomed frame, or on a pinch-zoomed page. Checked in real Edge and on WebKitGTK.
- `route` `fulfill` works on XMLHttpRequest, compared event for event with a real server in 21 scenarios. It used
  to send the request and say so.
- `animation scrub` no longer fires the page's own animation and transition events for its seeks: a toast
  removing itself on `animationend` survives a scrub.
- A bridge call or log read on a page with no bridge is a tool error; it used to answer `undefined` or an empty list
  as a success.
- `type_text` no longer corrupts number and date inputs. Log entries are bounded. Scrubbing restores the
  animation's time and state.

### Fixed: privacy

- Invalid custom redaction patterns fail `build()`. Redaction covers numbers, name/value pairs, `storage get` and
  short credential names. `wait_for event` omits the payload where the event bus is not allowed. Legacy
  `disabled_tools` names block their actions. The Test profile's allowlist promise now works. Refused requests
  cannot flood or write into the log.

### Fixed: CLI and watchdog

- `victauri run`: output reaches the terminal as it arrives, killing the launcher takes the app with it, on Unix
  even by SIGKILL (a small helper), and a closed stderr no longer changes the exit code. Old captures are pruned.
  A launcher killed outright is now said, by `logs stdout` (`launcher_gone`) and `victauri logs`.
- A stale discovery entry whose PID was reused, naming the current app's port, no longer makes `--app` refuse with
  "several apps": the server says which entry is real (`/info` now reports `pid`). In the CLI, bridge, test client
  and VS Code extension. A server refusing every token settles nothing, and asking is bounded to about 2 s a scan.
- `logs stdout` cursors hold the file's tag, so a rotation landing on a record boundary is seen and two rotations
  are reported as a gap. A reader racing a rotation could lose thousands of lines silently (19,413 to 32,808 of
  150,000 in a stress test): a file's tag and bytes now come from one open, here and in `victauri logs --follow`.
- `victauri test` first-launch default is 20 s: a cold webview measured 12.5 s against the old 10 s budget.
- Bridge: a `VICTAURI_PORT` pin that is down never reaches another app. Invalid UTF-8 no longer shuts it down.
- `victauri logs --follow` loses nothing across rotation. `setup` no longer pins user-level configs to one project
  and reports failures in its exit code. Output from a hostile plugin cannot drive the terminal.
- Watchdog: quoted recovery paths with spaces work, and a slow recovery command is no longer killed.
- With nothing discovered, the CLI, bridge, test client and the VS Code extension's auto-connect no longer send
  requests to whatever holds port 7373. The watchdog still polls it by default, and an explicit VS Code connect tries it.

### Fixed: other

- Screenshots of decorated windows keep their edges (Windows.Graphics.Capture crop). Trusted clicks respect page zoom.
- Database discovery skips non-SQLite files and finds `.db3`. The view-chain budget reads only places that name a
  table, so a column named like a view no longer refuses a healthy database.
- `/mcp` names the problem when `arguments` is not an object, where it said the method does not exist.
  `find_elements` in the test client takes a string as CSS. `screenshot` names the window it captured.
- The docs name the filter that keeps rmcp's per-request INFO lines off an app's console (`info,rmcp=warn`). With a
  plain `info` filter they still appear.
- A bare `e0` ref means that counter on the current page: a real consumer's suite hardcoded one. Performance metrics
  survive a reload's moment with no body.

### Changed: release and CI

- `rusqlite` range extended to `<0.42`; lockfile updates move CI onto rmcp 3.8, tauri 2.12, wry 0.57, tao 0.37 and
  tokio 1.54.1, which consumers without a lockfile already resolve.
- Release workflows use no caches (new guard `scripts/check-release-no-cache.sh`). The crate-exists check no longer
  misreads a published crate. `release-vscode.yml` requires green CI, including the Windows job.
  `mcp-registry.yml` refuses an unpublished version. `surface-audit.yml` covers the registry and GitHub Release.
- A new CI leg runs the demo with auth on, and a new test opens a second window.

## [0.10.2] - 2026-10-31

### Added — backend (Rust) log capture: the app's debug console, for agents

Victauri's log tools saw only the webview; the Rust backend's own diagnostics — what a
developer watches in the debug console — were invisible to an agent. Now:

- **`logs {action:"backend"}`** — structured Rust log entries (typed fields, span context,
  thread, file:line) with level / target-prefix / text / field filters and a `since_seq` cursor.
- **`logs {action:"backend_digest"}`** — counts per level, noisiest targets, repeated messages
  collapsed into templates, recent warnings/errors and every panic, in one call.
- **`wait_for {condition:"log"}`** — block until a matching backend line is logged (edge-triggered:
  woken the moment the line is captured; `since_ms` look-back or an exact `since_seq` cursor). A
  timeout says how many entries were evicted before the wait could check them (`missed_entries`).
- **`invoke_command {with_logs:true}`** — the result plus the backend lines logged during the call;
  a failing call (an error from the command, a timeout) carries them too, in its error result.
- **`logs {action:"stdout"}`** + **`victauri run -- <cmd>`** — an out-of-process launcher that
  captures raw stdout/stderr (zero app changes; any logger, `println!`, C libraries, `tauri dev`
  build errors) and records how the process exited (code / signal / NTSTATUS, decoded, with its
  last stderr lines) — so a crash's last words survive the crash, which no in-process capture can
  promise.
- **`victauri logs`** CLI — digest, filters, `--follow` (one line per event; monitor-friendly). A
  follow survives a busy app and a restart (it re-resolves the app through discovery, so a
  `tauri dev` rebuild with a new token and port is followed), and hands off to the crash capture
  when the app is gone for good.
- **Capture sources:** a zero-config panic hook (debug builds; `VictauriBuilder::capture_panics(false)`
  to opt out), `victauri_plugin::log_layer()` for `tracing` apps, `log_logger()` /
  `wrap_logger()` for `log` apps (incl. `tauri-plugin-log` via `TargetKind::Dispatch`). Victauri's
  own and the embedded `rmcp` SDK's lines are excluded (`VICTAURI_LOG_INTERNAL=1` keeps them);
  Tokio's runtime instrumentation is always excluded. `VICTAURI_LOG_LEVEL` (default `debug`) and
  `VICTAURI_LOG_CAPACITY` (default 5,000, max 100,000 entries) tune the capture.
- `victauri-test`: `backend_logs`, `backend_digest`, `wait_for_log`.
- Public API: `victauri_plugin::{log_layer, log_logger, wrap_logger, BackendLogLayer}`; the
  buffer and its helpers stay internal. `BackendLogLayer` implements `tracing_subscriber::Layer`,
  so `tracing-subscriber` 0.3 (≥ 0.3.18) is now a dependency of the plugin.

### Changed — for apps that change nothing

- **Debug builds install a panic hook.** It chains the hook installed before it, and that hook
  runs **first** (an app's own crash hook — zeroising secrets, writing a crash log — is never
  delayed). The first 20 panics keep a backtrace: frames are captured on the panicking thread,
  symbolised only when an agent reads the entry. `capture_panics(false)` turns it off. Release
  builds are unchanged.
- **Release builds stay free of Victauri code** with the documented `log_layer()` line: the
  layer type is empty in release builds (the app monomorphises a layer's methods whatever its
  value, so an always-`None` layer used to ship ~50 KB of capture code).
- New dependencies for apps that did not have them: `tracing-subscriber` (with `sharded-slab`,
  `thread_local`); `log` is already in every Tauri app's graph.

### Security and robustness (adversarial review of the new surface, before release)

- **Authorization:** the new actions are gated like every other (`logs.backend`,
  `logs.backend_digest`, `logs.stdout` — readable in the Observe profile, like the other logs).
  `wait_for log` and `invoke_command {with_logs}` need the capability of the log they return, and
  disabling the whole `logs` tool covers them too (they used to return log lines regardless).
- **Redaction:** output passes through the usual redaction (on in Observe/Test and with
  `strict_privacy_mode()`), now also of `key=value` pairs in free text — span context such as
  `login{password="…"}` (`#[instrument]` records every argument) and lines like `token=abc123`.
  With redaction on, `filter` / `fields` / `wait_for` match the REDACTED text, so a match can no
  longer confirm a hidden value one character at a time.
- **No deadlock with tokio-console setups:** with `tokio_unstable` + Tokio's `tracing` feature,
  Tokio traces waker clones while holding a `Notify` lock; capturing that event and waking
  waiters re-entered the same lock and froze every logging thread. Tokio's instrumentation is
  excluded, and a push from inside the notify machinery no longer wakes waiters.
- **Panics are not lost** while another thread holds the log buffer (an agent's query, another
  thread's log line); a panic on the thread that holds it is dropped rather than deadlocked.
- **Bounded memory:** field, span and message values are bounded while they are formatted (a
  multi-megabyte `#[instrument]` argument costs a few kilobytes per event, not its size per
  event); `victauri run` reads child output in bounded chunks.
- **Captures are private:** `victauri run` writes owner-only into a `console` directory under the
  private per-user Victauri directory (trust-checked like discovery, and with an owner-only ACL on
  Windows) — never a shared temp directory, where another local user could redirect it through a
  symlink or plant a forged capture. `victauri logs` only follows a capture path the app reports
  when it is one of the user's own captures; with `--app` and the app down it no longer shows
  another app's capture as this one's.
- **Terminal safety:** `victauri logs` prints one entry per line with control and bidi characters
  escaped (app colours stripped; in `--json`, C1 and bidi characters are `\u` escapes), status
  lines go to stderr, and a reader that closes the pipe is a clean exit.
- **`victauri run`:** records the exit even if a process the app started keeps its stdout open;
  passes non-UTF-8 output through to a Windows console; makes a relative `--capture` absolute (the
  app may run from another directory); leaves no empty capture when the command cannot start;
  rotates at 64 MB (falling back to a timestamped name, and stopping line capture rather than
  growing without bound if the file cannot be rotated); decodes a shell's 128+N exit codes.
- **Cursors:** a read with `since_seq` pages FORWARD — the oldest entries after the cursor,
  and `next_seq` continues right after them — so a follower that fell more than `limit` behind
  no longer skips the middle of a burst (it used to get the newest `limit` and a cursor at the
  end; found by a live soak against 4DA). `victauri logs --follow` reads a backlog without
  waiting a poll interval per page. A `logs clear` is no longer reported as an eviction gap; `wait_for` and the
  attached-log window jump to the cursor by index instead of rescanning the buffer under its lock.
- `victauri logs` rejects flag combinations it used to ignore silently (`--digest --follow`,
  `--target` / `--app` with `--stdout`).
- **Hints name the app's filter when a source is installed:** an app with `log_layer()` /
  `log_logger()` / `wrap_logger()` whose own filter passes nothing (an `EnvFilter` or
  `env_logger` built from the environment is error-only while `RUST_LOG` is unset) used to be
  told "no backend log source is active — add `log_layer()`…", the line it already had. Building
  a source now marks it installed (`sources.structured_installed`), and the hint says to set
  `RUST_LOG` / the filter instead (found by building a fresh consumer from the packaged crates).
- **`victauri logs` against an older plugin** says the app's `victauri-plugin` predates backend
  log capture and must be bumped to 0.10.2, instead of printing the plugin's ``unknown variant
  `backend` `` deserializer error — the likely first contact when the CLI is upgraded before the
  app (found by running the 0.10.2 CLI against 4DA on 0.10.1).
- **A final independent review of the post-audit changes** found these, all fixed with tests:
  - `wait_for {condition:"log", since_seq}`'s docs said "any `logs backend` call's `next_seq`" is
    a safe pre-work cursor; since cursor reads page forward, a truncated cursor read's `next_seq`
    points at OLDER entries, so a previous run's line could satisfy the wait. The docs now name
    the safe sources (`backend_log_cursor`, or a read without `since_seq`).
  - `logs stdout` cursor reads take at most 16 MiB of the capture but reported `truncated: false`
    when the line limit was not hit, so an agent paging a large capture stopped early. A read cut
    by that window now reports `truncated: true`.
  - `victauri logs --follow`: a crash followed by a restart within the re-attach window now
    prints how the previous process ended (its exit record and last stderr lines, plus warnings
    and errors that pass its `--level` / `--grep`), instead of only "app restarted"; a restart
    behind the same port and token (a fixed token, or auth off) is detected — by the `pid` every
    `sources` object now reports, else by a cursor that went backwards — instead of skipping the
    new process's first entries;
    entries evicted before a re-attach are reported; the raw-stdout follower reads a backlog
    without waiting an interval per page; an app that built `log_layer()` but has not logged yet
    is followed structurally, not switched to raw stdout; `--target` with raw stdout says it is
    ignored; and when an app that was not launched with `victauri run` dies, the follower no
    longer shows the newest capture on disk, which belongs to some other app.
  - The hint for a built-but-silent source also names a failed install (`set_boxed_logger(..)` /
    `try_init()` returning an error that `.ok()` hides) as a cause, not only the app's filter.
  - CI now runs the tokio-console deadlock test with `--cfg tokio_unstable` and
    `VICTAURI_LOG_LEVEL=trace` (Tokio's waker events are TRACE, below the default capture level).
    Without both it passed even with the deadlock's two defences removed; with them it hangs
    there and passes on the real code (measured).

### Repository and CI

- CI: Linux jobs cache the WebKitGTK `.deb` files and survive a crawling apt mirror (a bounded
  first attempt, then `archive.ubuntu.com`); a weekly RustSec check of main's lockfile;
  `actions/checkout` v5 (Node 24). The local pre-push gate gives `clippy` / `test` explicit
  timeouts (a cold worktree's `test` was killed at the 600 s default).
- The bump script fails on a failing `cargo` step and verifies `examples/tauri3/Cargo.lock` with
  `--locked` (it went stale when the plugin gained a dependency, which turned the non-required
  Tauri 3 canary red).

## [0.10.1] - 2026-10-27

### Added

- **`victauri tools` and `victauri call` — every tool from a plain shell.** Until now the
  shell reached only app commands (`victauri invoke`); the other 34 tools needed an MCP client,
  or `curl` plus the discovered port and token. Shell-first agents (Codex without MCP, Pi,
  OpenClaw) and CI scripts now run any tool as a command: `victauri call query_db
  query="SELECT 1"` prints the result as JSON on stdout. Arguments are `key=value` (string),
  `key:=json` (any JSON value), a leading JSON object, or `--args-file <path|->` (the reliable
  form in Windows PowerShell, which strips quotes inside JSON arguments). Image results
  (`screenshot`, `animation scrub`, `trace frames`) are decoded and saved with `--out`, never
  printed as base64. Exit codes: 0 success; 1 the tool reported an error or the app rejected
  the call (`{"error": …}` on stdout); 2 a local problem (bad arguments, no app reachable —
  nothing was sent — or an `--out` file / stdout that could not be written — the tool did run);
  3 the call was sent but did not complete (timeout, lost connection), so the tool may have
  run and a wrapper must not retry blindly. Output to a closed pipe (`| head`) is a clean exit.
  `victauri tools [name]` lists the tools, or one tool's arguments, from the live input
  schemas; with no app running it lists the built-in names and descriptions (a running app it
  cannot select — several apps, a wrong `--app` — is an error, not a fallback). Both use the same discovery, trust checks, `--app` pinning and token
  as `invoke`, take no port/URL/token flag, never print the token, and pass server-supplied
  text through the terminal sanitizer. A failed call checks for CLI↔plugin version skew. The
  agent guidance `victauri setup` writes now names `victauri call` as the fallback before raw
  REST. `victauri-test` gains `VictauriClient::call_tool_raw` (the complete MCP result: every
  content block and `isError`) and `VictauriClient::list_tools` (live tool schemas); `call_tool`
  is unchanged.

### Security

- **Dependency advisories published after 0.10.0** (#86; lockfile only, semver-compatible):
  `rustls-webpki` 0.103.15 → 0.103.16 (RUSTSEC-2026-0382, certificate verification may accept
  distrusted emSign intermediates), `webpki-roots` 1.0.7 → 1.0.10 (RUSTSEC-2026-0381, the bundled
  roots allowed trust in those intermediates), `tokio` 1.52.1 → 1.53.3 (RUSTSEC-2026-0386, unsound
  `AsyncFd` constructors, which Victauri does not call; 1.53.3 rather than 1.54.0, which has
  RUSTSEC-2026-0384 — 1.54.1 fixes that but was still inside a 3-day release hold). They reach
  `cargo install victauri-cli --locked` through the
  published lockfile, which is what 0.10.1 fixes. Victauri's own HTTP traffic is plain
  localhost; no Victauri code path verifies a remote certificate.

### Fixed

- **The server keeps answering while the app blocks its own async runtime** (#83). Victauri's
  MCP/REST server ran on Tauri's shared Tokio runtime, so an app that blocked its workers — a
  synchronous call inside an `async` command, a CPU-bound task, a scheduled job — froze
  `/health`, the REST and MCP endpoints and every Rust-side tool with it, exactly when an agent
  needs to look inside (measured live in 4DA: everything frozen for ~90 s). The server now runs
  on its own Tokio runtime (two async workers plus its own blocking pool, on a dedicated
  thread; it falls back to Tauri's runtime if that cannot be built or started). Eval results
  are delivered there too, so webview tools keep answering as well — they wait only on the
  app's main thread and webview, which they genuinely need. CPU-heavy work that used to run on
  an async worker (animation filmstrip composition, database discovery) moved to the blocking
  pool so it cannot stall `/health` on the two workers. The demo app's new
  `saturate_async_runtime` command and the E2E test
  `server_stays_responsive_while_the_app_blocks_its_async_runtime` prove it: while every worker
  of the app's runtime is pinned (checked by an async command that cannot answer), `/health`, a
  Rust-side tool, an `app_state` probe and `eval_js` all keep answering (on the shared runtime
  the slowest round took 3.7 s).
- **An eval's timeout covers the whole call** (#83). The liveness probe, the injection and the
  parse check are main-thread round trips, and the wait for the result started its own full
  timeout only after them — on a busy UI thread a "30 s" `eval_js` (and every tool built on it)
  could run for about two minutes. All steps now share one deadline: a main-thread round trip
  waits to *start* only as long as the call has left (a closure not picked up in time is
  abandoned and never runs, so the call reports that the code did NOT run), and a call out of
  time before its code was sent says exactly that. A closure that already started is still
  waited for, so "did my code run" stays truthful (a delivery that started and then outlived
  its grace now reports that the code *may* have run, not that it did not). Two floors keep
  short timeouts from turning load into false failures: sending gets at least 2.5 s (the
  liveness probe always keeps its full 2 s — a shorter one cannot tell a dead page from a busy
  one; a page whose bridge never signals ready is still probed, so it gets the "bridge not
  responding — missing capability / page not loaded" diagnosis), and code that reached the page
  gets at least min(timeout, 1 s) to answer, counted after the parse check; a result that has
  arrived is never reported as a timeout. A call now ends within max(timeout, 2.5 s) + 2 s (a
  probe dispatched just before the send deadline keeps its 2 s), plus the grace of a main-thread
  step that had already started. A call that runs out of send time at any step (before the
  probe, during it, or at the injection) gets the same "ran out of time before the code was
  sent — the app's UI thread is busy" diagnosis. `wait_for`'s page-side conditions get 24 s of
  extra eval time (was 5 s) — room for both main-thread start waits (up to 10 s each) and the
  probe's 2 s — so sending on a busy UI thread cannot cut off the condition's own answer.
- **A page-originated eval can no longer stall every agent eval while the app blocks its
  runtime.** The page commands (`victauri_eval_js` / `victauri_dom_snapshot`) run on the app's
  runtime and queued on the pending-eval lock; tokio's mutex hands a released lock to the first
  queued waiter, so a waiter whose runtime the app had just pinned held it until the app let go,
  and every agent eval waited behind it (a 1 s `eval_js` took ~6 s and blamed a busy UI thread).
  Code that may run on the app's runtime now never queues on that lock.

### Release process

- **crates.io publishing uses Trusted Publishing (OIDC)** — the release workflow no longer
  reads a stored `CARGO_REGISTRY_TOKEN`; it exchanges the run's GitHub OIDC token for a
  short-lived crates.io token that is revoked when the job ends (see RELEASING.md for the
  one-time per-crate setup — configure **all six** crates before tagging: the token covers only
  configured crates, so a missing one stops the publish after the earlier crates are live).
  When every crate is already on crates.io at the tag's version (a local publish, or a re-run),
  the workflow skips authentication and publishing and still cuts the GitHub Release.

## [0.10.0] - 2026-10-18

Built from an adversarial adoption audit (2026-10-16) of what stands between Victauri and being
the verifiable introspection and control tool for Tauri: **Tauri 3 support** alongside Tauri 2,
**complete IPC capture** across both of Tauri's IPC transports, an **honest IPC log** when a
`route` rule mocks real IPC, **one-command setup for 8 agent clients**, and a **zero release
footprint** option. Minor bump: victauri-plugin no longer enables Tauri's `wry` feature, which
can break a Tauri 2 build that disabled `tauri`'s default features (see MIGRATION.md).

### Added

- **Tauri 3 support (pre-release), without dropping Tauri 2.** victauri-plugin's `tauri`
  requirement now spans Tauri 2 and the Tauri 3 pre-releases (`>=2.0.0, <=3.0.0-alpha.5`; the
  `tauri-v3` build needs alpha.4 or newer, and alpha.4/alpha.5 are what was built — a version
  requirement cannot exclude alpha.0–alpha.3 while admitting 2.x). `tauri` allows one copy per
  build (`links = "Tauri"`), so cargo resolves it onto the app's own Tauri — which is why a crate
  that depends on victauri-plugin must also depend on `tauri` itself (on its own, cargo would pick
  the newest version the range admits, a Tauri 3 pre-release). Tauri 3 apps enable the new
  `tauri-v3` feature, which selects the Tauri 3 API spelling (`initialization_script`) and the
  Tauri 3 permission build step. Tauri 2 apps change nothing.
  Verified live against Tauri `3.0.0-alpha.5` on Windows (WebView2) and Linux (WebKitGTK, X11):
  the demo app's integration (26/26) and adversarial (22/22) suites pass on both, and on Linux a
  12-thread, 720-call concurrent soak finishes with no errors and the host alive. New `examples/tauri3` (the demo app
  built against Tauri 3, its own workspace) and a non-required `tauri3` CI canary job.
- **`victauri setup <client>…`** (CLI): wire Victauri into AI agent clients in one command —
  `claude`, `cursor`, `vscode` (alias `copilot`), `windsurf` (alias `devin`), `codex`, `gemini`,
  `zed`, `roo`, or `all`. Each gets `victauri bridge --app <identifier>` in that client's MCP
  config plus agent instructions (CLAUDE.md block + `.claude/skills/victauri/SKILL.md` for Claude
  Code; an AGENTS.md block for the rest; a GEMINI.md block importing AGENTS.md for Gemini CLI).
  `--dry-run` shows the changes; `--no-instructions` writes only MCP config.
- **`victauri init --client <clients>`** runs the same wiring during `init` (default `claude`, so
  plain `victauri init` produces the same files as before plus the Claude Code skill).
- **Comparison page** (`docs/src/comparison.md`): Victauri vs hypothesi/mcp-server-tauri,
  WebdriverIO's Tauri service, tauri-pilot, Playwright/CDP on WebView2 and CrabNebula DevTools,
  including where each of them is the better choice.
- **`victauri init --optional`** scaffolds the zero-release-footprint setup: `victauri-plugin` /
  `victauri-core` as optional dependencies behind a `victauri` Cargo feature, a
  `with_victauri(...)` wrapper that compiles in both feature states, the `victauri:default`
  permission granted at runtime (a capability file naming it would break builds without the
  feature), and `--features victauri` in the generated CI workflow and in every generated
  instruction file (CLAUDE.md, AGENTS.md, the Claude Code skill; `victauri setup` adds the same
  note when it finds `victauri-plugin` is an optional dependency). The
  default `victauri init` is unchanged (an ordinary dependency, inert in release); README and the
  getting-started guide now spell out what each choice costs, including the `bundled-sqlite` note.
  Verified on a scratch Tauri app: both feature states build in debug and release; with the
  feature, `eval_js` and the page-callable commands work live (the runtime grant is effective);
  without it, the dependency graph has no Victauri crate and the release executable contains no
  `victauri` byte sequence at all.
- `victauri doctor` accepts the runtime `victauri:default` grant instead of asking for a
  capability file, and the bridge's "backend not reachable" message names `--features victauri`.

### Changed

- victauri-plugin no longer enables Tauri's `wry` feature (a Tauri 3 `tauri` has no such feature,
  so requesting it would rule Tauri 3 out). The plugin is runtime-generic, like Tauri's own plugins;
  the app selects its runtime, and Tauri 2's default features already include `wry`. Only a Tauri 2
  app that sets `default-features = false` on `tauri` AND relied on Victauri to turn `wry` on is
  affected — add `"wry"` to its `tauri` features.
- `victauri init` now **merges** a `victauri` server into an existing `.mcp.json` instead of
  printing a snippet to paste. Config merges never clobber: the entry is inserted as text (JSONC
  comments, formatting and key order survive) and the result is re-parsed and verified before it
  is written atomically; an existing `victauri` entry is never changed; a malformed file is left
  untouched with the entry to add by hand. User-level files (Windsurf/Devin, `~/.codex`) are only
  written with `--user-config`.
- `victauri doctor` passes when *any* supported client's project config has a `victauri` server
  (it used to warn unless `.mcp.json` existed).
- **`#[inspectable]` compiles no metadata into release builds.** The `inventory` auto-discovery
  registration is now emitted under `#[cfg(debug_assertions)]` (evaluated in the consumer's
  profile), and in release the `<fn>__schema()` companion returns only the command name (and
  whether it is async). Before, every instrumented command's description / intent / examples /
  argument types shipped in release binaries and an `inventory` constructor ran at startup, even
  though the plugin is a no-op there. Measured on the demo app (release, `codegen-units = 1`):
  all 21 description strings present before, 0 after; executable 8,935,424 → 8,880,128 bytes.
  `__schema()` still exists in every profile, so code passing it to `VictauriBuilder::commands`
  or `register_commands!` keeps compiling. See MIGRATION.md if you read schema metadata or call
  `auto_discovered_commands()` in a release build.
- **The page-callable `victauri_eval_js` / `victauri_dom_snapshot` commands no longer clone a
  Tauri handle off the main thread.** They are `async` (they wait for the page), so Tauri extracts
  their arguments on a tokio worker; their `WebviewWindow` argument was a handle clone made and
  dropped there — the class of off-main `Rc` traffic behind the 0.9.0 Linux heap corruption. They
  now borrow the invoke message's own webview (`InvokeMessage::webview_ref`) and post to the main
  thread through the borrowed `AppHandle`. The page-facing contract (`invoke(..., { code })` →
  result string) is unchanged. A source guard test now also rejects a Tauri handle taken by value
  by either command. What remains is Tauri's own: like every async command in any Tauri app, the
  invoke message and resolver (each holding a `Webview`) are still moved to and dropped on the
  tokio worker; removing that would need a different page contract.

### Fixed — IPC capture on Tauri's postMessage transport

Tauri 2 sends IPC over a custom-protocol `fetch()` on desktop, but after ONE failed
custom-protocol fetch (a blocked scheme, a CSP error, a service worker — or a `route` `block`
rule on an IPC URL) it switches the page to `window.ipc.postMessage` for good, and on Android it
always sends commands over postMessage (only `Channel` data fetches still use the custom
protocol there). Victauri only intercepted the fetch path, so on the fallback the IPC log
— and ghost detection, `command_catalog`, `coverage`, `command_timings` and integrity checks
built on it — went silently empty.

- The bridge now captures postMessage-path IPC too: the request when Tauri serializes the IPC
  message, the response through the call's entry in Tauri's callback table. Entries carry the
  same fields (command, args, status, duration, response body) plus `transport: "post_message"`;
  the invoke key is never kept. A fetch attempt Tauri retried over postMessage counts once.
- New `ipc_capture` status (`transport`: `fetch` / `post_message_fallback` / `post_message` /
  `unknown`; `capture`: `full` / `requests_only` / `none` / `unknown`) in `get_diagnostics`
  (`info.ipc_capture`, plus an `ipc-postmessage-fallback` warning), and attached to
  `detect_ghost_commands`, `check_ipc_integrity` and `introspect` `coverage` / `command_catalog`
  / `command_timings`. Bridge method `getIpcCaptureStatus()`.
- `recording replay` skips postMessage-captured calls (page script could stage one). Additive:
  `IpcCall::transport` + `IpcCall::with_transport` / `is_post_message`.
- Responses on the postMessage path come from Tauri's `__TAURI_INTERNALS__.callbacks` table,
  added in Tauri 2.6; on Tauri 2.0–2.5 only requests are captured there (`requests_only`).
- Docs list what the IPC log does not capture: Rust→JS events outside `listen_events`, `Channel`
  messages, isolation-pattern args.

### Security — adversarial audit (2026-10-18)

Seven lenses attacked the candidate: network/auth, the JS bridge against a hostile page, the CLI
against a hostile project, plugin Rust / Tauri 3 / threading, every public claim, supply chain
and release, and a fresh outside user installing the packaged crates. Plus live runs inside 4DA
on its real database. No Critical or High security finding. Every behaviour fix below was
reproduced before it was made; the bridge, CLI trust, `init`, `doctor`, discovery,
`register_commands!`, `server.json` and database-selection fixes are pinned by tests that failed
before them (docs, the release-runner pin, dependency floors and hint text are not test-pinned).

- **An IPC mock Tauri cannot read never runs the real command.** Such a mock makes Tauri's
  `response.json()` throw, and Tauri then retries the REAL command over postMessage and keeps the
  page there. The pre-audit refusal missed three ways in: a pattern that does not name the IPC
  host (`greet`, `*/greet` — the natural way to write one), a content type with surrounding
  spaces (`Headers` trims it), and a mock the `Response` constructor rejects (an invalid header,
  a non-ByteString `status_text`). `route add` now builds every `fulfill` once (refusing what the
  constructor rejects) and judges the content type as Tauri reads it; a broader pattern is
  accepted with an `ipc_warning`, and a matching IPC call is answered with a Tauri error from
  Victauri (`mock_unreadable` in the log) — fail closed.
- **A mocked call can no longer be erased.** A mocked fetch was treated as one Tauri might retry,
  so page script re-planting its callback ids could stage a look-alike that erased or renamed
  it and faked a postMessage fallback. A mocked call is answered, never retried.
- **Contested callback ids are flagged.** When two different commands are serialized under one
  call's ids (page code running during Tauri's genuine fetch → postMessage retry can do this),
  the entry carries `ids_contested` and `contested_commands` instead of silently keeping the
  first (page-chosen) name.
- **IPC outcome by Tauri's own rule.** `Tauri-Response` decides a call's status, as it decides
  the app's `invoke`: a mock's HTTP status is ignored (a 500 with `Tauri-Response: ok` resolves
  the app's call and is now logged `ok`), and a 200 with no `Tauri-Response` — an OPTIONS
  preflight a page can send to any IPC URL, which runs no command — is `unknown`, never proof
  that a handler exists.
- **Page hooks get no live evidence.** A real response's status, `Tauri-Response` and body are
  read through the native `Response` / `Headers` getters (a patched `Headers.prototype.get`
  turned "command not found" into a verified handler), and the bridge's IPC log, route rules and
  route matches are appended, trimmed and walked without `Array.prototype` methods a page can
  replace (a `push` hook received the live entries and could strip `mocked` or rewrite a stored
  rule). IPC URL spellings fetch accepts but a raw prefix check missed (`HTTP://IPC.LOCALHOST/…`,
  `:80`) are normalized and logged. Ghost error samples are trimmed.
- **CLI trust check (bypass of the pre-audit fix).** An existing `victauri` entry was trusted when
  its command named `victauri` and its first argument was `bridge`, whatever else it set. It is
  now trusted only when nothing redirects it — `url` / `httpUrl` / `serverUrl` / `headers`, a
  non-`stdio` `type`, a non-empty `env` (`PATH`, `LD_PRELOAD`), `cwd` (also in Zed's nested
  command and Codex's env tables) — and its binary is bare `victauri` or a LOCAL absolute path: a
  UNC / device path (`\\host\share\…`, `//host/…` — Windows would run a remote binary and send it
  NTLM credentials) and `/proc/self/cwd/…` (inside the cloned repo) are not. `victauri setup`
  exits non-zero when such an entry blocks the wiring.
- **`init` never writes Rust that does not compile.** The `.plugin(victauri_plugin::init())` line
  was inserted before any line containing `.run(tauri::generate_context` and reported
  "Patched" — a one-line builder got a dangling statement. It is inserted only into a method
  chain; otherwise `init` prints the line to add. `init` also checks every path it will write
  (agent configs included) before its first write — a junctioned `.claude` left a
  half-initialized project — and refuses a virtual workspace manifest (it added `[dependencies]`
  that broke every cargo command), pointing at `--path`.
- **`doctor` reads code, not comments.** Its dependency checks parse the manifest, and its wiring
  and runtime-grant checks ignore commented-out code; `init`'s command scan ignores
  commented-out commands (each got a generated test that failed).
- **The right app with several running.** `victauri check` / `doctor` / `test` / … inside a
  Tauri project, and `cargo test` inside the app crate, pick that project's app (its
  `tauri.conf.json` identifier) instead of failing as ambiguous; `doctor` no longer reports
  "server not running" when several servers are. Connection hints name `npm run tauri dev` /
  `pnpm tauri dev` and `--features victauri`, and no longer suggest the same port again.
  `victauri setup claude-code` is accepted as an alias.
- **`register_commands!` needs no import.** It called `try_state` as a method, so the documented
  `.setup(|app| register_commands!(app, …))` failed with E0599 unless the file imported
  `tauri::Manager`. The macro now imports the trait itself.
- **A wrong `tauri-v3` setting names the fix** (a const assertion on `tauri::VERSION`) instead of
  a bare E0599.
- **`query_db` auto-selection.** WebKitGTK's `serviceworkers/`, `itp/`, `deviceidhashsalts/`,
  `CacheStorage/` and a top-level `databases/` are engine stores; engine directory names are
  matched only below the searched root, so a data dir under a folder named `WebKit` or
  `LocalStorage` no longer hides every database in it. (The exclusion steers auto-selection only;
  an explicit `path` can still be queried — see the security guide.)
- **Supply chain and release.** Dependency floors that could never resolve were raised (hyper
  1.9, hyper-util 0.1.20, tower 0.5.3, chrono 0.4.44); the CLI moves to notify 8, dropping the
  unmaintained `instant` (RUSTSEC-2024-0384) from what `cargo install --locked` builds.
  `server.json`'s description was 155 characters against the MCP Registry schema's 100, so
  publishing it failed (0.9.0 was never listed); it is 98 now and a test checks the
  schema-bounded fields. The Linux release binaries are built on `ubuntu-24.04` (glibc 2.39, as
  0.9.0 shipped) instead of `ubuntu-latest`, which moves to a newer image.
  `bump-version.ps1` requires PowerShell 7, and the Tauri 3 CI job's Linux check runs `--locked`.
- **Docs.** Corrected: the wrong-`tauri-v3` error text, what `tauri-v3` switches, the README's
  "Tauri 2 only" requirement, `testing.md`'s client snippets (they did not compile), where the
  generated tests run, `/health`'s body, the agent guidance `setup` writes (outcome-based ghost
  tiers, `route` for user-triggered IPC, the discovery-root order), the comparison page
  (CrabNebula's licence, two cells, dates), and the IPC URL lists (`https://ipc.localhost`).

### Security — pre-audit red team (four lenses; no Critical/High open)

Four adversarial lenses — CLI file writes, the JS bridge's IPC capture, the plugin's Rust /
Tauri 3 / build surface, and every release-note claim plus the supply chain — attacked this
candidate before the external audit. Every finding below was reproduced before its fix and is
pinned by a regression test.

- **postMessage IPC is page-forgeable, so it is no longer evidence.** Tauri's callback functions
  (`transformCallback`, `runCallback`, the callbacks Map) are page-callable, so page script could
  stage a postMessage-shaped "successful" call to a non-existent command — ghost detection then
  counted it as a verified handler — rename a real in-flight call, or re-plant a completed call's
  callback ids to erase it. Now: a postMessage message reusing the ids of a live or answered
  fetch call is ignored (only a fetch that really failed, or a mock Tauri could not read, is
  superseded); ghost detection keeps postMessage-only commands in a new `post_message_only` tier
  (never `verified_handlers`, never `confirmed_ghosts`); `command_catalog` prefers fetch-transport
  calls for shapes and flags `shapes_from_post_message`; Tauri's callback ids no longer appear in
  `getNetworkLog`.
- **`https://ipc.localhost` IPC was invisible.** An app with `useHttpsScheme` (Windows, Android)
  sends IPC to `https://ipc.localhost/<cmd>`; the bridge recognised only `http://` and `ipc://`, so
  its IPC log and every analysis built on it were empty while `ipc_capture` said "no IPC observed
  yet". All three schemes are recognised now, by capture and by `route`.
- **An IPC mock Tauri cannot read ran the real command.** A `fulfill` with no body, a non-JSON
  body or a 204 under `application/json` makes Tauri's `response.json()` throw; Tauri then retries
  the REAL command over postMessage and stays on postMessage. `route add` now refuses such a rule
  on an IPC URL and says why. A mocked call's logged outcome and body follow Tauri's own reading of
  the response (`Headers.get('Tauri-Response') === 'ok'`; body by content type up to the first
  comma). `routeMatchesIpc` also recognises command-specific patterns (`ipc.localhost/greet`),
  which the first version of the `ipc_note` check missed.
- **Smaller bridge fixes:** `ipc_capture` reports `post_message_hook: "replaced"` (and `capture:
  "none"` on the postMessage path) when page code replaces `JSON.stringify`; the observer is a
  method, so like the native function it cannot be called with `new` and has no `prototype`;
  `addRoute` returns a copy of the stored rule; an XHR to an IPC URL records Tauri's
  `Tauri-Response` outcome (a "not found" logged as ok and could verify a ghost).
- **CLI (`setup` / `init`), against a hostile or hand-edited project:** an existing `victauri`
  server that does not run the bridge (another program, a shell one-liner, a URL, or a binary the
  repo ships at a relative path) was reported "already configured" by `setup` and passed by
  `doctor`; it is now flagged `[!]` with the escaped command it actually runs (`doctor` warns),
  still never overwritten. The atomic write keeps the original file's Unix mode (a 0600 token-
  bearing config no longer becomes 0644; new user-level files are 0600) and refuses a read-only
  file. Comments inside an empty `{ }` survive the JSONC merge; TOML merges (Codex config,
  Cargo.toml) keep a BOM and CRLF line endings. `init --optional` only patches a
  `tauri::Builder::default()` in code — not one in a comment or string — and needs exactly one.
  Inline-table `[dependencies]` sections are read and extended, not clobbered; a malformed one is
  a clear error, not a panic. One refused file no longer aborts `setup` half-way (it is reported
  skipped with the entry to add by hand; a symlink inside the project still aborts before
  anything is written). An app that gates the plugin behind its own feature name gets that name
  everywhere (wiring, CI, instructions). The by-hand Codex entry is valid TOML, and an identifier
  starting with `-` is written as `--app=<id>`. The `--optional` docs say the runtime grant needs
  Tauri's `dynamic-acl` feature (on by default).
- **Docs and descriptions:** the README, tools reference and `fault` description no longer say the
  app's real IPC is out of reach; `testing.md` and `init()`'s rustdoc no longer say `#[inspectable]`
  registers metadata in release; the compatibility page states what CI actually covers; the
  comparison page is corrected on tauri-pilot's OS-level keys, `aix`'s maintainer, hypothesi's
  real-device mobile support, CrabNebula's releases and WebdriverIO's mocking/recording.
- **Dependencies:** the lockfile carries quinn-proto 0.11.19 / rustls 0.23.46 (RUSTSEC-2026-0339,
  -0341, -0342, -0346 … -0349 — published after 0.9.0); `cargo audit` and `cargo deny` are clean.

### Fixed — `route` rules on Tauri IPC: what they do, and an honest IPC log

The docs and the `route` tool description said Tauri IPC was observe-only. Measured live
(Windows, Tauri 2.11.5), that is false on Tauri's fetch transport: a `fulfill` rule on an IPC
URL answers the app's real `invoke` in the page — the Rust handler never runs — and `delay`
holds the call back (1,510 ms measured for a 1,500 ms rule). Worse, the IPC log recorded a
mocked response as a genuine backend `ok`, so a mocked success made ghost detection count a
non-existent command as a verified handler, and `command_catalog` / `coverage` / timings
learned shapes and latencies the backend never produced. (The old "matches but does not
control" observation came from a page an earlier `block` had already switched to
postMessage IPC.)

- IPC log entries a rule touched are tagged: `mocked: true` + `route_rule` when a rule
  answered the call, `route_delay_ms` when one held it back. A mocked call's `status` follows
  Tauri's own rule — `invoke` resolves only on `Tauri-Response: ok`, otherwise it rejects — so
  the log shows the outcome the page actually got.
- Ghost detection, `command_catalog` and `coverage` read the log with the new `getIpcLog`
  option `backend_only` (no mocked or blocked calls); `command_timings` uses `unrouted` (also
  no delayed calls). `logs ipc`, `slow_ipc` and `check_ipc_integrity` still show every call.
- `route add` returns an `ipc_note` whenever the rule can match an IPC URL (a broad pattern
  such as `*` or `localhost` too), saying exactly what happens: `fulfill` mocks (and how to
  make the call resolve or reject), `delay` delays, and `block` does NOT fail the call — Tauri
  retries it over postMessage and stays there until reload.
- The `route` tool description, tools reference, architecture and comparison pages now
  describe this; the comparison's "where the others win" entry narrows to transport-independent
  invoke mocking (postMessage IPC — Android, or after a fallback — is still observe-only).

### Fixed

- `query_db` auto-selection on Linux picked WebKitGTK's `hsts-storage.sqlite` (which sits in
  the app data dir next to the app's own database) over the app's database. WebKitGTK's
  stores (`hsts-storage`, and the `localstorage`, `ResourceLoadStatistics` and `MediaKeys`
  directories) are now treated as webview internals, and the demo app's adversarial suite
  asserts that auto-selection picks `demo.db` on every engine (it only printed the choice).
- The CLI README showed `victauri init ./my-tauri-app`; `init` takes `--path`.


## [0.9.0] - 2026-09-30

A correctness-and-hardening release built from four audit rounds: a full-surface review (three
lenses + a live sweep of 4DA), a five-lens pre-audit red team (auth/network boundary, new-code
correctness, data access & injection, supply chain, semver & claim honesty), and a six-lens
adversarial audit (network/auth, hostile page, data access, local attacker/CLI, concurrency,
release/supply chain) whose every finding was reproduced before it was fixed, and a round-4
adversarial audit + live end-to-end verification (demo, gauntlet, 4DA) of that candidate. **0.9.0 is a
deliberate, one-time semver break** (see below and MIGRATION.md) so that future field additions to
the data types are never breaking again. (The option/config structs `CodegenOptions`,
`SmokeConfig`, `VisualOptions`, `MaskRegion` and the `Junit*` report types deliberately stay
exhaustive so struct-update syntax keeps working.)

### Breaking — public data types are now `#[non_exhaustive]`

Output/data types across `victauri-core`, `victauri-plugin` and `victauri-test` (e.g. `IpcCall`,
`WindowState`, `DomSnapshot`, `VerificationResult`, `RecordedSession`, `VictauriState`,
`CommandTimingStats`, `PluginInfo`, `SmokeReport`, `AppEvent`'s struct variants, and several enums)
are `#[non_exhaustive]`. Code that *reads* them is unaffected; code that *builds* them by struct
literal uses the new constructors/builders instead (`IpcCall::new`, `WindowState::new(label)
.with_*(..)`, `CommandInfo::new(..).with_*(..)`, `AppEvent::console(..)`, …). `#[inspectable]` now
expands to those builders, so it keeps working unchanged. Internal-only modules and helpers
(`filmstrip`, the recording-drain plumbing, …) are no longer public API. `WebviewBridge` gained three
default-implemented methods (`try_get_window_states`, `try_list_window_labels`,
`eval_webview_resolved`) and documents that future additions will always have defaults.

### Round 4 — adversarial audit + live verification of the 0.9.0 candidate

Eight red-team lenses (including the CLI/local-attacker lens that never reported in round 3, and a
regression hunt over every round-3 fix) against candidate `43b7561`, then live runs on the demo,
the gauntlet (Windows, real display) and 4DA against its real 1.47 GB database. Every Medium was
reproduced live or in a V8 proof of concept, every fix has a test that failed first, and claims
that did not survive testing are listed under "Disproved" below. No Critical or High.

**Security / correctness (Medium)**

- **Page script could still erase the agent's evidence.** A synthetic `pagehide` (the bridge
  ignored `isTrusted`) wiped every captured log and switched console + DOM capture off for the
  life of the page; recordings then captured 0 events and the smoke suite failed. Only the
  browser's own page-transition events are honoured now.
- **The agent key leaked through `Function.caller`** (the round-3 claim that page script cannot
  read it was wrong): a page hook on `Array.prototype.filter`, a `then` getter or
  `Error.prepareStackTrace` reached the injected snippet holding the key. Agent ops and the eval
  plumbing are strict-mode, and a wrapper carrying the key is strict.
- **An unauthenticated `/health` flood made a healthy app look dead**: the bridge's liveness probe
  and the watchdog read the 429 as "down" (live: 88k × 429, every agent call "backend not
  reachable", watchdog recovery fired). A 429 from `/health` now means alive.
- **`animation scrub capture=true` took screenshots with `screenshot` disabled.** It also reported
  `"captured": true` with no filmstrip when every capture failed or the sheet was too large to
  compose (round 5): `captured` is now true only alongside a filmstrip, a capture failure is
  returned as `capture_error`, a compose failure is an error, and a sheet over the 512 MiB limit
  is refused after the first frame (with the largest `points` that fits) instead of after
  accumulating every raw frame.
- **`introspect contract_record` panicked** on any non-ASCII response over 4 KiB.
- **Trusted input** sent real keystrokes when focus had not landed on the element, and a trusted
  click used an unchecked page-controlled point (the title bar / close button was reachable). Both
  are verified now: focus through shadow roots and frames; actionability, iframe offsets and the
  window's client area.
- **Any probe error aborted an eval as "page reloaded"** (the round-3 claim that page script cannot
  forge one was wrong), inviting a double-executing retry. Only a positively different page aborts
  (a positive answer that same-window script forges still counts — see Round 5).
- **The `eval_js` auto-return scanner still dropped statements** (the round-3 "never drops a
  statement" claim was wrong): a line break inside `/* */`, a lone CR, a line ending in `1.`, and
  `of`/`yield` used as names. Differential check against node: 10,793 → 0 divergent of 35,459
  generated snippets — a result for that corpus, not a proof. Round 5 found three more shapes it
  did not cover, now fixed: a regex right after the `)` of an `if`/`while`/`for`/`with` head
  (`if (a) /'/.test(s)` inside a function, then another statement), `of` used as a name inside
  brackets (`L(of / 2); L(3)`), and a non-ASCII identifier ending in a keyword (`énew / 2; g()`).
  A new node differential over 20,000 snippets built around these shapes: 1,771 → 0 divergent of
  18,119 that parse. The scanner is a heuristic; when it cannot tell, it leaves the code unwrapped
  (no auto-`return`), which is the safe direction.
- **`query_db` refused legitimate queries** with `;`, `--` or `/*` inside quotes (`LIKE '%;%'`,
  present since 0.8.x), while `SELECT '--'; DELETE …` slipped past the stacked-query check. One
  quote-aware lexer now drives every pre-check (the SQLite authorizer remains the security
  boundary).
- **Discovery readers deleted live apps' entries** after one failed 100 ms connect, for every PID
  where `/bin/kill` is missing (NixOS/Guix/containers), and for an elevated app on Windows. Only a
  definitely-dead owner's entry is removed now.
- **A `VICTAURI_AUTH_TOKEN` without a port was sent to whoever held :7373** (a local squatter could
  collect it). It is sent only to the live app that owns that token.
- **VS Code "Generate test" pasted page text into Rust source unescaped** (code injection on
  `cargo test`); it now escapes like the CLI codegen.
- **Internal plumbing was public API** (`PageLoads`, `DrainWatermarks`, `DrainMark`, `DrainCursor`,
  `VictauriState.page_loads`/`drain_watermarks`, `mcp::drain_window_into_recording`); hidden
  before the tag, since hiding them later would be another break.
- **Release pipeline:** package verification ran dependency build scripts on the same runner as
  the step holding `CARGO_REGISTRY_TOKEN`. It now runs in its own secret-free job; the publish job
  compiles nothing.

**Compatibility**

- **Apps on rusqlite newer than 0.32 could not add `victauri-plugin` at all** (`links = "sqlite3"`
  conflict; current rusqlite is 0.40). The plugin now accepts rusqlite `>=0.32, <0.41`, so cargo
  unifies onto the app's own version (verified for apps on 0.40, 0.36, 0.32 and sqlx 0.8). The
  security setters whose return types changed across that range fail closed on every version, and
  CI tests the newest end.
- Verified against the dependency versions a fresh consumer resolves today (rmcp 3.5.0,
  tauri 2.12.0): clippy clean and all functional tests pass. Note: tauri 2.12 needs Rust 1.90, and
  its new default `staticVCRuntime` writes an `msvcrt.lib` stub that breaks *other* crates'
  doctests in the same Windows workspace (upstream; not a Victauri issue).

**Fixed (Low)**: resources honour a bare-name tool disable; both inspect action spellings work in
`disable_tools` and unknown names are warned about; `--app` on every CLI command, with exact
matching only (was substring); a clear error naming each app when several are running (was a
silent fallback to :7373 with misleading advice); `invoke_command_with_timeout` in `victauri-test`;
the bridge no longer cuts slow tools off at 120 s; the watchdog no longer logs its recovery
command; page and repo text is sanitized before it reaches terminals and CI logs (no forged
`::error` annotations); `init`/`record` refuse symlinked paths; the generated CLAUDE.md points at
the per-user token root; unpredictable UID-probe names; the fetch/XHR logs record the request
actually made (no planted IPC entries); route delays are clamped and capped; `read_app_file` and
app probes are bounded; page-callable window queries are budgeted; drain-watermark and screencast
races fixed; the main-thread lock stays held while an abandoned closure still runs; fault,
contract and page-load maps are capped; panicked background tasks are reported finished; WGC
capture runs on one COM thread with a bounded wait; `Locator::check()` works on ARIA checkboxes;
`victauri check` lists ghost names; `recording stop` flushes every window first (events captured
since the last 1 s drain tick were dropped; a window that cannot answer within 3 s is reported in
`final_flush_unreachable`); a request the guards refuse (401/403/415/429) closes its
connection, so refused requests (a web page's no-cors fetches, a local script) cannot park the
256 request slots, and a connection takes a request slot only once it has sent its first byte —
a connection that sends nothing (a page's `<link rel=preconnect>` across `*.localhost` names
never reaches a guard; measured in Edge: ~370 held, agent `/health` probes failing 17/30) waits
in a separate pool of 1,024 and is closed after 3 s instead of holding a slot for the header
deadline (round 5; that deadline is now 10 s, was 30 s). Residual: a local process can still fill the 256 slots with started-but-stalled
request heads until the header deadline (slow-loris is bounded, not prevented); GitHub Release notes are the version's CHANGELOG section (not raw commit
subjects) and the binaries ship with `SHA256SUMS`; tool-reference, MIGRATION, README and security
docs corrections.

**From the regression review of the round-4 fixes** (an independent lens over the fix commits;
no Critical/High): `interact click` refused every element inside an open shadow root as
"covered by <host>" — synthetic clicks since the actionability check was added, trusted clicks
since round 4 (reproduced live on WebView2; the hit test now descends into open shadow roots and
compares along the composed tree); the quote-aware SQL scanner missed SQLite's Tcl-style
parameters (`$a(')`… is one token) and passed one stacked query the old checker refused; the
rusqlite range forced `bundled` onto the app's rusqlite (now a separate default feature,
`bundled-sqlite`, with an opt-out); `victauri-test` cut tool calls without `timeout_ms` off at
60 s while the server allows 300 s; the VS Code extension counted a 429 on the authenticated probe
as success; plus a garbled error message, a stray doc comment, and a lost XHR log entry after a
throwing `open()`. (A proposed yield spin to shave up to ~15 ms off back-to-back main-thread round
trips on Windows was dropped while chasing the Linux host crash below; it was not the cause.)

**Linux host crash under concurrent introspection — root cause found and fixed.** Round-4 builds
lost the Linux/WebKitGTK host in ~25–50% of CI stress runs (the E2E sequence repeated against fresh
apps; glibc `corrupted double-linked list` / `unaligned fastbin chunk`), against 0 in 104 runs for
0.8.8 and every pre-round-4 build. The cause is below Victauri but Victauri triggered it: on Linux
every Tauri handle (`AppHandle`, `Webview`, `WebviewWindow`) carries tauri-runtime-wry's `Context`,
which holds the main-thread context by value — including tao's event-loop target and its
`Rc<RefCell<HashSet<WindowId>>>` — behind an `unsafe impl Send + Sync` whose contract is "main
thread only". Cloning or dropping any handle therefore bumps a non-atomic refcount that the main
thread bumps constantly. Victauri did that on every tool call: the main-thread dispatcher cloned the
`AppHandle` on the calling thread, and the eval callback (hit by every eval, drain tick and
snapshot) was an async command, which Tauri runs — extracting and dropping its `Webview` — on a
tokio worker. Proven with Victauri absent (a bare Tauri app running the same load in-process):
background threads that only clone and drop the `AppHandle` while the page makes IPC calls abort the
process; 12 threads of `run_on_main_thread` round trips with an off-thread clone aborted 5/5 (5/5
with an empty closure, 3/5 with no IPC at all); the same load with the handle taken on the main
thread ran 10/10 clean. Now the dispatcher's closure uses a handle owned by the main thread (the
caller only borrows the `AppHandle` to post it, which does not clone), and the eval callback plus
every other page-callable command that never waits are synchronous commands, which Tauri runs on the
main thread. Validated in CI (ubuntu-latest) on the fixed code: **0 host deaths in 40 stress runs**
(the unfixed code lost the host 37/80 the same day), while the Victauri-less repro still died 15/15
with the off-thread clone and 0/15 without it; the release head then passed all 23 CI jobs, and the
Linux E2E job now also repeats the heap-sensitive tests against three fresh apps. Live on 4DA
(Windows, 1.47 GB database): probe battery 121/121, auth-on flood 5/5, reload soaks 35,157 and
35,625 calls with 1 and 0 errors, dogfood 155/1/3 (the one failure is 4DA's own >30 s command, as
before the fix). Every bisect, allocator, sanitizer and SQLite experiment run on the way (listed in the
round-4 report) pointed at timing because a refcount race IS timing: it explains why the 0.8.8 lock
reduced the crash, why round-4's extra waits made it worse, and why identical code crashed or passed
depending on the build. **Residual (upstream):** `victauri_eval_js` / `victauri_dom_snapshot` (page
API, opt-in) must stay async, and an app's own async commands and background `AppHandle` clones go
through the same Tauri path — reportable to Tauri/tao.

**Disproved in round 4** (tested, not defects): eval ids leaking via `.caller` (V8 blocks the
second hop); `PRAGMA quick_check` overrunning its deadline on a 1.47 GB database (3.8 s); discovery
dirs left behind on a clean exit (removed on 0.8.8 and 0.9.0); Windows child processes inheriting
Victauri's sockets (tokio/mio sockets are not inheritable: close seen in µs, port rebindable);
Tauri lacking `#[tauri::command(rename)]` (supported since tauri-macros 2.6).

**Residuals, measured:** a 256-column × 1 MB `query_db` row raises the host's peak memory by
~0.5 GB for that one call (at most two run at once; the result is still capped at 5 MB). With
`auth_disabled()` there is no token to separate the agent from other local callers, so a local
`/health` flood can still rate-limit the agent (with auth on, the default, it cannot: verified on
4DA, 100,547 × 429 while every agent call succeeded).

### Security — adversarial audit round 3 (every finding reproduced before its fix)

- **High — compound-tool permission gate bypass.** The gate read `action` only when it was a JSON
  string and otherwise gated on the bare tool name, while serde still parsed
  `{"action": {"go_to": null}}` (and, over REST, a positional array body) into the real action. In
  the `Test` profile, which allows the bare `navigate`, `navigate.go_to` (FullControl-only) ran;
  with FullControl, any per-action `disabled_tools` entry could be bypassed the same way. Proven
  end to end against 0.9.0-pre: both bodies returned 200 and the webview navigated. A non-string
  `action` or non-object body is now refused before dispatch, a disabled tool is reported first,
  and a test reads every action enum's variants from its schema and requires each to have a
  capability, so the bare-name gate can never cover an action the parser accepts.
- **Recording replay could run a command in the wrong window, or one that never ran.** Page script
  could add a route that fulfils `http://ipc.localhost/<cmd>` and have it recorded as a successful
  IPC call; `recording replay` then invoked it for real — in the main window, whatever window
  recorded it (a window's Tauri capabilities are its own). Mocked/blocked calls are now recorded
  as such and never replayed, and each call replays in the window that recorded it (or not at all).
- **Page script could still observe or forge eval results** (the round-2 claim that ids never leak
  was wrong): hooking `Map.prototype.set` / `Set.prototype.add` / `window.String` exposed pending
  eval ids, and an `Object.prototype.toJSON` rewrote every result and log entry. Eval state is now
  null-prototype tables behind closures, ids are coerced without page-replaceable globals, and the
  bridge's stringify ignores a `toJSON` inherited from `Object.prototype`/`Array.prototype`. Logs
  hand out deep copies. (Same-window page script can still read, rewrite or drop its own window's
  results in transit — see Round 5 and docs/src/security.md.)
- **Agent-only bridge controls were callable by the page** (clear logs/routes, dialog auto-answers).
  They are now reachable only with a per-process key the plugin embeds in its own evals. (The
  animation scrub/sweep helpers are NOT behind the key: they stay on the public
  `window.__VICTAURI__`; only the old `__VICTAURI_SCRUB__` / `__SWEEP__` globals were removed.)
- **Compact snapshot lines could still be forged** through `role` and quote-stripped attribute
  values; every field is now encoded and each element yields exactly one well-formed line.
- **Windows discovery liveness** substring-matched `tasklist` output (PID 12 "matched" 123) and
  counted other users' processes (the cross-user PID-reuse fix had reached only Unix). It is now an
  in-process own-user check (`OpenProcess` + exit code + token SID), in the CLI bridge, the test
  client and the watchdog; the bridge no longer spawns `tasklist` every 1.5 s (measured 0.5–40 s
  under load, which stalled its own replies).
- **Browser requests and flooding.** Any web page could loop `<img src="http://127.0.0.1:7373/health">`
  (no `Origin` header) and drain the shared rate-limit bucket, 429-ing the agent. Requests with a
  `Sec-Fetch-Site` other than `none`, an unreadable `Origin`, or a `tauri://` origin are now refused
  before the limiter; authenticated callers have their own bucket; no `Access-Control-Allow-Origin`
  header is sent at all.
- **Connection exhaustion.** `axum::serve` set no hyper timer: a client trickling request headers
  held a connection forever, and with `auth_disabled` 64 slow bodies held every request slot. The
  server now runs HTTP/1.1 with a header deadline (10 s since round 5b; 30 s before), a 30 s / 2 MiB body deadline read after
  authentication, and a 256-connection cap; `/mcp` bodies are capped at 2 MiB like every route.
- **Discovery could be blocked by another local user** on Unix (shared `/tmp/victauri`, which the
  owner check then refused). The root is per-user (`$XDG_RUNTIME_DIR/victauri` or
  `<temp>/victauri-<euid>`); readers also scan the owner-checked legacy root.
- **Existence oracles and resource bombs in the data tools.** A symlink inside an app directory plus
  `..` revealed whether files outside it exist; "missing" and "outside" now answer identically. A
  2000-column row of 1 MB blobs built gigabytes before `query_db`'s result cap applied (now charged
  per cell, 256-column cap); a single `LIKE`/`replace`/`instr` step ignored the 5 s deadline for
  15–22 s (patterns capped at 1000 bytes, calls deadlined and limited to two at once);
  `list_app_dir` walked unbounded trees on the async executor.
- **Release supply chain:** the crates.io token was in the publish job's environment while every
  dependency's build script compiled; publishing now verifies tokenlessly and uploads `--no-verify`
  from the one step holding the token (round 4 moved verification to its own job: the same runner
  was still reachable). `require-ci-green` counts only a push run on `main`.

### Fixed — adversarial audit round 3 (correctness)

- **High — an eval could be reported as a syntax error and then run anyway**: a retried
  `invoke_command` executed twice. The 750 ms parse watchdog is gone: the code is delivered first
  and a check script right after it (webview evals run in order), and every outcome is settled
  exactly once.
- **Reload detection**: a reload within 250 ms of injection waited the full timeout, and a
  same-page ready signal delayed >250 ms discarded a real result. Each page load now carries a
  nonce; only a ready signal from a *different* page aborts an eval. (Script in another page cannot
  forge one; script in the same page can — see Round 5.)
- **Dropped calls leaked pending-eval slots** (a REST client that disconnected mid-call); 100 of
  them wedged every eval tool until restart. Slots are now released on drop everywhere.
- **Recording drain**: an event stamped ahead of Rust's clock was re-recorded on every drain,
  same-millisecond events were lost, a drain in flight across `stop`+`start` leaked old events
  into the new recording, pending network requests stayed pending forever, and one lone UTF-16
  surrogate in page text (a truncated emoji) stalled a window's recording. The drain is now keyed by
  a per-page sequence, scoped to its recording, and page JSON is surrogate-sanitized before parsing.
- **`#[inspectable]` advertised the wrong argument keys**: Tauri invokes commands with camelCase
  keys by default (`size_kb` → `sizeKb`), so an agent following the registry got "missing required
  key". `CommandArg` gains `key`; the macro honours `rename_all`/`rename`, raw identifiers, and
  detects injected framework arguments (`State<'_, a::B>`, `Request`, scopes) by type.
- **`victauri record` output**: bidi/control characters from page text made rustc reject the
  generated test; `:has-text("…")` inside a test id masqueraded as a text selector; `#a.b` was
  treated as the id `a.b`; scrolling to text passed the text as a CSS selector. Recorded selectors
  are now CSS-escaped by the bridge and parsed by shape.
- **`victauri-test`**: `Locator::check()`/`uncheck()` did nothing on React-controlled inputs
  (measured on React 18: `onChange` fired 0 times); they now click and verify. A stale element
  reference errors instead of reading as empty/unchecked. Visual baselines decode 16-bit, indexed
  and grey+alpha PNGs.
- **A panic in any tool handler** hung the MCP request until the client timed out (and reset the
  REST connection): chrono overflows on huge `since_ms`/`seconds` values reached it live. Look-back
  windows now saturate, and a panic boundary around both dispatchers returns an internal error.
- `query_db` refuses a write, a PRAGMA write or stacked statements before looking up any database,
  so the refusal no longer depends on whether the app has one (on Windows the demo app has none,
  and a `DELETE` came back as "only WebView internal databases were found"). The demo app now
  seeds a real `demo.db`.
- App-state probes run on the blocking pool with a timeout; a busy UI thread is reported as busy
  instead of "no windows"; relative DB paths resolve in a fixed root order for both `query_db` and
  `db_health`; `read_app_file` keeps UTF-8 when truncating mid-character; duplicate result column
  names keep every value; rmcp 3.4's `ServerInfo` deprecation no longer warns in consumers.
- Chrono overflow panics on huge `since_ms`/`seconds` values, `wait_for` ignoring its deadline,
  unserializable results reported as JavaScript errors, `dom_snapshot`/`find_elements` failing on
  a numeric `.value` (`<li value=3>`, `<progress>`), the auto-`return` scanner silently dropping
  statements (`i++ / 2; f()`, `obj.of\nf()`, …), bfcache restores disabling console capture,
  busy-UI timeouts reported as "no windows", command-timing samples for calls that never ran, trace
  start/stop races and unbounded `interval_ms`, and the CLI bridge's fixed 120 s timeout cutting
  off `invoke_command` calls allowed up to 300 s.

### CI / release / docs — round 3

- Semver Checks pinned to cargo-semver-checks 0.50.0 (0.48 could not read current rustdoc and
  passed without checking); failures are annotated. Codecov upload (failing silently on every run)
  replaced by an artifact. jsdom bridge tests fail instead of silently skipping in CI/preflight.
- MCP Registry name uses the case-sensitive GitHub login (`io.github.4DA-Systems/victauri`).
- Victauri's own example apps (demo, gauntlet) opt out of Tauri's default features and so lacked
  `x11`: tao then has no X11 window handle, and `screenshot` failed on Linux ("the underlying handle
  is not available") — reproduced on WebKitGTK/X11, fixed, verified returning a PNG. Apps using
  Tauri's defaults (as almost all do) were never affected.
- The live demo-app suites that CI never ran (`e2e.yml` last ran in May) were stale: 5 tests
  asserted a 4-card page, 12 commands, a silent unknown-command result, and elements on hidden tabs.
  They now match the app, restore the state they change, and pass in any order.
- victauri-core's README example compiles again and is now a doctest; visual-regression docs use
  the real API; crate/compat counts corrected.

### Security — pre-audit red team (no Critical/High found)

- **Hostile page content could forge or suppress eval results through a page-visible global.**
  Pending eval ids lived on `window.__VIC_EVAL__`; the eval bookkeeping now lives in the bridge's
  frozen closure, and serialization uses a `JSON.stringify` captured before any page script ran.
  (This closed that route only: same-window script can still rewrite or drop results in transit —
  see Round 5.)
- **The injected bridge's log getters returned its live internal arrays**, so page script could
  plant a forged "successful" IPC call (which `recording replay` would then invoke), hide its own
  traffic, or freeze the recording drain. They now return copies; drain watermarks are clamped.
- **Page text could forge lines in the compact DOM snapshot** (a newline in an RSS title → a fake
  `[eN] button "Save"` line steering an agent's click). Page-derived strings are now JSON-encoded.
- **`query_db` is enforced by SQLite's authorizer.** The string checks missed table-valued pragma
  functions (`SELECT * FROM pragma_optimize` ran) and the parenthesized write form
  (`PRAGMA user_version(5)`). Connections also run with `trusted_schema=OFF` + defensive mode, and
  `db_health` never counts virtual tables (counting runs module code). (Round 5: that check was
  `sql LIKE 'CREATE VIRTUAL%'`, which a crafted file defeats with `CREATE  VIRTUAL` — two spaces —
  planted through `writable_schema`; only SQLite's canonical `CREATE TABLE ` form is counted now.
  Note that `quick_check` still connects virtual tables and, on SQLite >= 3.44, runs their
  modules' `xIntegrity` — SQLite's built-ins (FTS3/4/5, R-Tree) plus any auto-extension the host
  process installed; Victauri registers none.)
- **Browser-originated POSTs must be JSON** — with `auth_disabled()`, a page on any localhost origin
  could fire CORS-simple (no-preflight) tool calls. The concurrency cap is now global (it was 64
  per route).
- `victauri bridge` counts only the current user's processes as alive (Unix); `query_db` absolute
  paths no longer act as a file-existence oracle; page-originated evals get their own small
  pending-eval budget so page script cannot starve the agent; the watchdog pins the app it watches
  and trusts discovery dirs by owner, not permission bits alone.

### Fixed — pre-audit correctness

- The eval "window closed" detection no longer fires on a busy UI (a listing that timed out read
  as "closed … it most likely ran — do not re-run it"), watches the exact window the script was
  delivered to, and never stalls past its deadline. A trailing `// comment` in `eval_js` code no
  longer turns the call into a parse error. ASI handling covers postfix `++`/`--`, regex literals,
  keyword operators at line end and U+2028/2029.
- Recording: the background drain and `recording flush` share one per-window watermark (they
  re-recorded each other's events); a new or imported recording never pulls in page history; IPC
  calls are keyed by completion time, so a command slower than the drain gap no longer stays
  "pending" forever.
- `trace` owns its recording by session id: restarting a trace no longer orphans the previous
  recording, stopping one never stops a recording someone else started, and the 30-minute
  auto-stop cannot stop a newer trace.
- `db_health` costs ~0 ms per table instead of ~25 ms (it capped out at ~200 tables per budget),
  budgets its metadata phase, and reports a failed count as incomplete.
- Main-thread callers of the bridge (a sync command, a menu handler) run inline instead of risking
  a deadlock on the dispatch lock; the Tauri-command eval paths go through the bridge (main thread,
  serialized) instead of calling `webview.eval` from a worker thread.
- `victauri-test`: rediscovery after an app restart pins the app's identity and never falls back to
  a default port; it also rediscovers on a refused connection.
- Tool annotations now match behavior (`recording`, `introspect`, `logs`, `window` are
  destructive; `verify_state`/`wait_for`/`assert_semantic` run caller JS; `inspect`/`animation`
  mutate the page), and several descriptions were corrected. The CLI's baked fallback tool list is
  regenerated and pinned to the live tools by a test.

### Found by the live 4DA verification (Victauri 0.9.0 inside the real app)

- **An eval in flight when its page reloads now fails fast** ("window 'main' loaded a new page
  while the call was in flight … check the app's state before re-running it") instead of waiting
  out the 30s timeout. Every bridge (re)init records a per-window page load (label supplied by
  Tauri, not the page); a 250ms grace keeps the page's own late ready signal from counting.
  Live: the in-flight eval returned 50ms after the reload.
- **`invoke_command` takes an optional `timeout_ms`** (max 300000) for legitimately slow commands
  (4DA's `get_blind_spots` takes up to 57s cold); a timeout error now says so. Aborted calls
  (timeout, app exit, closed window, reload) are no longer recorded as command durations.
- **`find_elements` no longer reports a valid selector as "invalid"** while the page is
  reloading (it validated against `document.body`, which is null mid-reload); it now says
  "page not ready".

### CI / release / docs

- VS Code release: the build job holds no secrets and runs `npm ci --ignore-scripts`; publish
  tokens are scoped to single steps. Surface Audit checks all six crates and fails on an unknown
  registry answer. `e2e.yml` repaired. Crates now ship their LICENSE. `deny.toml` denies unknown
  registries/git sources. `victauri init` writes a least-privilege CI workflow, builds `.mcp.json`
  with a JSON serializer, and refuses to write through symlinks.
- README/docs: action names regenerated from the real enums; latency and "identical on all
  platforms" overclaims corrected; plugin-as-dev-dependency advice fixed.

The remainder of this entry is the first (full-surface) audit round, merged in #71:

### Fixed — agent-visible correctness

- **`victauri bridge` no longer replays a tool call that already reached the app.** A call whose
  connection dropped after it was sent (the textbook case: `invoke_command quit_app` — the app exits
  mid-call) was re-sent up to 4× and then reported *"backend not reachable"*, telling the agent the
  call never happened. Only pre-send connect failures are retried now; a possibly-delivered call
  gets an accurate error (app exited / still running / timed out) and is never replayed.
- **`eval_js` / `invoke_command` report a closed window or a shutting-down app** within ~1s,
  as the expected outcome of a close/quit command — instead of hanging 30s and blaming "an
  unresolved promise, an infinite loop…".
- **`introspect db_health` degrades instead of failing on large databases.** On 4DA's 1.4 GB DB
  `quick_check` exhausted a single 5s deadline and the call returned only "timed out", discarding
  every cheap stat. Row counts and `quick_check` now run on separate budgets; a phase that runs out
  is reported (`row_count: null`, `row_counts_complete: false`, `integrity_check: "not completed…"`).
- **`recording.replay` no longer re-runs calls it cannot reproduce.** Recordings do not capture
  arguments, so a call that had arguments (now detected via `arg_size_bytes`), failed, or never
  completed is skipped and reported instead of re-invoked with no arguments.
- **`recording.import` refuses to silently discard an in-progress recording.**
- **`trace` stops the recording it started** (`with_events`) — it previously left the recorder and
  its per-second drain loop running forever. Traces also auto-stop after 30 min, cap the frame
  buffer at 256 MB and `frames` responses at 25 MB, and skip hidden windows (same rule as
  `screenshot`).
- **`eval_js` auto-return is ASI-aware.** `foo()\nbar()` was wrapped as `return foo()…`, so
  `bar()` silently never ran; leading comments no longer hide statement keywords.
- **`explain` reports real activity when no recording is running** (it always said "0 IPC calls").
- Command errors that are objects no longer collapse to `"[object Object]"`; the recording drain
  no longer re-ingests its newest event every second; drained events keep their own timestamp and
  window label; `p95` was the max for ≤ 20 samples; `/health` is no longer queued behind the
  64-request concurrency cap; `fault` `delay_ms` is capped at 120 s.

### Fixed — injected JS bridge (host-app safety)

- IPC response/request bodies are bounded (binary and > 64 KB bodies are recorded as a size marker
  instead of being decoded, parsed, and retained for 1,000 entries).
- The `console.*` hook can no longer throw into app code (`console.log(Object.create(null))`).
- XHR with a `URL` object no longer throws from `send()`; aborted/timed-out XHRs no longer stay
  pending forever (which wedged `wait_for network_idle`).
- `find_elements` redacts password input values (as snapshots already did).
- `route` fulfill with 204/205/304 no longer throws synchronously out of `fetch()`.
- Ref ids are stable across snapshots and the ref maps are pruned (they grew by the full DOM on
  every snapshot); the animation sampler's rAF loop stops after 60 s idle; plus `fill` on
  contenteditable, `matrix3d` parsing, shadow-root text in `wait_for`, and falsy IPC results.

### Fixed — CLI, test client, watchdog, VS Code, CI, docs

- `victauri-test`: discovered clients re-resolve port + token after an app restart (reconnect
  always 401'd with auth on); per-request timeout outlasts long `wait_for`s; no panic on non-ASCII
  error bodies; HTTP errors reported as such; SSE responses matched by id.
- `victauri check` / `doctor` read the right fields; `init` adds `victauri-core` + `tokio` and
  writes a CI workflow that works for the standard `src-tauri/` layout; the generated CLAUDE.md
  names real tools.
- `victauri-watchdog` discovers the app's actual port (and follows restarts) instead of assuming
  7373.
- VS Code extension (released separately on its own `vscode-v*` tag — these fixes are in the
  repository, not in the published 0.8.8 extension; see `editors/vscode/CHANGELOG.md`): DOM
  Explorer and Windows view showed nothing / junk; disconnection is now detected; discovery finds
  0.9 apps in the per-user Unix root and no longer counts another user's process as live.
- Surface Audit workflow had false-failed every week since July (crates.io 403s without a
  User-Agent); docs install pins, action refs and tool counts corrected.

### Round 5 — pre-publish audit

- **Breaking (permissions): `victauri:default` no longer grants `allow-victauri-eval-js` or
  `allow-victauri-dom-snapshot`.** They were in the default set although this entry describes them
  as "page API, opt-in". They are the only async Victauri commands left — on Linux an async
  command's argument extraction and resolver clone and drop Tauri handles on a tokio worker (the
  host heap-corruption class fixed above), so any page script in an app using `victauri:default`
  could drive that path in a loop — and `victauri_eval_js` is an eval reachable by page script
  regardless of the app's CSP. Nothing in Victauri calls them (the bridge and every tool use only
  `victauri_eval_callback`). The individual `allow-`/`deny-` permissions remain, so an app can opt
  back in; see MIGRATION.md.
- **The example apps dropped Tauri handles off the main thread**, the race MIGRATION.md tells apps
  to avoid: the demo's `run_pipeline` moved an `AppHandle` into `std::thread::spawn` (run three times
  by the integration tests) and the gauntlet's into `tauri::async_runtime::spawn`. A host death in
  CI could therefore have been the example's fault rather than Victauri's. Both now take one handle
  on the main thread in `setup` (`static APP: OnceLock<AppHandle>`) and background work only borrows
  it. The pattern is documented for apps under "Linux: keep Tauri handles on the main thread" in the
  compatibility docs.
- **CI never compiled the plugin without SQLite.** The "no default features" clippy step ran over the
  workspace, where the example apps' default-feature dependency on the plugin kept `sqlite` on
  through feature unification. CI now also runs clippy and the unit tests for `victauri-plugin`
  alone with `--no-default-features` (both clean locally). The MSRV job checks with `--locked`.
  The semver job's comment claimed the 0.8.8 → 0.9.0 check "passes as the intended major bump";
  for a 0.x major bump cargo-semver-checks runs no lints at all ("0 checks … 254 skip").
  RELEASING.md now says to also run `--release-type minor` for a major bump to list what actually
  changed.
- Docs: the plugin README's tools-reference link 404'd (GitHub Pages paths are case-sensitive:
  `/Victauri/`); the `sqlite` / `bundled-sqlite` features, including that `bundled-sqlite` also
  switches the app's own rusqlite to bundled SQLite and how to opt out, are documented in the
  plugin README and the configuration docs; the demo app's `.mcp.json` no longer passes the no-op
  `--wait`.
- Docs: MIGRATION.md contradicted itself on browser-originated requests (one bullet said an
  `Origin`-bearing POST gets 415 unless JSON, another that "any `Origin`" gets 403), and the
  security docs repeated the 403 claim. The actual rule, now in both: 403 for a `Sec-Fetch-Site`
  other than `none`, a non-localhost, unparseable or `tauri://` `Origin`; a localhost `Origin` is
  allowed through and a POST carrying it must be JSON (415 otherwise).
- **Claims corrected: same-window page script CAN forge and suppress eval results.** Tauri (2.11.5,
  `scripts/ipc-protocol.js`) sends every IPC message with the bare global `fetch(...)`, looked up
  at call time, so script that wraps `window.fetch` after the bridge loads sees every
  `victauri_eval_callback` body (`{"id": …, "result": …}`) and can rewrite or drop it. A jsdom
  proof of concept returned an agent's `return document.title` as a page-chosen string, and forged
  a liveness-probe answer that trips the "page replaced/reloaded" abort. Earlier entries in this
  release said page script cannot forge or suppress results, that the reload abort cannot be
  forged, and (in the security docs) that replay "never runs what did not run"; they are corrected
  in place. The real boundary: page script in the same webview is trusted for the integrity and
  confidentiality of that webview's eval results and probe answers (it can read, rewrite or drop
  them, and so can plant IPC calls in a recording of its window); it still cannot read the agent
  key or call keyed agent operations, and other windows and Rust-side tools are unaffected. Also
  corrected: the animation scrub/sweep helpers (`scrubPrepare`, `scrubSeek`, `scrubRestore`,
  `installSweepRecorder`, `readSweep`) are on the public `window.__VICTAURI__`, not behind the
  per-process key as round 3 said.
- MIGRATION.md did not list most of the API this release hid: all of `victauri_core::middleware`
  and `victauri_core::security`, `acquire_lock`/`acquire_read`/`acquire_write`, the plugin's
  `privacy::{strict,observe,test}_privacy_config` and several `database` / `js_bridge` /
  `screencast` items. It now lists every removed, hidden and newly `#[non_exhaustive]` item that
  `cargo semver-checks --release-type minor` reports against 0.8.8 for core, plugin and test.
  CONTRIBUTING.md no longer presents the hidden `acquire_*` helpers as API.
- **Regression fixed: reading the IPC or network log froze the app's UI for about a second.**
  Round 3 made every log read hand out deep copies, but `getIpcLog(limit)` / `getNetworkLog`
  copied every retained entry (up to 1,000 calls with bodies) before applying the limit — 859 ms
  per read with 1,000 × 56 KB bodies, against ~2 ms in 0.8.8, on the UI thread, for `logs ipc`,
  `slow_ipc`, ghost detection, coverage, `command_timings`, `command_catalog`, the ipc-log resource
  and `check_ipc_integrity` (which read both logs). Entries are now selected and limited first and
  only the returned ones are copied (still copies, never the live objects); name/status/timing
  projections use a body-free view; `waitForIpcComplete` reads the newest call in place.
- **An eval could hang until its timeout** when page script made `Object.prototype.toJSON` throw:
  the bridge marked the eval done and then failed to serialize both the result and its own error
  fallback, and Tauri serializes callback arguments with the page's `JSON.stringify`. Outcomes (and
  probe/ready signals) are now built from strings on prototype-less objects, and an unserializable
  result comes back as `__victauri_unserializable`.
- **Clicks on web-component content failed as "covered":** a hit point on slotted light-DOM
  content was not recognised as inside its shadow host (bridge `composedContains` and the trusted-
  click probe). Both now follow `assignedSlot`.
- Route globs: `?` was an unescaped regex token, so `*/api/search?q=*` never matched; `*` is the
  only wildcard and `?` now matches itself. Uncaught-error and unhandled-rejection messages are
  capped at 4,096 characters like console messages; `route add` parses its rule with the pristine
  `JSON.parse`; `logs … limit=0` returns no entries (it returned all of them).
- **The watchdog's `--app` was case-sensitive** while the bridge and victauri-test match
  identifiers ASCII case-insensitively, and a selector that matches nothing reads as "app down" —
  so `--app com.mock.app` against a healthy `com.Mock.App` fired the recovery command in a loop. It
  now matches exactly like the bridge.
- CLI bridge: a JSON-RPC batch (a JSON array) is answered locally with one `-32600` error per
  request (MCP removed batching in 2025-06-18; the server rejects batches without running them),
  instead of being forwarded — re-sent after a post-send failure — with its reply dropped; a blank
  `VICTAURI_APP=` / `--app ""` counts as unset (it selected an app named "" and every call said
  "backend not reachable"); a client's JSON-RPC *response* is never answered with an invented
  error; a tool call whose SSE response dies mid-stream now says it may already have run (it said
  "empty or non-JSON response").
- victauri-test: JUnit XML could contain characters XML 1.0 forbids (an ANSI escape in a page's
  console error made the whole report unparseable); they are replaced and tab/LF/CR are kept as
  character references. Page text in `verify()` check details, `assert_all_passed` panics and
  Locator errors goes through the same terminal sanitizer as the smoke summary, so it cannot drive
  the terminal or start a `::error` workflow command in a CI log.
- VS Code extension (released separately): it no longer re-sends the Bearer token to a port its app
  no longer owns (discovery is re-checked before every token-bearing request), and refresh polls
  cannot overlap.

### Round 5b — every remaining Low fixed before release

Round 5 closed its Mediums but listed ~35 Low findings from its six lenses. All of them are fixed
here (still 0.9.0), each with a test that failed first; behavior changes are in MIGRATION.md.

**Tools**

- `verify_state`, `assert_semantic` and `wait_for` (`expression`) accept a trailing `;` or
  `// comment` and multi-line expressions; a `wait_for` expression that does not parse fails at once
  instead of polling until its timeout. An expression that evaluates to `undefined` reads as `null`
  (it failed with "not valid JSON"). `wait_for` `timeout_ms: 0` checks once, immediately (the page
  treated 0 as its 10 s default and the call failed as "eval timed out").
- **Refused page actions are tool errors:** `interact`, `input`, `inspect` and `route add` report a
  page refusal (covered, disabled, hidden, detached, not fillable, unknown ref, invalid rule) as
  `isError` with the reason and a `[hint: …]`, instead of a successful `{ok:false}` result.
- `logs slow_ipc` honours `webview_label`; `explain diff` reports the real call count and each
  command once (a consecutive-only dedup double-listed interleaved commands).

**Plugin core, data access and threading**

- Plugin setup that runs off the main thread (a plugin registered at runtime from a background
  thread via `AppHandle::plugin`) now records the real main thread and installs its handle there;
  every webview/window tool used to fail with "main-thread app handle is not installed".
- Page-callable IPC queries are bounded: `victauri_get_ipc_log` returns the newest 100 calls by
  default (max 1000), and ghost detection / IPC integrity no longer copy the whole event log on the
  UI thread (14–17 ms → 0.1–3 ms on a 10,000-call log).
- `query_db` runs only SQLite built-ins, SQLite's own FTS/R-Tree/Geopoly functions and functions
  registered as deterministic; other app-registered functions are refused by name, and
  `load_extension` is never allowed. **Also fixed: R-Tree tables could not be read through
  `query_db` at all** (the authorizer refused the statements R-Tree prepares when it connects).
- `db_health` never runs app-registered virtual-table code: when such a module is registered and
  the file may contain virtual tables, `quick_check` runs per ordinary table
  (`integrity_check_kind: "quick_check (per table)"`, new `integrity_check_note`).
- An eval result is accepted only from the window it was sent to.
- Redaction covers URL credential parameters (`access_token`, `api_key`, `sig`, …), sensitive keys
  in JSON nested inside strings, JSON embedded in text, and truncated JSON; the remaining limits
  are listed in the security docs.
- The request-head deadline (also the idle keep-alive timeout) is 10 s instead of 30 s, and every
  Victauri HTTP client drops pooled connections after 5 s, so a pooled connection is never reused
  just as the server closes it.
- `probe` / `on_ready` docs state which thread they run on and that they must not touch Tauri
  handles; the main-thread round trip documents its real ~2× timeout worst case.

**Injected bridge**

- `css inject`'s remote-URL check is allowlist-based on a real CSS tokenizer: in a URL position only
  `data:` or a scheme-less, non-`//` reference passes (`url(https:evil/x)`, `http:/evil`,
  `image-set("//evil")` and escaped variants used to pass), and a `/*` inside a string can no longer
  hide a following remote `url()`.
- The animation scrub/sample helpers moved behind the per-process agent key (page script could
  erase or replace a sweep recording).
- Route rules match every spelling of a request (relative, absolute, `URL`, `Request`, XHR);
  a route glob's behaviour is documented.
- A reused XHR gets one network-log entry per request (later requests rewrote earlier entries; a
  re-`open()` mid-flight left a `pending` entry that wedged `network_idle`); `fetch()` with no
  arguments rejects natively; logged URLs over 2048 characters are stored cut (large `data:` URLs
  pinned up to 1000× their size); captured IPC bodies and the in-app `victauri_eval_js` /
  `victauri_dom_snapshot` commands use the init-time JSON functions, so a page `toJSON` or a
  replaced `JSON.stringify` cannot forge their results or hang them.

**Clients and discovery**

- The CLI bridge handles requests concurrently (a long `tools/call` no longer delays `ping`,
  parallel calls or `notifications/cancelled`; up to 32 in flight; one backend handshake), still
  never re-sending a possibly-delivered call.
- The bridge confirms the app's `/info` identity for `--app` before forwarding, refuses
  `VICTAURI_PORT` combined with a selector naming a different app (also in `victauri-test`/CLI
  discovery), and uses victauri-test's hardened liveness check on Unix (never a bare `PATH` lookup).
- Windows discovery readers (CLI/bridge, `victauri-test`, watchdog, VS Code) trust a discovery
  folder only if the current user owns it (or `BUILTIN\Administrators` with the user a member): an
  entry planted on a shared `TEMP` (e.g. MSYS2's `C:\msys64\tmp`) used to be trusted.
- On Unix, when `/tmp/victauri-<uid>` is unusable (another user created it first — a discovery
  denial of service), the plugin registers under `$XDG_STATE_HOME/victauri`
  (`~/.local/state/victauri`) and every reader scans it.
- `victauri doctor` exits 1 when a check fails; `init` prints plain paths (no `\\?\`) and its
  suggested `.mcp.json` snippet includes `--app`; the smoke suite never stops a recording it did
  not start (the check is reported skipped); IPC checkpoints are `u64` (they truncated on 32-bit —
  see MIGRATION); the 401 hint names the real token locations; `TestError` display neutralizes
  page-derived text (control characters, `::` workflow commands) while keeping line breaks.

**Tests, CI and docs**

- Eight timing-sensitive tests made deterministic (dispatch-gate, probe, file-read, rate-limiter,
  lock-wait and db_health tests now synchronize or count instead of racing wall-clock bounds);
  checked by running each 20–30× under full CPU oversubscription.
- The `rusqlite-range` CI job fails if the update did not actually reach rusqlite 0.40.x; the
  getting-started guide says the 1.88 MSRV is Victauri's own and that a fresh tauri 2.12 tree needs
  Rust 1.90; stale `<temp>/victauri/<pid>/token` paths and a "token is printed to the log" claim
  (it never is) corrected in the rustdoc.

## [0.8.8] - 2026-08-12

The MCP-infrastructure release: the embedded server jumps two SDK major versions
(rmcp 1.5.0 → 3.1.2) and speaks the sessionless MCP `2026-07-28` protocol natively while staying
fully backward compatible with every legacy revision (`2024-11-05` … `2025-06-18`). Verified
end-to-end inside live 4DA (protocol probes 8/8, all 35 tools live, 156-reload soak with zero
errors, 165-test dogfood suite) and adversarially re-swept before release. `cargo semver-checks`
vs 0.8.7: no semver update required — `^0.8` consumers pick it up automatically.

### Fixed

- **Host-process heap corruption on Linux/WebKitGTK under concurrent introspection.** Several of
  Victauri's main-thread round trips in flight at once corrupt the process heap, and glibc aborts
  the host app (`malloc(): unaligned tcache chunk detected` / `corrupted double-linked list`).
  `bridge.rs` now serializes the round trip through a single dispatch lock. The deadline covers the
  wait for that lock, so serializing cannot stack N callers into N × the timeout when the UI wedges
  — each caller still gives up after the same 10s total as before.

  This is a **long-standing bug, not new in 0.8.8**: the pre-rmcp-3.1.2 tree reproduces it at the
  same rate, so every earlier 0.8.x is affected. It was found while investigating an intermittent
  CI failure of the `webview_reload_during_introspection_is_safe` E2E test, and the investigation
  overturned the assumed cause on every point:

  | Hypothesis | Measured |
  |---|---|
  | Caused by webview reloads | **No** — reload-hammering alone: 0/4 deaths; introspection with no reload at all: 4/4 |
  | Caused by request volume | **No** — one unthrottled loop, same total calls: 0/4; three concurrent loops: 5/8 |
  | Caused by the HTTP/tokio layer | **No** — a tool touching no webview (`get_memory_stats`) at the same concurrency: 0/5 |
  | Caused by rmcp 3.1.2 | **No** — the pre-rmcp tree died 6/8 vs 5/8 for the current tree |
  | Fixed by locking the dispatch alone | **No** — still 4/8; what matters is round trips *in flight*, not how the message is posted |
  | Fixed by serializing the whole round trip | **Yes** — 0/28 |

  Serializing costs effectively nothing: the closures already execute one at a time on the single
  main thread, so this only stops several round trips being in flight around it.

- **A regression test that actually reproduces it** (`concurrent_window_introspection_is_heap_safe`).
  The two existing host-crash tests both call `eval_js` inside their hot loop; an eval is a full JS
  round trip (~10-30ms), which paced them to ~100 ops/sec and never built up enough concurrent
  round trips to trip the corruption. The new test calls only the fast window ops, with nothing to
  throttle it. Tuned by measurement rather than guessed: at 4 concurrent tasks the unfixed build
  survived 4/4, at 12 it died 2/4 with `SIGABRT` while the fixed build passed 6/6.
- **CI now captures the demo app's stderr and prints it when the E2E job fails.** The app's output
  was previously discarded, so a dead host surfaced only as "connection refused" with the actual
  glibc abort message lost — the direct reason this crash went undiagnosed across several releases.
- **`victauri-test`: IPC checkpoints survive the log's sliding-window cap.** `create_ipc_checkpoint`
  snapshotted the IPC log *length* and `ipc_calls_since` did `skip(length)` — but the server's log
  tools return a capped sliding window of the newest entries (default 100), so on any app with more
  than ~100 logged IPC calls the checkpoint equalled the window size and `calls_since` was silently
  ALWAYS empty (found live on 4DA during the rmcp 3.1.2 verification: every canary assertion in its
  dogfood suite failed). The checkpoint is now the newest entry `timestamp` (epoch ms) and
  `calls_since` filters by it with a 1000-entry read — immune to the window's position. Method
  signatures unchanged; verified live (the two failing 4DA dogfood tests pass with the fix, plus two
  new mock-server regression tests).
- **`victauri-test`: IPC checkpoints can no longer miss a call sharing the checkpoint's
  millisecond** (found by the pre-release GPT-5.5 adversarial audit). `ipc_calls_since` filters
  with a strict `timestamp > checkpoint`, so a call logged in the same millisecond immediately
  after `create_ipc_checkpoint` returned was silently invisible. The checkpoint now waits until
  the local clock has advanced past the checkpoint millisecond before returning (bounded at 5 ms
  against clock skew), so calls made after the checkpoint cannot share the boundary timestamp.
  Regression test pins the same-ms boundary; a second new test pins Bearer-auth enforcement on
  the `2026-07-28` `server/discover` lifecycle method for stateless MCP.

### Changed

- **MCP infrastructure upgraded to rmcp 3.1.2 (MCP protocol `2026-07-28`).** The embedded MCP
  server jumps two SDK major versions (1.5.0 → 3.1.2) and now speaks the sessionless MCP
  `2026-07-28` revision natively while remaining fully backward compatible with every legacy
  protocol version (`2025-06-18`, `2025-03-26`, `2024-11-05`): `initialize`-based clients keep
  negotiating their own version, the constant `Mcp-Session-Id: stateless` backfill for old strict
  CLIs is unchanged, the stateful legacy-session transport (`build_app_stateful`) still mints real
  sessions for legacy clients, and the sessionless REST API is untouched. All 0.8.4 stateless-422
  guard tests pass unchanged on the new SDK. New-protocol (`2026-07-28`) clients are always served
  statelessly per SEP-2567 — the wedge class the stateless default was built to avoid is now
  removed at the protocol level itself.
- **`tools/list` / `resources/list` now carry SEP-2549 cache hints** (`ttlMs: 300000`,
  `cacheScope: "private"`), letting clients cache the static tool/resource lists instead of
  re-fetching. rmcp strips the `2026-07-28` `resultType` discriminator when answering legacy peers;
  the `ttlMs`/`cacheScope` fields do reach legacy clients as extra result fields, which MCP result
  schemas (and every known client, including our own CLI/test clients) ignore. A regression test
  pins this exact wire behavior.
- Internal content-model migration (`Content`/`RawContent` → `ContentBlock`, `RawResource` →
  `Resource`, MRTR-aware `CallToolResponse`/`ReadResourceResponse` handler returns). No public
  Rust API change — `cargo semver-checks` against the published 0.8.7 baseline reports no semver
  update required, so consumers on `victauri-plugin = "0.8"` pick this up automatically.

## [0.8.7] - 2026-07-13

A `victauri-cli`-only release (the plugin and other crates are unchanged): the `victauri bridge`
stdio proxy now connects in a fresh terminal even when the app isn't running yet, and the change was
hardened through an internal three-lens red-team, an external GPT adversarial audit, and a two-lens
round-2 verification before shipping.

### Security (external GPT adversarial audit round)

- **The bridge re-resolves the trusted backend on every forwarded request** instead of reusing a
  cached `(port, token)`. Previously, after the app shut down (its discovery entry gone), a
  subsequent tool call could POST the cached Bearer token to whatever process had since bound the
  freed port — an attacker could receive the token and relay forged tool results. The token is now
  only ever sent to a currently-live, trust-checked, identity-matched discovery entry; the poller
  also drops the cached connection/session when the backend goes away. Regression test added.
- **Malformed/empty successful backend responses can no longer corrupt the stream or hang the
  client.** A non-SSE `2xx` body is relayed only if it is valid JSON, and a request that yields no
  payload (empty/non-JSON `2xx`, or `202`) gets a synthesized JSON-RPC error for its id instead of
  hanging.
- **`tools/list_changed` can no longer precede the initialize response.** The "ready for
  notifications" flag is now set on the client's `notifications/initialized` ack, not when the bridge
  answers `initialize`. A round-2 pass found the ack could then miss a backend-up edge that occurred
  during the handshake window, so the ack handler now emits the refresh once if the backend is
  already up.
- **A non-SSE `2xx` body is relayed as compact single-line JSON**, not verbatim — a valid but
  pretty-printed body can no longer be split across stdout lines and break a newline-delimited client
  (round-2 follow-up; the SSE path already had this rigor).

### Hardened (pre-release adversarial audit of the bridge cold-start change)

- **The availability poller is now the sole owner of the "backend up" state**, so a tool call
  that reconnects inside the 1.5s poll window can no longer silently consume the down→up edge and
  leave the client stuck on the baked fallback tool list — `tools/list_changed` always fires on the
  real transition.
- **stdin is read on a dedicated OS thread** feeding an async channel, so the blocking read never
  parks a tokio worker; the poller (and thus auto-go-live) now works even on a single-vCPU host.
- **The poller no longer emits notifications before the client's `initialize`**, and backs off to a
  slower cadence once the backend is up (no needless `tasklist`/`ps` probe every 1.5s all session).
- **The local `initialize` no longer advertises `resources.subscribe`** — mirroring the plugin,
  which deliberately omits it (no server-initiated push exists), so a client can't subscribe and
  wait forever.
- **The backend MCP lifecycle is completed for stateful servers**: after the bridge's backend
  handshake it replays `notifications/initialized` to the backend.
- **`ps`/`tasklist`/`kill` are invoked by absolute path** (System32 / `/bin` / `/usr/bin`), not via
  `PATH`, closing a PATH-hijack surface the poller would otherwise exercise continuously.
- **Mutex locks recover from poisoning** instead of cascading a single panic into the death of the
  bridge (or, silently, the reconnect poller); a `202` response to a request no longer leaves the
  client's id hanging.
- Swept the vestigial `--wait` from README / MIGRATION / getting-started examples.

### Fixed

- **`victauri bridge` no longer fails to connect in a fresh terminal when the app isn't running
  yet (the cold-start guarantee).** Victauri's MCP server is embedded inside the Tauri app, so it
  only exists while the app runs. The bridge used to discover the backend *before* answering the
  MCP `initialize` handshake, so with no app running it blocked — and the host (Claude Code) aborts
  at its 30s connection timeout. The result: **every fresh terminal opened before the app started
  reported `MCP server "victauri" connection timed out after 30000ms`.** The bridge now answers
  `initialize` (and `tools/list`) **locally**, so the MCP server always appears connected with its
  full tool surface, whether or not an app is running. Only actual tool *calls* require a live
  backend; when none is running they return a clear, actionable "backend not reachable — start the
  app" error instead of hanging.

### Added

- **The bridge auto-connects the moment the app comes up — no `/mcp` reconnect.** A background
  availability poller watches for the backend and, on a down→up transition, emits
  `notifications/tools/list_changed` (+ `resources/list_changed`), so the client refreshes from the
  baked fallback tool list to the live, version-accurate one automatically. While the app is down,
  `tools/list` serves a baked fallback (all tool names + descriptions, extracted from the plugin's
  `#[tool]` annotations) so an agent still sees the full surface.

### Changed

- **Discovery is now cheap even with many stale discovery directories.** Liveness is snapshotted in
  ONE OS call (`tasklist`/`ps`) per scan instead of one process spawn per directory, and dead-PID
  entries are filtered before any HTTP `/health` probe; the probe itself now has a tight connect
  timeout so a closed/filtered stale port can't stall a scan. A cold-start scan with dozens of stale
  dirs completes in well under a second (previously seconds).
- **`victauri init` no longer writes `--wait` into `.mcp.json`.** The flag is now a no-op (the
  handshake never blocks) and is still accepted so existing configs keep working. The generated
  `CLAUDE.md` guidance now tells agents the server connects even before the app is running, and that
  a "backend unreachable" tool error means "start the app", not "switch to CDP".

## [0.8.6] - 2026-07-08

Security-focused release prep for the repo-local local pre-push gate. No public Rust API change and
no runtime plugin behavior change for Victauri users; the hardened files are repo developer tooling and
are not included in the published crates.

### Security

- **Closed a tracked `core.hooksPath` bypass in the gate installer.** If a maintainer had configured
  `core.hooksPath=.githooks`, the installer wrote its verifier into the tracked `.githooks/pre-push`
  file itself. A hostile branch could then replace that tracked hook and execute on `git push` before
  any integrity check ran. The installer now refuses to install when Git's active `pre-push` hook path
  is tracked by the repo, preserving the invariant that the verifier lives only in untracked hook
  storage.
- **Fixed Windows-native `core.hooksPath` normalization under Linux/WSL-style bash.** Git can report
  a configured `D:\...\hooks` path as a repo-prefixed pseudo-path when that config is read by Linux Git
  from a mounted Windows checkout. The installer now normalizes Windows drive paths for the active shell
  before writing or asserting the hook location, preventing false-success installs into a path Git will
  not execute.
- **Expanded the integrity pin set for gate tooling.** The installed verifier now pins
  `.githooks/pre-push`, `.gate/gate.json`, `tools/install-gate.sh`, and
  `tools/test-install-gate.sh`, so the local gate cannot run a branch-modified helper script through a
  fixed `gate.json` command.
- **Retained the unconditional `.gate/gate.json` absent sentinel from the round-2 release candidate.**
  A branch that adds `gate.json` after install still reads as drift and fails closed.

### Added

- **`tools/test-install-gate.sh` regression harness.** Covers default-hook drift, add-after-install
  `gate.json`, tracked `.githooks` refusal, Windows-native hook path normalization, relative custom
  hooks, and Husky-v9 `.husky/_` hooks. The local gate now includes this cheap installer harness
  before the Rust fmt/clippy/test jobs.

### Fixed

- **Cleared `RUSTSEC-2026-0204` in the lockfile** by bumping `crossbeam-epoch` from `0.9.18` to
  `0.9.20`. The dependency is reached through Criterion benchmarks/dev-dependencies, not Victauri
  runtime code.

## [0.8.5] - 2026-06-20

A "fix all known issues before release" pass: ships the `victauri check` tool-count fix that landed
after 0.8.4 was cut, plus a thorough documentation correctness + honesty sweep (two audit agents,
every finding verified against the live code). No public Rust API change.

### Fixed

- **`victauri check` no longer prints `Tools:  ?`.** `get_plugin_info` reports the tool count nested
  at `tools.total`, but `cmd_check` read a flat `tool_count` / bare-numeric `tools` — both miss, so it
  always showed `?`. Extracted a tested `parse_tool_count` (reads `tools.total`, with the legacy shapes
  as fallbacks); 2 unit tests. (Crates: `victauri-cli`.)
- **Documentation code examples that would panic or not compile.** mdbook examples aren't doctested, so
  several had drifted from the API:
  - **Panicking:** `detect_ghost_commands` results were indexed by non-existent keys (`ghost_commands`,
    `ghosts`) then `.as_array().unwrap()` — corrected to `confirmed_ghosts` (README, `testing.md`,
    `testing-tauri-apps.md`).
  - **Won't compile:** `eval_js` REST param `expression` → `code`; the standalone `assert_json_*`
    helpers are synchronous and take `&Value` (were shown as awaited client methods);
    `assert_windows_exist()` takes no args; `assert_dom_complete_under` takes a `Duration`;
    `smoke_test()` / `smoke_test_with_config(cfg)` arity, `SmokeConfig.max_dom_complete_ms` (not
    `max_load_ms`), `SmokeReport::passed_count()/total_count()` (not `.passed`/`.total`);
    `client.checkpoint` / `events_between` / `eval_js_in` / `register_command` don't exist (use the
    `recording` tool / `dom_snapshot_for` / a `webview_label` field / `.commands(&[…])`); every
    `.build()` returns a `Result` (config snippets now `.unwrap()`).
  - **Reference-table fixes:** `query_db` and `check_ipc_integrity` return-key lists corrected to match
    the real output shapes.

### Changed

- **Honest public claims.** "the IPC history has no `eval_js` equivalent" was false (the IPC log is
  derived from the page's own `fetch` traffic) — reframed so the database and command registry are the
  AppHandle-only items, and the IPC log is noted as sharing the webview's fate. "a CDP-class tool can't
  attach at all" on WKWebView/WebKitGTK softened to the accurate "no Chrome DevTools Protocol surface"
  (those engines have their own, separate remote-inspector protocols). The registry-enumeration claim
  now notes it covers the `#[inspectable]` subset plus IPC-log mining. (Supersedes PR #17.)

### Security

Pre-publish adversarial-audit hardening (four red-team passes; no Critical/High found; all changes
internal, no public API or behavior change for normal callers):

- **DNS-rebinding `Host` guard tightened.** `is_localhost_host` rejected a bracketed-IPv6 prefix that
  smuggled a non-localhost authority (`[::1].evil.com`), and accepted any `:`-suffix without validating
  it (`localhost:notaport`, `[::1]:garbage`). It now requires the port to parse as a `u16` and matches
  `localhost` case-insensitively. (Defense-in-depth: the Origin guard already blocked the browser path.)
- **`/health` is now rate-limited.** It was registered after the rate-limit layer (axum applies a layer
  only to routes registered before it), so it was un-throttled; it is now covered while staying
  auth-exempt for liveness probes.
- **`query_db` absolute-path branch opens the canonical validated path** (it previously opened the
  caller's literal path — an asymmetry with the relative branch — narrowing a validate/open TOCTOU).
- **Windows discovery directory: the shared root is ownership-checked before the per-PID directory is
  created**, mirroring the Unix parent-ownership check — defeating a pre-planted/owned shared-root swap
  on a multi-user `TEMP`.
- **Docs/CI honesty + correctness:** redaction reframed as a best-effort lint (not a security boundary);
  "backend tools are read-only" scoped to the introspection tools (`invoke_command` can mutate); the
  Open VSX publish step's always-false `if:` fixed; a drifted CI toolchain pin aligned.

## [0.8.4] - 2026-06-20

CLI↔plugin **version-skew** compatibility fix, driven by an in-the-wild session that drove a live
Tauri app through Victauri. An **old `victauri` CLI (0.5.6)** built for the pre-stateless *stateful*
server aborted the MCP handshake against a **0.8.x stateless** plugin with the cryptic
`no mcp-session-id header` — while wrongly blaming a not-running app (it was running). The cliff is
client-side and old binaries cannot be patched, so the fix is server-side. Additive and semver-clean
(a backfilled response header + clearer diagnostics — no API or output-schema change).

### Fixed

- **Stateless MCP now backfills a constant `Mcp-Session-Id` for old/strict clients.** rmcp's stateless
  Streamable-HTTP transport never emits an `Mcp-Session-Id`; a strict client built for the stateful
  server treats its absence as a fatal handshake error. The `/mcp` route (stateless mode only) now
  emits a fixed sentinel `Mcp-Session-Id: stateless`. It is never validated server-side, so it can
  never go stale → the `422 "expected initialize request"` wedge that stateless mode exists to prevent
  cannot return. Clients may ignore or echo the extra header; both paths are supported. Scoped to
  `/mcp` via a per-route layer, so `/api/tools`, `/info`, and `/health` are unaffected.
- **`victauri doctor` now counts CLI↔plugin version-skew warnings in its summary.** The warning already
  printed, but the final pass/warn/fail counts under-reported it. The connection helper also avoids
  classifying unrelated generic "session" errors as version skew unless the error names the MCP
  handshake symptoms (`Mcp-Session-Id`, `expected initialize request`, or an initialize-time 422).
- **The `victauri-test` GitHub Action now tolerates cold webview startup.** Its `check: true`
  diagnostics retry only while `victauri check` reports the known JS-bridge-not-ready class, so Linux
  WebKit can finish loading after `/health` is already green without masking unrelated failures. The
  action's default `victauri-version` is also version-synced to `0.8.4`.

### Added

- **`victauri check` / `doctor` warn loudly on CLI↔plugin version skew.** When the CLI's own
  `major.minor` differs from the running plugin's, both commands print a non-fatal warning naming the
  cryptic symptom (`no mcp-session-id header`) and the one-line fix (`cargo install victauri-cli
  --force`), including the OS-specific command to kill the stale `victauri bridge` proxy processes that
  hold the on-PATH binary locked during reinstall ("Access is denied" / "Text file busy").
- **Connection-failure diagnostics now match the real cause.** A `401`/`Unauthorized` (auth is on by
  default) and a version-skew handshake failure previously both surfaced as the generic "is your app
  running?" while the app *was* running. `victauri check` now classifies the failure and points at auth
  (discovery token / `VICTAURI_AUTH_TOKEN` / `auth_disabled()`) or a CLI upgrade accordingly.
- **Compatibility guard tests now cover the strict-client path directly.** The stateless transport
  tests prove the `initialize` response carries `Mcp-Session-Id: stateless`, an echoed compat id works
  through `notifications/initialized` and a later tool call, bogus session ids still never 422, auth
  remains enforced, and the compat header does not leak to `/api/tools`, `/info`, or `/health`.

### Changed

- **`bridge not responding` errors now name the page-not-loaded case.** A dev-server
  connection-refused or a blank error page has no JS bridge, so `dom_snapshot` / `eval_js` / console
  tools correctly fail — the message now says exactly that and points at the `screenshot` tool, which
  works regardless of page JS (it is what cracked the in-the-wild white-screen diagnosis).

## [0.8.3] - 2026-06-16

In-the-wild fixes from a live 4DA analysis session driven **entirely through the Victauri
bridge** (REST `/api/tools`, no CDP/Playwright): a full morning-brief + preemption review on
the running app. The 0.8.2 host-crash fix held (bridge enabled, no `VICTAURI_DISABLE`, no
crash). Two genuine, generic friction points surfaced; both fixed here, then hardened by a
GPT-5.5 adversarial audit (which confirmed the omitted-label gap below and found no `query_db`
security regression). Additive and semver-clean (a serde alias + a pre-capture visibility
resolution — no output-schema change).

### Fixed

- **`screenshot` of a non-visible window no longer returns a stale/wrong image silently.** A
  native screenshot captures the on-screen surface; a hidden window has none, so the OS capture
  path (PrintWindow / `CGWindowListCreateImage`) yields stale, empty, or *another window's*
  pixels with no error — and an agent cannot tell a wrong image from a right one. Two paths are
  fixed: **(1)** an explicitly-requested hidden window (e.g. 4DA's hidden `briefing` panel
  returned the *main* window's pixels) now returns a clear, actionable error; **(2, GPT audit
  P2)** `screenshot {}` with **no label** previously resolved through `find_window(None)`, which
  prefers `"main"` *unconditionally* — so an app that hides main but leaves a secondary window
  visible captured hidden main. The tool now resolves its own visible target (prefer a visible
  `main`, else the first visible window, else a clear "no visible window to capture" error) and
  passes it explicitly to the OS-handle lookup. `find_window` itself is unchanged — other callers
  (e.g. `eval_js`) may legitimately target a hidden window.

### Changed

- **`query_db` accepts `sql` as an alias for the `query` field.** Passing the intuitive `sql`
  key previously failed with an opaque HTTP 400 and no hint that the field is named `query`. The
  alias removes the paper-cut; the tool description now states the field name explicitly.

## [0.8.2] - 2026-06-15

### Fixed

- **Host-process crash under webview reload — the real fix.** 0.8.1's main-thread dispatcher
  *reduced* but did **not eliminate** the crash: it is a Tauri-runtime `Rc<Webview>` use-after-free
  (`STATUS_*_BUFFER_OVERRUN`) that fires when an IPC request hits `tauri::ipc::protocol::get`
  **during a webview reload** (HMR / navigation, preceded by Tauri's "app reloaded while running an
  async op" warnings). Victauri does not cause that Tauri race, but it **amplified** it: the
  background event-drain loop eval'd `getEventStream` in *every window every second* — each eval
  injects JS that calls back over IPC (`victauri_eval_callback`) — so a multi-window app saw a
  constant stream of IPC requests, forever, even when idle, every one of which is a chance to land
  in a reload window. (0.7.11 drained only the default window ≈ 1/sec and was effectively clean;
  0.8.0 made it per-window ≈ N/sec and crashed every few cycles.) **0.8.2 gates the drain loop on an
  active time-travel recording**, so idle introspection produces zero background eval-callback churn
  — removing the dominant amplifier. New regression test reloads the webview while introspecting
  concurrently (the actual trigger the 0.8.1 test failed to exercise).

### Changed

- **`explain` and the JS-event side of `event_bus` now reflect events only while a recording is
  active.** Continuous passive event capture was inseparable from the constant IPC churn above, so it
  is now tied to `recording start` (its natural scope as a session-narration tool). `event_bus`'s
  native Tauri window/lifecycle events are unaffected and always captured.

## [0.8.1] - 2026-06-14

### Fixed

- **Window-target param is no longer silently ignored.** `eval_js`/`snapshot`/etc. accept a
  `webview_label`; `screenshot`/window-management accept a `window_label`. An agent that passed the
  intuitive `window` (or the *other* tool's spelling) hit a serde unknown-field drop → `None` → the call
  always landed on the MAIN window, so multi-window apps (e.g. 4DA's briefing/notification windows) still
  needed CDP. Every webview/window tool now accepts `window`, `window_label`, and `webview_label`
  interchangeably (`#[serde(alias = …)]`, backward-compatible — output schemas unchanged). Found in the
  2026-06-14 live 4DA dogfood of 0.8.0. Regression tests cover `eval_js`, `snapshot`, and `screenshot`.
- **Database introspection is now bounded and root-contained.** `introspect db_health` no longer
  accepts relative `../` escapes or redirecting filesystem entries outside configured roots, no
  longer executes the side-effecting `wal_checkpoint` PRAGMA, and safely quotes arbitrary SQLite
  table names. `query_db` now runs on a blocking worker with a real CPU deadline plus cell/result
  byte caps; `db_health` has the same deadline and a bounded table listing. Exact-`max_rows` results
  are no longer falsely marked truncated.
- **All MCP and plugin-command webview/window access now stays on Tauri's main thread.** Background
  access to `AppHandle::webview_windows()` could race Tauri's non-atomic webview handle storage and
  crash the host process under concurrent real IPC. A shared main-thread dispatcher now covers
  eval, state/list, native handles, and window-management operations, with a live stress regression.
  The dispatcher also runs its closure under `catch_unwind`, so a panic on the UI thread becomes an
  error instead of aborting the host process (and the caller fails fast rather than waiting out the
  timeout).
- **Pure Wayland screenshots fail safely instead of capturing the full desktop.** Linux X11 and
  XWayland retain per-window capture; when that path is unavailable Victauri now returns an
  actionable error rather than leaking unrelated windows through the old `grim` fallback.
- **Consumer CI examples no longer track mutable `main`.** README/docs now reference
  `4DA-Systems/victauri/.github/actions/victauri-test@v0.8.1`, matching the already-pinned
  generator and composite action.
- **Adversarial-audit hardening (concurrency + filesystem).** From a deep pre-publish audit: the
  main-thread dispatcher uses `block_in_place` so blocking on the UI reply never starves the embedded
  server's runtime workers, and skips a mutation whose caller already timed out (no "spontaneous"
  window change after a reported failure). The `query_db`/`db_health` CPU deadline is now a hard
  wall-clock interrupt (the opcode-sampling progress handler under-counts a single long scan).
  `read_app_file` does its file IO on a blocking worker and opens the canonical validated path (a
  swapped FIFO can't stall the executor, and the open matches what containment approved). Trusted
  (OS-level) native input no longer blocks a runtime worker.

## [0.8.0] - 2026-06-14

Driven by the scale-gauntlet cross-engine net and an exhaustive live sweep of 4DA
(379 commands, 747 MB SQLite), then **validated end-to-end against 4DA rebuilt from
source** (every fix proven inside the live process), and hardened by a GPT-5.5 adversarial
audit before release.

**Breaking (minor-version bump under 0.x).** The tool-OUTPUT schemas and runtime behaviour
are backward-compatible — agents/MCP clients need no change. The break is a Rust public-API
cleanup: internal MCP protocol types are no longer re-exported, so a path-dependency on
`victauri-plugin` must move from `"0.7"` to `"0.8"`. See MIGRATION.md.

### Changed (breaking)

- **MCP tool *parameter* types are no longer public API.** The `*Params` / action enums
  (e.g. `IntrospectAction`, `EvalJsParams`) were re-exported from `victauri_plugin::mcp::*`;
  they are an internal protocol surface deserialized from JSON, used only by this crate's
  private tool methods, and they change every release. They are now `pub(crate)`, so adding
  a tool action or field is no longer a (mechanical) breaking change and `cargo
  semver-checks` stays meaningful for the plugin. No consumer used these types.
- **`introspection::TimingSamples` is now crate-private** and the unbounded `pub samples:
  Vec<Duration>` field is gone — replaced by a bounded ring buffer (fixes an unbounded
  per-command memory growth). `CommandTimings` and the other `introspection` types consumers
  actually use remain public.
- Consumers: bump the dependency requirement `victauri-plugin = "0.7"` → `"0.8"` (and
  `victauri-test`). Nothing else changes.

### Added

- **`introspect command_catalog`** — mines the live IPC log for each command's argument
  and result *shapes* (inferred in JS so response bodies never leave the webview), merged
  with the `#[inspectable]` registry. Gives an agent real call/return schemas even when
  the app does not use `#[inspectable]` (where `get_registry` returns names with null
  schemas). Observed commands carry `call_count` / `error_count` / `last_status` plus
  inferred `arg_shape` / `result_shape`; registry-only commands appear as `observed:false`.
  `get_registry`'s description now points to it. (Live on 4DA: 34 observed commands with
  real nested schemas.)

### Fixed

- **Cross-engine bridge correctness (WebKit).** Fixed Chromium/`WebView2`-only JS-bridge
  assumptions that were silently wrong on `WKWebView` (macOS) / WebKitGTK (Linux): the IPC
  scheme (`ipc://` vs `http://ipc.localhost`) and the perf APIs (`performance.memory` /
  longtask / paint). A new cross-engine gauntlet (`examples/gauntlet-app` + battery) is a
  **required CI gate on Linux and macOS** to prevent regressions.
- **Bridge resilience.** The liveness probe now runs before every eval, including the
  **default (unlabeled) window** — previously only labeled windows were proactively
  probed, so the most common path hung the full eval timeout (~30 s) on first contact with
  a reloaded/unready bridge. It now fails fast (~2 s) with a clear message. A hard
  pending-eval capacity check runs **before** the probe.
- **Database reachability.** Relative `db_search_paths` (e.g. `../data`) now resolve
  against the launch CWD **and every executable ancestor**, so `query_db` /
  `introspect db_health` find the database regardless of the directory the app was launched
  from (binaries usually run from `target/debug/`). Live-proven: reached the 4DA database
  from a `target/debug` CWD that defeats the old CWD-only resolution.
- **Three correctness-under-load defects** surfaced by the robustness battery.

### Security

- **`introspect command_catalog` is gated per-action.** It maps to the
  `introspect.command_catalog` capability (FullControl-only, like its sibling introspection
  actions) and is pinned in the exhaustive `AUTHZ_SPEC` test, so
  `disabled_tools: ["introspect.command_catalog"]` is honored — closing a per-action
  authorization gap (the action would otherwise fall back to the bare `introspect`
  capability) before it shipped.

### Internal

- Plugin test suite ~10–15 min → ~40 s: four concurrent tests shared one stateful MCP
  session whose SSE responses stalled `resp.text()` ~300 s each; moved to per-task
  sessions. 499 plugin tests green; clippy `--all-targets` / `--no-default-features` /
  `--release -Dwarnings` / `fmt` clean across the matrix.

## [0.7.11] - 2026-06-08

Driven by a real session driving **live 4DA**'s embedded Victauri 0.7.10. Six issues
(VIC-1..6) were filed against Victauri; all are addressed here. Additive / bugfix — **no
breaking output-schema change** (Semver Checks green), so `"0.7"` consumers pick it up.

### Fixed

- **`detect_ghost_commands` is now OUTCOME-based, not a registry diff (VIC-1, core-value).**
  It used to diff frontend-invoked commands against Victauri's `#[inspectable]` registry — an
  incomplete subset of the real `tauri::generate_handler!` set (which Tauri exposes no runtime
  API to enumerate) — so every real-but-uninstrumented command (4DA's `set_language`) and every
  framework `plugin:*` builtin was reported as a ghost; 0.7.10 only added a caveat. It now keys
  on the IPC **outcome**: a command that returned success at least once **provably has a
  handler** (`verified_handlers`, never flagged — this is what excludes `set_language`); a
  command that only ever errored "not found" is a `confirmed_ghosts` entry (high confidence,
  registry-independent); `plugin:*` commands are `excluded_builtins`. The legacy `frontend_only`
  remains as a much-tighter weak-candidate tier (invoked, never succeeded, not a builtin, absent
  from the registry). Additive output fields; 5 regression tests.
- **`get_diagnostics.bridge_version` no longer drifts (VIC-2).** The JS bridge's self-reported
  version was a hand-maintained literal that the bump script find-replaced each release; it
  silently stuck at `0.7.8` through 0.7.10, so `get_diagnostics` reported a stale `bridge_version`
  on a fresh process and the startup self-check logged a false "Bridge version mismatch" every
  launch. `init_script()` now injects `env!("CARGO_PKG_VERSION")` into a placeholder, so the JS
  bridge version is **always** the crate version (matching the Rust `BRIDGE_VERSION` const) and
  cannot drift again. The bridge tests assert this equality.
- **`resolve_command` no longer returns opaque N-way ties (VIC-3).** When command metadata was
  absent, several commands tied on score and came back in arbitrary (HashMap) order. Added a
  deterministic name tiebreak plus a small name-coverage specificity bonus, so ranking degrades
  gracefully (a query word hitting the short `settings` outranks the same word buried in
  `get_app_settings_v2`).
- **`introspect event_bus` is capped (VIC-4).** It dumped the full Tauri + app event buffers (up
  to ~11k events / ~1.68 MB / tens of thousands of lines), overflowing the tool result cap. It
  now returns the newest `limit` events per category (default 100) with the true `count` and a
  `truncated` flag, and accepts `limit` / `since_ms` to scope output.
- **Clearer MCP-restart diagnostics (VIC-5).** The 422 stale-session class was already eliminated
  by 0.7.10's stateless-by-default transport, and `victauri bridge` already auto-reconnects on an
  app restart. The remaining rough edge — an opaque "server unreachable" while the app rebuilds —
  now returns an actionable message explaining the app is likely restarting and the bridge
  reconnects automatically.

### Changed

- **`invoke_command` args contract clarified (VIC-6).** Investigation confirmed the MCP and REST
  paths are identical (same `InvokeCommandParams`, same `execute_tool` dispatch and forwarding),
  so a "missing argument" via MCP but not REST is a caller passing args flat instead of nested
  under `args`. The tool/param description now states the shape explicitly
  (`{"command":"…","args":{…}}`). No behavior change.

## [0.7.10] - 2026-06-07

Driven by an in-the-wild session that drove **live 4DA** over the REST bridge and
documented five frictions. The two that were real, generic correctness bugs (verified
against HEAD, not the session summary) are fixed here — live-verified against the
demo-app and green across the full multi-platform CI incl. Live-App Proof on all three
OS. All changes are **additive / bugfix — no breaking output-schema change** (Semver
Checks green), so consumers on `"0.7"` (e.g. 4DA) pick them up with no requirement
change.

### Fixed

- **`introspect command_timings` is no longer blind to the app's real frontend IPC.**
  It only ever recorded commands driven through Victauri's own `invoke_command` tool,
  so it reported `0 profiled` while a live app made hundreds of real calls. It now
  *also* derives per-command `call_count` + min/max/avg/p95 latency from the live IPC
  log (new `ipc_traffic` field) — the figure that reflects actual usage — alongside a
  `note` making the two sources explicit. `ipc_commands_observed` is also reported.
- **`introspect coverage` no longer reports "0 invoked" on busy apps.** It eval'd the
  full `getIpcLog()` *with* request/response bodies, which exceeds the 5 MB eval-result
  cap on a heavy-traffic app → empty parse → `0 invoked` despite live traffic (the same
  busy-app failure mode fixed for `logs`/ghost-detection on 2026-05-29, which had missed
  this call site). Switched to the body-free command-name projection; added
  `ipc_calls_observed` so a zero is now diagnosable.
- **`detect_ghost_commands` no longer over-claims.** `frontend_only` means "absent from
  Victauri's `#[inspectable]` introspection registry" — a strict *subset* of the real
  `tauri::generate_handler!` set — but the docstrings and tool description claimed "no
  backend handler", so any app not fully using `#[inspectable]` (e.g. one with an empty
  registry) had every real command flagged as a ghost. Corrected the wording and added
  a purely-additive `reliability` (`none` / `low` / `high`) + plain-language `note`.

### Changed

- **`detect_ghost_commands` output is enriched (additive).** Adds `reliability` + `note`;
  the existing `frontend_only` / `registry_only` / totals fields are preserved verbatim.
- **`victauri-cli doctor`** and the **`victauri-test` `NoGhostCommands`** smoke check are
  now reliability-aware — they no longer treat `frontend_only` entries as bugs unless the
  registry is complete (`reliability: high`). (`NoGhostCommands` also had a latent
  always-passes bug — it read a `ghost_commands` key that never existed — now fixed.)
- **The MCP `/mcp` transport now runs STATELESS by default** (rmcp's default is stateful).
  Stateful mode minted an in-memory `Mcp-Session-Id` at `initialize` that dies on app
  restart / idle eviction / SSE-stream drop, after which rmcp answers `422 "expected
  initialize request"`. Because `422` is non-standard for an expired session (the spec uses
  `404`), a generic MCP client — including the agent harness that speaks rmcp directly and
  cannot use the recovering `victauri bridge` — never re-initializes and stays wedged for the
  whole run, forcing the sessionless REST API for everything. Stateless mode has no session
  to lose, so that 422 class cannot occur, and responses are returned as plain
  `application/json`. All 35 request/response tools and one-shot `resources/read` are
  unaffected. Stateless drops only the long-lived server-push SSE channel — and Victauri
  never actually implemented resource-update push (subscribe/unsubscribe only recorded
  intent; nothing emitted notifications), so no working feature is lost. The hollow
  `resources.subscribe` capability is no longer advertised. `build_app_stateful` keeps the
  stateful session transport available for clients that require the session protocol. The
  `victauri-test` client and `victauri bridge` handle either mode transparently.

### Security

- **A blank auth token no longer disables auth — the contract is now uniformly
  "auth on by default unless `auth_disabled()`".** v0.7.9 *normalized* an empty or
  whitespace `auth_token("")` / `VICTAURI_AUTH_TOKEN=""` to **no auth** (a silent
  fail-open: a botched env var or build script could turn auth off without anyone calling
  `auth_disabled()`). The plugin builder's `resolve_auth_token` now treats a blank
  configured token as *unset* and **generates a real auto-token** instead, so auth stays
  on unless the operator explicitly opts out. The CLI `victauri bridge` got the matching
  client-side fix: on the `VICTAURI_PORT` override path a blank `VICTAURI_AUTH_TOKEN` is
  treated as unset and falls through to the token discovered for that exact port, rather
  than sending an empty Bearer that would 401 every call (`normalize_env_token`). This
  reverses the v0.7.9 "empty tokens normalized to no auth" behavior noted below.
- **Discovery directory is now locked to the current user with a true owner-only DACL on
  Windows (round-4 audit #4).** The previous `icacls /inheritance:r /remove … /grant:r`
  hardening stripped inherited ACEs and the common world/group principals, but a *pre-planted
  explicit ACE for an arbitrary principal* (the auditor's example: `BUILTIN\Guests`) survived,
  because `/grant:r` replaces only the owner's ACE. Victauri now (1) **verifies the directory
  is owned by the current user** before trusting it — refusing an attacker-pre-planted dir on
  a shared `TEMP` (the Windows counterpart to the existing Unix uid check) — and (2) **replaces
  the DACL with a PROTECTED owner-only DACL** via the Win32 security API
  (`SetNamedSecurityInfoW`), so no inherited or pre-existing explicit ACE can survive. The old
  `icacls` path remains only as a logged fallback if the API call fails on an unusual
  filesystem. Applied to both the plugin server and the browser native host; proven by a test
  that plants a `Guests` ACE and asserts it is gone after the lockdown. (The plugin is
  `#[cfg(debug_assertions)]`-gated and the default per-user `TEMP` is not writable by other
  users, so the prior residual was never exploitable on a default setup — this closes it for
  non-default shared-`TEMP` layouts too.)
- **`victauri bridge` discovery now verifies directory ownership before trusting a token**
  (audit #15, read side). The bridge — the stdio MCP proxy Claude Code connects through —
  scanned `<temp>/victauri/<pid>/` and read the Bearer token after only a process-liveness
  check. On a shared-temp Unix host a local attacker could plant a fake `<pid>` directory
  (named after one of their own live processes) pointing at a server they control and
  harvest the real token (and feed forged tool results). `discover_servers` now applies the
  same `dir_is_trusted` guard `victauri-test` already used: a directory is trusted only if
  it is a real directory (not a symlink), owned by the current uid, and not group/other-
  writable. No effect on Windows (per-user temp). Found by the pre-release internal sweep.

#### Red-team audit hardening (external cross-model adversarial pass)

A cross-model (GPT/Codex) adversarial audit of the pre-release `b9fd6de` found, and this
release fixes, the following — each independently reviewed and verified against the code:

- **A4 browser channel — WebCrypto key-import hook (critical).** The MAIN-world bridge
  imported its HMAC key lazily via the page-controllable global `crypto.subtle`, with the
  raw nonce as key material — a hostile page that patched `crypto.subtle.importKey`/`sign`
  at `document_start` could steal the nonce and defeat the A4 authentication. The bridge now
  captures pristine `crypto.subtle`/`TextEncoder`/`JSON`/`Promise` references at
  `document_start` (before page scripts run) and imports the key eagerly during the nonce
  handshake. (Browser extension — EXPERIMENTAL, separate cadence.)
- **A4 command replay + signed-payload TOCTOU.** Authenticated command ids are now consumed
  before execution (a page replaying a valid command event can't repeat side effects), and the
  exact MAC'd args are snapshotted as JSON and executed as an immutable copy (the shared event
  detail was page-mutable during the async MAC verification). Mirrored in both worlds.
- **Weak nonce fallback.** Without a CSPRNG the ISOLATED relay fell back to a guessable
  `Date.now()+Math.random()` nonce; it now returns `null` and the channel fails closed.
- **Cross-port auth-token leak.** On the `VICTAURI_PORT` override path the bridge paired the
  *first* token found among any running app with the requested port — sending one app's Bearer
  token to an unrelated localhost port. Token is now matched to its exact port (`token_for_port`).
- **Unix symlink-clobber + discovery-token disclosure.** Discovery-dir setup chmod'd *through*
  a planted symlink and wrote the token through it; uid probes used symlink-following
  `fs::write`. Now refuses symlinked/untrusted paths, uses `O_EXCL` probe files, never chmods a
  symlink target, and won't `remove_dir_all` a directory it does not own. Applied across the
  plugin server, the CLI bridge, the test client, and the browser host discovery.
- **Release pipeline / supply chain.** SHA-pinned the remaining floating GitHub Actions
  (`docs.yml`, `surface-audit.yml`); added a protected `environment: release` to the npm and
  VS Code publish jobs; removed the `|| npm install` lockfile-bypass fallbacks (`npm ci`
  everywhere); switched credentialed publishes to `npx --no-install`; and the crates publish
  job now additionally `needs` the release-binary build and the packaged extension before the
  irreversible publish.

## [0.7.9] - 2026-06-07

Driven by the agent-eval A/B (`scripts/agent-eval/RESULTS.md`), which refuted the
naive "browser tools can't reach the Rust backend" thesis and surfaced the honest,
defensible one — *browser tools can **poke** a Tauri backend, but only Victauri can
**read** it safely: the database, the command registry, and the IPC history have no
`eval_js` equivalent, the backend tools run read-only and webview-independent, and on
macOS/Linux a CDP-class tool can't attach at all.*

### Added

- **`detect_ghost_commands` gains a `since_ms` time window.** Pass `since_ms` (e.g.
  `5000`) to scope ghost detection to commands invoked in the last N milliseconds —
  the non-destructive per-test pattern (invoke the suspect action, then detect). The
  eval found the session-persistent IPC ring buffer buried a true-positive ghost in
  stale probe traffic; this lets an agent get a clean signal without `logs
  {action:'clear'}` (which wipes the log for every reader). New
  `VictauriClient::detect_ghost_commands_since`. The cutoff is evaluated in the
  webview's own clock, so there's no Rust↔JS skew.

### Changed

- **Documentation honesty.** The FAQ, introduction, and project pitch no longer claim
  "Playwright sees only the browser glass" (the eval showed any `eval_js`-capable tool
  can invoke Tauri commands via `window.__TAURI_INTERNALS__.invoke`). They now lead
  with the validated *poke-vs-read-safely* thesis and the genuine moat: read-only
  safety, the no-`eval_js`-equivalent capabilities (`query_db`, registry enumeration,
  IPC history with bodies, native process state), cross-platform reach, and
  webview-independent robustness.
- **Honest release-cost claim (audit B6).** "Compiles away to nothing / zero binary
  size overhead" is corrected to **zero *runtime* cost** — the server is
  `#[cfg(debug_assertions)]`-gated so `init()` is a no-op in release, but the crate
  still compiles in (add it as a `dev-dependency` for zero binary footprint).
- **Firefox scope (audit C4):** the native-host installer registers Chromium browsers;
  the Firefox MV3 port's native-messaging manifest must be registered manually.

### Security

Response to a two-pass cross-model (GPT-5.5) adversarial audit. The keystone was a
structural authorization bypass; the rest hardens the real machine-touching surfaces
(npm, the browser native host, and CI), since the in-app plugin is a no-op in release.

- **Centralized action-level authorization (audit A3/B4 — the keystone).** The
  dispatchers gated only on the bare tool name, leaving per-action enforcement to each
  handler — so actions whose handler forgot to check (e.g. `route.clear`/`clear_all`)
  were reachable even when an operator disabled them, and the Test profile's per-action
  matrix entries were unreachable. A new `mcp::authz::canonical_capability` resolves the
  authoritative `tool.action` identity, and both the REST and MCP dispatchers gate on
  `PrivacyConfig::is_call_allowed(bare_tool, capability)` before dispatch. `recording.
  replay`/`flush` are now FullControl-only; `verify_state`/`assert_semantic` (arbitrary
  eval) are correctly removed from the Test profile. A new **negative dispatch test
  suite** proves through the real dispatch path that blocked actions cannot execute.
- **MCP resources now honor privacy (audit B1).** `read_resource`/`subscribe` applied
  redaction but no access control — a strict profile that blocked log/window reads as
  tools could still read them as resources. They now apply the same capability gate.
- **Empty auth tokens rejected (audit B2).** A `Some("")`/whitespace token enabled the
  auth middleware while reporting `auth_required: true` and accepting an empty Bearer.
  Empty tokens are normalized to "no auth" with a loud warning. **(Superseded in 0.7.10
  — see above: a blank token now generates a real auto-token instead of disabling auth,
  so the contract is uniformly "auth on by default unless `auth_disabled()`".)**
- **`query_db` PRAGMA allowlist (audit C10).** Side-effecting PRAGMAs (`wal_checkpoint`,
  `optimize`, `incremental_vacuum`) are now rejected even without an `=`, on top of the
  existing READ_ONLY open flag and write-form block.
- **Port-fallback overflow (audit C7):** `try_bind` no longer overflows `u16` when the
  preferred port is near 65535 (`checked_add`).
- **Browser native host (audit B5/C3/B9/C5):** stop logging the full bearer token (add
  a user-only discovery file); require a real extension id on install (no silent
  `EXTENSION_ID` placeholder); reap pending dispatch entries on write failure; add an
  HTTP concurrency limit; npm postinstall fails loud instead of silently exiting 0.
- **npm install no longer modifies the system without consent (audit #1):** the
  postinstall no longer auto-registers the native-messaging host (browser manifests +
  Windows registry) on every install — opt in with `VICTAURI_BROWSER_AUTO_REGISTER=1`
  or run `npx victauri-browser install <ext-id>`.
- **Browser extension channel forgery closed (audit A4).** The ISOLATED↔MAIN content-script
  channel shipped the secret nonce inside every `__victauri_command` event on the shared
  `window`, so a hostile page could read it and race a forged `__victauri_response` (the relay
  matched responses by id only) — verified exploitable in real Chromium. Commands AND responses
  are now authenticated with an HMAC-SHA256 keyed by the nonce, which is exchanged only in the
  synchronous `document_start` handshake and never placed on a post-page event; the relay/bridge
  ignore any message without a valid MAC (and fail CLOSED on non-secure http:// origins, where
  Web Crypto is unavailable). Closes both response forgery and command injection; re-verified in
  real Chromium. Chrome + Firefox; reusable `extensions/chrome/tests/e2e/a4-channel-forgery.mjs`.
  Browser mode remains **experimental** (no per-domain/tab privilege model yet); prefer the Tauri
  plugin path for the strongest guarantees.
- **Browser extension now loads.** The manifests referenced `icons/icon-*.png` that did not
  exist in the repo and weren't generated at build, so Chrome refused to load the unpacked
  extension. Added the icon set (Chrome + Firefox) and bumped both manifests off the stale 0.7.1.
  Fixed the Firefox `strict_min_version` to 128 (the `world: "MAIN"` content script the bridge
  needs is only enabled by default in Firefox 128 — it was silently broken on the declared 109).
- **Release/CI hardening (audit A6/C6/D8/#8):** the crate-release workflow only triggers
  on `v[0-9]+.[0-9]+.[0-9]+` tags (a `vscode-*` tag can't fire the crates.io publish);
  third-party actions pinned to commit SHAs; the GitHub Release stays gated on the
  crates publish + `require-ci-green`.
- **Watchdog DoS bounds (audit B12):** clamp the poll interval (≥1s) and failure
  threshold (≥1) so a zero value can't busy-loop / recover every poll; stop logging the
  full recovery command line.
- **Dependencies (audit D10):** verified vitest (4.1.8) and tmp (0.2.7) already patched;
  added the missing `extensions/npm` lockfile; remaining cargo-audit advisories are all
  transitive through tauri/wry/notify with no fix available (documented).

## [0.7.8] - 2026-06-06

A build-correctness release: `victauri-plugin` now compiles in configurations our
CI never exercised (it only ever built default-features + debug). The 0.7.7 compat
retest — which builds the plugin as a `default-features = false` path dep — surfaced
the whole class.

### Fixed

- **`victauri-plugin` failed to compile with `default-features = false`.**
  `query_db`'s `#[cfg(feature = "sqlite")]` gating broke the rmcp `#[tool_router]`
  macro (cfg isn't evaluated at macro-expansion time), so the crate failed with two
  `E0599`s. `query_db` is now always registered as a tool; the SQLite implementation
  moved to a `sqlite`-gated `query_db_impl`, and without the feature the tool returns
  a clear "compiled without the sqlite feature" error. Consumers that drop the heavy
  rusqlite C dependency via `default-features = false` can now build.
- **`cargo test --release` failed to compile** — a unit test referenced a
  `#[cfg(debug_assertions)]` helper; the test is now gated the same way.
- **`RUSTFLAGS=-Dwarnings cargo build --release` failed** on unused imports/constants
  — they're used only by the debug-gated MCP server (`init()` is a zero-cost no-op in
  release), so the release path now allows that intentionally-dead code.

### Changed (CI / internal)

- CI now builds the configurations consumers actually hit so this class can't regress:
  `clippy --no-default-features` and `clippy --release` (both `--all-targets`,
  `-D warnings`).
- The compatibility retest harness now authenticates (sends the Bearer token), so its
  smoke battery actually runs — it scored Kanri 15/15 against 0.7.7. (Harness only;
  not part of the published crates.)

_(No API or behavior changes for consumers on the default configuration. npm
`@4da/victauri-browser` and the VS Code extension are unchanged — crates-only.)_

## [0.7.7] - 2026-06-05

A focused single-fix release closing the one residual from 0.7.6.

### Fixed

- **`victauri test` smoke suite failed on headless CI.** `assert_screenshot_ok` relied on
  `screenshot()` returning `Ok` even when the tool errored; the 0.7.6 `isError` fix correctly
  stopped swallowing tool errors, so on a headless runner (no native/X11 window handle to
  capture) the screenshot check began failing ("1 of 11 checks failed"). It now tolerates the
  headless "no window handle" tool-error — its documented intent — while still failing on
  transport/connection errors. Apps with a real display are unaffected (screenshot returns image
  data as before).

### Changed (CI / internal)

- The repo's own E2E job now builds and tests the **local** `victauri-cli` instead of
  `cargo install`-ing the published crate, so CI validates the code being released rather than
  the previous version (added an opt-in `cli-source-path` to the `victauri-test` composite
  action; external consumers are unaffected and still install the published crate).

_(No API or behavior changes for consumers. npm `@4da/victauri-browser` and the VS Code extension
are unchanged in 0.7.7 — the fix is crates-only.)_

## [0.7.6] - 2026-06-05

Driven by an in-the-wild session that used Victauri to debug a real app's scoring
pipeline (fire-and-forget background work over a large live backlog). The job
succeeded, and the honest teardown named the friction. This release closes the
real, generic gaps it surfaced. All additive — `^0.7`-compatible.

### Added — async-completion awareness (the #1 friction)

Fire-and-forget Tauri commands return instantly while work runs on a background
task, leaving an agent to hand-poll or guess with sleeps. `wait_for` gains two
conditions to await **true** completion:

- **`expression`** — polls a JS expression every interval until it is truthy (or
  equals `expected`). It may `await`, so you can await a status command directly:
  `wait_for { condition: "expression", value: "(await window.__TAURI_INTERNALS__.invoke('get_status')).running === false" }`.
  Level-triggered and race-free; **no app changes required**. Evaluated server-side
  via the same engine as `eval_js` (CSP-safe).
- **`event`** — blocks until a named Tauri event fires, evaluated server-side
  against the captured event bus with a `since_ms` look-back (default 2000) so an
  event emitted in the gap after `invoke_command` is not missed. Custom events must
  be captured via `VictauriBuilder::listen_events(&["…"])`.

New `VictauriClient` helpers: `wait_for_expression`, `wait_for_event`.

### Added — `app_state` tool + state probes (first-class app internals)

Reading domain state (a pipeline's version, a queue's depth, cache stats) used to
mean `query_db` + grepping logs. Apps can now register probes —
`VictauriBuilder::probe("name", || json!({ … }))` — and agents read them through the
new **`app_state`** tool (no args lists probe names; `{ probe: "name" }` returns its
JSON snapshot). Probes run in the Rust process with **no IPC round-trip and no
frontend involvement** — the direct-backend introspection a browser-external tool
cannot do. New `VictauriClient::app_state`. (**25 standalone/compound tools** now.)

### Added — actionable connection diagnostics

A failed connection used to surface as a bare "connection refused", indistinguishable
from a crash, a never-started app, or a backend mid-rebuild. `VictauriClient::discover`
now classifies the discovery directory **before** stale-entry cleanup and attaches a
diagnosis: *stale process* (app exited — crashed/closed/rebuilding; check your build
terminal), or *none* (app not running, or a release build where Victauri is
debug-gated). `victauri doctor` surfaces the same diagnosis instead of a flat "[SKIP]".

### Added — demo-app `run_pipeline` / `pipeline_status` + `pipeline` probe

The demo app now mirrors the real fire-and-forget scenario: `run_pipeline` returns
immediately and emits `pipeline-complete` when its background thread finishes;
`pipeline_status` exposes a pollable status; a `pipeline` state probe reports
`{ pipeline_version, processed, running }`. End-to-end tests await completion via
both the event and the expression path and read state via `app_state`.

### Changed — agent guidance (`victauri init` CLAUDE.md)

The generated agent block now teaches awaiting async backend work with
`wait_for` (`expression`/`event`) instead of sleeps, reading app internals via
`app_state` probes, driving specific code paths through `invoke_command`, and that
`query_db` is read-only by design (mutate via the app's own commands).

### Fixed — GPT-5.5 adversarial red-team pass

A cross-model adversarial audit of this release surfaced real, mostly pre-existing
defects (several stale findings were verified and dismissed). Fixed:

- **`VictauriClient` swallowed MCP tool errors** — `call_tool` returned a tool's
  failure text as `Ok(...)` because it ignored `result.isError`. A failed `eval_js`
  (`throw`), an invalid selector, or any `tool_error` now correctly surfaces as
  `Err(TestError::ToolError(..))`. (Aligns the SDK with the existing
  `regression_eval_throw_returns_mcp_error` / `high_level_api` expectations.)
- **The read-only `Observe` privacy profile was not read-only** — `inspect.highlight`
  and `inspect.clear_highlights` inject/remove DOM overlay nodes, and `logs.clear`
  erases captured IPC/network evidence. These mutating sub-actions were listed but
  never enforced (their handlers skipped the permission check). They are now enforced
  and excluded from `Observe` (still allowed in `Test`/`FullControl`).
- **Tool-invocation metric double-counted** — both transport chokepoints
  (REST `execute_tool`, MCP `ServerHandler::call_tool`) increment `tool_invocations`,
  yet ~19 handlers *also* incremented via a redundant `track_tool_call()`, inflating
  the count on every transport. Removed the per-handler calls; each call now counts
  exactly once, and *all* tools are counted (not just the ones that opted in).
- **`release.yml` could cut a GitHub Release without a successful crates.io publish** —
  `github-release` now `needs: [build, chrome-extension, publish]`.
- **Coverage reported 100% for an empty registry** — a no-commands run now reports 0%
  (unmeasurable, not falsely "fully covered"); the CLI still emits its explicit
  "no commands registered" warning.

## [0.7.5] - 2026-06-02

Two adversarial red-team passes (cross-model) before release. The first pass found
9 issues; the second confirmed all 9 fixed and surfaced a real intent-ranking bug
plus three UX footguns. All fixed below.

### Fixed — red-team audit (first pass)

- **macOS bridge discovery** — `victauri bridge` used a Linux-only `/proc/{pid}` liveness check, so on
  macOS it found *no* running server (the feature was non-functional on macOS). Replaced with a portable
  POSIX `kill -0` check that works on macOS + Linux. (Caught by CI after 0.7.4 — see the new
  `require-ci-green` release gate.)
- **`eval_js` recovery test** — a demo-app adversarial test asserted the old 30s-timeout behavior for a
  syntax error; updated to the fast parse-failure + clean-recovery behavior introduced in 0.7.3.
- **Stale `BRIDGE_VERSION`** — the const was frozen at `"0.5.0"` (the bump script never touched it), so
  `get_plugin_info` reported the wrong bridge version and the runtime self-check logged a false mismatch
  on every startup. Now derives from `env!("CARGO_PKG_VERSION")` so it can never drift.
- **`detect_ghost_commands` output clarified** — the report now has separate `frontend_only` (true ghosts:
  frontend-invoked with no backend handler) and `registry_only` (registered-but-unused) fields, instead of
  dumping both into one misleading `ghost_commands` list.
- **`list_app_dir` no longer hard-errors on a missing dir** — returns a structured `{ exists:false,
  entries:[], count:0 }` (a fresh app with no data dir is queryable state, not a failure). Both
  `list_app_dir` and `read_app_file` now run a lexical traversal guard *before* the existence check (so a
  traversal attempt is rejected as traversal, not reported as "not found").
- **Chrome test dependency CVE** — bumped `vitest` `^3.2.1` → `^4.1.8` (GHSA-5xrq-8626-4rwp, critical);
  `npm audit` is clean and all 169 bridge tests still pass.
- **Native-messaging tests** no longer write binary protocol frames to `cargo test` stdout (the dispatcher's
  writer is now injectable; tests use a sink), so real failures aren't buried in noise.
- **Demo-app accessibility** — primary buttons / tab badges failed Victauri's own WCAG-AA contrast check
  (white on `#8b5cf6` = 4.23:1); darkened to pass; low-contrast muted text raised too.
- **Metadata/doc fixes** — VS Code `package-lock.json` synced to its `package.json` version; npm README no
  longer advertises an unbuilt Linux-aarch64 binary; `examples/demo-app/test_deep.sh` no longer asserts the
  ancient `0.2.1` version (now version-agnostic) and uses the default port 7373.

### Fixed — red-team audit (second pass)

- **Intent resolution ranked the wrong command** — `resolve("increase counter")` returned `get_counter`
  (whose *name* contains "counter") above `increment` (whose *intent* is literally "increase counter"),
  because there was an exact-*name* bonus but no exact-*intent* bonus. Added `SCORE_EXACT_INTENT` so a
  query that exactly matches a command's natural-language intent dominates incidental name-substring
  matches. Regression test added.
- **`assert_semantic` no longer requires `label`** — the field was a required `String`, so a minimal
  `{expression, condition}` call failed deserialization with an opaque 400 (the tool description never
  mentioned it). `label` is now `#[serde(default)]`.
- **`recording.checkpoint` auto-generates an id** — `checkpoint_id` is now optional; when omitted a
  `cp-<uuid>` is generated and echoed back, so a quick positional marker no longer hard-errors with
  "missing checkpoint_id".
- **Stale demo/test scripts** — `examples/demo-app/test_deep.sh` called `audit_accessibility` as a
  standalone tool (it is an `inspect` action); fixed. Removed the long-superseded root `test_live.sh`,
  which predated the compound-tool refactor and called dozens of tool names that no longer exist.

## [0.7.4] - 2026-06-02

### Fixed — agents could bind the WRONG app / wedge on restart (CDP-fallback root cause)

- **`victauri bridge` now guarantees the agent reaches the RIGHT app, dynamically.** A static
  `.mcp.json` `url:` hardcodes a port; when several Victauri apps run (or one falls back off a
  busy 7373) that port can point at a *different* app, so every `mcp__victauri__*` call fails
  with 404/422 and agents give up and use CDP. The bridge now resolves the backend **by app
  identity**: discovery records the Tauri `identifier` + `product_name`, and
  `victauri bridge --app <identifier>` (or `VICTAURI_APP`) binds that exact app regardless of
  which port it landed on. With no selector it uses the single running app, or errors clearly
  listing the running apps — never a silent wrong-app binding.
- **Transparent restart recovery.** Every dev rebuild/relaunch invalidates the MCP session. The
  bridge now caches the `initialize` handshake and re-establishes a fresh session
  (re-discovering the port) on a stale session (404/409/422) or connection drop — the previous
  code cleared the session then replayed the tool call with no session, which the server 422'd.
  Verified by an E2E test that drives the real binary through a simulated restart.
- **First-contact verification.** `/info` and `get_plugin_info` now report `app.identifier`, so
  an agent can confirm it reached the intended app.
- **`victauri init` bakes `--app <identifier>`** into `.mcp.json` (read from `tauri.conf.json`)
  for zero-config multi-app correctness; the generated CLAUDE.md teaches agents to verify
  identity, pin `--app`, and use the sessionless REST API — not CDP — on any wedge.

## [0.7.3] - 2026-06-01

### Security — red-team / audit hardening (release blockers)

- **Browser-extension bridge provenance (audit #2) — re-announce leak closed.** The previous
  nonce gate generated the secret in the MAIN world and re-broadcast it on a perpetual,
  page-triggerable `__victauri_handshake_req` listener. Because the MAIN world shares the page's
  `window`, a hostile page could fire that request, capture the re-announced nonce, and then drive
  the privileged bridge (`eval`, `getCookies`, `getLocalStorage`, …). The nonce is now **generated
  in the ISOLATED relay** (page JS cannot read that scope) and handed to MAIN via a **single-shot
  responder** that is spent by the legitimate `document_start` pull — so a page can never re-elicit
  it. Applies to both Chrome and Firefox extensions. New regression tests reproduce the exfiltration
  attack and assert it fails (Chrome vitest: 169 pass, +6 provenance tests). **Honest scope:** this
  closes the *proactive re-announce* recovery, but the nonce is still observable on a legitimate
  command event (MAIN world == page world) — so the nonce gate remains a hardened *speed-bump*, not a
  true boundary; the capabilities that matter (httpOnly cookies, screenshots) stay service-worker-gated.
  See `docs/src/security.md`.
- **`query_db` / `introspect db_health` no longer select the wrong database (red-team blocker).**
  Selection previously took the first `.db` a directory walk happened to enumerate, with no ranking
  and no exclusion of WebView/browser-engine internal stores — so an agent could confidently inspect
  a WebView profile DB instead of the app's real DB. Now: (a) WebView/engine internals (Cookies,
  QuotaManager, IndexedDB, Local Storage, WebKit/EBWebView dirs, …) are excluded; (b) the largest
  remaining candidate wins; (c) configured `db_search_paths` are **exclusive** when set (no silent
  fallback to OS app dirs); (d) a clear, actionable error is returned when only internals are present
  instead of querying the wrong DB. (4 new tests, incl. the exact red-team layout.)
- **`css inject` blocks remote `@import` / `url(...)` by default (audit / red-team).** Injected CSS
  was added to the page verbatim, so `@import url(https://attacker/…)` or `url(//host)` turned a
  debugging tool into a data-exfiltration / SSRF channel (acute when chained with page-sourced prompt
  injection). A comment-stripping sanitizer now rejects `@import` and remote `url(...)` targets;
  relative, `data:`, and `#fragment` refs are allowed. New `allow_remote: true` param opts back in.
  (4 new tests.)
- **`app_info` env-var secret denylist, dialog fail-closed, command-filter enforcement, core DoS
  bounds** — verified intact at this HEAD (audit #5, #32, #30/#31, #14/#18-21).

### Changed

- **`VictauriClient` auto-recovers from a stale MCP session (HTTP 422).** When a tool call returns
  HTTP 422 "expected initialized request" — the session went stale because the in-app server
  restarted, the client reconnected, or `notifications/initialized` was missed — the client now
  re-runs the handshake once and retries transparently (bounded, no re-init loop). If the session is
  still stale, the error names the cause and points to the sessionless REST endpoint
  (`POST /api/tools/{name}`). Closes #2.
- **`eval_js` fails fast on malformed syntax instead of hanging for the full timeout.** A syntax
  error in the submitted code previously broke the parse of the whole injected wrapper, so the
  callback never fired and the call blocked for the entire (30s) eval timeout. A CSP-safe parse
  watchdog now reports a likely syntax error in ~0.75s. (We intentionally do **not** use
  `new Function`/`AsyncFunction` to surface the `SyntaxError`, because dynamic code generation is
  gated by the same `unsafe-eval` CSP that blocks `eval()` — which is exactly why the bridge uses an
  inline async-IIFE. The watchdog distinguishes a parse failure, which never marks the script
  "started", from valid-but-slow code, which is left to run to the real timeout.)
- **`app_info.databases` now returns objects, not bare strings.** Each entry is
  `{ path, size_bytes, webview_internal, selected }` across **all** roots (configured
  `db_search_paths` + every OS app dir), so an agent can see and disambiguate the real app DB and
  which one `query_db` would auto-select. (Previously: relative path strings from `data_dir` only.)
- **Auth documentation reconciled with auth-on-by-default.** 12 locations across the mdbook docs,
  READMEs, `SECURITY.md`, and a stale crate doc-comment/test that still said auth was "off/optional
  by default" now correctly describe auth as enabled by default (auto-generated, auto-discovered
  token) with `.auth_disabled()` to opt out.

### Fixed

- **Dev-dependency advisories** — `ws` (bridge-test harness, GHSA-58qx-3vcg-4xpx, moderate) bumped to
  8.21.0; `tmp` (VS Code `@vscode/vsce` packaging tooling, GHSA-ph9p-34f9-6g65, high) bumped to 0.2.7.
  Both dev/build-only (neither ships to end users); non-breaking lockfile updates.
- **E2E regression harnesses** — `scripts/e2e/01,02` updated from the stale `0.5.6` / 31-tool
  assertions to `0.7.2` / 34 tools, and the tool-registration loop now includes `route`/`trace`/
  `animation`.

## [0.7.2] - 2026-05-31

### Added — Animation-debugging suite (motion introspection, no CDP)

- **New `animation` compound tool (34th MCP tool)** — gives an agent quantitative, deterministic, cross-platform access to the webview's animation engine via the Web Animations API. Works identically on WebView2/WKWebView/WebKitGTK with no CDP. Motion was the last blind spot in agent perception (screenshots are frozen instants); this closes it.
  - **`list`** — `getAnimations()` introspection: declared timing (duration/delay/easing/iterations), computed progress, keyframes, play state, and the animating target element. (An animation only appears while running/pending — trigger it first.)
  - **`scrub`** — deterministically pauses the target's animation and seeks it to N evenly-spaced points (`await animation.ready` + double-rAF freezes each frame), returning the exact geometry curve (rect + transform + opacity per point). With `capture=true`, also returns a single contact-sheet **filmstrip PNG** of the whole arc plus a manifest mapping cells to progress/time. Frozen frames are jank-free, so it beats real-time capture for fast animations. CSS-driven animations only (JS/rAF animations are not seekable — errors clearly and suggests `sample`).
  - **`sample`** — real-time `requestAnimationFrame` motion recorder, decoupled from the blocking eval so event-triggered sweeps are catchable: `record=true` arms a watcher, trigger the animation, then `record=false` reads the measured per-frame curve, jank stats (dropped frames, max frame gap), and declared-vs-measured duration. Works for any animation including JS/rAF-driven ones.
- **`filmstrip` module** — composes raw RGBA frames into one grid PNG (pure Rust). `screenshot.rs` refactored to expose `capture_window_raw` (raw RGBA + dims) on Windows/macOS/Linux-X11; Wayland (grim, PNG-only) returns a clear error for raw capture.
- **`VictauriClient` methods** `animation_list`, `animation_scrub`, `animation_sample_arm`/`_read`.
- **demo-app** ships a deliberately-miscalibrated, re-triggerable slide-in (`#sweep-toast`/`#sweep-btn`) as a calibration target; agent-eval corpus gains task **T7** (calibrate the sweep).
- Verified live against the demo-app: `list` read the broken config exactly; `scrub` returned the overshoot curve (tx 420→473→…→−48) + a 2716×1212 filmstrip; `sample` recorded 145 frames over 1199.8ms with 0 jank.

### Added — Per-window introspectability diagnostic

- **`window introspectability`** action — probes every window's JS bridge and reports which ones Victauri can actually see vs. which are **blind**. A window that returns `introspectable:false` while `visible:true` is almost always missing the `victauri:default` capability: Tauri's per-window permission ACL silently blocks the bridge's callback IPC, so `eval_js`/`dom_snapshot`/`animation`/`find_elements` see nothing with no error. The diagnostic turns that silent dead-end into an actionable, up-front message naming the exact capability file to edit. Required per window (not just `main`) — the common multi-window gotcha. Verified live: flags a capability-stripped window correctly and passes a fully-capable one.

### Changed — Loud failure on blank window capture

- **Native window capture no longer returns a silent blank frame on transparent/composited windows.** GDI capture (`PrintWindow`/`BitBlt`) cannot see a transparent or GPU-composited window (no DWM redirection surface) — it previously returned an all-white/empty image that looked like a successful capture, so `animation scrub`'s filmstrip would silently produce a blank. `capture_window_raw` now detects the uniform blank frame (and reports whether `WS_EX_LAYERED`/`WS_EX_NOREDIRECTIONBITMAP` is set) and **fails with an actionable error naming the OS desktop-composite workaround** instead. Opaque-window capture is unchanged. (5 new unit tests.)

## [0.7.1] - 2026-05-31

### Changed

- **Resilience: `eval_js` fails fast when the webview reloads or the app stops responding.** Previously, if the bridge went away mid-session (e.g. an SPA navigation, a Tauri app's startup-recovery re-navigation, or an app crash), every subsequent eval blocked the full timeout (up to 30s) and returned an unclear result. Now, when an eval times out, the next eval on that window does a fast liveness probe (~2s) and fails immediately with a clear "the webview may have reloaded or the app stopped responding" message if the bridge is gone. Harmless when the bridge is alive — the re-probe succeeds in milliseconds (verified: a normal eval 70ms after a 30s timeout). The timeout message also now names the reload/crash case as a possible cause.

### Internal / docs

- Property tests for the `eval_js` auto-return heuristic (fuzz + multi-statement-corruption invariants) — the code that caused the worst bug, now locked down.
- New adversarial multi-step real-app E2E suite run against the demo-app in CI (`e2e-real-app` job) — the guard the original happy-path tests lacked.
- `bump-version` scripts now update the `[workspace.dependencies]` inter-crate pins automatically.
- Tools reference docs: added `route`/`trace`/trusted-input/iframe; corrected stale `query_db`/`wait_for`/`list_app_dir`/`read_app_file` params.

## [0.7.0] - 2026-05-30

### Added — Webview parity (Playwright-grade, no CDP)

- **Trusted (OS-level) input (Phase 2).** `input` (`type_text`/`press_key`) and `interact` (`click`) accept `trusted: true` to deliver real OS input events (`isTrusted: true`) instead of synthetic DOM events — for app handlers that gate on `event.isTrusted` and browser features needing user activation. Implemented on Windows via Win32 `SendInput` (Unicode keystrokes, named keys, and DPI-aware absolute mouse clicks); macOS/Linux return a clear "not implemented on this platform" error and callers fall back to synthetic input. New `WebviewBridge` methods `native_type_text`/`native_key`/`native_click`. Verified live on Windows: keyboard `keydown.isTrusted === true`, click `isTrusted === true` at the correct coordinates. (Cookie *set* for non-httpOnly cookies is available today via `eval_js` `document.cookie=...`; httpOnly cookie-set via the platform cookie store is deferred.)
- **`trace` tool — screencast / visual timeline (Phase 4).** `start` captures the window at a fixed interval (`interval_ms`, `max_frames` ring buffer) via the platform-native screenshot path; `with_events=true` also drives the event recorder. `stop` returns a summary (frame count, duration, timestamps, recorded event count); `frames` returns the captured PNGs; `status` reports progress. Pairs with `recording` and `logs` to form a Playwright-trace-style bundle — cross-platform, no CDP.
- **Same-origin iframe traversal (Phase 3).** `dom_snapshot` (compact + JSON) and `find_elements` now descend into same-origin `<iframe>`/`<frame>` content; cross-origin frames are marked and skipped. Elements inside frames get ref handles and are fully interactable (`interact`, `input`). Actionability checks are now frame-aware — the occlusion/viewport checks run against the element's own document/window, fixing false "covered by …" rejections for frame elements (`getBoundingClientRect` is relative to the element's own frame viewport).
- **`route` tool — network interception (Phase 1).** Match webview `fetch`/XHR by URL (`substring`/`glob`/`regex`/`exact`, optional method) and **block** (abort), **fulfill** (return a synthetic `status`/`headers`/`body`/`content_type` mock — fetch only), or **delay** (latency injection). `times` limits firings; `route matches` logs intercepts; rules are page-scoped. The Playwright `route()` equivalent, implemented purely in the JS bridge — works identically on WebView2/WKWebView/WebKitGTK. (XHR supports block/delay; fulfill is fetch-only. Top-level navigation, sub-resources, and WebSocket frames are not intercepted; for Tauri IPC-layer faults use `fault`.)

## [0.6.0] - 2026-05-30

### Fixed

- **CRITICAL: `eval_js` silently returned wrong values for multi-statement code.** The auto-return heuristic prepended `return` to any code not starting with a statement keyword, so a statement block like `foo(); return bar()` was rewritten to `return foo(); return bar()` — executing only the first statement and silently discarding the rest (typically returning `undefined`). This affected the extremely common "do X, then return Y" pattern (`localStorage.setItem(...); return localStorage.getItem(...)`, `window.scrollTo(...); return window.scrollY`, etc.). The heuristic is now string/comment/template-aware and only prepends `return` to a single bare expression; multi-statement code and code with an explicit `return` are used as-is.
- **Deeply-nested `eval_js` results leaked the internal envelope.** serde_json's default recursion limit (128) caused results nested deeper than ~127 levels to fail parsing and silently fall through to returning the raw `{"__victauri_ok":...}` envelope as a string. When the recursion-limited parse fails, the envelope is now stripped by string slicing (no recursion) so the actual value is returned. (The recursion limit is intentionally *not* disabled — an unbounded recursive parse/serialize of a pathologically deep result overflows the worker thread stack and crashes the host.)
- **`logs ipc`/`logs network`/`logs slow_ipc` and `detect_ghost_commands` failed on real apps.** These tools fetched the entire IPC/network log — including full request/response bodies — and exceeded the 5 MB eval cap on apps with substantial traffic (e.g. responses containing large arrays). They now apply a default entry limit (100) and truncate per-entry fields larger than 4 KB; `detect_ghost_commands` projects only command names; `slow_ipc` truncates each returned entry.
- **`window get_state` on a nonexistent label** now returns an error instead of an empty array (which read as "success, no state").
- **`window resize` with zero width/height** is now rejected with a clear error.
- **`eval_js` timeout message** now explains that JavaScript syntax errors surface only as a timeout (the webview cannot report parse errors back to the host), alongside unresolved promises and infinite loops.

### Added

- **`VictauriBuilder::db_search_paths(paths)`**: register extra directories for `query_db` and `introspect db_health` to search for SQLite databases, beyond the OS app directories. Many apps store their database in a project/working directory or a custom location that the default app-data search cannot reach. Configured roots take precedence in auto-discovery, and absolute `query_db` paths are permitted when they resolve within an allowed root (read-only and path-traversal-guarded as before).

### Security

- **`query_db` blocks the write form of PRAGMA** (`PRAGMA name = value`) explicitly. The connection was already opened `SQLITE_OPEN_READ_ONLY` (so writes could not persist), but the write form is now rejected up front so the read-only contract does not rely solely on the open flags. Read forms (`PRAGMA name`, `PRAGMA name(arg)`) remain allowed.

## [0.5.6] - 2026-05-28

### Changed

- **BREAKING: Auth enabled by default.** The MCP server now auto-generates a UUID v4 Bearer token on startup and writes it to the discovery directory (`<temp>/victauri/<pid>/token`). Clients using `VictauriClient::discover()` pick it up automatically — zero config change needed. To opt out: call `auth_disabled()` on `VictauriBuilder`. See Migration Guide for details.
- **Environment variable allowlist trimmed.** `get_diagnostics` now exposes 16 safe prefixes (down from ~30). Removed: `PATH`, `RUST*`, `CARGO*`, `APPDATA`, `LOCALAPPDATA`, `USERPROFILE`, `TEMP`, `TMP`, `PROGRAMFILES*`, `SYSTEMROOT`, `WINDIR`, `COMSPEC`, `PROCESSOR_*`, `NUMBER_OF_PROCESSORS`, `COMPUTERNAME`, `OLDPWD`.
- **Rate limiter 429 responses** now include `Retry-After: 1` header per RFC 6585.

### Added

- **DNS rebinding guard** (both plugin and browser crates): Middleware validates `Host` header is `localhost`, `127.0.0.1`, `[::1]`, or `localhost:<port>` — blocks DNS rebinding attacks via crafted hostnames.
- **Origin guard** (browser crate): URL-parsed origin validation blocks subdomain smuggling (e.g. `localhost.evil.com`). Rejects non-localhost origins and null origins.
- **Security response headers**: All responses include `X-Content-Type-Options: nosniff`, `Cache-Control: no-store`, `X-Frame-Options: DENY`, `Access-Control-Allow-Origin: null`, `Content-Security-Policy: default-src 'none'`.
- **SQL comment stripping**: `query_db` strips `--` line comments and `/* */` block comments before the read-only check, preventing comment-based injection bypasses.
- **Stacked query blocking**: `query_db` rejects queries containing `;` (multiple statements), preventing `SELECT 1; DROP TABLE` attacks.
- **Discovery file ACLs** (Windows): Port and token files in the discovery directory are restricted to the current user via `icacls /inheritance:r /grant:r <user>:F`.
- **Eval output size limit**: `eval_js` results capped at 5 MB (`MAX_EVAL_RESULT_LEN`). Oversized results return an error with the actual size, preventing memory exhaustion from `JSON.stringify` on large DOM trees.

### Fixed

- Browser crate `rate_limit()` now returns proper 429 with `Retry-After` header (was returning bare 429).
- Rate limiter concurrent test assertion widened to account for token refill timing variance.

## [0.5.5] - 2026-05-28

### Added

- **`AppEvent::Console` variant:** Console log events now have a dedicated event type instead of being mapped to `StateChange` — cleaner typing for explain narratives and recording
- **`AppEvent::is_internal()`:** Centralised check for Victauri infrastructure events (replaces scattered string-matching)
- **Bridge ready signal:** JS bridge sends `__victauri_bridge_ready__` callback on initialization — eval pipeline waits for this signal instead of racing on first eval
- **Discovery session tokens:** Server always writes a session token to the discovery directory — clients auto-read it for future zero-config auth
- **Cross-platform E2E CI:** Demo app E2E tests now run on Linux (xvfb), macOS, and Windows in CI
- **Regression E2E tests:** 8 targeted tests validating all v0.5.3/v0.5.4 fixes (eval errors, IPC log purity, recording after stop, explain noise, CSS selector errors, checkpoint labels)
- **Soak test:** `soak_test.rs` — 120-second longevity test checking memory growth, latency degradation (`VICTAURI_SOAK=1`)
- **Concurrent stress test:** `concurrent_stress_test.rs` — 10-client concurrent tool exercise for 60 seconds (`VICTAURI_STRESS=1`)
- **IPC capture health check:** `check_ipc_integrity` warns when zero IPC entries but >5 network requests detected

## [0.5.4] - 2026-05-27

### Fixed

- **Eval envelope protocol:** Replaced `__error` key convention with `__victauri_ok`/`__victauri_err`/`__victauri_type` envelope — eliminates false positives when user JS returns objects with `__error` key, and distinguishes `undefined` value from `"undefined"` string
- **XHR interceptor:** Added `isVictauriInternal` filter to XMLHttpRequest interceptor — Victauri IPC no longer leaks into network log via XHR path
- **Explain narrative:** Filters now check `key.starts_with("console.")` instead of `caused_by.contains("victauri")` — app console logs mentioning "victauri" are no longer suppressed
- **Recording methods:** `events_since()`, `events_between()`, `get_checkpoints()`, and `events_between_checkpoints()` now fall back to `last_session` after `stop()` — agents can query recording data after stopping
- **Bridge probe caching:** Probes are cached per window label, preventing redundant 2-second probes on repeated calls to the same window
- **WeakRef map cleanup:** Full `weakRefMap` sweep on every `snapshot()` call — GC'd element entries are removed, preventing map growth in long sessions
- **Drain loop injection safety:** UUID interpolation in drain loop now uses `js_string()` helper instead of raw string interpolation

### Added

- **Recording flush:** New `recording.flush` action triggers immediate one-shot event drain instead of waiting for the 1-second polling interval
- **query_db expanded search:** Database discovery now searches `app_data_dir`, `app_config_dir`, `app_local_data_dir`, and `app_log_dir` (deduplicated)

## [0.5.3] - 2026-05-27

### Fixed

- **Release Blocker:** Victauri's own IPC traffic (`plugin:victauri|*`) no longer fills the 1000-entry `networkLog` — real app IPC evidence is preserved
- **Release Blocker:** Multi-window eval (hidden windows) now fails fast with diagnostic in 2s instead of timing out after 30s — bridge probe detects unresponsive windows
- **Release Blocker:** `eval_js` errors surface as MCP `isError` — `throw new Error()` returns structured error, `undefined` returns `"undefined"`, `null` returns `"null"`
- **Recording:** `replay` and `export` now work after `stop()` — session data persisted in `last_session` field
- **Recording:** `checkpoint_label` parameter now accepts `label` as alias via `#[serde(alias)]`
- **find_elements:** Invalid CSS selectors now return descriptive error instead of silently returning `[]`
- **explain:** Narrative (summary/last_action/diff) no longer dominated by Victauri's own drain loop callbacks — internal IPC and state changes filtered out

## [0.5.2] - 2026-05-26

### Changed

- **BREAKING (introspect tool):** `managed_state` action renamed to `plugin_state` for clarity
- **BREAKING (introspect tool):** `tasks` action renamed to `plugin_tasks` to distinguish from app tasks
- **victauri-plugin**: `introspect.capabilities` now returns structured security config (CSP, `freeze_prototype`), configured plugins, window definitions, and privacy profile — previously returned only basic config
- **victauri-plugin**: `introspect.processes` now enumerates child processes (sidecars, background workers) with PID, name, and memory usage — previously returned only the host process info
- **victauri-plugin**: `introspect.event_bus` events are now captured automatically via `listen_any` — apps no longer need to manually push events

### Added

- **victauri-plugin**: `VictauriBuilder::listen_events(&["event-name", ...])` — register custom Tauri event names to capture in the event bus (window lifecycle events are captured automatically)
- **victauri-plugin**: Automatic window lifecycle event capture — resize, move, focus, close, theme change, drag-drop events are pushed to `EventBusMonitor` without app opt-in
- **victauri-plugin**: `enumerate_child_processes()` with platform-native APIs: Windows `CreateToolhelp32Snapshot`, Linux `/proc`, macOS `proc_listchildpids`
- **victauri-plugin**: `tauri_config()` now exposes window definitions, plugin list, and security configuration (capabilities, CSP)

### Removed

- **victauri-plugin**: `introspect.fs_scope` action removed (redundant with `app_info` tool which already provides directory paths)

### Fixed

- Chrome/Firefox extension popup version display updated from v0.1.0 to v0.5.0
- VS Code extension `package-lock.json` version synced to 0.5.0
- Social preview SVG tool count updated from 28 to 31
- VS Code `esbuild` bumped to ^0.25.0 (resolves moderate security advisory GHSA-67mh-4wv8-2f99)
- npm audit now reports 0 vulnerabilities across all JS packages

## [0.5.0] - 2026-05-26

### Added

- **victauri-plugin**: `introspect` compound tool with 15 actions for deep backend introspection — `command_timings` (per-command min/max/avg/p95), `coverage` (session command usage), `contract_record`/`contract_check`/`contract_list`/`contract_clear` (IPC schema drift detection), `startup_timing` (plugin init phases), `capabilities` (Tauri v2 permission audit), `db_health` (SQLite diagnostics), `managed_state` (full plugin internals), `processes` (PID, platform, arch), `tasks` (tracked async task status), `fs_scope` (app directory paths), `event_bus`/`event_bus_clear` (combined Tauri + app event timeline)
- **victauri-plugin**: `fault` compound tool for IPC chaos engineering — `inject` (delay/error/drop/corrupt fault types with optional trigger limits), `list`, `clear`, `clear_all`. CDP cannot inject failures at the backend IPC layer.
- **victauri-plugin**: `explain` compound tool for natural-language event narration — `summary` (aggregate events into narrative with type counts), `last_action` (causal chain with arrows), `diff` (count IPC/DOM/errors/interactions over time window)
- **victauri-plugin**: `recording.replay` action — re-executes all IPC commands from a recorded session, compares response shapes, reports per-command pass/fail with shape diff on drift
- **victauri-plugin**: `EventBusMonitor` — `Arc<RwLock<VecDeque<CapturedTauriEvent>>>` ring buffer (1000 capacity) for Tauri native events, combined with `EventLog` in `introspect.event_bus`
- **victauri-plugin**: `TaskTracker` — tracks spawned async tasks (MCP server, event drain loop, on_ready probe) via `Arc<AtomicBool>` finished flags
- **victauri-plugin**: Managed state introspection via `introspect.managed_state` — serializes full `VictauriState` internals: event counts, registry size, recording state, active faults, contract baselines, timing data, task status, tool invocations, uptime, port
- **victauri-plugin**: `FaultRegistry` (thread-safe `RwLock<HashMap>`) with `CommandTimings` (per-command timing stats), `ContractStore` (IPC contract baselines with JSON shape diffing), `StartupTimeline` (plugin init phase timestamps)
- **victauri-plugin**: `JsonShape` recursive type structure extraction from JSON for contract comparison; `diff_shapes()` detects new/removed fields and type changes
- **victauri-core**: `EventLog.since(timestamp)` for time-windowed queries with `chrono::TimeDelta`

### Changed

- Tool count increased from 30 to 31 (19 standalone + 12 compound)
- Bridge version bumped to 0.5.0

## [0.4.0] - 2026-05-26

### Changed

- **BREAKING:** **victauri-plugin**: Authentication **disabled by default** — the MCP server binds to `127.0.0.1` only and the plugin is `#[cfg(debug_assertions)]`-gated, so auth adds friction without meaningful security for local dev. Use `auth_enabled()`, `auth_token("...")`, or `VICTAURI_AUTH_TOKEN` env var to opt in. **(Historical: REVERSED in [0.5.6] — auth has been ON by default since v0.5.6 with an auto-generated token; opt out with `auth_disabled()`. This 0.4.0 default is no longer current.)**
- **victauri-plugin**: `auth_disabled()` is now a backwards-compatible no-op (auth is already off by default) **(Historical — no longer true since [0.5.6]: `auth_disabled()` now actually disables the default auto-token.)**
- **victauri-plugin**: `generate_auth_token()` now delegates to `auth_enabled()` logic

### Added

- **victauri-plugin**: `VictauriBuilder::auth_enabled()` — opt-in auth with auto-generated UUID token
- **victauri-plugin**: `VictauriBuilder::register_command_names(&["cmd1", "cmd2"])` — lightweight command registration without proc macros
- **victauri-plugin**: `VictauriBuilder::commands(&[CommandInfo])` — register full command schemas
- **victauri-cli**: `victauri invoke <command> [--args '{}']` — call any Tauri IPC command from terminal
- **victauri-cli**: `victauri doctor` — full setup diagnosis
- **victauri-cli**: `victauri init` now scaffolds CLAUDE.md with agent instructions that make AI agents prefer Victauri over CDP/Playwright
- **ci**: Production-ready GitHub Action at `.github/actions/victauri-test/` with branding, diagnostics, and coverage support

## [0.3.0] - 2026-05-24

### Changed

- **victauri-plugin**: IPC `wait_for_capture` replaced polling loop (50ms×10) with event-driven signaling — fetch interceptor now notifies waiters after response body parsing completes, eliminating 500ms worst-case latency
- **victauri-test**: `VisualOptions` defaults to `platform_baselines: true` — baselines stored in `tests/snapshots/{os}/` for cross-platform CI

### Added

- **victauri-test**: `MaskRegion` — exclude rectangular areas from visual comparison (timestamps, animations, user-specific content)
- **victauri-test**: `ThresholdPreset` enum — `Strict` (pixel-perfect), `Standard` (default), `AntiAlias` (subpixel-tolerant), `Relaxed` (cross-platform lenient)
- **victauri-test**: `VisualOptions::with_preset()` and `with_mask()` fluent builders
- **victauri-test**: `VisualDiff.masked_pixels` field reports excluded pixel count
- **victauri-test**: `VictauriClient::dom_snapshot_for(label)` — DOM snapshot targeting a specific webview
- **victauri-test**: `VictauriClient::screenshot_for(label)` — screenshot of a specific window by label
- **victauri-test**: `VictauriClient::is_alive()` — quick health check without session overhead
- **victauri-test**: `VictauriClient::reconnect(max_wait)` — re-establish MCP session after app restart, polls health with 250ms backoff
- **victauri-test**: `VictauriClient::get_ipc_calls_for(command)` — replaces `get_ipc_calls` with clearer preposition
- **victauri-test**: `VictauriClient::get_ipc_calls_since(checkpoint)` — replaces `ipc_calls_since` with verb-first naming

### Deprecated

- **victauri-test**: `VictauriClient::get_ipc_calls()` — use `get_ipc_calls_for()` instead
- **victauri-test**: `VictauriClient::ipc_calls_since()` — use `get_ipc_calls_since()` instead
- **victauri-test**: `VictauriClient::ipc_checkpoint()` — use `create_ipc_checkpoint()` instead

## [0.2.0] - 2026-05-10

### Security

- **victauri-plugin**: Origin guard rewritten with URL parsing — `starts_with("http://localhost")` replaced with `url::Url::parse()` + host comparison, blocking `localhost.evil.com` and `localhost@evil.com` prefix smuggling attacks
- **victauri-plugin**: Action-level privacy in strict mode — `invoke_command`, `window.manage`, `window.resize`, `window.move_to`, `window.set_title` now blocked alongside existing tool-level gates
- **victauri-plugin**: `file:` URL navigation blocked by default — `VictauriBuilder::allow_file_navigation()` to opt in
- **victauri-plugin**: `RegexSet::new().expect()` replaced with match + tracing fallback
- **victauri-plugin**: `deflate_compress` returns `Result` instead of panicking

### Changed

- **BREAKING:** **victauri-plugin**: `PrivacyProfile` enum replaces boolean `strict_privacy_mode()` — three tiers: `Observe` (read-only), `Test` (observe + interactions + input + recording), `FullControl` (everything, default). `strict_privacy_mode()` now maps to `Observe` profile. New `privacy_profile(PrivacyProfile)` builder method.
- **victauri-plugin**: `interact` tool now gated by privacy profile — blocked in `Observe`, allowed in `Test` and `FullControl`
- **victauri-plugin**: `recording` tool now gated by privacy profile — blocked in `Observe`, allowed in `Test` and `FullControl`
- **victauri-plugin**: `get_plugin_info` now reports `privacy.profile` field (`"observe"`, `"test"`, `"full_control"`)
- **victauri-plugin**: `invoke_command` in `Test` profile requires command to be on the allowlist

### Added

- **victauri-core**: `acquire_lock`, `acquire_read`, `acquire_write` helpers for mutex/rwlock poisoning recovery with tracing diagnostics (replaces 28 raw `PoisonError::into_inner` calls)
- **victauri-core**: `DomElement.attributes` and `DomSnapshot.ref_map` changed from `HashMap` to `BTreeMap` for deterministic serialization
- **victauri-test**: Per-process server discovery directories (`<temp>/victauri/<pid>/`) for CI parallelism with TCP-based liveness filtering
- **victauri-test**: `TestApp` stderr capture — connection timeout errors now include last 10 lines of app stderr
- **victauri-test**: 12 new `VictauriClient` methods: `double_click`, `hover`, `click_by_selector`, `fill_by_text`, `fill_by_selector`, `select_option_by_id`, `select_option_by_text`, `select_option_by_selector`, `scroll_to_by_id`, `scroll_to_by_selector`, `double_click_by_id`, `double_click_by_text`
- **victauri-test**: Codegen compile test harness validates all generated method names exist on `VictauriClient`
- **victauri-plugin**: Centralized output redaction at `call_tool` boundary — applies to all text responses uniformly
- **victauri-plugin**: Per-process metadata.json written alongside port/token files (PID, port, version, timestamp)
- **victauri-cli**: `--allow-empty-registry` flag for `coverage` command; exits 1 on empty registry by default
- CI coverage job with `cargo-llvm-cov` and Codecov upload
- Release workflow: dry-run + test gate before publish, `victauri-cli` added to publish sequence
- `MIGRATION.md` — upgrade guide for v0.1.x → v0.2.0
- **victauri-test**: Visual regression testing — `compare_screenshot()` with pixel-level PNG diffing, configurable channel tolerance, diff image generation, RGB/Grayscale auto-conversion
- **victauri-test**: `VictauriClient::screenshot_visual()` convenience method — capture + compare in one call
- **victauri-test**: IPC coverage tracking — `coverage_report()` compares registered commands against observed calls, `assert_coverage_above()` for threshold enforcement
- **victauri-test**: `VerifyBuilder::coverage_above()` for fluent coverage assertions
- **victauri-test**: `JunitReport` — generate JUnit XML reports from `VerifyReport` for CI integration
- **victauri-core**: Test codegen engine — `generate_test()` converts `RecordedSession` into compilable Rust test code with idiomatic selector resolution (`click_by_id`, `click_by_text`, raw fallback)
- **victauri-core**: `DomInteraction` event type with `InteractionKind` enum (Click, DoubleClick, Fill, KeyPress, Select, Navigate, Scroll)
- **victauri-core**: `inventory`-based command auto-discovery via `CommandInfoFactory`
- **victauri-plugin**: JS interaction observer — captures click, dblclick, change, keydown with `isTrusted` check and `bestSelector()` resolution
- **victauri-plugin**: `parse_bridge_event()` public API for unit-testable event parsing
- **victauri-cli**: `coverage` command — report IPC coverage with optional `--threshold` and `--junit` flags
- **victauri-cli**: `record` command — connect to running app, capture interactions, generate test file
- **victauri-cli**: `watch` command — re-run tests automatically on file changes via `notify` crate
- **victauri-cli**: `init` command — scaffold test directory with starter smoke tests
- **victauri-test**: `WaitForBuilder` fluent API — `client.wait("text").value("Hello").timeout_ms(15_000).run().await` as alternative to positional `wait_for()`
- **victauri-test**: `PluginInfo` and `MemoryStats` typed response structs — `plugin_info()` and `memory_stats()` methods with deserialized returns alongside raw JSON `get_plugin_info()`/`get_memory_stats()`
- **victauri-test**: `create_ipc_checkpoint()` verb-first canonical name — `ipc_checkpoint()` deprecated with forwarding alias
- **victauri-test**: `TestError::Connection` now carries structured `host`, `port`, `reason` fields instead of a flat string
- **victauri-test**: `VictauriClient` exposes `host()` and `port()` accessors
- **victauri-plugin**: `logs` tool `wait_for_capture` parameter — polls up to 500ms for pending IPC responses before returning log, eliminating race conditions in test assertions

## [0.1.2] - 2026-05-07

### Fixed

- **victauri-plugin (macOS)**: `extern "C"` block changed to `unsafe extern "C"` for Rust 2024 edition compatibility -- previously failed to compile on macOS CI runners with `error: extern blocks must be unsafe`
- **victauri-plugin (macOS)**: Added process memory stats via `task_info(MACH_TASK_BASIC_INFO)` -- previously returned "memory stats not available on this platform"
- **victauri-plugin**: Rate limiter integration test rewritten to use injectable `RateLimiterState` via new `build_app_full()` -- previously flaky because sequential requests couldn't outpace the 1000-token/sec default refill
- **victauri-plugin README**: Corrected tool count from "55 tools / 17 categories" to accurate "23 tools (9 compound + 14 standalone)" with full tool table
- Multiple clippy lint fixes for cross-platform CI: `cast_lossless`, `items_after_statements`, `doc_markdown`, `map_unwrap_or`, nul-terminated C-string literals, redundant pointer casts

### Changed

- **CI**: Added `fail-fast: false` to check and test matrix jobs so one platform failure no longer cancels the others
- **CI**: Added `npm install` step for jsdom bridge tests with `working-directory` (Windows compatible)
- **victauri-plugin**: Bridge tests gracefully skip when jsdom is not installed

### Added

- `build_app_full()` public API for constructing axum router with custom rate limiter (useful for testing)
- macOS process memory reporting (`virtual_bytes`, `resident_bytes`, `resident_max_bytes`)
- CODE_OF_CONDUCT.md (Contributor Covenant v2.1)

## [0.1.1] - 2026-05-01

### Fixed

- **victauri-test**: `VictauriClient` now correctly parses SSE (`text/event-stream`) responses from rmcp MCP servers — previously `call_tool()` would fail with JSON parse errors on valid responses
- **victauri-plugin (Windows)**: Screenshot now captures WebView2 content by using `PW_RENDERFULLCONTENT` flag with `PrintWindow` — previously returned blank images because WebView2 uses GPU/DirectComposition rendering that `PW_CLIENTONLY` alone cannot capture

### Added

- **victauri-test**: 75 E2E integration tests against the demo app covering all 23 tools, 3 resources, authentication, concurrent sessions, cross-boundary verification, and edge cases
- **victauri-test**: Auto-discovery of port and auth token via temp files (`victauri.port`, `victauri.token`) with env var and default fallbacks
- **victauri-plugin**: Port fallback — tries ports 7374-7383 if preferred port is taken, writes actual port to temp file for client discovery
- **victauri-plugin**: Auto-event recording background loop — polls `getEventStream()` every 1s during recording, eliminating manual event capture
- **victauri-plugin**: Rate limiter bumped to 1000 req/sec default for test workloads
- **victauri-test**: `connect_with_token()` for authenticated connections

### Changed

- **BREAKING:** `SemanticAssertion.condition` is now `AssertionCondition` enum instead of `String` — invalid conditions are caught at deserialization, not deep in evaluation logic
- **BREAKING:** All 9 compound tool `action` parameters are now typed enums (`InteractAction`, `InputAction`, `WindowAction`, `StorageAction`, `NavigateAction`, `RecordingAction`, `InspectAction`, `CssAction`, `LogsAction`) — invalid actions are rejected at JSON deserialization with clear variant listings
- **BREAKING:** `WaitForParams.condition` is now `WaitCondition` enum instead of `String`
- **BREAKING:** `StorageParams.storage_type` is now `Option<StorageType>` enum, `NavigateParams.dialog_type`/`dialog_action` are now `Option<DialogType>`/`Option<DialogAction>` enums, `WindowParams.manage_action` is now `Option<ManageAction>` enum
- **BREAKING:** `SnapshotParams.format` is now `Option<SnapshotFormat>` enum instead of `Option<String>`
- `events_between_checkpoints` returns `Result` with specific error variants instead of `Option`
- Extracted `json_result` helper in MCP handler, eliminating 14 repeated serialization blocks
- All match-based extractions replaced with `let...else` (32 sites)
- All `map().unwrap_or()` chains replaced with `map_or()` (10 sites)
- All redundant closures replaced with method references (53 sites)
- `Default::default()` replaced with explicit type calls per `default_trait_access`
- Scoped `use` imports moved before statements per `items_after_statements`

### Added (code quality)

- `AssertionCondition` enum with `FromStr`, `Display`, `Serialize`/`Deserialize`, and feature-gated `JsonSchema` (`schema` feature on victauri-core)
- 16 typed enums replacing string parameters across plugin and core crates
- `Serialize` and `Display` implemented on all 13 action enums for symmetric serde and ergonomic formatting
- `#[must_use]` on all 26 value-returning public functions (constructors, getters, builders, analysis)
- `# Errors` documentation on all public `Result`-returning functions
- `# Panics` documentation on all functions containing panicking assertions
- Backticks on all code items in doc comments (73 sites)
- Crate-level documentation on all crates, binaries, and build scripts
- `#![deny(missing_docs)]` enforced in victauri-core, victauri-plugin, and victauri-test — missing doc comments fail the build
- `FLOAT_EPSILON` named constant for floating-point severity classification
- **20 clippy lints enforced at deny level** (17 pedantic + 3 nursery) in workspace config: `redundant_closure_for_method_calls`, `missing_errors_doc`, `must_use_candidate`, `return_self_not_must_use`, `manual_let_else`, `map_unwrap_or`, `doc_markdown`, `uninlined_format_args`, `single_match_else`, `default_trait_access`, `cast_lossless`, `needless_raw_string_hashes`, `if_not_else`, `missing_panics_doc`, `items_after_statements`, `clippy::all`, `derive_partial_eq_without_eq`, `use_self`, `redundant_pub_crate`
- Centralized lint configuration in `[workspace.lints]` (Cargo edition 2024)
- `CommandInfo::new()` builder pattern with `with_description`/`with_intent`/`with_category` — eliminates 9-field struct literal boilerplate
- `Display` implemented on 10 public types: `VerificationResult`, `Divergence`, `DivergenceSeverity`, `GhostCommandReport`, `GhostCommand`, `GhostSource`, `IpcIntegrityReport`, `IpcCall`, `IpcResult`, `ScoredCommand`
- `From<IpcCall> for AppEvent` conversion
- `Divergence` and `DivergenceSeverity` re-exported from crate root
- 26 runnable doc-test examples across core + test crates (up from 6): `verify_state`, `detect_ghost_commands`, `check_ipc_integrity`, `EventLog::push`, `EventLog::ipc_calls`, `EventRecorder::start`/`stop`, `VerificationResult` (construction + Display), `CommandRegistry::search`/`resolve`, `CommandInfo::new`, `DomSnapshot::to_accessible_text`, `GhostCommandReport::Display`, `IpcIntegrityReport::Display`, `assert_json_eq`, `assert_json_truthy`, `assert_no_a11y_violations`, `assert_performance_budget`, `assert_ipc_healthy`, `assert_state_matches`
- Named constants replacing magic numbers: PNG encoding (`PNG_SIGNATURE`, `CRC32_POLYNOMIAL`, `ADLER32_MOD`), server (`DEFAULT_WEBVIEW_LABEL`), auth (`BEARER_PREFIX_LEN`), builder validation (`MAX_EVENT_CAPACITY`, `MAX_RECORDER_CAPACITY`, `MAX_EVAL_TIMEOUT_SECS`), recorder (`DEFAULT_MAX_EVENTS`)
- `// SAFETY:` comments on all `unsafe` blocks (FFI, macOS bridge, watchdog env tests)
- `Eq, PartialEq` derived on 18 core data types for ergonomic `assert_eq!` in tests
- `clippy.toml` with `too-many-lines-threshold = 100` and `type-complexity-threshold = 300`

### Removed

- 39 dead param structs from pre-compound-tool era (replaced by compound params)
- `tool_not_found` helper (no longer needed with typed action enums)
- `introspection_params.rs` and `recording_params.rs` modules (all structs superseded)
- Dead `RecoveryHint` variants (`RetryLater`, `TryAlternative`) and `ref_not_found` helper
- Per-crate `#![deny(unsafe_code)]` attributes (now in workspace lints)

### Fixed (code quality)

- `score_command` per-word score normalization — multi-word queries no longer inflate scores ~Nx compared to single-word queries, making cross-query ranking reliable
- 6 ghost tool names in `VictauriClient` test client (`fill`, `type_text`, `get_window_state`, `get_ipc_log`, `start_recording`, `wait_for` parameter name)
- Benchmark code silently discarding `Result` from `EventRecorder::start`
- README code examples using non-existent API methods

## [0.1.0] - 2026-04-28

Initial public release.

### Added

- Workspace with 5 crates: victauri-core, victauri-macros, victauri-plugin, victauri-test, victauri-watchdog
- 23 MCP tools (9 compound + 14 standalone) covering WebView, Windows, Backend, Storage, Navigation, Verification, Time-Travel, CSS/Style, Accessibility, Performance
- 3 MCP resources: victauri://ipc-log, victauri://windows, victauri://state
- `#[inspectable]` proc macro for Tauri command instrumentation with JSON schema generation
- JS bridge v0.3.0 with DOM walking, ref handles, console capture, mutation observer, network interception, navigation tracking, dialog capture, waitFor polling
- IPC interception via `fetch` monkey-patching (Tauri 2.0 `ipc.localhost` protocol)
- Privacy layer: command allowlists/blocklists, tool disabling, regex-based output redaction, strict mode
- Rate limiting (1000 req/sec default, token bucket with AtomicU64)
- `VictauriBuilder` for port/auth/capacity configuration
- `VICTAURI_PORT` and `VICTAURI_AUTH_TOKEN` environment variable support
- Release-safe: zero overhead in release builds via `#[cfg(debug_assertions)]`
- Cross-platform CI (Linux, Windows, macOS) with clippy, tests, docs, MSRV, security audit, dependency checks, semver checks
- 415+ tests (121 core + 4 macro + 123 plugin unit + 118 integration + 38 adversarial + 5 watchdog + 6 doctests)
- 16 Criterion benchmarks across 5 groups
- Windows screenshot via `PrintWindow` + custom PNG encoder (no external dependencies)
- macOS screenshot via `CGWindowListCreateImage` + alpha un-premultiply
- Linux screenshot via X11 `GetImage` (x11rb) with Wayland fallback via `grim`
- OS-level process memory stats (Windows `GetProcessMemoryInfo`, macOS `task_info`, Linux `/proc/self/statm`)
- victauri-watchdog crash-recovery sidecar with configurable recovery commands
- victauri-test crate: typed MCP HTTP client (`VictauriClient`) with session management and assertion helpers (`assert_json_eq`, `assert_json_truthy`, `assert_no_a11y_violations`, `assert_performance_budget`, `assert_ipc_healthy`, `assert_state_matches`)
- Demo app example with 12 instrumented commands (greet, counter CRUD, todo CRUD, settings, state dump)
- Shadow DOM traversal in DOM snapshots
- Cross-boundary state verification, ghost command detection, IPC integrity checking
- Event recording with checkpoints, export/import, and replay sequences
- CSS inspection, visual debug overlays, accessibility auditing, performance profiling
- Tag-triggered release workflow for crates.io publishing

### Security

- JS injection prevention: all manual string escaping replaced with `serde_json::to_string()` via `js_string()` helper
- URL validation via scheme allowlist (http/https/file only) using the `url` crate parser
- DNS rebinding protection for localhost server
- Security headers (X-Frame-Options, X-Content-Type-Options, Cache-Control)
- Screenshot error handling: `GetDIBits()` return value checked on Windows

[Unreleased]: https://github.com/4DA-Systems/victauri/compare/v0.10.3...HEAD
[0.10.3]: https://github.com/4DA-Systems/victauri/compare/v0.10.2...v0.10.3
[0.10.2]: https://github.com/4DA-Systems/victauri/compare/v0.10.1...v0.10.2
[0.10.1]: https://github.com/4DA-Systems/victauri/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/4DA-Systems/victauri/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/4DA-Systems/victauri/compare/v0.8.8...v0.9.0
[0.8.8]: https://github.com/4DA-Systems/victauri/compare/v0.8.7...v0.8.8
[0.8.7]: https://github.com/4DA-Systems/victauri/compare/v0.8.6...v0.8.7
[0.8.6]: https://github.com/4DA-Systems/victauri/compare/v0.8.5...v0.8.6
[0.8.5]: https://github.com/4DA-Systems/victauri/compare/v0.8.4...v0.8.5
[0.8.4]: https://github.com/4DA-Systems/victauri/compare/v0.8.3...v0.8.4
[0.8.3]: https://github.com/4DA-Systems/victauri/compare/v0.8.2...v0.8.3
[0.8.2]: https://github.com/4DA-Systems/victauri/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/4DA-Systems/victauri/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/4DA-Systems/victauri/compare/v0.7.11...v0.8.0
[0.5.3]: https://github.com/4DA-Systems/victauri/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/4DA-Systems/victauri/compare/v0.5.0...v0.5.2
[0.5.0]: https://github.com/4DA-Systems/victauri/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/4DA-Systems/victauri/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/4DA-Systems/victauri/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/4DA-Systems/victauri/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/4DA-Systems/victauri/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/4DA-Systems/victauri/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/4DA-Systems/victauri/releases/tag/v0.1.0
