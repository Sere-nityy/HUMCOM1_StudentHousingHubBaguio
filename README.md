# StudentHousingHub Baguio

Student housing directory and viewing guide for college students near SLU, UC, UB, and UP Baguio. Built to help renters compare rules, commute notes, and listing details before paying any deposit.

## Project Info

- **Name:** Pasking, Dreavy
- **Section:** IDA - 2
- **Theme:** Student housing comparison and scam-cautious viewing guide for Baguio City
- **Deployment:** GitHub Pages (`main` branch)

## Page List

| File | Purpose |
| --- | --- |
| `index.html` | Landing screen, project goal, how the directory works, and campus overview |
| `pages/rooms.html` | Filterable room catalog with detail modal and photo gallery |
| `pages/verify.html` | Viewing and listing-check request form with room picker |
| `pages/register-property.html` | Landlord listing submission form with amenities, house rules, and uploads |
| `pages/register-property-submitted.html` | Post-submission summary and review steps for landlords |
| `pages/support.html` | Searchable FAQ, viewing safety checklist, issue report form, and error guide |

## Project Structure

- `css/style.css` — single shared stylesheet with responsive breakpoints (`768px`, `640px`, `480px`)
- `javascript/rooms.js` — room filtering, detail modal, and gallery zoom controls
- `javascript/verify.js` — room picker and viewing request interactions
- `javascript/register-property.js` — landlord form checks and photo preview handling
- `javascript/register-property-submitted.js` — submission summary display
- `javascript/support.js` — FAQ tabs, search filtering, and error preview modal
- `docs/DESIGN_NOTES.md` — target audience, persuasive design, POUR accessibility findings, trade-offs, ethics, and credits

## Notes & Limitations

- AI has helped on accomplishing this project, as I disclose my AI use where the ideas, assets, page layout and color-scheme are solely from me. Everything is built from my own concept, layout, color palette, and asset choices, with AI assistance for drafting, refactoring, pointing out errors,  and debugging code and docs.
- Listings, availability timestamps, and submission flows run client-side as a front-end prototype with no live database or official city-hall verification.
- Image, icon, and reference credits belong in `docs/DESIGN_NOTES.md`.
