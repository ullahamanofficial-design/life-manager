Life Manager website
====================
Upload this whole folder to any static host (Netlify Drop, Cloudflare Pages, GitHub Pages).
The site needs HTTPS (all of those give it for free).

Files
- index.html            the app
- manifest.webmanifest  lets people install it on the home screen
- sw.js                 offline support
- icon-192.png, icon-512.png

Notes
- Each person's data stays in their own browser. There is no server and no shared login.
- Cloud backup and file upload only exist on claude.ai. On this website use the Backup text and the Drive link field.
- PDF download needs internet (it loads two small libraries).
