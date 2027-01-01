# RoomFlux Finds

Cozy Room & Desk Finds affiliate website for GitHub Pages.

## Files
- `index.html` — complete responsive website
- `products.js` — product data; replace launch candidates with verified Admitad partner-store products and affiliate URLs
- `assets/hero.webp` — website hero image
- `assets/logo.png` / `assets/logo.webp` — logo
- `assets/favicon-*.png` — favicons
- `assets/social-banner.jpg` — Facebook/Pinterest banner
- `LAUNCH-PLAN.md` — niche, product hunting, Pinterest, Facebook and account setup plan

## Publish on GitHub Pages
1. Create a GitHub repository named `roomflux-finds`.
2. Upload all files in this folder to the repository root.
3. Open repository **Settings → Pages**.
4. Choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
5. Save and wait for the public GitHub Pages URL.

## Adding a live affiliate product
In `products.js`, replace a launch candidate with verified fields:

```js
{
  id: "example-product",
  title: "Benefit-focused product title",
  category: "Desk Setup",
  icon: "💡",
  gradient: "linear-gradient(135deg,#312e81,#0891b2)",
  description: "Honest, useful description.",
  price: "$18.99",
  rating: "4.8",
  orders: "5,000+",
  status: "Verified",
  affiliateUrl: "https://ad.admitad.com/g/..."
}
```

Never commit Admitad API secrets, passwords or private keys to GitHub.
