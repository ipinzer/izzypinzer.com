# Layouts directory

Layouts wrap page content with structure shared across the website. A layout is broader than a component: it usually controls the complete document shell around a page.

## Structure

- `BaseLayout.astro` supplies the HTML document, page title and metadata, global stylesheet, navigation, main content area, and footer.

Most files in `src/pages` render their content inside `BaseLayout`. A change here can affect every page.

## Edit the base layout

Use this file for site-wide document behavior such as metadata, shared navigation/footer placement, or resources needed on every page. Page-specific headings and content belong in `src/pages`; reusable sections belong in `src/components`; global visual rules belong in `src/styles/global.css`.

When editing the title or metadata logic, inspect browser tabs and page source on more than one route. When changing structure, test Home, Portfolio, one project, About, and Resume at desktop and phone widths.

## Add, rename, or remove a layout

Add another layout only when a group of pages genuinely needs a different document structure. Import it explicitly in those pages. Before renaming or removing a layout, search for all imports and update them. Because layouts have a site-wide effect, always run `npm run build` after changes.
