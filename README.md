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

## Drawing a circuit
- Pick a tool, then **tap the line between two dots** to place it: Wire, Resistor, V source, I source, Dep. V, Dep. I.
- **Edit:** tap a part to set its value (with prefix menu), name and direction.
- **What's given** (resistors): Resistance, Voltage (a "4 V across it" problem), Current ("3 mA through it"), Not given, or **Unknown**.
- **Unknown:** the app finds the value that makes a condition true, e.g. "Rx so that Rx absorbs 5 mW".
- **Dependent sources:** pick the part that controls them, voltage across or current through, and the gain (e.g. 2 × Ix).
- **Label:** tap dots to name points a, b, c…, then add V_ab under *Voltage between points*.
- **I arrow / V arrow:** place signed current and voltage arrows. **Erase**, **Undo**, and **Examples** (basic circuits plus Chapter 2 problems).
- Power in the table follows the passive sign convention (absorbed / supplied).
- **Passive sign convention switch** (under the tools): V and I arrows on a part become a linked pair with the current pointing into the + end. Flipping one flips both, and each pair shows P = V·I (positive = absorbed, negative = supplied).

## Updating
Upload a changed `index.html` to the repo the same way. The app picks up the new version the next time you open it with internet.

## Notes
- Your values and arrows are saved on the phone.
- The site address is public, but nobody will find it unless you share it.
- To try it on your PC first, open the same address in Chrome or Edge. You can install it there too, from the ⊕ icon in the address bar.
