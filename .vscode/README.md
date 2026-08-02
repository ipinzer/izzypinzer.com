# Visual Studio Code configuration

This folder contains shared Visual Studio Code settings for this repository. Git tracks these files so every person who opens the project receives the same recommended extension, Tasks, and Run and Debug choices.

## Structure

- `extensions.json` recommends the Astro extension when the repository opens.
- `tasks.json` defines commands shown under **Terminal > Run Task**.
- `launch.json` defines choices shown in the **Run and Debug** sidebar.

These files do not change the deployed website. They make local development commands easier to find and run.

## Available tasks

- **Website: Start development server** runs `npm run dev` and keeps watching files.
- **Website: Build production site** runs `npm run build`. It is the default build task and can also be started with `Command+Shift+B` on a Mac.
- **Website: Preview production build** runs `npm run preview`. Build the site before starting this task.

Start a task with **Terminal > Run Task**. Long-running development and preview tasks can be stopped from the Command Palette with **Tasks: Terminate Task**.

## Available Run configuration

**Website: Run locally** runs `npm run dev` in a Visual Studio Code terminal. Open **Run and Debug**, choose the configuration, and select Play or press `F5`. Stop it with the debug Stop button or `Control+C` in its terminal.

## Edit, add, or remove configuration

Both configuration files use JSON. Preserve quotation marks, commas, braces, and the `version` field.

- Edit a label or name to change what Visual Studio Code displays.
- Edit `script` in an npm task only when the matching script exists in `package.json`.
- Add a task by copying one complete object inside the `tasks` list, adding a comma between objects, and changing its label and script.
- Add a Run configuration by copying one complete object inside `configurations` and changing its name and command.
- Remove a task or configuration by deleting its complete object and one adjoining comma.

Keep labels unique so users can tell entries apart. Do not put passwords, tokens, or machine-specific absolute paths in these shared files. After editing, check Visual Studio Code's Problems panel, run the affected entry, and confirm it starts or completes as expected.
