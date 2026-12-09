---
"@caravan/wallets": major
"caravan-coordinator": patch
---

Upgrade `@trezor/connect-web` from 9.6 to 10.0.1. Trezor stops supporting Connect 9 on December 31, 2026 (https://connect.trezor.io/9/changelog/).

Connect 10 routes every Trezor call through Trezor Suite: the Suite desktop app (26.7.2+) over a localhost WebSocket, or Trezor Suite Web in a popup on Chromium-based browsers. The Trezor Connect popup and the standalone Trezor Bridge are gone, so Firefox and Safari users need Suite desktop.

Breaking changes for apps that use `@caravan/wallets`:

- If you set a Content Security Policy, allow `ws://127.0.0.1:21335` in `connect-src` (for Suite desktop) and `https://suite.trezor.io` in `frame-src` (for Suite Web's bootstrap iframe). A `Cross-Origin-Opener-Policy` of `same-origin` breaks the Suite Web popup; use `same-origin-allow-popups` instead.
- `TREZOR_CONNECT_URL` (and its `REACT_APP_`/`VITE_` variants) is no longer read. Connect 10 has no `connectSrc` setting.
- TrezorConnect is now initialized on the first Trezor interaction instead of at import time, so the browser's local network access prompt only appears for users who use a Trezor. If the user blocks that prompt, Trezor interactions use Trezor Suite Web instead of failing.

Errors thrown by Trezor interactions now carry the TrezorConnect error `code` (e.g. `Browser_LocalNetworkPermissionMissing`), and interaction messages now refer to Trezor Suite instead of the Trezor Connect window.
