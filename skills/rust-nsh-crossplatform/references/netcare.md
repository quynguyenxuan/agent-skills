# NetCare reference workspace

Use these commands and paths when working in `nsh-test`. For a different repository, inspect its manifests and adapt the examples. Run commands from the repository root. The reference uses NSH CLI 0.11.1, Rust 1.97+ and the `nsh-ui` revision in `ui-host/Cargo.toml`; do not update pins as a side effect of using this skill.

## Upstream NSH references

- [NSH skill at 0.11.1](https://github.com/longbridge/nsh/tree/v0.11.1/skills/nsh): Rust UI, reactive bindings, packaging and testing.
- [NSH design guides at 0.11.1](https://github.com/longbridge/nsh/tree/v0.11.1/skills/nsh-design-guides): use for new screens or design changes while preserving the existing app style.
- [nsh-ui skill at the workspace's pinned revision](https://github.com/native-shell/nsh-ui/tree/cfb76222285df60bbd754a47cd8c772c940bdd37/skills/nsh-ui): use for actual component names, props, events, tokens and samples. If available locally, prefer the dependency checkout corresponding to the Cargo lockfile.

Upstream documents `npx skills add longbridge/nsh` and `npx skills add native-shell/nsh-ui` for agents that support the Skills installer. These commands may fetch a newer revision than the app uses; the pinned links above are sufficient for lookup. Installation is optional.

## Add or change a page

1. Follow an existing `extensions/<id>/` crate and `plugin-api/src/lib.rs` for `Frame`, `Reply`, `Node` and `export_extension!`. Name the Cargo package `netcare-ext-<id>` and its Wasm bin `<id>` so the packer finds it. Build UI with `plugin_api::ui` wherever its existing builders fit. Use a stable event ID and keep page state changes in the extension.
2. Add the route to the shell in `extensions/shell/src/lib.rs`. Register the native handler in `mobile/src/lib.rs`; update `ui-host/src/mobile.rs` if the route belongs in the Android tab bar or drawer. Web and desktop resolve the file name from the extension ID. `web/src/runtime.rs` and `desktop/src/runtime.rs` implement the browser and Wasmtime ABIs, respectively.
3. If a new `Node` variant is needed, handle it in `ui-host/src/lib.rs` and `server/src/ssr.rs`. Make an intentional read-only or omitted representation for interactive overlays in SSR. Do not break older page state when adding fields; use defaults or a migration when needed. For lazy UI, follow `ui-host/src/request_controls.rs`, `ui-host/src/request_dialog.rs`, and the explicit registration statements in `web/src/lib.rs`.
4. `Demo UI` lives at `/demoui`; the catalog is `plugin-api/src/demo_catalog.rs`, the page extension is `extensions/demoui/`, and the interactive examples live in `ui-host/src/demo/mod.rs`. A demo addition must keep the catalog, renderer and registrations in sync.

## Web and desktop

`protoc` generates the RPC types; use the matching Wasm target, LLVM tools, and `wasm-bindgen` CLI version requested by the checked-in lockfile/build. `web-js/` is a separate JS/JSX variant, not the Rust web app.

```sh
rustup target add wasm32-unknown-unknown
cargo check --locked --workspace
cargo run --locked --release -p greet-server --bin pack-web
cargo run --locked --release -p greet-server
```

The packer calls `nsh package web --target web`, builds all page bins with profile `web-extension`, and writes `.wasm`, gzip and Brotli level 11 into `dist/NetCare AI/`. Repacking writes to that directory; avoid repacking a live preview without coordinating the output. Axum defaults to loopback `127.0.0.1:3000` and reads `APP_ADDR` and `APP_WEB_DIR`. `/health` and the sample ConnectRPC `Greet` are available; `/` is CSR and `/ssr` is the read-only HTML snapshot with NSH takeover. Guest extensions are under `/extensions/`; inspect `nsh-app` in the packaged HTML for NSH side modules and their dependencies. Rust dev changes rebuild and reload; JS/TSX hot reload is a separate workflow. Standalone Wasm guests still need their own rebuild and serving step.

```sh
cargo build --locked -p 'netcare-ext-*' --bins --release --target wasm32-unknown-unknown
cargo check --locked -p netcare-desktop --features gui
cargo run --locked -p netcare-desktop --features gui
```

Linux desktop needs GTK 4.14+ and development headers. Set `NETCARE_PLUGINS` only when overriding the default `target/wasm32-unknown-unknown/release`. A headless guest smoke test is `cargo run --locked -p netcare-desktop -- shell messages dashboard`. This checks the guest path, not desktop painting.

## Android dev APK

Use the Android SDK and NDK from the installed environment, with `ANDROID_HOME` and a JDK (`JAVA_HOME` or `PATH`). NSH 0.11.1 uses Android platform 36 and build tools such as 35.0.1. Install the Rust target `aarch64-linux-android` for `arm64-v8a`. If using `cargo check` directly, provide `CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER` and `CC_aarch64_linux_android` with the NDK's `aarch64-linux-android26-clang` where needed; `nsh package` sets up the cross-toolchain itself. Use `adb devices` before promising a runtime test.

```sh
time env CARGO_PROFILE_RUNNER_LTO=off CARGO_PROFILE_RUNNER_OPT_LEVEL=0 \
  CARGO_PROFILE_RUNNER_CODEGEN_UNITS=32 CARGO_PROFILE_RUNNER_INCREMENTAL=true \
  CARGO_PROFILE_RUNNER_DEBUG=0 \
  nsh package mobile --target android --abi arm64-v8a \
  --id com.example.netcare.rust.dev --name 'NetCare AI Rust Dev' --out dist/android-dev
```

These are invocation-only overrides for NSH's generated `runner` profile; leave the release defaults intact. The dev APK is debug-signed and can coexist with `com.example.netcare.rust`. Check `apksigner verify` and `aapt2 dump badging` on the new APK, confirm the requested ABI, and if publishing a download, verify the served bytes match. In this workspace's measured trial, first build with fast settings took about 4 minutes, then a small Rust edit rebuilt in about 20 seconds. A release rebuild after an edit took about 6.5 minutes with fat LTO. These are examples, not promises; time the current build.
