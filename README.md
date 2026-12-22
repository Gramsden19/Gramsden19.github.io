# George Ramsden — Engineering portfolio

This repository hosts the public edition of the December 2026 portfolio using GitHub Pages. It uses the exported static HTML, CSS and publication-safe assets, with no server, framework dependencies, or build step.

## Structure
- `index.html`: overview, projects, skills and experience.
- `projects/<slug>/index.html`: project case studies.
- `resume/index.html`: public résumé.
- `assets/`: public images, diagrams and résumé PDF.
- `_astro/`: original exported portfolio stylesheet.
- `.nojekyll`: enables serving underscore-prefixed folders on GitHub Pages.

## Local preview
From the repository root, run `python3 -m http.server 8000` and visit http://localhost:8000/. Stop with Ctrl+C.

## Updating the website
Edit the corresponding HTML and CSS files, add public-safe assets, and test the page links locally. For new projects, create a directory under projects and add a home-page card. Update the printable public résumé and its PDF together. Commit and push changes to main; GitHub Pages publishes from the root automatically.

Keep private drafts, contact details, course solutions, unpublished team/client drawings and unapproved third-party materials outside this public repository. Clearly distinguish individual contributions from team work and proposed designs from completed testing. The original private Astro source is retained separately. December 22 update: expanded public case studies to match the private portfolio structure, retaining publication-safe explanations while withholding unapproved drawings, confidential design details and direct contact information.
