# Ray's Fried Chicken — Website

Premium, conversion-focused marketing site for Ray's Fried Chicken.
Built with **Next.js 16 (App Router) · TypeScript · Tailwind CSS · Framer Motion**.

## Run it

```bash
cd web
npm install
npm run dev      # http://localhost:3000
npm run build    # production build
npm start        # serve production build
```

## Design direction

Hybrid cinematic theme (decided with the client):

- **Dark, cinematic hero & feature sections** — charcoal `#0B0B0C`, warm amber + Ray's red glow.
- **Light menu / reviews / locations sections** — cream `#FBF6EC` so the white-background product
  photography reads cleanly.
- **Ray's red `#E4002B`** used as the accent throughout. Display type: **Anton**; body: **Plus Jakarta Sans**.

## Sections (single page, `app/page.tsx`)

Hero · Signature Showcase · Menu (tabbed) · Why Ray's · Reviews · Gallery (lightbox) ·
Locations (interactive map) · Online Ordering · Footer (newsletter + socials).

## Where to edit content

Everything customer-facing lives in **`lib/site.ts`**:

| What | Edit |
|------|------|
| Brand name, phone, email | `BRAND` |
| Delivery / order links (Uber Eats, DoorDash, Talabat) | `ORDER_LINKS` |
| Signature items | `SIGNATURES` |
| Full menu (6 categories) | `MENU` |
| Why Ray's pillars | `WHY` |
| Testimonials | `REVIEWS` |
| Branch addresses, hours, map | `LOCATIONS` |

> Order buttons currently point to placeholder platform URLs — swap them in `ORDER_LINKS`.
> Locations use sample data + Google Maps embeds; the layout adapts to any number of branches.

## Images

Product photography lives in `web/public/images/`. Replace the named files
(`nashville-wings.jpg`, `loaded-fries-jalapeno.jpg`, `family-feast.jpg`, `gallery-*.jpg`, …)
with updated shots of the same name to refresh the site.

## Performance & quality

- `next/image` with AVIF/WebP, responsive `sizes`, lazy loading (hero is `priority`).
- `prefers-reduced-motion` respected globally; all parallax / Ken Burns / marquee animations disable.
- Semantic landmarks, skip-link, focus-visible rings, `aria` labels, 44px+ touch targets.
- SEO: full metadata, Open Graph, Twitter cards, JSON-LD `Restaurant` schema, `sitemap.xml`, `robots.txt`.
