# Nyumbani PWA: upload to GitHub Pages

Files (all 8 go in the ROOT of the repository, not inside a sub-folder):
index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png, README.md

1. github.com > New repository > name it nyumbani > Public > Create.
2. Click "uploading an existing file". Open this folder, press Ctrl+A, and drag the FILES (not the folder) into the page.
3. Wait for every file to show a green tick, then click Commit changes.
4. Settings > Pages > Source: "Deploy from a branch" > Branch: main, folder: / (root) > Save.
5. After 1-2 minutes your app is at https://YOUR-USERNAME.github.io/nyumbani/
6. On your phone open that link in Chrome > menu (three dots) > Install app (or Add to Home screen).

Updating later: change index.html, edit the version in sw.js (nyumbani-v1 to nyumbani-v2), upload again.
