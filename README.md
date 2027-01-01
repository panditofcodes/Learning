# Interview Preparation Tracker

A static, responsive interview-topic tracker for GitHub Pages.

## Deploy
1. Upload `index.html` to the root of your GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select branch `main`, folder `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site.

## Progress storage
Progress is saved in this browser's `localStorage`. Use **Export progress** to download a JSON backup and **Import progress** to restore it in another browser/device. Clearing browser storage will remove local progress if it has not been exported.

## Topic content
The topic list is embedded in `index.html`; editing it requires changing the `TOPICS` constant.
