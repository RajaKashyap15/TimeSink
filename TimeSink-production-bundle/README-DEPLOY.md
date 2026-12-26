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


## Firebase setup required before enabling account sync
1. In Firebase Authentication, enable Email/Password and Google providers.
2. Add the deployed website hostname (for example `timesink-self.vercel.app`) under Authentication > Settings > Authorized domains.
3. Create Cloud Firestore in production mode.
4. Publish the `firestore.rules` file supplied with this update.
5. Test signup, login, Google popup, password reset, guest use, and progress restore on a second browser profile before public release.

The app keeps guest progress in local storage. On first login, if cloud progress already exists, the user is asked whether to load cloud progress or upload the current browser progress. If no cloud profile exists, the current browser progress is uploaded to the new account.


## Firebase accounts and profile separation
- Guest progress continues to use the legacy `ts_` browser-storage keys.
- Signed-in local cache is isolated by Firebase UID using `ts_user_<uid>_` keys.
- Logging out switches the UI and active storage back to the guest profile; account progress remains in Firestore and the account-specific local cache.
- The Dashboard tab shows the signed-in user's account progress or a guest sign-in prompt.
- Publish the included `firestore.rules` before testing cloud sync. Do not use open read/write rules.
- Test account switching in a fresh browser profile before production deployment.

## Feature update
- Infinite Clicker now has Stop/Resume Auto controls. Stopping pauses passive coin generation; manual clicks remain available.
- Reset Clicker resets the coin balance, clicker upgrades, and click count after confirmation.
- Shop now includes 10 purchasable themes: Midnight, Ocean, Forest, Sunset, Mono, Lavender, Crimson, Arctic, Aurora, and Golden Hour.
- The signed-in dashboard includes a Donate for Wellbeing panel with UPI ID `rajakashyap01@ptyes`; the QR image area is intentionally blank for now.


## Media Tools update
- Added a separate Tools category with image-to-PDF, MP4-to-MP3, and direct MP4 URL download utilities.
- Image-to-PDF and MP4-to-MP3 process user-selected files locally in the browser. MP4 URL conversion and direct downloads require a public direct media URL whose host permits CORS.
- YouTube, Instagram and Facebook page URLs are not supported as downloader sources. Use the platforms' official download/export options for content you own or are authorized to save. No DRM, login, or platform restriction bypass is provided.
- Reset Clicker now clears clicker upgrades and click statistics while preserving the shared TimeSink coin wallet and purchased themes.
- The media conversion libraries (jsPDF and lamejs) are loaded from public CDNs, so an internet connection is required for these tools.

- MP4-to-MP3 and direct MP4 URL downloads now enforce a 2 GB limit (via `MAX_MEDIA_BYTES` and streamed `Content-Length`/byte-counter checks). Very large files processed entirely in browser RAM may still be limited by device memory.

- Added 11 interactive stress-relief games under the Stress Relief category (Bubble Wrap, Fidget Cube, Zen Sand, Slime Stretch, Sound Chimes, Calm Cards, Ink Ripples, Sky Lanterns, Color Flow, 5-4-3-2-1 Reset, and Worry Shredder).
- Fixed broken escaped newlines, ensured real-time header coin updates on every Infinite Clicker tap, and kept UPI/animated QR displayed at the bottom for guests and inside Dashboard for signed-in users.

- Added Direct P2P File Share (WebRTC DataChannel) under Media Tools with 25 GB cap (10 GB+ capable), backpressure control, and File System Access API streaming-to-disk for multi-GB receives.

- Updated Direct P2P File Share (v5) with explicit Sender/Receiver tabs, cryptographically generated 4-digit pairing code gate, exact filename/MIME/byte preservation, and 25 GB ceiling.
