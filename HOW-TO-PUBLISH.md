# Putting Pocket OrgChem on the web

This folder is the whole app. Upload all of it, keeping the `icons` folder inside, and anyone can open it at your own web address. No Claude account is needed. Once a phone has opened it, it also works offline.

## Option 1: GitHub Pages (free, public)

1. Sign in to GitHub (or create a free account).
2. Create a new **public** repository named `pocket-orgchem`.
3. On the repository page, choose **Add file → Upload files**. Drag in everything in this folder (index.html, manifest.webmanifest, sw.js, HOW-TO-PUBLISH.md and the icons folder), then choose **Commit changes**.
4. Open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, and choose **Save**.
5. After a minute or two, the page shows your address. It looks like `https://YOUR-USERNAME.github.io/pocket-orgchem/`.

## Option 2: Netlify Drop (drag and drop)

1. Go to https://app.netlify.com/drop.
2. Drag this whole folder onto the drop area.
3. Netlify gives you a preview address ending in `netlify.app`. The site stays behind a temporary password until you log in or sign up to claim it. After you claim it, check the site settings to make sure it is public.

## Put it on a phone like an app

- **iPhone (Safari):** open the address, tap **Share**, then **Add to Home Screen**.
- **Android (Chrome):** open the address, tap the **⋮** menu, then **Install app** or **Add to Home screen**.

It opens full screen with its own icon.

## Updating later

When the app changes, you'll get a new copy of this folder. Upload the new files over the old ones. Phones pick up the new version the next time they open the app with internet.

## Later: the app stores

With the site live, you can paste its address into https://www.pwabuilder.com to make an Android package for Google Play. That needs a Google Play developer account. The Apple App Store needs a paid Apple Developer membership and a Mac.
