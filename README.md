# Brick Sticker Studio v3

A static, inventory-first sticker maker for DUPLO-compatible bricks.

## Run
Open `index.html` in a full browser, or upload it to a static host (such as GitHub Pages). No build or server is required. The accompanying catalog JSON is a reference for future development, not a runtime dependency.

## Use
1. Choose your bricks, quantities and faces.
2. Pick a collection or customize artwork. The Persian alphabet shortcut creates 32 faces from eight tall bricks.
3. Preview and download the PDF. Print on US Letter full-sheet sticker paper at Actual size / 100%, and check the 50 mm calibration ruler on ordinary paper first.

Online fonts are loaded from Google Fonts when available; local fallbacks are used otherwise. Emoji appearance depends on the browser/OS. Projects use browser local storage where permitted; the Project menu also saves and opens JSON project files. Images are processed locally.

The library uses suggested sticker cut dimensions, not measurements certified by LEGO. Adjust sizes to your physical pieces before printing. Not affiliated with the LEGO Group. Remove loose/peeling stickers and supervise young children.

## Testing
Chromium mobile viewport (390 x 844): three-step flow, Persian alphabet (32 faces, 1 page), mixed long/end faces, custom Persian text, no horizontal overflow. PDF generated in-browser and verified to have a US Letter MediaBox (612 x 792 points). Network fonts and actual download/printing were restricted in the test environment. Physical fit and iOS Safari are not verified.
