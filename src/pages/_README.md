# Pages directory

This folder controls the website's URLs. Astro uses file-based routing: most files here become pages, and their location determines their web address.

This guide begins with `_`, so Astro ignores it instead of publishing it as a page. Keep the underscore if this file is renamed.

## Structure

- `index.astro` is the Home page at `/`.
- `about.astro` is the About page at `/about`.
- `portfolio.astro` is the portfolio index at `/portfolio`.
- `resume.astro` is the Resume page at `/resume`.
- `portfolio/[slug].astro` is the shared template for normal project pages. `[slug]` is replaced by each project Markdown filename.
- `portfolio/internship-work.astro` is a custom page that overrides the shared template for that address.

Page files normally import `BaseLayout`, reusable components, and data near the top between `---` lines. The HTML-like middle controls content. The `<style>` section at the bottom contains styles used only by that page.

## Edit an existing page

Open the file matching the page address. Plain words between `>` and `<` are usually visible text. Imports, braces, component names, and code between the opening `---` lines control behavior and should be changed carefully.

Save the file, run `npm run dev`, and review that page at desktop and phone widths. Test every changed link or button.

## Add a page

1. Create a lowercase `.astro` filename using hyphens instead of spaces, such as `services.astro`.
2. Copy the structure of a simple existing page so it includes `BaseLayout` and established container styles.
3. Change the title and content. The example becomes available at `/services`.
4. Add a link in `src/components/Nav.astro` only if the page belongs in the main navigation.
5. Test the new address and run `npm run build`.

For a nested address such as `/services/design`, create `services/design.astro`.

## Rename or remove a page

Renaming a page file changes its URL. Update every navigation link, button, and reference to the old address. Deleting a page removes that URL; old links will stop working unless a redirect is added.

Do not create ordinary notes or draft `.astro` or `.md` files here because Astro may publish them. Project descriptions belong in `src/content/projects`, not here.
