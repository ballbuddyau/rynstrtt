# Peptide Warehouse Australia

Single-file website for [Peptide Warehouse Australia](https://peptidewarehouse.com.au) — Australia's premium research peptide supplier.

## Stack

- Pure HTML / CSS / JavaScript — no build tools, no dependencies
- Single `index.html` file
- Client-side routing (no server required)
- Google Maps embed (Find Us section)

## Features

- Homepage with hero, product grid, COA quality section, testimonials
- 7-product catalogue with individual product pages
- Shopping cart with qty controls, shipping selection, free shipping threshold
- Age verification gate
- Checkout with PayID / PayPal, coupon code support (`FIRST10`)
- Pre-order banner and notices sitewide
- COA Testing library page
- Shipping policy page with Australia Post delivery times
- FAQ accordion page
- About page with Google Maps embed and Australia map icon
- Contact page with form
- Email signup popup (10% off, code `FIRST10`)
- Light / dark mode toggle

## Deployment

### GitHub Pages (recommended)

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your site will be live at `https://yourusername.github.io/peptide-warehouse/`

### Custom Domain

Add a `CNAME` file to the repo root containing your domain:

```
peptidewarehouse.com.au
```

Then configure your DNS:
- `A` record → `185.199.108.153` (GitHub Pages IPs)
- `A` record → `185.199.109.153`
- `A` record → `185.199.110.153`
- `A` record → `185.199.111.153`

### Any Static Host

Upload `index.html` to any static hosting provider (Netlify, Vercel, Cloudflare Pages, etc.).

## Coupon Codes

| Code | Discount |
|------|----------|
| `FIRST10` | 10% off entire order |

To add more codes, edit the `COUPONS` object in the `<script>` section of `index.html`:

```js
const COUPONS = {
  'FIRST10':  { type:'percent', value:10, label:'10% off (FIRST10)' },
  'SAVE20':   { type:'percent', value:20, label:'20% off (SAVE20)' },
};
```

## Products

Products are defined in the `products` array near the top of the script section. Each product has:

- `name`, `spec`, `price`, `cat`, `flag`
- SVG colour palette (`bg`, `cap`)
- Detail page data in `productDetails` (description, sequence, purity, batch, etc.)

## Notes

- No backend — contact form and checkout are UI-only
- Cart does not process real payments; PayID details and PayPal redirect are placeholders
- All products are marked as pre-order dispatching within 2 weeks
