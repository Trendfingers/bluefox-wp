# BlueFox Email Subscribe — WordPress plugin

Adds visitors to a [BlueFox Email](https://bluefox.email/) subscriber list from an Elementor Pro form or the `[bluefox_subscribe]` shortcode. The API key stays on your server. After activation: **Settings → BlueFox Email**.

## Latest release

| Version | File | SHA-256 |
|---|---|---|
| 0.1.0 | [`releases/bluefox-email-0.1.0.zip`](releases/bluefox-email-0.1.0.zip) | `79663443dba51b94cc17b7841ceaaa97354f00bd0ac399bd44957cd7c01e2722` |

Requires WordPress 6.4+ and PHP 8.1+. License: GPL-2.0-or-later (the source code is inside the ZIP).

## Install

1. Download the ZIP and check it:
   - Windows: `Get-FileHash -Algorithm SHA256 bluefox-email-0.1.0.zip`
   - Linux/macOS: `sha256sum -c bluefox-email-0.1.0.zip.sha256`
2. WordPress admin → **Plugins → Add New → Upload Plugin** → choose the ZIP → **Install Now** → **Activate**.
   (Or unzip it into `wp-content/plugins/` — the archive contains a single `bluefox-email/` folder.)
3. Updating: upload the newer ZIP; WordPress offers to replace the installed version.

Developed by [Trendfingers Ltd](https://trendfingers.com/plugins-extensions).
