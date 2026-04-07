[alternative](https://greasyfork.org/en/scripts/572856-universal-domain-redirect
i made a good enough fix you can run on any browser with tampermonkey or violent monkey)
# MegaCloudFixFireFox

A Firefox extension that redirects all requests from `megacloud.blog` to `megacloud.tv`.

## Purpose

Some anime streaming sites reference megacloud.blog as their video host, which may be unavailable or blocked. This extension transparently rewrites those requests to megacloud.tv, both at the network level and inside the page itself.

## Files

- `manifest.json` - Extension manifest (Manifest V2, Firefox-compatible)
- `background.js` - Intercepts requests at the network level via the `browser.webRequest` API
- `content.js` - Patches fetch and XMLHttpRequest inside the page at document_start
- `rules.json` - Declarative redirect rules

## Installation

1. Go to `about:debugging#/runtime/this-firefox`
2. Click "Load Temporary Add-on"
3. Select the `manifest.json` file inside the `megacloudfixfirefox` directory

Note: Temporary add-ons are removed on browser restart. For permanent installation, the extension would need to be signed via Mozilla.

## How it works

Two layers of interception run simultaneously:

- `background.js` uses the `browser.webRequest` API to intercept and redirect any network request to `megacloud.blog` before the browser connects
- `content.js` patches `window.fetch` and `XMLHttpRequest.prototype.open` directly inside the page at `document_start`, catching requests that originate from iframes or player scripts before the network layer sees them

No data is collected or transmitted.

## Chrome version

A Chrome / Chromium-compatible version of this extension is available at [RAELIE1/MegaCloudFix](https://github.com/RAELIE1/MegaCloudFix).
