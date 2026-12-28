---
name: rust-nsh-crossplatform
description: Build and maintain Rust apps with Native Shell (NSH) and nsh-ui across web, desktop, and Android, with Axum, ConnectRPC, and independently loadable page extensions. Use for a NetCare-style Rust app or when working on NSH page plugins, Wasmtime desktop hosts, lazy Wasm, native Android controls or APKs, SSR, bundle size, or comparable load-time benchmarks. Complements the official nsh and nsh-ui skills.
---

# Rust NSH cross-platform apps

## Start with the target and the existing app

Inspect the workspace, `nsh.json` and Cargo manifests before editing. Identify the platform and build mode the user asked for. Keep an existing Rust app in Rust; use JS/JSX only when asked for a separate variant. Preserve the platform entry points, SDK and dependency pins, running previews, and current cache. For the reference workspace's exact commands and registration points, read [NetCare reference](references/netcare.md).

Use the official `nsh` skill for the component model, signals, native APIs and packaging; use `nsh-ui` for props, events, theme and widget composition. For product UI design, consult `nsh-design-guides` as needed. If the skills are not installed, read their version-matched source or docs. Check actual component signatures before implementing; do not substitute APIs from another UI framework. Installing a documentation skill can reduce API lookup and rework; it does not speed up Rust compilation.

## Keep the integration thin

- Give each page an extension crate that owns its state, events and render function. Use the shared typed UI tree (`Frame -> Reply` in NetCare) so the same page logic works on each host. Keep protocol types and limits in the shared API. Validate extension IDs, exports, message sizes and memory ranges where the host crosses the Wasm boundary. Extend the renderer deliberately when the protocol grows; preserve existing callers and the serialized state they still use.
- Put routing, event delivery, platform services and rendering in the host; keep feature rules in the extension. On web, load the standalone page Wasm using browser WebAssembly. On desktop, load the guest through Wasmtime with resource limits. On NetCare Android, the same Rust extensions are statically linked and called through the shared contract; do not add Wasmtime to Android or claim the APK downloads page Wasm.
- Adapt chrome to the platform: use native screens, tab bars, safe-area insets and system pickers on mobile when supported. Keep Android JNI work on the UI thread, retain callback handles until completion, and handle cancellation without changing the selected value. Keep platform-specific changes behind the correct target gate.
- Keep ConnectRPC schemas and generated Rust types at the RPC boundary. Let Axum serve RPC and web assets on the same origin when possible. Distinguish real data integration from sample endpoints and fixtures.

## Load and render only what is needed

- Treat a standalone page guest and an NSH UI side module as different artifacts. Keep the initial shell and first page cheap. Use NSH named registration and `ComponentElement::by_name` for offscreen UI such as dialogs and gallery samples; keep a lightweight trigger for an on-demand control. Register each lazy wrapper as its own statement. A typed call to the same implementation on the initial path can pull code back into the main Wasm. Check the packaged manifest and the browser's actual network requests; filename alone is not proof of a lazy load.
- Negotiate precompressed Brotli or gzip at the server, with an identity fallback and `Vary: Accept-Encoding`. Cache digest-named files long-term; revalidate HTML and fixed-name extension files unless their URLs are versioned. Measure the bytes actually served: browsers may negotiate gzip on plain HTTP away from loopback, and splitting source code does not guarantee smaller compressed output.
- If asked for SSR, render useful, escaped HTML from the same page data or view model. In NetCare the HTML is a read-only first view until NSH takes over; this is not hydration. Keep private data out of shared HTML caches. Verify the HTML works without JS if that is a goal, and measure the time to see content separately from the time controls accept input.

## Build and verify the requested deliverable

1. Run the smallest host or target check that exercises the changed code. Add a workspace check if the ABI, shared UI host or RPC contract changed.
2. Build the requested platform. Preserve dependency caches; use a fast Android dev configuration for iteration and the normal optimized profile for release or runtime comparisons. If asked for timing, time the actual package command and distinguish first build from rebuild after an edit.
3. Exercise the feature through its normal entry point. For web, verify both the interaction and expected lazy downloads. For desktop, observe the app window and exercise the feature where possible. For Android, verify signing, package ID and ABI, and install/run only if a device or emulator is available. Say explicitly when an artifact was only built or inspected, not run on Android.
4. Confirm any requested preview or download actually responds before giving its address. Use a local bind by default and expose it on other interfaces only when requested. Keep dev and release APKs separate; a unique dev package ID lets them coexist.

## Compare performance fairly

Name the exact builds, browser version, viewport, cache state, network/CPU settings, encoding and sample size. Use the same method before and after, and report medians plus relevant tail values if you have enough samples. Separate main and on-demand bytes, startup content, and first versus subsequent interaction latency. Report real content readiness when comparing DOM and Canvas: browser LCP may report a Canvas app's HTML loading label instead of its drawn UI. Use the same visual frame criterion for both when making that comparison.
