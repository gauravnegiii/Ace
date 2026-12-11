ACE - home workout tracker (installable web app)

WHAT'S IN THIS FOLDER
index.html, manifest.webmanifest, sw.js and the icon files. Keep them together.

STEP 1 - PUT IT ONLINE (it needs https to install)
Any static host works. Easiest options:
- Netlify Drop (app.netlify.com/drop): drag this whole folder onto the page.
- GitHub Pages: upload the files to a repository and turn on Pages.
- Cloudflare Pages: create a project and upload the folder.

STEP 2 - INSTALL IT ON YOUR PHONE
- iPhone: open the link in Safari, tap Share, then Add to Home Screen.
- Android: open the link in Chrome, open the menu, then Install app
  (or Add to Home screen).

MOVING YOUR EXISTING WORKOUTS
Your data is stored per website, so the new app starts empty. In the old
version, open History, tap Show backup and copy the text. In Ace, open
History, paste it into the box and tap Restore from text.

UPDATING LATER
If you change index.html, edit the version name at the top of sw.js
(for example ace-v1 to ace-v2) so phones pick up the new copy.
