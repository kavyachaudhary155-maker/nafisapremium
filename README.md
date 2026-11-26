# Nafisa Boutique — Vite multi-page website

## Local development
1. Open this folder in VS Code.
2. Run `npm install`.
3. Run `npm run dev`.

## Production build
Run `npm run build`. Vite writes the deployable site to `dist/`.
Run `npm run preview` to preview the production build locally.

## Vercel deployment
Import this repository into Vercel. Set the Root Directory to `.` (this folder must contain `package.json` directly).
- Framework preset: Vite
- Build command: `npm run build`
- Output directory: `dist`
- Install command: `npm install`

All seven HTML pages are Vite build inputs. The homepage storefront JavaScript is page-aware, so secondary pages do not crash when storefront-only elements are absent.

Note: checkout is currently an email-based order enquiry prototype. Connect a production commerce backend and payment provider before accepting live orders.
