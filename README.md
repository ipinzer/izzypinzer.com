# Izzy Pinzer — Interior Architecture Portfolio

A portfolio website for **Isadora (Izzy) Pinzer**, built with [Astro](https://astro.build).

- Zero client-side JavaScript, optimized/responsive images (WebP/AVIF)
- Content lives in easy-to-edit Markdown + JSON — no CMS, no database
- Clean Scandinavian-minimal design (self-hosted Fraunces + Inter fonts)

## Set up on macOS

### Tools you need

- **macOS Terminal** — already installed at `Applications > Utilities > Terminal`.
- **Git** — used to download the repository and track changes.
- **Node.js 22.12.0 or newer** — runs Astro and the project tooling. npm is
  included with Node.js; it does not need to be installed separately.
- **Visual Studio Code** — the recommended editor. The
  [Astro extension](https://marketplace.visualstudio.com/items?itemName=astro-build.astro-vscode)
  is optional but provides syntax highlighting, formatting, and code completion.

The steps below use [Homebrew](https://brew.sh), the package manager for macOS.
If Homebrew is already installed, skip step 1.

### 1. Install Homebrew

Open Terminal and run the installer shown on the
[Homebrew website](https://brew.sh). When it finishes, follow any instructions
it prints to add Homebrew to your shell, then confirm it works:

```bash
brew --version
```

### 2. Install Git, Node.js, and Visual Studio Code

```bash
brew install git node@22
brew install --cask visual-studio-code
```

Add Homebrew's Node.js 22 installation to your shell path:

```bash
echo 'export PATH="$(brew --prefix node@22)/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Verify that every command is available. Node.js must report `v22.12.0` or
newer; npm is installed along with it.

```bash
git --version
node --version
npm --version
code --version
```

If `code` is not found, open Visual Studio Code, press `Command+Shift+P`, and
run **Shell Command: Install 'code' command in PATH**. Restart Terminal and try
`code --version` again.

### 3. Clone and open the repository

Choose a folder where you keep projects, then run:

```bash
cd ~/Documents
git clone https://github.com/ipinzer/ipinzer.github.io.git
cd ipinzer.github.io
code .
```

If GitHub asks for credentials when cloning, follow GitHub's
[authentication documentation](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github).
Cloning this public repository normally does not require authentication.

### 4. Install project dependencies

From the repository directory in Terminal, run:

```bash
npm install
```

This reads `package.json` and installs Astro and the other dependencies into a
local `node_modules/` directory. Run it again after pulling changes that modify
`package.json`.

### 5. Start the development site

You can start the website with a Visual Studio Code button or with a terminal
command. These are options for doing the same thing; use whichever is more
comfortable.

#### Option A: Use Run and Debug

1. Select the **Run and Debug** icon in the left sidebar. It looks like a play
  button with a small bug.
2. Choose **Website: Run locally** from the list at the top.
3. Select the green play button, or press `F5`.
4. Wait until the terminal prints a Local address, then open
  [http://localhost:4321](http://localhost:4321).

Use the red square Stop button in the debug toolbar to stop the server. If its
terminal remains open, click inside the terminal and press `Control+C`.

#### Option B: Use a Visual Studio Code Task

1. Select **Terminal > Run Task** from the menu bar.
2. Choose **Website: Start development server**.
3. Open [http://localhost:4321](http://localhost:4321) after the Local address
  appears in the terminal.

To stop it, open the Command Palette with `Command+Shift+P`, run **Tasks:
Terminate Task**, and choose the development-server task.

#### Option C: Use the terminal

```bash
npm run dev
```

Open [http://localhost:4321](http://localhost:4321) in a browser. Astro watches
the project files and refreshes the site as they change. Press `Control+C` in
Terminal to stop the server.

### 6. Verify a production build

Before submitting or deploying changes, create the static production site:

```bash
npm run build
```

The generated site is written to `dist/`. To inspect that build locally, run:

```bash
npm run preview
```

Then open the URL printed in Terminal, usually
[http://localhost:4321](http://localhost:4321). Press `Control+C` to stop the
preview server.

Visual Studio Code also provides matching options under **Terminal > Run Task**:

- **Website: Build production site** runs the same check as `npm run build`.
  It is also available with the default build shortcut, `Command+Shift+B`.
- **Website: Preview production build** runs the same server as
  `npm run preview`. Run the build task first, open the Local address shown in
  the terminal, and terminate the task when finished.

### Returning to the project later

```bash
cd ~/Documents/ipinzer.github.io
git pull
npm install
npm run dev
```

Adjust the first command if you cloned the repository somewhere else.

### Troubleshooting

- **`command not found: brew`** — restart Terminal and complete the Homebrew
  shell setup instructions printed by its installer.
- **The Node.js version is too old** — run `brew update && brew upgrade node@22`,
  then open a new Terminal window and check `node --version` again.
- **Port 4321 is already in use** — stop the other development server or run
  `npm run dev -- --port 4322` and open
  [http://localhost:4322](http://localhost:4322).
- **Dependency installation behaves unexpectedly** — make sure Terminal is in
  the repository (`pwd` should end in `ipinzer.github.io`), then run
  `npm install` again and use the first error shown to diagnose the issue.

## Project structure

The repository is organized by purpose. Most day-to-day content changes happen
in `src/content`, `src/data`, `src/assets`, and `public`. The files in
`src/pages`, `src/components`, `src/layouts`, `src/lib`, and `src/styles` control
how the website works and looks.

```
ipinzer.github.io/
  .vscode/            # shared VS Code tasks and Run configurations
  public/             # files served without processing, including PDFs
  scripts/            # maintenance and deployment helper scripts
src/
  assets/             # source photos that Astro optimizes during builds
    projects/<slug>/  # one photo gallery folder per project
    about/            # About-page portrait and gallery photos
    home/             # the Home-page hero photo
  components/         # reusable pieces such as navigation and footer
  content/projects/   # one Markdown description file per project
  data/
    site.json         # identity, contact details, and Home biography
    about.json        # About-page heading and biography
    resume.json       # Resume-page content
    manifest.json     # accessible descriptions for photos
    presentations.json # project names mapped to presentation PDFs
  layouts/            # shared page shell and metadata
  lib/                # code that finds and orders photos
  pages/              # one route or page template per website address
  styles/             # site-wide colors, fonts, spacing, and base styles
  content.config.ts   # rules that validate portfolio project settings
astro.config.mjs      # Astro website and build configuration
package.json          # Node.js version, dependencies, and npm commands
```

Each important folder contains its own `README.md` with local instructions.
The Pages guide is named `_README.md` because Astro ignores page files beginning
with an underscore; naming it `README.md` would publish an unwanted `/README`
page.

### Where should I make a change?

| Change | Folder or file | Local guide |
| --- | --- | --- |
| Change VS Code tasks, Run configurations, or extension recommendations | `.vscode` | [`.vscode/README.md`](.vscode/README.md) |
| Add, edit, feature, hide, or remove a project | `src/content` | [`src/content/README.md`](src/content/README.md) |
| Add, replace, reorder, or remove photos | `src/assets` | [`src/assets/README.md`](src/assets/README.md) |
| Change biographies, contact details, resume text, or photo descriptions | `src/data` | [`src/data/README.md`](src/data/README.md) |
| Replace the resume or project PDFs | `public` | [`public/README.md`](public/README.md) |
| Change a page heading or add a page | `src/pages` | [`src/pages/_README.md`](src/pages/_README.md) |
| Change navigation, footer, cards, or galleries | `src/components` | [`src/components/README.md`](src/components/README.md) |
| Change the shared page shell or metadata | `src/layouts` | [`src/layouts/README.md`](src/layouts/README.md) |
| Change shared image-loading behavior | `src/lib` | [`src/lib/README.md`](src/lib/README.md) |
| Change colors, fonts, spacing, or general appearance | `src/styles` | [`src/styles/README.md`](src/styles/README.md) |
| Use or maintain deployment helpers | `scripts` | [`scripts/README.md`](scripts/README.md) |

Do not edit `node_modules`, `.astro`, or `dist`. They are generated folders:
`node_modules` contains installed packages, `.astro` contains temporary Astro
data, and `dist` contains the latest production build. Their contents can be
recreated and are not committed to Git.

## Editing the website in Visual Studio Code

The Explorer in Visual Studio Code is the file list on the left side of the
window. Select a folder's arrow to open it, then select a file to edit it.
Unsaved files show a dot on their tab. Save with `Command+S`.

Before starting an edit:

1. Open the repository in Visual Studio Code.
2. Select **Source Control** in the left sidebar.
3. Open the **More Actions (`...`)** menu at the top of Source Control, then
  select **Pull** to download the latest work before making changes.
4. Open **Terminal > New Terminal** and run `npm install` if dependencies may
   have changed.

### File types used by this website

- **Markdown (`.md`)** contains project information and descriptions. Most text
  can be edited like a normal document.
- **JSON (`.json`)** contains organized lists of text. Keep all quotation marks,
  commas, square brackets, and curly brackets in place. A missing comma can stop
  the site from building.
- **Astro (`.astro`)** controls page layouts, fixed headings, and features. Edit
  these files carefully because they mix visible text with code.
- **Images and PDFs** are stored in `src/assets/` or `public/` rather than pasted
  into a document.

## Add a new portfolio project

Each normal project needs two things with the same short name: a Markdown file
and an image folder. This short name is called a **slug** and becomes part of the
page address. For example, the slug `beach-house` creates
`/portfolio/beach-house`.

Use lowercase letters, numbers, and hyphens only. Do not use spaces. Do not use
`internship-work`, because that name belongs to a custom page in this site.

### 1. Create the project description

1. In the Explorer, open `src/content/projects`.
2. Right-click the `projects` folder and select **New File**.
3. Name the file with the new slug and `.md`, such as `beach-house.md`.
4. Paste this template into the file and replace the example text:

   ```markdown
   ---
   title: "Beach House"
   category: other
   order: 1
   meta:
     When: "Spring 2026"
     Class: "Interior Architecture Studio"
     Professor: "Jane Doe"
     School: "Endicott College"
     Programs: "Revit, Enscape"
   ---

   Write the main project description here.

   **Concept:** Write the concept description here.

   **Process:** Write any process information here.
   ```

5. Save the file.

The two `---` lines and everything between them are project settings. Keep the
setting names and indentation exactly as shown.

- `title` is the title visitors see. It may contain spaces and punctuation.
- `category: featured` displays the project on both the Home and Portfolio
  pages under Featured Projects.
- `category: other` displays it under Other Projects on the Portfolio page.
- `category: internship` also displays it under Other Projects. It is available
  for internship-related work.
- `order` controls position within a category. Lower numbers appear first. The
  numbers do not have to be consecutive.
- `meta` creates the facts shown beside the description. Change, add, reorder,
  or remove rows as needed. Each row uses `Label: "Value"` and must remain
  indented by two spaces.

The text after the second `---` is the description. Leave a blank line between
paragraphs. Use `**Concept:**` to make a label bold, `## Heading` for a heading,
and `- Item` for a bulleted list.

### 2. Add and arrange the project photos

1. In the Explorer, open `src/assets/projects`.
2. Right-click the `projects` folder and select **New Folder**.
3. Give the folder exactly the same slug as the Markdown file, such as
   `beach-house`.
4. Drag `.jpg`, `.jpeg`, or `.png` photos from Finder into the new folder in
   Visual Studio Code.
5. Rename the photos `00.jpg`, `01.jpg`, `02.jpg`, and so on. Keep each file's
   real extension; a PNG should be named `00.png`, not `00.jpg`.

Photos appear alphabetically. The first photo is the large hero at the top of
the project page; the remaining photos form the gallery. Numbering with two
digits keeps the order predictable. To rearrange photos, rename their numbers.

For good performance, resize very large source images to no more than about
2000 pixels on their longest side before adding them. Astro creates optimized
copies when the site builds.

### 3. Choose a different card cover, if needed

By default, the first photo is also used on the Home and Portfolio cards. To use
another photo for those cards, add `cover` below `order` in the Markdown settings:

```markdown
order: 1
cover: "03.jpg"
meta:
```

The filename must exactly match a photo in that project's folder, including
capitalization and extension. This changes the card image only; the first
alphabetical photo remains the large project-page hero.

### 4. Add accessible photo descriptions

Photo descriptions help people using screen readers understand the images.
Open `src/data/manifest.json`, find the `projects` section, and add an entry for
the new slug following an existing project as an example:

```json
"beach-house": [
  {
    "file": "00.jpg",
    "alt": "Sunlit beach house living room with pale wood finishes"
  },
  {
    "file": "01.jpg",
    "alt": "Kitchen rendering viewed from the dining area"
  }
]
```

Add a comma between this project and the next project in the file. Each `file`
must exactly match its photo. Describe what is visible rather than writing
"image of." If no matching description exists, the site uses a generic
description, so this step is strongly recommended.

### 5. Add a presentation PDF, if available

1. Drag the PDF into `public/presentations` and give it a simple filename, such
   as `beach-house.pdf`.
2. Open `src/data/presentations.json`.
3. Add the slug and PDF path, using an existing line as a model:

   ```json
   "beach-house": "/presentations/beach-house.pdf"
   ```

Remember to add a comma before or after the new line when another line follows
it. A **Download presentation (PDF)** button will appear on the project page.

## Change an existing project

- **Title, category, order, facts, or description:** open the matching file in
  `src/content/projects` and edit it using the rules above.
- **Make a project featured:** change its `category` to `featured`. Change it to
  `other` to remove it from the Home page without deleting it.
- **Add photos:** drag them into the matching `src/assets/projects/<slug>` folder,
  number them in the desired order, and add descriptions to `manifest.json`.
- **Replace a photo:** use the same filename as the old photo. In Visual Studio
  Code, delete the old file and drag the replacement into the folder.
- **Remove a photo:** delete it from the project image folder and remove its
  matching entry from `manifest.json`. Renumber the remaining files if needed.
- **Change the page address:** rename both the Markdown file and image folder to
  the new slug. Also change that project's key in `manifest.json` and
  `presentations.json`. Existing links to the old address will stop working.

## Remove or temporarily hide a project

Git remembers deleted files, so a committed project can be restored later.

To remove a project completely, delete its Markdown file, image folder,
`manifest.json` section, presentation mapping, and presentation PDF. Test the
Portfolio page afterward to confirm that it is gone and that the site builds.

To hide a project without deleting its content, rename its Markdown file from
`project-name.md` to `project-name.md.disabled`. The file remains in the
repository, but Astro no longer treats it as a project. Rename it back to
`project-name.md` to publish it again.

## Change other website content

### Home-page name, title, biography, and contact details

Open `src/data/site.json`.

- `name` appears in the navigation and over the home hero.
- `fullName`, `title`, `email`, `location`, `linkedin`, `linkedinName`,
  and `copyright` hold identity and contact information used by the site.
- `tagline` is saved for future use but is not currently displayed.
- `homeAbout` is a list of Home-page biography paragraphs. Keep each paragraph
  in quotation marks, separated by commas.

### About-page heading, biography, and photos

Open `src/data/about.json` to change the `heading` or biography `paragraphs`.
Keep each paragraph in quotation marks and separate paragraphs with commas.

About photos live in `src/assets/about`. They appear alphabetically: the first
file is the large portrait and the rest form the square gallery. Use names such
as `00-portrait.jpg`, `01-studio.jpg`, and `02-process.jpg` to control their
order. Add or update the matching entries in the `about` section of
`src/data/manifest.json` so each photo has an accurate description.

### Home-page hero photo

Open `src/assets/home`. Delete the current image and drag in the replacement.
Keep exactly one `.jpg`, `.jpeg`, or `.png` image in this folder; otherwise it
is not clear which image Astro should use. A wide landscape image works best.

### Resume text and downloadable PDF

Open `src/data/resume.json` to edit the name, title, summary, education,
experience, skills, or awards and activities shown on the Resume page. Follow
the punctuation pattern already in the file:

- Items inside a list are separated by commas.
- Text stays inside double quotation marks.
- To add an education or experience item, copy one complete item including its
  opening and closing braces, paste it beside the existing items, and edit it.
- To remove an item, remove its complete block and one adjoining comma.

To replace the downloadable resume, delete
`public/Izzy_Pinzer_Resume.pdf` and drag the new PDF into `public`. Keep the
filename exactly `Izzy_Pinzer_Resume.pdf` so the existing button still works.

### Fixed headings, labels, and navigation links

Some visible words are part of page layouts rather than data files:

- `src/pages/index.astro` contains Home-page headings and button text.
- `src/pages/portfolio.astro` contains the Portfolio heading, introduction,
  and category headings.
- `src/pages/about.astro` contains About-page button text.
- `src/pages/resume.astro` contains Resume section headings and button text.
- `src/components/Nav.astro` contains navigation labels and destinations.
- `src/components/Footer.astro` contains footer text and links.

Plain text between `>` and `<` can usually be changed safely. Do not remove
braces, angle brackets, parentheses, or quotation marks around code. Adding a
new page, changing the layout, adding a form, or changing site behavior is a
code feature rather than a content edit. It may require changes in several
`.astro` files and should receive extra testing on desktop and mobile.

## Test changes locally before committing

Always review changes on your computer before saving them to GitHub.

### 1. Start the local website

1. Save all files with **File > Save All**.
2. Start the website using any one of these equivalent options:
  - Open **Run and Debug**, choose **Website: Run locally**, and select Play.
  - Select **Terminal > Run Task**, then **Website: Start development server**.
  - Open **Terminal > New Terminal** and run:

    ```bash
    npm run dev
    ```

3. Open [http://localhost:4321](http://localhost:4321) in a browser. Leave the
   terminal running while testing. Most saved edits appear automatically.

### 2. Review the affected pages

For a project change, check the Home page, Portfolio page, and full project
page. Confirm the title, category, order, card image, hero image, gallery order,
description, facts, and PDF link. For other edits, check every page where that
information appears.

Also check:

- No text or image is missing.
- Links and download buttons open the intended destination.
- Images are sharp, correctly cropped, and in the intended order.
- There are no spelling errors or unintended spaces.
- The browser has no obvious layout problems at both a wide desktop size and a
  narrow phone-like size. Drag the browser window narrower for a quick check.

Stop the server with the debug Stop button, **Tasks: Terminate Task**, or
`Control+C`, depending on how it was started.

### 3. Run the production check

Run **Website: Build production site** from **Terminal > Run Task**, press
`Command+Shift+B`, or use the equivalent terminal command:

```bash
npm run build
```

A successful check ends with `[build] Complete!`. If it shows an error, do not
commit yet. Read the first error, open the named file and line, correct the
problem, save, and run `npm run build` again. JSON errors are commonly caused by
a missing comma, an extra comma after the last item, or a missing quotation mark.

## Save changes with Git and GitHub

**Git** records named snapshots of the repository's files. A snapshot is called
a **commit**. Commits make it possible to see what changed and restore older
work. **GitHub** stores a shared online copy of those commits. **Pushing** sends
local commits from the Mac to GitHub; it is the step that makes committed
changes available to the repository's deployment process and other editors.

### Review and commit in Visual Studio Code

1. Save all files and make sure `npm run build` succeeds.
2. Select the **Source Control** icon in the left sidebar. A number on the icon
   shows how many files changed.
3. Under **Changes**, select each filename to review the comparison. Removed
   lines are red and added lines are green. Make sure only intended files and
   content are included.
4. Move the pointer over **Changes** and select the **+** icon to stage all
   reviewed files. Staging chooses which changes belong in the next commit. To
   stage one file at a time, use the **+** beside that file.
5. Type a short summary in the message box, such as `Add beach house project`
   or `Update resume and about photos`.
6. Select **Commit**. If prompted to stage all changes, review the list and
   confirm only when every listed change belongs in this commit.

One commit should describe one related piece of work. Do not commit
`node_modules` or `dist`; these generated folders are not part of the website's
source files and should not appear in Source Control.

### Push the commit to GitHub

1. After committing, select **Sync Changes** or **Push** in Source Control or in
   the bottom status bar.
2. Confirm the action if Visual Studio Code explains that it will pull and push
   commits.
3. Sign in to GitHub in the browser if prompted, then return to Visual Studio
   Code.
4. Wait until the spinning progress indicator stops. Source Control should no
   longer show an outgoing commit.
5. Open the repository on GitHub and confirm that the new commit appears on the
   `main` branch.

If Sync reports a conflict, do not discard either version. A conflict means
someone changed the same area on GitHub. Open each file listed under **Merge
Changes**, choose the correct content in Visual Studio Code's Merge Editor,
test the combined result, commit the merge, and sync again. Ask a technical
collaborator for help if it is unclear which version should remain.
