# Assets directory

This folder contains source photos imported by the website. Astro reads these files during a build and creates smaller optimized versions for visitors.

## Structure

- `home/` contains the single Home-page hero image.
- `about/` contains the About-page portrait and gallery images.
- `projects/` contains one folder per portfolio project.

Supported image types are `.jpg`, `.jpeg`, and `.png`, including uppercase extensions. Resize unusually large originals to about 2000 pixels on the longest side before adding them. Do not edit generated images in `dist/_astro`; they will be replaced by the next build.

## Home image

Keep exactly one image in `home/`. Delete the old image before dragging in its replacement. A wide landscape image works best. The Home page automatically uses the image it finds here.

## About images

Files in `about/` appear alphabetically. The first is the large portrait; every later image appears in the square gallery. Prefix names with numbers to control order, for example:

- `00-portrait.jpg`
- `01-studio.jpg`
- `02-process.jpg`

For every added or renamed image, update the `about` list in `src/data/manifest.json`. Remove the matching manifest entry when deleting a photo.

## Project image folders

Every folder inside `projects/` must use the exact slug of a Markdown file in `src/content/projects`. For `beach-house.md`, use `projects/beach-house/`.

Within a project folder, files appear alphabetically. The first image is the project-page hero and the rest form the gallery. Use `00.jpg`, `01.jpg`, and so on for predictable ordering. A PNG must keep `.png`; changing only the extension does not convert an image.

The first image is also the card cover unless the project Markdown file has a `cover: "filename.jpg"` setting. That setting changes the card only, not the project hero.

## Add, replace, reorder, or remove

- Add: drag the image from Finder into the correct folder, give it the next numbered filename, and add its description to `src/data/manifest.json`.
- Replace: delete the old file and add the replacement with exactly the same filename, or update every matching reference if the filename changes.
- Reorder: rename the numeric prefixes, then update filenames in `manifest.json` and any `cover` setting.
- Remove: delete the image and its entry in `manifest.json`. If it was named as a cover, remove or change the `cover` setting.
- Add a project folder: create it with the exact same slug as its project Markdown file.
- Remove a project folder: first confirm the matching project is also being removed or hidden.

After any image change, run `npm run dev` and inspect the Home, About, or project page. Then run `npm run build` to catch missing or invalid files.
