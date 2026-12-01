# Case Finder: iPhone web app

This folder is the Casebook Case Finder as an installable, offline web app. Host it once, add it to your iPhone home screen, and it then runs full-screen and works without internet.

## 1. Host it on GitHub Pages (free, about 5 minutes, easiest from a computer)

1. Sign in at github.com (create a free account if needed).
2. Click **+ → New repository**. Name it `casefinder`, choose **Public** (free GitHub Pages needs a public repository), and click **Create repository**.
3. On the new repository page, click **uploading an existing file**. Drag in everything inside this folder: `index.html`, `sw.js`, `manifest.webmanifest`, `pdf.min.js`, `pdf.worker.min.js`, the `icons` folder and this README. Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then click **Save**.
5. After a minute or two the page shows your address, for example `https://your-username.github.io/casefinder/`.

## 2. Install it on the iPhone

1. Open that address in **Safari**.
2. Tap **Share → Add to Home Screen → Add**.
3. Open **Case Finder** from the home screen once while online, so it saves itself for offline use.
4. To open cases, first save the casebook PDFs in the Files app (On My iPhone or iCloud Drive). Then tap **Link your casebook PDFs** and pick them. Each PDF is linked once and stays on the phone.

## Good to know

- Anyone who has the address can open the index (titles, tags, page numbers and short problem statements). Your casebook PDFs are never uploaded: they stay on your phone.
- Linked PDFs and your done/starred marks belong to the home-screen app. Deleting the app from the home screen deletes them too.
- To publish an update, replace the files in the repository. The app picks up the new version the next time it is opened online.
