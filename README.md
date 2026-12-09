# Shifty's photography site

## Put it online (one time)
1. Create a new GitHub repository (for a personal site you can name it `yourusername.github.io`).
2. Upload everything in this folder, including the hidden `.github` folder.
   If the `.github` folder will not upload, use Add file > Create new file, type
   `.github/workflows/build-manifest.yml` as the name and paste the file contents.
3. Go to Settings > Pages, set Source to "Deploy from a branch", pick `main` and `/ (root)`, then Save.
4. Your site appears at the address GitHub shows on that page.

## Add photos (any time)
1. Open your repository on GitHub, then open `photos/` and the game's folder (for example `photos/vrchat`).
2. Add file > Upload files, drop your images, and press Commit changes.
3. Wait about a minute. A built-in job updates `photos.json` and the new photos appear at the top of the home feed, newest first.

Supported: jpg, jpeg, png, webp, avif, gif. Tip: resize big screenshots (around 2000 px wide) so the site loads fast.

## Add a new game
1. Create a folder inside `photos/` (for example `photos/elden-ring`) by uploading a photo to that path.
2. Open `site.json` and add a line to `games`:
   `{ "id": "elden-ring", "short": "elden", "name": "Elden Ring" }`
   The order in this list is the order of the links at the top right.

## Change the name
Edit `title` and `heading` in `site.json`.

Only you (and anyone you add as a collaborator) can change the site, because changes go through your GitHub repository.
