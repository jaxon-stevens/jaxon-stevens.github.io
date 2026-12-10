# Jaxon Stevens — Engineering portfolio

Static GitHub Pages site. No build tools or dependencies required.

## Publish
Extract the ZIP. Upload the contents of the extracted folder (not the enclosing folder) into the root of jaxon-stevens.github.io. Replace index.html and preserve the directory structure. Commit changes. Check Settings > Pages for the configured publishing branch and root.

## Maintain
- index.html: homepage, biography, skills and project cards.
- css/style.css: shared colors, typography, layout and existing demo styles.
- css/projects.css: project-only overrides.
- projects/: individual project pages; copy template.html to create a new one, then add a card/link in index.html.
- js/tire-sorting.js: standalone conveyor demonstration; only loaded on the tire project page.
- assets/: images, diagrams, reports and programs. Add files and link from project pages using ../assets/reports/example.pdf. Remove private information and verify permission before publishing.

Preview by opening index.html locally. For a local server, run `python -m http.server 8000` in this folder and visit http://localhost:8000.

The conveyor is a simplified browser demonstration, not the original PLC program. Routing assumes blackwall Z6, whitewall Z7, reject Z8. Actual documentation is pending. No empty or nonfunctional simulations are included for other projects.
