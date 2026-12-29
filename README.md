# Perihom — Luxury Spices Storefront

A responsive, single-file storefront built for **Perihom** (Indicflow Solutions LLP, Faridabad, Haryana), with a warm botanical palette and an editorial, origin-led presentation.

## Features Included
- **Perihom Botanical Identity**: A consistent warm ivory, terracotta, and leaf-green palette with responsive editorial storytelling.
- **Brand Story Artwork**: The supplied Perihom identity image and the tagline “Perihom brings the flavour of the world closer to home.”
- **Spice-Farm Hero Gallery**: Three Unsplash farm-landscape photos with captions, automatic rotation, direct slide controls, pause/resume, and reduced-motion support.
- **Bespoke Inline SVG Artwork**: Brand crest monogram, 3D-shaded stand-up pouches with live weight updates (`100g` / `200g` / `500g`), Discovery Trio, Royal 5-Spice Collector Box, interactive **India Spice Origin Map**, kitchen pairing bowls, and Dry Fruits Reserve apothecary jars.
- **Interactive E-Commerce Demo**: Category filters, Quick View modals with flavor-profile meters, Recipe Pairing modal with one-click multi-spice add, persistent slide-over bag drawer, ₹499 free shipping progress bar, `PERIFIRST` (10% off) coupon support, FAQ accordion, and demo checkout confirmation.

## Quick Customization
Open `index.html` and edit the configuration objects inside `<script>`:
- `STORE_CONFIG`: Brand name, email, FSSAI license number (once issued), shipping threshold (`499`), flat fee (`59`), and coupons (`PERIFIRST`).
- `PRODUCTS`: Titles, origins, tasting notes, pouch colors, and pack-size prices.

## Uploading to GitHub
### Option A: Browser Upload (No Terminal)
1. Create a new repository on GitHub (for example `perihom-storefront`).
2. Click **Add file → Upload files**.
3. Drag `index.html`, `README.md`, and `.gitignore` into the uploader and click **Commit changes**.

### Option B: Git CLI
```bash
git init
git add index.html README.md .gitignore
git commit -m "Initial Perihom luxury storefront"
git branch -M main
git remote add origin https://github.com/<your-username>/perihom-storefront.git
git push -u origin main
```

## Previewing on GitHub Pages
1. Open your repository on GitHub and go to **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then click **Save**.
4. Your static preview URL will appear at `https://<your-username>.github.io/perihom-storefront/`.

> **Note:** GitHub Pages is intended for static previews and showcases rather than live online businesses or e-commerce transactions. For real payments, UPI/COD, inventory, and orders, use a commerce platform such as Shopify.

## Moving Into Shopify
- Always **duplicate your theme first** (`Online Store → Themes → Actions → Duplicate`).
- Paste individual visual sections via **Online Store → Themes → Edit Code → Sections → Add a new section** (`.liquid` files) with scoped CSS classes to avoid styling bleed across the rest of your store.
- Native **Custom Liquid** blocks/sections inside the Theme Editor have a **50 KB limit** per setting, so split large SVG/HTML blocks cleanly rather than pasting the entire standalone page into one Custom Liquid box.
