# Markucjusz Project Lab — portfolio publicznych projektów (Project Hub 1.0.2)

Responsive bilingual (PL/EN) static portfolio hub built with vanilla HTML, CSS and JavaScript for GitHub Pages. Public-facing brand: **Project Lab**; repository and Pages URL remain **Project-Hub** for continuity.

## Features
- Current Focus section (public projects only)
- Public project cards and category filtering
- Project statuses, roadmaps and Development Log
- Future ideas section
- PL/EN switch and responsive layout
- Basic SEO/Open Graph metadata and favicon
- Data-driven content; edit files in `data/`

## Public project visibility
Only entries marked `public: true` in `data/projects.js` are included in the portfolio and related roadmap cards. Leave the flag out or set it to `false` for projects you do not want to showcase. Development Log entries are displayed only when they belong to Project Lab or a listed public project. Do not put private project details in public data files, logs, roadmap or ideas.

## Publish on GitHub Pages
1. Upload files and folders to the repository root.
2. Repository Settings → Pages → Deploy from a branch.
3. Select `main` and `/(root)`, save.

## Editing content
- `data/projects.js`: project cards; visibility flag; `public: true` for public projects.
- `data/roadmap.js`: roadmap items; cards are shown only for projects marked public.
- `data/updates.js`: development log; put newest entries at top.
- `data/ideas.js`: Future Ideas.
- `js/language.js`: translations.
- `css/style.css`: styles.

## Adding an update
Copy an entry in `data/updates.js`, update date/project/title/description/tags, insert it at the top and provide both Polish and English text. Avoid describing planned work as completed.

## Adding a project
Give it a unique ID, category, status, bilingual description/currentGoal/nextStep and links. Set `public: true` only if you intend it to appear publicly. Supported categories: `tools`, `industrial`, `games`, `science`, `experiments`.

## Project continuity backup

The living project backup records permanent working rules, confirmed decisions, project status, roadmap and recovery instructions: [PROJECT-CONTINUITY.md](PROJECT-CONTINUITY.md). Update it after every significant project session or decision.
