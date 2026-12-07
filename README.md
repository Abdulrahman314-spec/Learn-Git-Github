# Git & GitHub: The Complete Project Flow

A lightweight, single-page quick reference that guides beginners through the core Git workflow—from creating and committing a local project to connecting it to GitHub and syncing changes. It also summarizes common commands for cloning, pulling, inspecting, restoring, and working with branches.

## What’s Included

- A five-step checklist for starting a local project: create files, initialize Git, check status, stage changes, and commit.
- A visual daily workflow covering edit, status, stage, commit, and push, with a button that animates the sequence.
- First-upload guidance for connecting a local repository to a newly created GitHub repository.
- Command references for cloning, pulling, viewing history and diffs, restoring unstaged edits, and switching branches.
- Click-to-copy behavior for displayed command snippets when the browser clipboard API is available.
- A two-color accent selector and a progress checklist whose state is saved in browser local storage.
- Responsive layouts for narrower screens.

## Technologies

- HTML for the page content and structure.
- CSS for styling and responsive layout.
- Vanilla JavaScript for the checklist, loop animation, accent selection, and clipboard interactions.

The page loads `style.css` and `main.js` directly. The repository contains no package manifest, external library references, or build configuration.

## Run

Open `index.html` in a web browser. No build or dependency-installation step is indicated by the project files. Clipboard access depends on browser support and permissions/context.

## Files

- `index.html` — the quick-reference page and Git/GitHub instructions.
- `style.css` — visual styling and responsive breakpoints.
- `main.js` — page interactions and browser-local state.
