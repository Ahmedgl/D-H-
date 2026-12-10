# DREAM HOUSE — Video-inspired Luxury Real Estate Studio

A responsive Arabic real-estate management website inspired by the supplied video: warm coral/pink-to-red gradients, bold black editorial typography, floating property imagery, carousel navigation, soft glass surfaces, and animated transitions.

## Publish
1. Back up the current deployed files and any important browser data first.
2. Extract this ZIP.
3. Upload **all files in this ZIP to the root** of the GitHub Pages repository, replacing the previous site files.
4. Keep every file together; `index.html`, `styles.css`, `app.js`, `pdf-engine.js`, and `imported-data.js` must be in the same folder.
5. Open the published site on the same browser/device that contains the existing local data.

## Included features
- Video-inspired property showcase carousel with animated image presentation, arrows, dots, and responsive mobile layout.
- Dashboard, inventory, search, filters, clients, reports, and property selection.
- Add/edit/delete property workflows.
- Property-specific fields for apartments, buildings/towers, and land, plus additional investment/construction fields.
- Upload and preview a property photo and a separate sketch/floor-plan image.
- Property PDFs include a dedicated brochure page layout, photo and sketch slots, price, size, type, purpose, location, owner/contact, category-specific specifications, additional investment details, and the complete free-text description.
- Properties with more than 12 structured fields automatically continue onto additional A4 pages so the details are not silently omitted.
- Client reports retain their separate export layout.
- Original imported property data, SQL files, and existing local-storage key are retained.

## PDF export notes
- Select one or more properties and use the PDF export action.
- Every property gets its own brochure sequence; large records can continue across multiple A4 pages.
- If an image or sketch has not been uploaded, the PDF clearly reserves the media area and indicates that it was not provided.
- Arabic text is rendered through the browser canvas; use a modern browser with internet access on first load so the Cairo font can load correctly.

## Data safety and limitations
- This project currently stores data in browser `localStorage`; it is not a cloud database. Data is device- and browser-specific.
- Images are compressed before saving, but a very large number of high-resolution images can exceed browser storage limits. If saving fails, reduce image size or use a cloud storage/database backend.
- Existing records are retained through the same storage key and imported data files. Back up the current browser data before replacing a live deployment.
- The included login remains the existing client-side demo login. It is not secure authentication for a public production system.

## Files
- `index.html` — application structure
- `styles.css` — video-inspired visual system and responsive motion
- `app.js` — property, client, search, save/edit/delete, and carousel logic
- `pdf-engine.js` — A4 brochure and client PDF generation
- `imported-data.js` — retained imported property catalogue
- `supabase.sql`, `excel-import.sql` — retained database/import scripts
- `dream-house-villa-banner.jpg` — retained project asset

## Checks performed
- `node --check app.js`
- `node --check pdf-engine.js`
- `node --check imported-data.js`
- HTML duplicate-ID check
- ZIP integrity check

A full live browser test against the user's deployed GitHub Pages URL and their device-specific localStorage still requires that published URL and access to that browser session.


## V5 visual and PDF refinements
- The property carousel now cycles through six coordinated editorial palettes inspired by the supplied reference recording (warm neutral, ochre, berry, coral, lilac, and blue).
- PDF pages select a coordinated palette per property instead of forcing one brand color across every listing.
- PDF media layout is conditional: when both a property photo and a sketch exist they appear side by side; when only one exists it receives a full-width frame; when neither exists the media section is omitted entirely and the property details move up. No empty-image placeholder is printed in the PDF.
- Existing data structure and imported property records are retained.
