# Third-party software

This is an independent integration for Herdr, not an official Herdr or Terminal Browser release.

The installer downloads the Apple Silicon runtime and source for [Terminal Browser v0.19.0](https://github.com/zenbu-labs/terminal-browser/releases/tag/v0.19.0) directly from upstream. It verifies both SHA-256 digests in `runtime-lock.json` before extraction and preserves the signed Electron 45.5.0 application.

Terminal Browser and its Pixel engine are Copyright 2026 Zenbu Labs, Inc. Their MIT license notices are preserved in `licenses/terminal-browser.txt` and `licenses/pixel.txt`, and copied into each installation. The native grid patch changes Pixel's full-frame image placement for native Herdr. The JavaScript patches adjust the user agent and tab selection and add cookie flushing, native agent handoff and in-page DevTools menus.

See the [Electron license](https://github.com/electron/electron/blob/v45.5.0/LICENSE) and [Chromium license](https://chromium.googlesource.com/chromium/src/+/main/LICENSE). The upstream source and lockfile specify the Rust dependencies used for the native build.

Herdr is separately installed and licensed under Apache-2.0. The workspace references its shipped mods; it does not redistribute their source.
