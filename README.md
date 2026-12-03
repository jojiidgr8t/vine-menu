# The Vine Cafe menu

A static site. No database, no build step.

## Deploy on Vercel
1. Create a GitHub repository and upload everything in this folder (index.html must be at the top level).
2. On vercel.com choose **Add New → Project** and import the repository.
3. Set Framework Preset to **Other**, leave the build settings empty, and click **Deploy**.

Or, with the Vercel CLI, run `vercel --prod` inside this folder.

## Update the menu
1. Open `your-site.vercel.app/editor`.
2. Edit, then tap **Download menu.json**.
3. In GitHub, upload it over the old `menu.json` (keep that exact name) and commit.
4. Vercel redeploys on its own.

Before going live, replace the sample items and untick "Show the sample menu notice".

## Good to know
- `/editor` has no password. Visitors can open it, but they cannot change your live menu.
- Drafts are saved only in the browser you edit in.
- To preview on your computer, run `python3 -m http.server` here and open http://localhost:8000.
  Opening index.html by double-clicking will not load the menu.
