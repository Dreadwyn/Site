# Dreadwyn portfolio

## Direction contract

**THESIS:** Editorial index of working artifacts, not a generic service landing page.

**OWN-WORLD:** Swiss publication design: white, #F7F7F8, Klein blue #002FA7, sans-serif type, real screenshots, sharp grid rules.

**STORY:** Prospective clients encounter three concrete cases, browse the categorized index and find contact details. Demos and prototypes are distinguished from published products.

**FIRST VIEWPORT:** Large left-aligned headline and two actions; real CalcMint screenshot in a cobalt frame. On narrow screens the case follows the introduction.

**FORM:** Code-led publication index, seed: none (unavailable). Asymmetric case grid and filter-aware deep links; details expand in place.

**FINISH:** "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance"

## Asset provenance

- calcmint.jpg, ashlanfu.jpg, aether.jpg, atelier.jpg, delivery.jpg, tools.jpg: actual screenshots of linked owner-managed public sites, captured Dec 26 2026 with ad and analytics requests blocked.
- krona (if present): previously published concept imagery extracted from existing public portfolio; explicitly labeled concept illustration.
- Techora content architecture: CSS diagram, labeled concept illustration, not a screenshot.

## Architecture

Static EN and RU documents generated with node build.cjs. projects.json is the source of truth; style.css controls layout and app.js powers filtering, search, view and copy. All cases readable without JS; controls are keyboard reachable. No external fonts or trackers.

- techora.jpg: actual local build screenshot from public Techora repository on Dec 26, 2026 (74 pages built); not a live deployment.
