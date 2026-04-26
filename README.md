# Shopify SEO Checklist

A practical, no-BS SEO checklist for Shopify stores. Based on real optimizations that took [YourHealthier](https://yourhealthier.com) to Lighthouse 99/95/100/100.

## Performance
- [ ] Add explicit width/height to all images
- [ ] Use CSS aspect-ratio as fallback for CLS
- [ ] Defer all non-critical JavaScript
- [ ] Remove unused Shopify apps (each one adds JS)
- [ ] Lazy load below-the-fold images

## SEO
- [ ] Add JSON-LD Product Schema (price, availability, brand, reviews)
- [ ] Add BreadcrumbList Schema
- [ ] Set canonical URLs on every page
- [ ] Generate dynamic meta descriptions from product data
- [ ] Submit sitemap to Google Search Console
- [ ] Fix tab content hidden with display:none (Google won't index it)

## Accessibility
- [ ] Descriptive alt text on all images (not just "product image")
- [ ] Proper heading hierarchy (H1 > H2 > H3)
- [ ] Focus states on all interactive elements
- [ ] Sufficient color contrast ratios

## Best Practices
- [ ] No mixed content
- [ ] HTTPS everywhere
- [ ] Remove deprecated APIs

## Blog SEO
- [ ] H2/H3 hierarchy in all posts
- [ ] PubMed citations for health claims
- [ ] FAQ Schema on every post
- [ ] 12-18 internal links per post
- [ ] Related Reading section

---

Built while optimizing [yourhealthier.com](https://yourhealthier.com) — a DTC supplement brand running on zero ad spend.
