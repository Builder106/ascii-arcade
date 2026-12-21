# ascii-arcade journal

dev notes on turning a spinning terminal donut and playable ASCII DOOM into a cross-platform live wallpaper app.

## 2026-10-29

### wallpaper engine compatibility

checked what it takes to run `aa-web` scenes inside Wallpaper Engine on Windows and Android. Wallpaper Engine opens local `index.html` directly over `file://` in CEF without any local HTTP server, and mobile `.mpkg` packs work offline with no internet permission.

had to strip absolute `/pkg/` or `/fonts/` paths and ESM imports cleanly or `file://` breaks on MIME/origin checks. bundled an offline-friendly setup with plain relative paths, self-hosted Pixelify Sans woff2, an inlined webGL/canvas bridge, and Wallpaper Engine `wallpaperPropertyListener` hooks for scene, theme, and FPS.

### cross-platform doom binary + GPL source packaging

sorted out why Windows and Linux desktop builds had no bundled `doom_ascii` next to them. macOS `make-app.sh` already built a local `doom_ascii`, while Windows and Linux shells had no build path and couldn't rely on `doom_ascii` sitting on PATH.

since `doom_ascii` is GPL-2.0 and the rest of the repo is MIT, I kept binaries opt-in behind `INCLUDE_DOOM=1` / `AA_BUILD_DOOM=1` and stopped shipping prebuilt GPL binaries in public packages. Freedoom (`doom1.wad` / `freedoom1.wad`) is BSD so that can travel normally, while anyone wanting native DOOM compiles `doom_ascii` from source with `scripts/setup.sh` (or installs it on Windows via MSYS2/MinGW).

### gnome shell 46+ wayland extension

finally tackled GNOME Wayland, which I punted back in June because GNOME won't implement `wlr-layer-shell`. built a small GNOME Shell extension (`aa-gnome`) using GJS + St/Meta/Clutter (`Main.layoutManager._backgroundGroup` underneath desktop icons) driven over a local Unix socket / stdout stream from `aa-core`.

ran straight into an ugly GJS teardown race on logout/disable: async Gio `Subprocess` callbacks keep firing after `disable()` nulls out the actor, which throws disposed-object warnings and fails EGO review. wired a generation counter + `GCancellable` cleanly inside `disable()` so stale callbacks bail out early, and bumped `metadata.json` to target GNOME 45-48.

### desktop shell parity & cpu drop (20% -> 5%)

both Windows and Linux wallpaper shells were missing real tray controllers and still burning ~20% CPU idle-rendering at 60fps in places. gave Windows a WinForms/native tray controller (`NotifyIcon`) and Linux a simple tray + Zenity/GTK fallback chooser so users aren't stuck editing CLI flags.

dropping the default wallpaper cadence to ~24-30fps with dirty-rect / buffer skipping cut steady CPU usage from ~20% down to ~5% on Linux and Windows without making donut or matrix look chopppy.

## 2026-10-15

### mac demo recording

captured the real macOS desktop wallpaper demo cleanly without white-matte transparency artifacts by driving Accessibility + `screencapture -l <windowID>` against the actual desktop-level `NSWindow` backing store.

### hyperframes fake-clock doom bug

