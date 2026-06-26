## Plan: Build Digital Marketplace with Provided Products

### Products (prices already +10%, rounded)
All items are **AI Tools / Digital Services** category. Each product card will show 3 tabbed price tiers (1M / 3M / 6M) — Super Grok uses 6M / 12M.

| # | Product | 1M | 3M | 6M |
|---|---|---|---|---|
| 1 | Claude AI Pro | ₹770 | ₹1650 | ₹2420 |
| 2 | Claude AI Max 5x | ₹1980 | ₹2750 | ₹3850 |
| 3 | Claude AI Max 20x | ₹2750 | ₹3850 | ₹4950 |
| 4 | Higgsfield Pro (600 credits) | ₹770 | ₹1650 | ₹2750 |
| 5 | Higgsfield Max (1800 credits) | ₹1650 | ₹2200 | ₹3080 |
| 6 | Higgsfield Scale (25k credits) | ₹2750 | ₹4400 | ₹6600 |
| 7 | ChatGPT Plus | ₹550 | ₹990 | ₹1650 |
| 8 | ChatGPT Pro | ₹770 | ₹1650 | ₹2750 |
| 9 | ElevenLabs Creator | ₹770 | ₹1650 | ₹2200 |
| 10 | HeyGen Pro (1000 credits) | ₹770 | ₹1650 | ₹2200 |
| 11 | OpenArt Infinite (24k credits) | ₹770 | ₹1650 | ₹2200 |
| 12 | Veo 3 Ultra (25k credits) | ₹990 | ₹1650 | ₹2750 |
| 13 | Super Grok | — | 6M ₹1650 | 12M ₹2750 |

Shared description (Service Features) applies to all.

### Build scope (one pass)
1. **Lovable Cloud**: enable; tables `profiles`, `purchases`; auth (email + Google).
2. **Design system** in `src/styles.css`: dark futuristic theme — deep indigo/black bg, electric cyan + violet accents, Space Grotesk + Inter, glassmorphism cards, glow gradients (no generic purple-on-white).
3. **Routes**: `/` Home (hero, featured products, categories, CTA), `/shop` (search + filter + sort), `/product/$id` (details + plan tabs), `/contact` (EmailJS, auto-fills user info), `/profile` (auth-gated, purchase history), `/auth`.
4. **Components**: `Navbar` (with auth modal trigger), `Footer`, `ProductCard` (3-tier price tabs), `PlanSelector`, `AuthModal`, `BuyNowFlow` (saves purchase request to `purchases` table, triggers EmailJS).
5. **Data**: `src/data/products.ts` with the 13 products above + shared features list.
6. **EmailJS**: contact form + buy-now notification; will ask user for `SERVICE_ID`, `TEMPLATE_ID`, `PUBLIC_KEY` via secrets after scaffold (publishable, can live in `.env` as `VITE_*`).
7. **Animations**: Framer Motion (page fades, card hover lift, hero gradient).
8. **SEO**: per-route head() with unique title/description.

### Notes
- Buy Now requires login → opens auth modal if signed out → on submit, writes `{user_id, product_id, plan, price, status:'pending'}` to `purchases` and sends email; user sees confirmation + entry in `/profile`.
- All product images will be generated (premium tier) — 13 images, AI-themed.
- No payment gateway (per spec) — purchase = request.
