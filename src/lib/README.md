# Library directory

This folder contains shared TypeScript helpers: code that prepares data for pages and components but does not render a page itself.

## Structure

- `images.ts` finds Home, About, and project source images; sorts them by filename; connects them to descriptions in `src/data/manifest.json`; and chooses project card covers.

## How image loading works

`images.ts` uses Astro's `import.meta.glob` to include supported image files at build time. `projectImages(slug)` finds images in the matching project folder and sorts them alphabetically. `projectCover(slug, preferredFile)` uses the requested cover or falls back to the first image. About images are also alphabetical, while the Home helper expects an image in `src/assets/home`.

Routine photo changes should be made in `src/assets` and `src/data/manifest.json`; this helper normally does not need editing.

## Edit or add helpers

Change this code only when image behavior or shared data processing must change. Keep exported function names stable unless every import is updated. Add a helper here when multiple pages need the same non-visual behavior; visual markup belongs in Components.

Before renaming or removing an exported function, search for all uses. Run `npm run build` after every change because image imports and TypeScript errors are detected during the build.