tried rendering the promo trailer through HyperFrames (`--browser-gpu`) and noticed DOOM stuck spinning on the title demo frame. turns out HyperFrames freezes `Date.now()` / `requestAnimationFrame` between captured frames while `doom_ascii` inside WASM ticks on real wall-clock timers, so the render loop starved the emulator :(

patched the demo harness so `doom_ascii` advances deterministically per captured frame instead of drifting against fake browser time.

## 2026-10-14

### web showcase, 3d arcade cabinet & attract mode

built the web storefront (`site/`) for ascii-arcade. went through quite a few rounds tuning it after the first version felt too stiff:

- fixed 8 keyboard/router nav bugs where scene switches fought browser hash history
- rebuilt the virtual arcade joystick with real pointer drag instead of clickable arrow hints
- replaced blurry scaled canvas labels with crisp 5x5 block pixel letters
- swapped Handjet out for Pixelify Sans and squeezed `aa-web.wasm` down cleanly with `wasm-opt -O3`
- modeled an isometric arcade cabinet in Blender (`meshopt` + Brotli compression for glTF delivery) so the landing page feels like walking up to a real machine

eventually pivoted the top hero into a hands-off "attract mode" cycling Donut, Matrix, Life, and DOOM automatically while visitors scroll, keeping interactive controls a click away below.

## 2026-08-22

### shortcut conflict (`⌘⌥E` vs `⌘⌥V`)

macOS grabbed `⌘⌥V` somewhere upstream / conflicted with Finder paste-move conventions depending on the active app, so I remapped the toggle hotkey cleanly to `⌘⌥E` and re-tested global monitor delivery without Accessibility friction.

### linux build & xtool cross-compilation notes

set up cross-checking on an ARM64 Linux build VM using `swiftly` (needed `libcurl4-openssl-dev` installed first for SwiftPM downloads). also kept `site/pkg/` cleanly scoped out of Rust/Swift CI boundaries so web wasm builds don't pollute native checks.

upgraded `smithay-client-toolkit` to `0.21.1` on the Linux Wayland backend after API churn, and explored `xtool` (`ld64.lld` + extracted Xcode SDK + Metal shader bundles) to see how far Linux-to-iOS/macOS cross-building actually goes.

also added 0.9s character dissolve transitions when swapping scenes on macOS, plus switched SwiftPM coverage checks to plain JSON output right in CI.

## 2026-07-04

### android live wallpaper engine (jni + agp 9)

got the Android live wallpaper working on `WallpaperService.Engine` wired directly to `aa-core` / `aa-render` via Rust JNI (`EnvUnowned` changes on recent `jni` crate + AGP 9 build setup).

retired Fire and Clock from the mobile wallpaper picker so users don't burn battery or stare at clipped digits on portrait phones, and put DOOM behind a double-gated opt-in (`-scaling` tuning included) since running a full DOS/POSIX emulator loop as a phone wallpaper is asking for thermal throttling :/

## 2026-07-03

### ios live photo pivot

apple doesn't give third-party apps an Android-style live wallpaper daemon on iOS, so the cleanest native route is generating real Live Photos (paired still + short `.mov` looped over `PHPhotoLibrary`) that users set as Lock Screen wallpapers.

hit two annoying iOS snags:

1. `PHPhotoLibrary.shared().performChanges` crashed with `@MainActor` isolation `SIGTRAP` when invoked inside an async actor helper; fixed isolation carefully around the completion block.
2. Xcode / SPM hit a `METAL_LIBRARY_OUTPUT_DIR` path collision when bundling Metal shaders inside the iOS target.

### native swift rewrite over expo + unified cli

started testing mobile with Expo + React Native Skia/Fabric (`tick()` loop), and quickly ran out of patience fighting JS bridge frame drops and native build plumbing. threw out the Expo shell and rewrote iOS in native SwiftUI + Metal directly over `aa-core`.

also pulled the scattered binaries together under one `aa` CLI entry point, added XDG `.desktop` / Windows `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` autostart registration, and finished `aa-web` wasm demos for the browser.

## 2026-06-25

### windows WorkerW verified on real windows

spun up a Windows Server 2019 spot VM on GCP over FreeRDP to test `aa-windows.exe donut` against real Explorer windows. WorkerW works: the donut sat right behind CMD and normal desktop windows :)

hit three concrete bugs getting the first frame on screen:

1. missing `VCRUNTIME140.dll` on stock Windows -> fixed permanently with `target-feature=+crt-static` in `.cargo/config.toml`
2. missing app icon -> generated `icon.ico` from `assets/logo.svg` and embedded via `winres`
3. silent startup crash from `WS_CHILD` + null parent HWND -> `CreateWindowExW` demands a valid parent when `WS_CHILD` is set, so passing the WorkerW host HWND directly fixed it

also added `#![windows_subsystem = "windows"]` so there's no ugly console window hanging around that kills the wallpaper if you close it. minor quirk on Windows Server RDP sessions: desktop icons disappear after `WM_SPAWN_WORKERW` (fine on Windows 10/11 consumer desktops, will double-check there later).

## 2026-06-24

### pixels > compilers (headless sway + theme bug)

first time actually seeing `aa-linux` render Wayland pixels without a physical monitor: ran headless `sway` (`WLR_BACKENDS=headless WLR_LIBINPUT_NO_DEVICES=1 WLR_RENDERER=pixman`), launched `aa-linux matrix amber` + `grim`, and grabbed the PNG.

the matrix rain rendered on a real layer-shell background surface... in green instead of amber. every test and `clippy -D warnings` was green, yet both Windows and Linux shells forgot to call `Scene::apply_base_color(theme.text)`. one-line fix in each shell and re-snapped to confirm actual amber pixels.

### wayland backend + real linux stack

got access to an Ubuntu 24.04 aarch64 build VM and finished the real `wlr-layer-shell` backend (`smithay-client-toolkit` background layer + `SlotPool` shm + `wl_surface.frame` pacing). only hit 8 minor `u32`/`usize` mismatches on first compile!

also noticed `scripts/setup.sh` had a `#!/bin/zsh` shebang and zsh-only function syntax (`CLEANUP() { ... }` missing `;`), so switching it to `#!/usr/bin/env bash` got `doom_ascii` building cleanly on Linux and proved DOOM-over-`forkpty` works end to end on Linux too.

### rust cross-platform port

