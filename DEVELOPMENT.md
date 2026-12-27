# Greater Greece: 2024 — v6 development export

This portable export contains the game files from the published version 6. The original site remains unchanged. It is a static HTML/CSS/JavaScript browser game with no build step or package manager required. The live engagement scenes are fictional arcade visuals with scripted effects, not operational weapon simulations.

## Start with GitHub on iPhone

1. In Safari, open https://github.com/new and create a **private** repository called `Greater-Greece-2024`. Initialize it with a README. Do not publish the source publicly until third-party photo licenses have been checked.
2. Download the ZIP to Files on your iPhone. On your repository's main page, choose **Add file > Upload files**, select the ZIP from Files, and commit it. If GitHub proposes a branch, merge its pull request into the default branch before proceeding.
3. On the repository main page, tap **Code > Codespaces > Create codespace on main** (or the default branch). If controls are missing, request the desktop website in Safari. Codespaces is a cloud workspace, with a limited free monthly allowance. Avoid enabling paid overages.
4. In the Codespaces terminal, paste these lines to extract and commit the game files:

```sh
unzip -o Greater-Greece-2024-v6-source.zip
git add dist DEVELOPMENT.md
git commit -m "Import Greater Greece 2024 v6 source"
git push
```

5. Start a preview in the Codespaces terminal:

```sh
python3 -m http.server 8000 --directory dist
```

Open the forwarded port 8000 from the Ports panel or the preview notification. Keep port visibility private. Stop the server with Ctrl+C and stop the codespace when finished to conserve the free allowance.

On a computer, extract the ZIP and run the same Python server command from the extracted root. The game is at http://localhost:8000.

## Source map

- `dist/index.html` — page structure and script loading.
- `dist/style.css` — responsive layouts, engagement controls and visual theme.
- `dist/game.js` — campaign data, inventory and economy functions, UI, browser-local saves and fictional engagement playback.
- `dist/catalog.js` — aircraft, naval, ground and defense reference catalogs.
- `dist/models.js` — original stylized 3D meshes for scene actors.
- `dist/cinema.js` — WebGL/canvas renderer, visual effects, fictional scene animations and cameras.
- `dist/photo-data.js` — equipment photo references.
- `dist/assets/` — images, concept sheets, and scene art; `dist/assets/photos/sources.json` records existing photo sources.

The archive intentionally excludes hosting credentials, Git metadata, ChatGPT publication configuration, and personal campaign save data. To migrate progress, use the original game's **Save & settings** export feature, then use the corresponding import feature in the new copy. Your progress resides in browser-local storage, separate from these source files.

## Development advice

Create a new Git branch for each significant update and preserve the original v6 source. Keep the campaign and inventory data separate from visuals. Improve the original 3D assets, lighting, camera work, arcade animation, UI, performance and accessibility incrementally. Test all three visual theaters and save/import behavior after changes. The game can be developed with ordinary web tools; the existing source does not require Three.js, Godot or Blender, although those may be useful for later visual upgrades.

The cinematic renderer now choreographs projectile trails from moving display aircraft to their staged impact points, keeps the target and burst together during the exit animation, and banks aircraft according to their flight paths. These are authored visual effects only; they do not model real weapon behavior, performance or outcomes.

## Asset rights

The package preserves the images and existing source credits from the user's current game for private development and backup. Some reference photos are third-party images with unverified reuse permissions. Review their individual source and license before publicly redistributing or commercializing the game, and replace any unsuitable images with original or appropriately licensed art. No blanket rights grant is implied.
