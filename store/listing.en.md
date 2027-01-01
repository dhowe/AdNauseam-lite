# Store listing (English)

## Name

AdNauseam Lite

## Short description

Fight back against advertising surveillance

## Description

AdNauseam Lite is the Manifest V3 version of AdNauseam, a free and open-source browser extension that fights back against tracking by advertising networks.

Like an ad blocker, it hides the ads on the pages you visit. It also collects them in a vault you can explore, and quietly visits each one in the background, so that the profile advertising networks build about you becomes less reliable.

- Hides ads and blocks trackers and malicious sites, using the same filter lists as uBlock Origin Lite, on which it is built
- Shows the ads it has collected in the AdVault, with an estimate of their cost to advertisers
- Can be turned off, or set to strict blocking, on any site
- Keeps your ads and settings in your browser: nothing is sent to us

What to expect:

- AdNauseam Lite makes requests to the addresses of the ads it collects. This is its purpose, and it cannot be turned off separately in this version. To stop it on a site, disable AdNauseam Lite there.
- Use it on its own. Turn off other ad blockers, including AdNauseam, while it is enabled.

AdNauseam is made by Daniel C. Howe, Helen Nissenbaum and Mushon Zer-Aviv.

Source code: https://github.com/dhowe/AdNauseam
Help: https://github.com/dhowe/AdNauseam/wiki/AdNauseam-Lite

## Single purpose

Protect the user from advertising surveillance, by hiding ads, blocking trackers, and visiting the collected ads to obfuscate the user's advertising profile.

## Permissions

| Permission | Why it is needed |
| --- | --- |
| Access to all sites | Ads and trackers can be on any page. Needed to hide and collect ads, and to visit their addresses. |
| `declarativeNetRequest` | Blocks or allows requests according to the filter lists. |
| `scripting` | Injects the styles and scripts that hide ads and detect them on a page. |
| `userScripts` | Runs the custom filters that the user writes or imports. |
| `activeTab` | Lets the popup, element picker and zapper act on the current page. |
| `storage`, `unlimitedStorage` | Keeps the settings, filter lists and collected ads in the browser. |
| `offscreen` | Visits the collected ads, and compiles the user's custom filters. Neither can run in a service worker. |
| `alarms` | Runs deferred maintenance jobs. |

## Data

- No analytics, no accounts, and no server of ours receives data.
- The collected ads, including the address and title of the page where each was found, are stored only in the browser. The user can export or delete them from the vault.
- Visiting an ad sends a request to the advertiser's address, with the browser's cookies for that address, as a click would.
- Filter lists are part of the package. The extension only downloads a list when the user imports one.

## Notes for the reviewer

1. Open a page with ads. They are hidden, and the toolbar icon shows how many were collected.
2. Click the icon, then open the vault to see them.
3. The visits to ads are the `GET` requests made by `offscreen.html`.

The code is not minified, except for third-party libraries. Build instructions: https://github.com/dhowe/AdNauseam-lite/blob/main/BUILD.md
