SATCHEL - offline travel organiser
==================================

These files are a complete installable web app (a "PWA"). Put the whole folder on any
free static host ONCE, open the link on your phone while you have signal, and add it
to your home screen. After that it opens with no signal at all.

Easiest hosts (all free):
  - Netlify Drop:   go to app.netlify.com/drop and drag this folder onto the page.
  - Cloudflare Pages: Workers & Pages > Create > Pages > Upload assets.
  - GitHub Pages:   put these files in a repo, then Settings > Pages > deploy from branch.

Then on your phone:
  iPhone:  open the link in Safari > Share > Add to Home Screen.
  Android: open the link in Chrome > menu > Install app.

Open it once while online so it can save itself (Settings inside the app shows
"Installed for offline use" when it is ready).

Your trips are stored on the phone itself. Use Settings > Copy backup now and then
and paste it into Notes or an email, because browsers can clear saved data.

Files:  index.html (the app), sw.js (offline caching), manifest.webmanifest + icons.
