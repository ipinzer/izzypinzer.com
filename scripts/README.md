# Scripts directory

This folder contains command-line helpers for repository maintenance and deployment. These are not website pages and are not sent to visitors.

## Structure

- `deploy-fastmail.sh` contains the Fastmail deployment workflow.

## Use a script

Open the script and read it before running it so you understand which files, remote systems, or credentials it uses. Run scripts from the repository root unless the script says otherwise. Do not place passwords, API keys, or other secrets directly in a committed script.

## Edit or add a script

Shell scripts use the `.sh` extension. Preserve the existing error handling and quote paths and variables. Document required tools, environment variables, and an example command near the top of a new script or in this README.

Test changes in the least destructive way available. Deployment scripts can alter the live site, so do not run one merely to test formatting. Use `bash -n scripts/script-name.sh` to check shell syntax, then review the Git diff. Make new scripts executable only when they are intended to be run directly.

Before renaming or removing a script, search the repository and external deployment settings for references to its path.
