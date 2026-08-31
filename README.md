# Kindling — deployment package

Everything needed to host Kindling as a real, installable web app.

## Files
- `index.html` — the app itself (same as before, now with manifest + icon links + service worker registration)
- `manifest.json` — makes it installable ("Add to Home Screen" on Android/iOS, or "Install app" in Chrome desktop)
- `sw.js` — service worker; caches the app shell so it opens even with no connection
- `icon-192.png`, `icon-512.png`, `icon-180.png` — home screen / app icons
- `icon.svg` — source icon if you want to redesign it later

## Deploy in 5 minutes (GitHub Pages, free)
1. Create a new repo on GitHub (public, e.g. `kindling`).
2. Upload all the files in this folder to the repo root (keep the filenames exactly as-is — `index.html` must stay named that).
3. Repo → Settings → Pages → set Source to your default branch, root folder.
4. GitHub gives you a URL like `https://yourname.github.io/kindling/` in a minute or two — that's your live app.

## Or: drag-and-drop hosting (no git needed)
Netlify Drop (`app.netlify.com/drop`) or Cloudflare Pages — drag this whole folder onto the page, get a live URL immediately. Same files, no setup.

## Installing it like an app
Once it's live at a real URL:
- **Android (Chrome)**: open the URL → menu → "Add to Home screen" / "Install app". It'll launch full-screen with the icon above, no browser chrome.
- **iOS (Safari)**: Share button → "Add to Home Screen".
- **Desktop (Chrome/Edge)**: an install icon appears in the address bar.

## Multiple people, one device (Profiles)
Kindling now supports separate profiles — useful if more than one person shares the same phone/browser and wants their reflections kept private from each other.

- Each profile can optionally have a PIN. **A PIN-protected profile is genuinely encrypted (AES-GCM)** — not just hidden behind a UI check. Without the correct PIN, that profile's sparks and reflections are unreadable, even by someone with direct access to the browser's storage.
- **Be realistic about what this is and isn't.** This is device-local protection between people sharing one browser — it is not a cloud account system, and profiles don't sync between devices (that's what the backup export/import feature is for). There is no "forgot my PIN" recovery: real encryption means a forgotten PIN makes that profile's data genuinely unrecoverable, by design. Write your PIN down somewhere if you use one.
- Existing users updating from a version before profiles existed: your data is automatically migrated into a single unnamed profile ("Me") the first time you open the updated app — nothing is lost, no action needed.
- Switch profiles or lock the current one anytime via the profile icon (top-left of the top bar).

## Share-to-Kindling (Web Share Target)
Once installed on **Android**, Kindling shows up as a destination in other apps' native Share menu — share a highlighted quote from a reading app, a link from your browser, anything with text — and it opens Kindling on the Add screen with that content pre-filled, ready to review and save as a spark.

- **Android/Chrome only.** iOS Safari does not support the Web Share Target API at all — there's no way to make "Share to Kindling" appear on iPhone.
- **Requires the installed home-screen app**, not just the site open in a tab.
- **If you already had Kindling installed before this update**: Android caches the manifest for installed PWAs and doesn't always notice it changed right away. If "Kindling" doesn't appear in your Share menu after redeploying, remove it from your home screen and reinstall it (Add to Home screen again) to force it to pick up the new manifest.

## Important: the Drive-connected buttons
"Also write to Drive," "Sync to Google Doc," and any Anthropic API calls in the app only work while running inside Claude's artifact preview, where those requests are authenticated for you automatically. Once this is hosted as a standalone site, those specific calls will fail (they already fail gracefully with an error toast — nothing breaks) since there's no logged-in Claude session to authenticate through. Local features — sparks, journaling, import, export/download, dark mode — all work exactly the same, fully offline-capable.

## Bumping the cache after you edit index.html
If you change index.html later, bump `CACHE_NAME` in `sw.js` (e.g. `kindling-v2`) — otherwise returning visitors may keep seeing a cached old version for a while.

## Next step: real native Android app
This PWA is already installable and works like an app, but if you want an actual Play Store listing:
- **Capacitor** — wraps this exact HTML/JS as a native Android project, ~30 min of Android Studio setup, minimal code changes needed.
- **Trusted Web Activity (Bubblewrap)** — turns the hosted PWA URL directly into a thin native wrapper for the Play Store, even less to maintain.
Both start from what's already in this folder — nothing here needs to be rewritten to go that route.
