# Nova Mobile — Luxe Store V2

Standalone Vite + React + TypeScript mobile-first boutique concept. Run `npm install`, then `npm run dev`. Build with `npm run build`.

## Design and assets

The previous dark cinematic concept remains untouched. This version uses a light, editorial layout, soft neutral product stages, boutique bento tiles, horizontal snap scrolling, and restrained motion. It is built mobile-first with a thumb-reachable Call/WhatsApp bar. CSS phone and accessory artwork is an intentional placeholder. Replace it with optimized AVIF/WebP images under `public/assets/phones/` and `public/assets/accessories/`, using responsive `srcset` where you add image components. No 3D model is currently required; the phone illustration is the fallback.

## Shop details and products

Edit the typed `Product` array in `src/main.tsx`. Update Nova Mobile, city, address, hours, phone, WhatsApp number, and map query in the same file and `index.html` JSON-LD. Current details and prices are examples. Main visual styles live in `src/style.css`; accent is `--accent`.

The enquiry form validates required fields and opens a prefilled WhatsApp message. Connect its submit handler to your preferred backend or Formspree if enquiries should be stored.

## Deploy

Run `npm run build`, then deploy `dist/` to Vercel or Netlify. Add real `sitemap.xml` and `robots.txt` with your final production domain before launch.

## Still needed

Final shop name/logo, phone and WhatsApp numbers, address, hours, approved product prices, product/accessory photography and repair/warranty terms. No 3D model needed for this build.