to make native wallpapers happen on Windows and Linux without maintaining three engines, rewrote the ~1800-line Swift `AsciiArcadeCore` in Rust (`aa-core`, `aa-render`, `aa-doom`, `aa-windows`, `aa-linux`). `portable-pty` gives ConPTY on Windows and `forkpty` on Linux/macOS under one API, so DOOM comes along for free.

two sneaky bugs during integration:

- a float-drift accumulator bug in `Stepper` occasionally swallowed a due tick (fixed with an epsilon)
- a screen-buffer test assumed terminal auto-wrap, whereas `doom_ascii` writes explicit newlines per scanline

landed both WorkerW (`windows` crate + GDI `StretchDIBits`) and X11 root-pixmap (`x11rb` setting `_XROOTPMAP_ID` / `ESETROOT_PMAP_ID`, covering XWayland too).

### stable signing identity + doom fixes

macOS `make-app.sh` used ad-hoc signing (`codesign --sign -`), changing the `cdhash` every rebuild and making TCC re-prompt for Accessibility on every single install. added `scripts/setup-signing.sh` to generate a constant self-signed identity (OpenSSL 3 PKCS#12 needs `-legacy -keypbe PBE-SHA1-3DES -certpbe PBE-SHA1-3DES -macalg sha1` or macOS `security import` rejects the MAC!).

also fixed three DOOM visuals back-to-back:

- **black screen regression:** reinstalls defaulted to `INCLUDE_DOOM=0` AND `drawBitmap` skipped uncolored cells (`nil` color), hiding the error text itself! fixed fallback color + turned `INCLUDE_DOOM=1` back on
- **upside down framebuffer:** `drawBitmap` computed `rect.maxY - (row+1)*cellH` inside a flipped `NSView` (`isFlipped = true`), flipping the whole game vertically right past four screenshots until I noticed the HUD was at the top :D
- **resolution & brightness:** bumped default scaling `2 -> 1` (native 320x200 so HUD digits and menu text are actually readable) and bumped `DOOM_GAMMA` from `0` (pitch-black shadows) to `2` via `-fixgamma 2`

## 2026-06-23

### capture tools, packaging & core text speedups

since `⌘⇧3` / `⌘⇧4` skips the desktop wallpaper window layer completely, added built-in screenshot (`⌘⌥S`, saves to `~/Desktop` + clipboard) and 3-second `.mp4` recording (`⌘⌥R`, `CGWindowListCreateImage` -> `AVAssetWriter` at 15fps).

turned the tool into a proper self-distributed `.app` + DMG (`SMAppService.mainApp` login item, `UserDefaults` state, BSD Freedoom WADs bundled, `doom_ascii` opt-in). skipping Mac App Store permanently because global key capture + desktop wallpaper levels don't survive App Sandbox.

fixed two big scene/perf issues too:

- reseeded Game of Life with real gliders, pulsars, and glider guns on solid `█` 3x3 blocks because uniform random soup quickly decayed into boring static ash (note: transparent desktop captures composite over white matte in screenshots, not real black!)
- replaced `NSMutableAttributedString` rebuilds (which choked Fire's ~10k gradient cells) with a batched Core Text glyph renderer bucketed by color + capped `CVDisplayLink` around ~30fps, cutting draw time down to ~8ms/frame

expanded the cabinet from Donut/Helix/DOOM to include Matrix rain, Doom-fire, Life, Pipes, and a big block-digit Clock using `SteppedScene` + `ColoredFrame`, plus 90s idle auto-cycling. (quirk: AppKit pulls in QuickDraw `RGBColor`, so we qualify `AsciiArcadeCore.RGBColor`.)

## 2026-06-10

### merged & pushed public

merged the old `donut` and `doom` repos via `git subtree` into [github.com/Builder106/ascii-arcade](https://github.com/Builder106/ascii-arcade), wrote `DoomScreenBuffer` (parses home/clear/erase + SGR truecolor without dragging in a full terminal emulator), and kept the Vapor browser path around as a fallback.

first macOS CI run blew up because `macos-14` had Swift 5.10 while `Package.resolved` v3 + Vapor 4.121.4 required Swift 6.0; bumped CI to `macos-15`. also hit a local annoyance where SwiftPM's `build.db` throws `disk I/O error` on Google Drive FUSE mounts, so local-disk clones are needed for heavy builds.

## 2026-04-29

### donut wallpaper prototype

first working `DonutCore` + AppKit desktop-level `NSWindow` with scanlines, glow, and Hacker / Amber / Ice / Ghost color presets.

## 2025-09-24

### doom-over-pty

earliest prototype: `doom_ascii` wrapped in a `forkpty` bridge streaming to `xterm.js` over a Vapor WebSocket plus a hotword watcher. messy in pieces, later became the heart of `DoomScene`.
