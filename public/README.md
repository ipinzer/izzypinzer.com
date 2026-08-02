# Public directory

Files here are copied directly into the finished website without Astro processing. Their folder path becomes their public URL. For example, `public/presentations/office.pdf` is available at `/presentations/office.pdf`.

## Structure

- `CNAME` tells GitHub Pages to use the custom domain. Do not change or remove it unless the domain changes.
- `favicon.svg` is the small website icon shown in browser tabs.
- `Izzy_Pinzer_Resume.pdf` is downloaded from the Resume page.
- `presentations/` contains downloadable portfolio presentation PDFs.

Unlike photos in `src/assets`, public files are not resized or optimized. Keep PDFs reasonably compressed so downloads remain fast.

## Replace the resume

Delete the old PDF and drag in the new one. Keep the exact filename `Izzy_Pinzer_Resume.pdf`; otherwise the button in `src/pages/resume.astro` must also be changed. Open the Resume page locally and test the download button.

## Add or replace a presentation

1. Add the PDF to `presentations/` with a lowercase, hyphenated filename.
2. Add or update the project entry in `src/data/presentations.json`.
3. Open the project locally and test its Download presentation button.

To replace a PDF without changing links, use the same filename. To rename one, update `presentations.json`. To remove one, delete both the PDF and its mapping so the project no longer shows a broken download button.

## Other public files

Add a file here only when it must keep its original format and public filename. Website photos should normally go in `src/assets` so Astro can optimize them. Before removing any public file, search the repository for its filename to find pages or data that link to it.

Note: because everything in `public` is copied to the deployed site, this README is also publicly accessible as a file. It contains maintenance instructions only and no private information.
