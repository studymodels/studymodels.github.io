# StudyModels catalog

The 54 original HTML resources remain standalone and unchanged. The catalog uses catalog-data.js, catalog.js, site.css, and view.html/viewer.js.

To add a resource, place its HTML file in the repository and append an entry to window.STUDYMODELS.models in catalog-data.js. Use an existing subject, topic and type, suggested grades, Ukrainian/English labels and bilingual=true only if the resource actually supports ?lang=en. The viewer accepts only paths registered in the catalog. The catalog has combined filters and paginates 24 resources per page. Original HTML links remain valid.

Virtual investigations are interactive simulations, not necessarily complete laboratory worksheets. Grade tags are suggested, not official curriculum mapping.

## Learning tools
Favorites, recent history and lesson selection are saved locally (no accounts or tracking). Lesson URLs contain the selected public model paths. QR generation is local with the MIT-licensed qrcode.js (see LICENSE-qrcode.txt). Catalog images are topic diagrams, not screenshots; live preview loads only on demand. Compare mode opens independent models. Five models have curated prediction questions. Six starter physical experiments and a generic CSV measurement table are in experiments.html. No PWA, analytics or automatic data extraction from models is implemented.