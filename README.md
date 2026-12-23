# Erwan Mercier — Portfolio

Personal portfolio site of Erwan Mercier, computer science engineering student (EPITA Lyon): games, automation and AI agents.

Live content is plain static HTML, CSS and a little JavaScript. No build step, no dependencies.

## Structure

- `index.html` — home page: hero, projects, skills, ethics, background, hobbies, contact.
- `projects/` — one detail page per project (`mole-tale.html`, `asteroid.html`, `minimake.html`, `clara.html`).
- `style.css` — shared styles.
- `main.js` — EN/FR language toggle (remembered in `localStorage`), image/video enlargement.
- `assets/` — screenshots and clips for each project.
- `erwan-mercier-cv.pdf` — downloadable CV.

## Running locally

Open `index.html` in a browser. Nothing to install.

## Languages

English is the default. The French version is switched in place with the `EN / FR` buttons in the header; the choice is stored in the browser.

## Deployment

Any static host works (GitHub Pages is the intended target). Publish the repository root as-is.
