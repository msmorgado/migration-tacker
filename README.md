# Migration Roadmap Tracker

A lightweight, responsive checklist for your six-month New Zealand / Australia teacher-migration preparation.

## Features
- Check off tasks by month.
- Automatically saves progress in the current browser using `localStorage`.
- Export progress as a JSON backup and import it later.
- Print the checklist.
- No backend, account, or API key required.

## Run locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Create a new GitHub repository (for example, `migration-roadmap-tracker`).
2. Upload `index.html` and `README.md` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Open the URL shown in the Pages settings.

## Important: where progress is saved
Progress is stored in `localStorage` in the browser on the device where you use the app. It is not uploaded to GitHub and does not automatically sync between devices or browsers. If you clear browser site data, use a different browser, or switch devices, progress may not be available. Use **Export my progress** regularly and **Import backup** to restore it elsewhere.

GitHub hosts the app files; it does not host your private checklist progress. Anyone with the published site URL can use their own separate local checklist.

## Customizing
Edit the `months` array near the top of the `<script>` section in `index.html` to change month labels or tasks.
