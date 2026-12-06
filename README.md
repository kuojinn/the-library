# The Library

Folklore's research archive of Singapore brands. Each brand has its history, its story (as told, and as recorded), its values and promise (marked evidenced, claimed or inferred), where it's headed, and content angles, with a source behind every fact.

## What's in this folder

- `index.html` is the app. It's one page with no build step.
- `brands/<slug>.json` holds one record per brand. `brands/index.json` lists them.
- `SCHEMA.md` describes the record format. New brands follow it.
- `img/` holds the openly licensed images only (Wikimedia Commons, CC licences).

## Images and rights

The private Claude version of The Library shows every image. This GitHub copy includes only the images whose licence allows republishing (rights `"open"`). For copyrighted images (`"reference"`), the record keeps the title, credit and a link to the source page, and the app shows a link instead of the picture. Don't add copyrighted brand photos to a public repo.

## Put it on GitHub (no code needed)

1. On github.com, create a new repository called `the-library`.
2. Choose **Add file → Upload files**, drag in everything from this folder (keep the `brands` and `img` folders), then **Commit**.
3. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. The site appears at `https://<your-username>.github.io/the-library/` after a minute or two.

GitHub Pages sites are public, even when the repository is private, unless you're on GitHub Enterprise Cloud. Keep the repo private and skip step 3 if this research should stay internal.

## Adding a brand

Add `brands/<slug>.json` in the shape described in `SCHEMA.md`, then add the slug to `brands/index.json`.
