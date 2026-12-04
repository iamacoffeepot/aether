# aether

> [!IMPORTANT]
> **This repository is archived and read-only.** aether served its purpose:
> its design was carried into
> [Aethereal](https://github.com/iamacoffeepot/aethereal), which is now the
> main repository and where all development continues. The code, the decision
> records, and the guide stay here as a reference. Nothing new lands in this
> tree, and its issues and pull requests take no further activity.

[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](#license)

aether is an application engine for games, tools, and interactive systems. A
thin native **substrate** owns the window, the GPU, audio, files, and the
network, and hosts both native and WebAssembly **actors**; actors never call
each other, they only send typed **mail** to a **mailbox**. A **chassis**
picks which native capabilities a process composes, so the same actor runs
under the desktop profile with a window and a wgpu renderer, under the
headless profile driven by a timer, or inside a test harness that reads back
frames.

What that buys you: a world drawn from world-space triangles, textured quads,
GPU shapes and text; a mesh DSL and OBJ import; audio with sampled instrument
banks and streamed tracks; keyboard, mouse and window input as subscriptions;
files, HTTP, TCP, subprocesses and the clipboard as ordinary mail. Guest code
compiles to `wasm32-unknown-unknown` and is loaded, replaced in place, and
introspected while the engine runs.

The engine is also driveable from outside the process. A test harness, a human
at a console, or an agent can start engines, load and replace code, inspect
live contracts, capture frames, and gather evidence over framed RPC without
linking into the runtime.

The project is a Rust 2024 workspace, frozen at its last commit on `main`.
Everything below describes that tree as it stands. Accepted Architecture
Decision Records under `docs/adr/` preserve the load-bearing design and its
rejected alternatives. A few applications built on the engine live in this
tree, the release demo among them; they consume the library rather than belong
to it. The engine was written with an AI coding agent as a deliberate bet,
under recorded decisions and CI gates; [How this was built](#how-this-was-built)
says exactly what that meant.

## Start here

- [Introduction](docs/guide/introduction.md) — what aether is and the main task paths.
- [Run the demo](#run-the-demo) — package the desktop chassis and watch it draw.
- [First live-engine session](docs/guide/orientation/first-engine-session.md) — start, inspect, observe, and clean up one engine.
- [Architecture overview](docs/guide/architecture.md) — operator, hub, substrate, capability, and guest boundaries.
- [Repository map](docs/guide/orientation/repository-map.md) — crates and where a change belongs.
- [Subsystem map](docs/guide/systems.md) — runtime, hosting, I/O, media, tooling, and product systems.

The full mdBook navigation lives in [SUMMARY.md](docs/guide/SUMMARY.md).

## Architecture in one minute

```text
operator
   │ MCP / framed RPC
   ▼
stable tunnel → aether-mcp → hub + artifact stores
                               │ engine id
                               ▼
                         child substrate
                 ┌──────────────────────────┐
                 │ chassis capabilities     │ native actors
                 │ registry + scheduler     │ mail runtime
                 │ wasm components          │ guest actors
                 │ logs/traces/cost/capture │ evidence
                 └──────────────────────────┘
```

- A **kind** is a named message schema; a **mailbox** is an actor address.
- Native capabilities and wasm components use the same actor/mail model.
- A **chassis** selects the drivers and native capability runtimes for a
  process: desktop, headless, hub, or substrate harness.
- The **hub** supervises child engines and stores content-addressed chassis and
  component artifacts.
- `aether-mcp` adapts agent-facing JSON tools to live engine RPC/mail. The tool's
  active schema is the argument reference.

Read [Process topology and chassis](docs/guide/architecture/process-topology.md)
and [Guest/native boundaries](docs/guide/architecture/guest-native-boundary.md)
for the detailed model.

## Build and run

Prerequisites: `rust-toolchain.toml` pins the toolchain and adds the
`wasm32-unknown-unknown` target, so rustup installs both on first use. On Linux
the audio and GPU crates need system packages: `libasound2-dev` to build, and
`mesa-vulkan-drivers` to run the rendering tests without a GPU (CI installs
exactly these). Component scenarios in the test suite need the component wasm
built first: run `cargo xtask build-wasm` once before `cargo test`. A scenario
whose wasm is missing fails rather than skipping; set `AETHER_ALLOW_WASM_SKIP=1`
to take the skip deliberately. The fleet-harness scenarios also need the
chassis binaries, which `cargo xtask dist` packages together with the wasm into
`dist/`.

The workspace root has no default binary.

```sh
cargo build
cargo test
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo fmt -- --check
```

Run a chassis explicitly:

```sh
# Desktop: window/input/GPU/audio profile
cargo run -p aether-chassis-desktop --bin aether-desktop

# Headless: timer-driven engine profile
cargo run -p aether-chassis-headless --bin aether-headless

# Hub: fleet supervision and artifact stores
cargo run -p aether-chassis-hub --bin aether-hub
```

Use `--print-config` after the binary separator to inspect the knob registry and
its environment/default selections without booting the engine. This discovery
dump runs before config-file and per-capability CLI overlays, so it is not the
final effective configuration:

```sh
cargo run -p aether-chassis-headless --bin aether-headless -- --print-config
```

## Run the demo

![A teapot built from mesh DSL primitives, pale blue faces with dark outlines, drawn in the desktop chassis](docs/media/demo.png)

```sh
cargo xtask package --profile release --spec crates/aether-demo/demo.json --assets crates/aether-mesh/examples
```

A teapot authored in the mesh DSL, drawn by the kit mesh viewer and framed
by the kit camera and camera controller: WASD pan, the arrow keys yaw and
pitch, and Z/X zoom. Nothing is sent by hand; the demo's last component sends
the viewer its load at boot. The image above is a desktop-chassis capture of
that composition. The command writes a depot to `target/package/`; run
`target/package/aether-desktop` with no flags at all, because everything the
demo needs is inside it.

Without packaging, the same composition runs straight out of the checkout —
build the component wasm, then boot the desktop chassis against the demo's
boot manifest (from the repository root, since a boot manifest resolves its
paths against the working directory):

```sh
cargo xtask build-wasm
cargo run -p aether-chassis-desktop --bin aether-desktop -- \
  --boot-manifest crates/aether-demo/demo.boot.json \
  --assets-dir crates/aether-mesh/examples
```

See [crates/aether-demo/README.md](crates/aether-demo/README.md).

## Final state

Archived pre-1.0. Every crate carries one workspace version (`0.3.0-alpha`)
and none were published to crates.io. The tree also holds the 0.4.0-alpha work
that was never cut as a release; [CHANGELOG.md](CHANGELOG.md) lists it. The
ADRs under `docs/adr/` record why each subsystem has the shape it has. For the
engine that is still developed, go to
[Aethereal](https://github.com/iamacoffeepot/aethereal).

Error policy: `unwrap` and `expect` are clippy-denied in production code, so
the several thousand hits a grep finds are test assertions. Errors cross
boundaries as typed enums. A trap inside the native runtime aborts the process
on purpose (ADR-0063) rather than continuing on corrupted state.

Working at the freeze: the desktop, headless, and hub chassis and the in-process substrate harness; the
mail scheduler and settlement tracking; wasm component load, drop,
and in-place replace with state carried across the swap; rendering (world
triangles, textured quads, GPU shapes, text) with a depth-tested camera; audio
with built-in and sampled instruments plus streamed tracks; window control and
native menus; input subscriptions; file, HTTP, TCP, subprocess, and clipboard
capabilities; per-actor logs, traces, and cost tables; frame capture; the
package depot; and the two in-repo test harnesses.

Never built here: no scene or asset editor application and no control set (a
screen is drawn from render shapes and text draws); no replication or netcode layer, only the
framed RPC the hub and its engines speak plus the HTTP and TCP capabilities; no
asset pipeline beyond the mesh DSL, OBJ import, WAV and SFZ audio, and TTF
fonts, so there is no importer, no texture format past raw RGBA pixels, and no
asset build step.

## Drive a live engine

Start the local MCP stack only when a task needs it:

```sh
scripts/ensure-tunnel.sh
```

Codex reads the `aether-hub` endpoint from `.codex/config.toml`; MCP clients that
consume `.mcp.json` use the same local endpoint. Starting a subprocess cannot add
tools to an already-open client session, so reconnect the server in that surface
if the `mcp__aether-hub__*` tools are still absent.

A safe session follows this loop:

```text
list engines
  → spawn one owned engine
  → inspect live kinds/handlers
  → upload before selecting an artifact
  → load/send/observe
  → terminate the exact owned engine
```

Stored artifacts, running engines, and loaded component instances are separate
resources. Read [Operating a live engine](docs/guide/operating/index.md) before
automating fleet or replacement work.

## Write a component

A component crate exposes a wasm `cdylib` and depends on `aether-actor`.

```rust
use aether_actor::{ActorInitError, WasmActor, WasmCtx, WasmInitCtx, actor};
use aether_kinds::{Ping, Pong};

pub struct Echo;

#[actor]
impl WasmActor for Echo {
    const NAMESPACE: &'static str = "example.echo";

    fn init(_ctx: &mut WasmInitCtx<'_>) -> Result<Self, ActorInitError> {
        Ok(Self)
    }

    #[handler::request]
    fn on_ping(&mut self, _ctx: &mut WasmCtx<'_>, ping: Ping) -> Pong {
        Pong { seq: ping.seq }
    }
}

aether_actor::export!(public = [Echo]);
```

For multi-actor modules, every export lives in one `public` list:

```rust
aether_actor::export!(public = [Console, Inspector, Worker]);
```

A load names the type by namespace unless the module exports exactly one.
Build for `wasm32-unknown-unknown`, call `upload_component` with the
artifact path, then call `publish`/`load_component` with the returned
registry selector—not a host wasm path.

See [Writing a component](docs/guide/recipes/writing-a-component.md) and
[Components and lifecycle](docs/guide/systems/components.md).

## Workspace map

| Layer | Crates | Responsibility |
|---|---|---|
| Data and wire | `aether-data`, `aether-codec`, `aether-math`, `aether-kinds` | ids, schemas, canonical encoding, framing, shared vocabulary |
| Guest SDKs | `aether-actor` and its derive crate | actor authoring, exports, contexts, replies |
| Runtime | `aether-substrate` | registry, mail, scheduler, native/wasm hosts, settlement |
| Native services | `aether-render`, `aether-audio`, `aether-fs` and the rest of `aether-<cap>` | one crate per capability mailbox: render, text, audio, clipboard, window, FS, HTTP, TCP, process, RPC, component, lifecycle, fleet, inventory, trace |
| Chassis and harnesses | `aether-chassis` + `aether-chassis-*` | per-chassis crates over a shared composition layer; harnesses in `aether-harness-*` |
| Guest actors | `aether-kit`, `aether-mesh`, `aether-demo` | camera and mesh viewer; the geometry DSL library; the release demo's bring-up component |
| Operator bridge | `aether-mcp` | MCP tools, live schemas, RPC and bounded evidence projection |
| Tooling | `xtask`, fixture crates, excluded `fuzz/` | dist/bundle discovery, compatibility artifacts, nightly fuzz targets |

Capability request/reply kinds normally live with their capability, in that
capability's own crate at `aether-<cap>/src/kinds.rs`. `aether-kinds` is
reserved for genuinely cross-cutting or explicitly upstream contracts.

## Testing and packaging

Choose the narrowest boundary that proves the change:

- unit tests for codecs, parsers, validation, and state machines;
- **SubstrateHarness** for the real in-process scheduler/capability/wasm/frame boundary;
- **FleetHarness** for real hub RPC, artifact stores, and forked child engines;
- performance trials for paired latency/throughput/keep-up evidence;
- the isolated nightly `fuzz/` crate for untrusted parsers and wire boundaries.

See [Tests that earn their place](docs/guide/testing.md) and
[SubstrateHarness and FleetHarness](docs/guide/testing/substrateharness-and-fleetharness.md).

Packaging commands have distinct outputs:

```sh
cargo xtask dist      # component wasm + chassis artifacts + dist/manifest.json
cargo xtask package --chassis desktop --components aether-kit
                      # a shippable depot: chassis binary + content-addressed pack/
```

They are not the same operation as landing a PR or publishing a versioned
release. Read [Distribution and packaging](docs/guide/building/distribution.md).

## Contributing

This repository takes no contributions. It is archived, so its issues and pull
requests are closed to new activity, and work on the engine happens in
[Aethereal](https://github.com/iamacoffeepot/aethereal). The issue history,
[CONTRIBUTING.md](CONTRIBUTING.md), and the
[agent and contributor workflow](docs/guide/contributing/agent-workflow.md)
remain as a record of how changes were planned, approved, and landed here.

## Documentation

- `docs/guide/` — task-oriented mdBook source.
- `docs/adr/` — numbered decision records; check status and supersession.
- `AGENTS.md` / `.agents/skills/` — the repository constraints and workflows Codex worked under.
- `CLAUDE.md` / `.claude/skills/` — the same for Claude Code.
- `.github/workflows/` — the hosted CI that gated this tree; conventions in its README. It no longer runs.

Build the guide with mdBook (`cargo install mdbook`; CI pinned 0.4.40):

```sh
mdbook build docs
```

## How this was built

This codebase was developed with Claude Code. Every load-bearing decision was
recorded as an Architecture Decision Record before the code landed; the records
sit under `docs/adr/`, each carrying the alternatives that were rejected and
why. Every change arrived as a pull request. Its `CI pass` check aggregated
formatting, clippy with warnings denied, rustdoc, the sharded test suite,
duplicate-code detection, unused-dependency detection, lockfile freshness, and
a check on newly added lint suppressions, and a pull request landed on `main` by
squash-merge once that check and the `Lint title` check were green.

## License

Licensed under either [Apache License 2.0](LICENSE-APACHE) or
[MIT](LICENSE-MIT), at your option. Contributions were dual-licensed under the
same terms unless explicitly stated otherwise; see [CONTRIBUTING.md](CONTRIBUTING.md).
