# Beza Youth Floor 3D

Interactive 3D model of the Beza youth floor (3rd floor, Beza Africa Christian Worship Center).
Open `index.html` through a web server; it loads `model2.json`, `floor.jpg`, `emblem.png` and `screen.jpg` from the same folder.

## Publish with GitHub Pages
1. Create a public repository (for example `beza-youth-floor-3d`) and upload every file in this folder to it.
2. Settings → Pages → Build and deployment → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` → Save.
3. After a minute the site is live at `https://<your-username>.github.io/beza-youth-floor-3d/`.

## Publish with Firebase Hosting
1. Install the Firebase CLI once: `npm install -g firebase-tools`, then `firebase login`.
2. In this folder run: `firebase deploy --only hosting --project <your-firebase-project-id>`.
3. The site is live at `https://<your-firebase-project-id>.web.app`.
