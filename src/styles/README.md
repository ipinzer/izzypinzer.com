# Styles directory

This folder contains styles shared across the whole website.

## Structure

- `global.css` defines font imports, colors, spacing variables, typography, links, buttons, containers, and other site-wide defaults.
- Page- or component-specific styles usually live in the `<style>` section of the corresponding `.astro` file.

## Edit global appearance

Use the variables near the top of `global.css` for coordinated colors and spacing. Changing a variable can affect many elements at once. Edit shared selectors only when every use should change; otherwise place the rule in the page or component that owns it.

Do not remove font imports until checking every `font-family` variable. Keep text/background contrast readable and preserve visible keyboard focus styles.

## Add or remove styles

- Add a global rule when it is reused across several pages.
- Add a page-specific rule to that page's `<style>` section.
- Search for a class or variable before removing it to confirm nothing still uses it.
- Avoid creating a second rule that conflicts with an existing selector.

After any style change, run `npm run dev` and inspect Home, Portfolio, a project, About, and Resume. Check wide desktop and narrow phone widths, long headings, navigation wrapping, buttons, links, and keyboard focus. Finish with `npm run build`.
