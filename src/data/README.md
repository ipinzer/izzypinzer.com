# Data directory

This folder holds structured website text and mappings in JSON files. JSON is read by page and component code; invalid punctuation will stop the production build.

## Structure

- `site.json` contains the name, professional title, email, location, LinkedIn details, copyright, and Home-page biography.
- `about.json` contains the About-page heading and biography paragraphs.
- `resume.json` contains the Resume-page summary, education, experience, skills, and awards or activities.
- `manifest.json` maps photo filenames to accessible descriptions.
- `presentations.json` maps project slugs to downloadable PDFs in `public/presentations`.

## JSON editing rules

- Keep keys and text inside double quotation marks.
- Separate neighboring items with commas.
- Do not place a comma after the final item in an object or list.
- Keep square brackets around lists and curly braces around grouped fields.
- To add a complex item, copy one complete neighboring item, including its braces, then edit the copy.

Visual Studio Code highlights many JSON mistakes. Run `npm run build` after every change; errors often identify the filename and line.

## Edit site, About, or resume text

Open the matching file, change only the text inside quotation marks, and preserve punctuation. To add a paragraph or list item, copy an existing quoted item and add a comma between it and its neighbor. To remove one, delete the complete item and one adjoining comma.

`site.json`'s `tagline` is stored for future use but is not currently displayed. Replacing the Resume-page text does not replace the downloadable PDF; that file lives at `public/Izzy_Pinzer_Resume.pdf`.

## Edit photo descriptions

`manifest.json` has `projects` and `about` sections. Every entry contains an exact `file` name and an `alt` description. The project key must match its project slug.

Describe what is visibly important, such as `Sunlit reception area with curved wood desk`. Avoid `image of` and do not use filenames as descriptions. When renaming or deleting an image, update its manifest entry at the same time.

## Edit project presentation links

Each `presentations.json` entry connects a slug to a PDF:

```json
"beach-house": "/presentations/beach-house.pdf"
```

The left side must match the project slug. The right side must begin with `/presentations/` and exactly match a file in `public/presentations`.

## Add or remove data

Before adding a new field, confirm that a page or component reads it; otherwise it will be stored but not displayed. Removing a field that code expects may break the site. Routine additions and removals inside existing paragraph, resume, manifest, and presentation lists are safe when their JSON structure is preserved.
