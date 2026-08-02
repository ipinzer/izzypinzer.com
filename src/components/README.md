# Components directory

Components are reusable pieces of interface shared by pages. Their filenames use `.astro`, and pages import them rather than repeating the same markup and styles.

## Structure

- `Nav.astro` renders the site name and primary navigation links.
- `Footer.astro` renders contact details, LinkedIn, and copyright information from `src/data/site.json`.
- `ProjectCard.astro` renders each clickable project image and title on Home and Portfolio.
- `Gallery.astro` renders the image gallery on project pages.

Each component can have three parts: setup code between `---` lines, HTML-like markup, and a `<style>` section. Values passed in from a page are called props.

## Edit a component

Use repository search before editing to see every page that imports the component. A change here may affect several pages at once. Visible text can usually be edited directly; data expressions inside braces come from another file and should remain intact unless behavior must change.

- Change navigation labels or destinations in the `links` list in `Nav.astro`.
- Change footer contact values in `src/data/site.json`, not in `Footer.astro`.
- Change card or gallery layout carefully because all projects use it.

## Add a component

1. Create a clearly named PascalCase file such as `ContactButton.astro`.
2. Define any required props and markup using a neighboring component as a pattern.
3. Import it into each page or component that should display it.
4. Test all uses at desktop and phone widths.

A component file does nothing until another file imports and renders it.

## Rename or remove

Search for the filename and component name first. Update all imports when renaming. Remove every import and use before deleting a component, then run `npm run build`; unresolved imports will fail the build.
