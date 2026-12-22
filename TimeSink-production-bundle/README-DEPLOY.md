# TimeSink — production deployment bundle

## Files
- `index.html` — the cleaned single-page application.
- `sw.js` — separate service worker with same-origin caching and versioned cache cleanup.
- `manifest.json` — installable PWA metadata.
- `icon-192.png`, `icon-512.png` — generated PWA icons.

## Deploy
1. Upload **all five files** to the same directory on a static host.
2. Serve the site over HTTPS (required for service workers outside localhost).
3. Configure the host to serve `index.html` for the site root.
4. Replace the SEO/social metadata with the final public domain and add a real Open Graph image after the domain is known. The placeholder `your-domain.com` references were removed rather than publishing incorrect metadata.
5. Test a fresh browser profile and an existing profile. If a previous service worker has cached an old version, unregister it once in browser DevTools > Application > Service Workers, then reload.

## Important product limitations
- This is a static, client-side app. Progress is stored in each visitor's browser; it is not synced across devices and can be cleared by browser settings.
- XP, coins, streaks and achievements are client-side game mechanics, not secure server records. Users can modify local storage or imported backups.
- No backend, account system, analytics, or server-side validation is included.

## Changes made
- Removed the accidental extra HTML document and the pasted icon-generator/service-worker snippets from the end of the page. Those belong in separate files.
- Removed fake aggregate review/rating structured data and invalid placeholder canonical/social URLs.
- Added a real PWA manifest, generated icons, and a separate service worker.
- Restricted reset actions to TimeSink's `ts_` local-storage keys instead of clearing the entire site's local storage.
- Added validation and allow-listing for imported backup fields before applying them.
- Added a page-hide persistence flush to reduce loss of pending saves.
- Added basic touch support to the particle playground and improved canvas scaling on small screens.
- Added safer `noopener,noreferrer` handling for share popups.

## Validation performed
- JavaScript syntax checked with Node.js.
- Service-worker syntax checked with Node.js.
- PWA manifest and JSON-LD parsed as valid JSON.
- HTML document structure checked for one doctype and one root `<html>` element.

This is a static pre-deployment cleanup, not a substitute for live browser/device testing, accessibility review, security-header configuration, or final domain-specific SEO setup.
