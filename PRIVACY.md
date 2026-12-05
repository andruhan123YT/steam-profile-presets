# Privacy Policy — Steam Profile Presets

_Last updated: 2026-12-05_

## Summary

Steam Profile Presets is a browser extension that lets you save and restore
Steam profile customization sets (background, frame, mini-profile, animated
avatar, game profile, profile theme, favourite badge, showcases, avatar
image). The extension stores data **only on your own computer**, in the
browser's local extension storage. No data is collected, transmitted, or
shared with the developer or any third party beyond Steam itself, which is
required for the extension to function.

## What data the extension handles

The extension processes the following data **only when you explicitly press a
button** ("Save current customization", "Apply", "Export", "Import"):

- **Steam profile customization items** (IDs, names and preview images of
  equipped frames, backgrounds, game profile, theme, favourite badge,
  showcase configurations).
- **Your Steam ID** of the currently logged-in account, read from your
  steamcommunity.com session.
- **Your avatar image** (only if the "Avatar image" checkbox is enabled when
  saving). Stored as a base64 data URL inside the corresponding preset.
- **Preset name** that you type yourself.

The extension does not read, store, or transmit your Steam password, login
cookies, or any access token. Requests to Steam are authenticated by your
browser's existing steamcommunity.com session, exactly as when you edit your
profile on the Steam website yourself.

## Where the data is stored

All presets are stored locally via the `chrome.storage.local` API on your
device. They never leave your machine unless **you** click "Export JSON",
which produces a file you can save or share at your own discretion.

## What we do NOT do

- We do **not** operate any server. There is no backend.
- We do **not** collect analytics, telemetry, crash reports, or usage data.
- We do **not** sell, rent, or share your data.
- We do **not** use your data for advertising or for any purpose unrelated
  to the single advertised function of the extension.
- We do **not** transfer your data to third parties.

## Network requests made by the extension

To do its job, the extension talks to Steam's own endpoints from your
browser, using your existing Steam session:

- `steamcommunity.com` — read your equipped items, inventory, profile edit
  page and avatar address; apply items, theme and favourite badge through
  the same service endpoints the Steam profile editor uses; upload the
  avatar; save showcase configuration.
- `*.steamstatic.com` — download your avatar image when "Avatar image" is
  enabled, and load item preview thumbnails shown in the popup.

These requests are made directly from your browser to Steam. They do not
pass through any server controlled by the developer.

## Permissions justification

- `storage` — to save your presets locally.
- Host permissions for `steamcommunity.com` and `*.steamstatic.com` —
  required to read and apply Steam profile customization and to show
  preset previews.

## Your control

- You can delete any preset from the popup at any time.
- You can remove all data by uninstalling the extension; Chrome clears its
  local storage on uninstall.
- Exported JSON files are owned and controlled by you.

## Account safety

The extension only performs the actions you would normally perform yourself
on your Steam profile edit page, and only when you press a button. It does
not run in the background, does not act on a schedule, and does not
interact with any account other than the one currently signed in to
steamcommunity.com in your browser.

## Contact

For questions about this policy, please open an issue in the extension's
public repository or contact the developer through the Chrome Web Store
support link on the extension's listing page.
