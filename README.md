# Ranking Luxury Cloth

A lightweight static storefront MVP for Ranking Luxury Cloth's men's suit and tailoring collection. It uses plain HTML, CSS, and JavaScript and deploys to GitHub Pages when changes are pushed to `main`.

## What is included

- Ten numbered men's suit concepts spanning classic, modern, relaxed and formal cuts.
- Search, an interactive shortlist, and direct email enquiries with visitor reply details.
- A scripted style assistant and direct email feedback/enquiry forms using Formspree.
- Owner-supplied editorial photographs stored locally in `assets/photos/`.

The ten suit visuals are locally hosted vector design concepts, not photoreal product shots or confirmed stock. Confirm final designs, fabrics, measurements, prices, and availability with the business before presenting any concept as a finished garment.

## Updating the collection

Edit product cards in `index.html` to change names, images, descriptions, and RLC identifiers. Keep the matching entries in the `pieces` array in `script.js` in sync; the array supplies shortlist and enquiry details. Add or edit suit categories in the filter buttons and the corresponding card `data-style` values.

Replace the suit concept illustrations in `assets/suits/` with approved product photography when available. Owner and editorial photos are under `assets/photos/`.

## Feedback and enquiries

The feedback and selected-suit enquiry forms submit to Formspree (`https://formspree.io/f/xaejbgjl`), which processes entries and forwards them to the business email configured and verified in Formspree. Visitors provide their email address in the Reply-To field so the owner can respond directly. Selected-suit enquiries include links to concept illustrations; images are not attached. The static site does not store submissions. Formspree is a third-party service; review its privacy terms and submission limits.

The on-page Style Assistant provides scripted answers for basic collection questions and can forward the chat transcript and visitor email to the same Formspree inbox. It is not generative AI and does not provide live agent chat; the owner replies asynchronously by email.

## Deployment

The workflow in `.github/workflows/pages.yml` publishes the repository root to GitHub Pages on pushes to `main`. Enable **Settings → Pages → Build and deployment → GitHub Actions** if Pages has not been configured for the repository.
