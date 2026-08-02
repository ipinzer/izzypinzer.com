# Content directory

This folder contains portfolio project records. Astro turns each Markdown file in `projects/` into a project that appears on the website.

## Structure

- `projects/` contains one `.md` file per project.
- `../content.config.ts` defines the allowed project settings and validates them during a build.

Do not put a normal `README.md` inside `projects/`: Astro would try to treat it as a project. Keep this guide here, one level above the collection.

## How a project is connected

A project slug is the Markdown filename without `.md`. For `beach-house.md`:

- The page address is `/portfolio/beach-house`.
- Photos belong in `src/assets/projects/beach-house/`.
- Photo descriptions use the `beach-house` key in `src/data/manifest.json`.
- An optional PDF uses the `beach-house` key in `src/data/presentations.json`.

Use lowercase letters, numbers, and hyphens for slugs. Do not use spaces. The slug `internship-work` is reserved for a custom page.

## Project file structure

Each file begins with settings between two `---` lines, followed by the visible description:

```markdown
---
title: "Beach House"
category: other
order: 1
cover: "03.jpg"
meta:
  When: "Spring 2026"
  Programs: "Revit, Enscape"
---

Write the project description here.

**Concept:** Write the concept here.
```

- `title` is the visible title.
- `category` must be `featured`, `other`, or `internship`.
- `featured` projects appear on Home and Portfolio; the other categories appear only on Portfolio.
- `order` is a number. Lower numbers appear first within a category.
- `cover` is optional and must exactly match a project photo filename.
- `meta` is optional. Its indented label/value rows appear beside the description.

## Add or copy a project

1. Copy a similar `.md` file in `projects/` and rename the copy with the new slug.
2. Replace all settings and description text.
3. Create the matching image folder under `src/assets/projects`.
4. Add photo descriptions and an optional presentation mapping in `src/data`.
5. Test the Home, Portfolio, and project pages, then run `npm run build`.

## Edit, hide, or remove

- Edit: change settings or description in the matching `.md` file. Preserve the `---` lines and indentation.
- Reorder: change `order`, then check for ties or unexpected category ordering.
- Feature or unfeature: change `category` between `featured` and `other`.
- Hide: rename `project-name.md` to `project-name.md.disabled`. Rename it back to publish it again.
- Rename: rename the file and every matching slug in Assets, `manifest.json`, and `presentations.json`. This changes the public URL.
- Remove: delete the Markdown file, matching image folder, manifest section, presentation mapping, and presentation PDF.

Git records committed renames and deletions, so they can be restored later. Always build before committing.
