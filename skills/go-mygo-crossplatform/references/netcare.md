# NetCare Go reference

This reference describes the existing MyGo app, not a requirement for every new app. Inspect the live checkout before reusing commands or paths.

## Map the entry points

| Path | Responsibility |
| --- | --- |
| `cmd/web/main.go`, `cmd/web/manifest.json` | Start the shared MyGo window; declare shell, default route, standalone routes, and per-extension RPC permissions. |
| `pluginapi/plugin.go`, `cmd/extension/` | `Frame`/`Reply` and node types; the versioned guest ABI and per-page build entry points. |
| `uihost/`, `web/extensions.js` | Render the shared UI tree, cache guests loaded on demand, route actions, and handle authorized same-origin ConnectRPC calls. |
| `extensions/` | Page and shell implementations. `messages` loads demo data from RPC; `telegram` is an offline UI preview. |
| `rpc/`, `cmd/server/`, `server/` | Protobuf, generated Go stubs, ConnectRPC handlers, and `net/http` static serving. |
| `web/demoui/` | Separate MyGo gallery with the upstream demo catalog and additional mobile examples. |
| `cmd/telegram-android/`, `extensions/telegram/mobile_native.go` | Native Telegram UI demo; shares fixtures and art with the web extension, not the browser runtime. |

## Web and RPC

The reference pins MyGo `v1.0.0-beta.17`, Go `1.27.3+`, and uses TinyGo `0.45+`, `brotli`, and `gzip`. Use the live `go.mod` and Makefile when versions or targets change.

```sh
go test ./...
GOOS=js GOARCH=wasm go vet ./cmd/web ./uihost
make web
APP_ADDR=127.0.0.1:3081 APP_WEB_DIR=dist/web go run ./cmd/server
```

`make run` builds and serves the app; `APP_ADDR` selects the listen address. Bind to loopback for local checks unless the user asks for remote access. `make generate` runs `protoc` plus pinned Go and ConnectRPC generators; use it after schema changes. Check a real request when verifying RPC:

```sh
curl -fsS http://127.0.0.1:3081/netcare.v1.InboxService/GetInbox \
  -H 'Content-Type: application/json' \
  -H 'Connect-Protocol-Version: 1' --data '{}'
```

The main route preloads `app.wasm`, the shell, and the default messages guest. A direct `/?page=telegram` request loads Telegram without starting NetCare's inbox RPC. Verify a new route is registered in the manifest, built under `extensions/<id>.wasm`, and not fetched during unrelated startup. Use `make demoui` to rebuild only the gallery. Its bundle is separate from the main app.

## Android

Use a JDK and Android SDK/NDK recognized by the pinned CLI (`JAVA_HOME` and `ANDROID_HOME` when discovery needs help). `make android-demoui` and `make android-telegram` invoke `mygo build -platform android/arm64` and produce APK and AAB artifacts under `dist/android/`. Do not swap existing app IDs or signing keys when rebuilding an installable app. Verify the specific output with `apksigner verify` and `aapt2 dump badging`; check `adb devices` before claiming an install or launch. A machine without cached Gradle or SDK dependencies may take substantially longer than a warm build.
