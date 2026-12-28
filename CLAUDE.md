# danielway.github.io

Daniel Way's personal website. Static site built with **Eleventy (11ty)**, Nunjucks
templates, and SCSS compiled to CSS. Deployed to GitHub Pages.

## Commands

- `npm start` — local dev server with watch + live reload (http://localhost:8080)
- `npm run build` — clean `dist/` and build the static site (`dist/` is gitignored)

## Content model

- Input is `src/`, output is `dist/`. `assets/`, `images/`, `fonts/` are passthrough-copied
  to the site root by [.eleventy.js](.eleventy.js).
- Content is authored as **folders of `index.md`** with YAML front matter (see `src/projects/`,
  `src/writing/`).
- A content type joins a **collection** via the `tags:` declared in its **layout's** front
  matter — e.g. [src/_includes/project.njk](src/_includes/project.njk) has `tags: projects`, so
  every page using `layout: project.njk` lands in `collections.projects`.
- Directory data files (`*.11tydata.js`) set the sort `date` and `eleventyNavigation` for a folder.
- [src/_includes/base.njk](src/_includes/base.njk) loads page CSS by URL segment:
  `pageSegment = urlSegments[1]`, so anything under `/projects/...` loads `src/css/projects.scss`.
