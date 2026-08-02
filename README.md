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

```
src/
  assets/            # source images (optimized at build time by astro:assets)
    projects/<slug>/ # gallery images per project (00.jpg is the cover)
    about/           # about-page photos
    home/            # home hero image (hero.*)
  content/projects/  # one Markdown file per project
  data/
    site.json        # name, contact, socials, home about blurb
    about.json       # about-page bio paragraphs
    resume.json      # structured resume content
    manifest.json    # maps image files -> alt text (auto-generated)
  components/         # Nav, Footer, Hero, ProjectCard, Gallery
  layouts/           # BaseLayout
  pages/             # index, portfolio, portfolio/[slug], about, resume
public/
  resume.pdf         # downloadable resume
```

## Editing content

### Add or edit a project

1. Create `src/content/projects/<slug>.md`:

   ```markdown
   ---
   title: "My New Project"
   category: featured   # featured | other | internship
   order: 0             # sort order within its category
   meta:
     When: "Spring 2024"
     Class: "Studio IV"
     Professor: "Jane Doe"
     School: "Endicott College"
     Programs: "Revit, Enscape"
   ---

   Your project description in Markdown. Use **Abstract:**, **Concept:**, etc.
   ```

2. Drop the images in `src/assets/projects/<slug>/`, named so they sort in the
   order you want (`00.jpg`, `01.jpg`, ...). `00` is used as the cover and hero.

That's it — the project appears on the Portfolio page automatically.

### Update text / contact info

Edit the JSON files in `src/data/`. To replace the resume PDF, overwrite
`public/resume.pdf`.

### Change the home hero

Replace the file in `src/assets/home/` (keep a single image there).

## Notes

Images are downscaled to 2000px in the repo and further optimized at build time,
so pages stay sharp but load fast.
