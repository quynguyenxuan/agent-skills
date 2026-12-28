---
name: go-mygo-crossplatform
description: Build, maintain, package, and benchmark Go apps using MyGo native UI, browser WebAssembly, Android APKs, and ConnectRPC. Use for MyGo projects, NetCare-style page extensions, TinyGo WASI guests, mobile components, DemoUI galleries, Android SDK/NDK builds, or web bundle, RAM, and startup investigations. Complements the official MyGo skills.
---

# Go MyGo cross-platform apps

## Start with the platform and the existing app

Inspect `go.mod`, `mygo.json`, the Makefile, and existing entry points. Preserve dependency pins, application IDs, signed release settings, and build caches. Distinguish three targets before editing:

- **Native MyGo:** Go views rendered by `github.com/egoist/mygo/ui`. Android uses native MyGo mobile widgets and a compiled Go shared library.
- **Browser MyGo:** compile the host for `GOOS=js GOARCH=wasm`; MyGo draws its UI in a canvas and loads the matching `wasm_exec.js` from the build's Go toolchain.
- **MyGo WebView:** the OS WebView renders HTML/CSS/JS, and MyGo's bridge calls Go. Use this when the requested frontend is DOM-based; wrapping an existing canvas Wasm app in WebView does not turn it into HTML UI.

Use the official `mygo-skills` loader from the app's module directory. Run `go tool mygo skills` when the CLI is declared as a Go tool, or `go run github.com/egoist/mygo/cmd/mygo skills` when the module requires MyGo. Use `skills get maintenance`, `skills get native-modules`, or `skills get automation` as needed. Prefer the project's pinned CLI over a globally installed copy. Check actual component signatures against that version, especially when moving from 0.x to 1.x. For the reference app's wiring and commands, read [NetCare reference](references/netcare.md).

## Keep the integration small

- Give each page extension ownership of its view description, state, events, and feature behavior. Keep routing, the common renderer, guest lifecycle, and allowed platform calls in the host. For independent web artifacts, compile even the shell and default page as separate guests; preload only what the entry route needs and load other guests on navigation. Packages linked into the host are not independent Wasm artifacts.
- In the NetCare pattern, TinyGo `wasip1` guests exchange `Frame` and `Reply` over a versioned ABI. Reuse the existing schema and lifecycle. Bound input/output, check guest exports and memory ranges, keep render keys stable, validate route IDs and RPC requests in the host, and avoid adding filesystem or network access to a UI-only guest.
- Keep Protobuf definitions and generated ConnectRPC code at the boundary. Serve the web app and ConnectRPC together when possible. In a split app, let the host make same-origin requests on behalf of an allowed guest and cancel or ignore results when that page is gone. Keep UI-only clones offline with fixtures; navigation for inspection is fine, but do not add service or messaging behavior the user did not request.
- In native views, use MyGo signals and keyed helpers instead of rebuilding a tree manually. Make UI changes on the UI thread; post asynchronous results back using the pinned MyGo APIs. For Android use suitable `ui/mobile` controls, routing, and safe-area behavior. Use an official plugin if it provides the device feature. Add a native module only when needed: Go interface plus Kotlin on Android or Swift on iOS; test permissions, cancellation, and lifecycle on the target OS.

## Build, verify, and report

1. Run the smallest check that exercises the change. Check the browser build explicitly after host changes; `go test ./...` on Linux does not compile `js/wasm`-only entry points. Compile affected guests for WASI when the contract changes.
2. Open the real entry point. On web, confirm the default and on-demand requests in browser network data, and exercise relevant controls at desktop and phone widths. If a standalone gallery is requested, keep its Wasm off the main app's startup path.
3. For Android, use the pinned MyGo CLI and installed JDK, Android SDK, and NDK. Build one ABI when requested; report the actual ABI and minimum Android version. Check the APK's signing, package ID, and ABI. A release build can still be debug-signed for sideloading. Install and exercise it if a device or emulator is available; otherwise state exactly what was verified.
4. Confirm any requested preview or download responds before sharing the link. Keep build outputs out of source control unless the user explicitly requests an artifact release.

## Measure performance before changing architecture

Use the same browser, viewport, cache state, network conditions, and workload for comparisons. Separate content-ready time from FCP and LCP: a canvas app's LCP may be its HTML loading label. Compare bytes actually transferred, not raw Wasm size, and check browser requests to prove lazy loading. Serve Brotli and gzip according to `Accept-Encoding`, retain an identity fallback and `Vary: Accept-Encoding`, and verify the Wasm MIME type. A non-local HTTP browser may negotiate gzip rather than Brotli.

For memory, distinguish renderer PSS/RSS, the full browser session, the delta from a blank tab, and backend memory. Record the GPU path and measure startup CPU separately from idle. Wasm linear-memory capacity is not total RAM. Use targeted A/B checks with equivalent rendered UI before attributing memory to fonts, a renderer, caches, or a leak.
