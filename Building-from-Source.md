Polygluttony is a [Tauri 2](https://tauri.app) app: a Rust engine (`src-tauri/`) with a React 19 + TypeScript interface (`src/`).

## Requirements

- [Bun](https://bun.sh)
- [Rust](https://rustup.rs), stable, **1.90 or newer**
- The [Tauri prerequisites](https://tauri.app/start/prerequisites/) for your OS

On Debian or Ubuntu, these are the packages the release build installs:

```bash
sudo apt-get install -y libwebkit2gtk-4.1-dev libgtk-3-dev libayatana-appindicator3-dev \
  librsvg2-dev patchelf build-essential curl wget file libxdo-dev libssl-dev
```

## Build and run

```bash
git clone https://github.com/blyat-uk/polygluttony.git
cd polygluttony
bun install
bun tauri dev      # run with hot reload
bun tauri build    # build an installable bundle for this OS
```

The bundle lands in `src-tauri/target/release/bundle/`. To build only one format, pass it along, for example `bun tauri build --bundles appimage`.

There's no release build for Intel Macs. Building on one is untested.

## Tests and checks

```bash
cargo test --manifest-path src-tauri/Cargo.toml   # the Rust test suite
bun run build                                     # type-checks the interface, then builds it
```

## Generated code

- **TypeScript types** in `src/types/generated/` are generated from the Rust types by [ts-rs](https://github.com/Aleph-Alpha/ts-rs) and committed. After changing a Rust type that crosses into the interface, run `bun gen:bindings` and commit the result.
- **The route tree** (`src/routeTree.gen.ts`) is generated on every dev run and build, and isn't committed.

## Where things are

| Path | What's there |
|---|---|
| `src-tauri/src/ass/` | Reading and writing `.ass` files, tag handling |
| `src-tauri/src/translation/` | Batching, the translation pipeline, clean-up and verify |
| `src-tauri/src/validation/` | Line markers, alignment and drift detection |
| `src-tauri/src/glossary/` | Glossary building, normalize, web lookup, reference terms |
| `src-tauri/src/llm/` | The Anthropic, OpenAI and Gemini clients |
| `src-tauri/prompts/` | The built-in prompts |
| `src/features/` | One folder per page of the app |
| `src/episode/` | The live episode window |

## Releases

Pushing a `v*` tag runs `.github/workflows/release.yml`. It builds Windows, macOS (Apple Silicon) and Linux, and publishes the release once all three succeed.
