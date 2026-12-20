# Timms Signature Series — Virtual Vault

A fan-made virtual binder for the fictional Oklahoma State Road to Glory career of Cordale Timms (#7).

## Site contents

- 12 released cards (nine freshman originals, ST-010, ST-011, and CT-012).
- 24 front/back PNG images in `cards/`, including the corrected CT-012 hair artwork.
- Interactive browser-based flipping, enlarged card viewing, and collection filters.
- An unreleased **Grandfield Origins** concept, clearly marked as not yet approved.

## Publish on GitHub Pages

1. On GitHub create a **public** repository called `timms-virtual-vault`.
2. Upload `index.html`, `.nojekyll`, `cards.json`, and the complete `cards/` folder to the repository root. Commit these files to `main`.
3. In repository **Settings → Pages**, set Source to **Deploy from a branch**, Branch `main`, Folder `/(root)`, then Save.
4. Your URL will look like `https://YOUR-USERNAME.github.io/timms-virtual-vault/`.

If all files are committed, GitHub Pages republishes the same website URL when updates are pushed.
Do not upload only the ZIP archive: extract it first so `index.html` exists at the root.

## Adding a card later

Add front and back art to `cards/`. Add one entry in the array in the `index.html` script, and in `cards.json` for archival tracking. Commit the files to `main`. Maintain original IDs and approved artwork. A new card is never auto-published solely because it was discussed in ChatGPT.

## Notes

All visual collectibles and simulated stats are fictional and unofficial. This is a public portfolio website if hosted using a public repository. No private information, photo files, or internal project notes beyond the released art should be committed.