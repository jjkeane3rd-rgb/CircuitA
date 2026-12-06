# Circuit Analyzer: phone app

An installable web app (PWA). Once it's online, you install it from your phone's browser. It gets its own home-screen icon, opens full-screen with no browser bars, and works offline.

## 1. Put it online (free, about 5 minutes, done once)

A phone can only install the app from an **https** address. GitHub Pages hosts it for free:

1. Sign in or sign up at https://github.com
2. Click **+ → New repository**. Name it `circuits`, set it to **Public**, and click **Create repository**.
3. On the new repo page, click **uploading an existing file**. Drag in **everything inside this folder**: `index.html`, `manifest.webmanifest`, `sw.js` and the `icons` folder. Then click **Commit changes**.
4. Go to **Settings → Pages**. Under *Branch*, choose **main** and **/ (root)**, then click **Save**.
5. After a minute your app is live at `https://YOUR-USERNAME.github.io/circuits/`

## 2. Install it on your phone

**iPhone (Safari):** open the address, tap **Share** → **Add to Home Screen** → **Add**.

**Android (Chrome):** open the address, then tap **Install** in the pop-up, or **⋮ → Add to Home screen → Install**.

Open it once while online. After that it works with no connection.

## Updating
Upload a changed `index.html` to the repo the same way. The app picks up the new version the next time you open it with internet.

## Notes
- Your values and arrows are saved on the phone.
- The site address is public, but nobody will find it unless you share it.
- To try it on your PC first, open the same address in Chrome or Edge. You can install it there too, from the ⊕ icon in the address bar.
