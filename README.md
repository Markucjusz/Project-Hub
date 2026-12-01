# Markucjusz Project Lab — Project Hub 1.0

Responsive bilingual (PL/EN) static portfolio hub built with vanilla HTML, CSS and JavaScript for GitHub Pages.

## Features
- Current Focus feature section
- Project cards and category filtering
- Project statuses
- Per-project roadmap
- Development log
- Future ideas
- PL/EN switch
- Responsive layout
- Basic SEO/Open Graph metadata and favicon
- Data-driven updates: edit the files in `data/`, not the page markup

## Publish on GitHub Pages
1. Create a public repository named `Project-Hub` (or another name).
2. Upload all files and folders from this package to the repository root.
3. Repository Settings → Pages → Build and deployment: choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then Save.
5. Wait for the Pages deployment and open the URL shown in Settings → Pages.

## Editing content
- `data/projects.js`: project cards and featured project. Set `featured: true` for the project shown in Current Focus (ideally only one).
- `data/roadmap.js`: project milestones.
- `data/updates.js`: new entries in Development Log; put newest first.
- `data/ideas.js`: Future Ideas cards.
- `js/language.js`: UI labels in Polish and English.
- `css/style.css`: styles.

## Adding an update
Copy the existing object in `data/updates.js`, update its date/project/title/description/tags, and insert it at the top of `window.UPDATES`. Keep both `pl` and `en` text versions. Save/commit and check the published page.

## Adding a project
Copy a project object in `data/projects.js`, give it a unique `id`, category, status, bilingual description/currentGoal/nextStep and links. Categories supported: `tools`, `industrial`, `games`, `science`, `experiments`. Statuses: `active`, `upgrade`, `maintenance`, `planned`, `experiment`, `completed`.

## Notes
The initial Development Log entry documents the hub kickoff only. It does not claim that other project upgrades listed in Roadmap have already been completed. Roadmaps are intentions and can change.
