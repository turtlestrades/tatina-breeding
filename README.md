# Sachin Chauhan — Dog Breeding Website

Static website for **Sachin Chauhan**'s home-raised dog breeding program, focused on parent dog profiles, home-raising standards, upcoming litters, FAQ, and direct puppy inquiries (no e-commerce shop or cart).

## Live Preview (GitHub Pages)

- **Live site:** https://turtlestrades.github.io/tatina-breeding/

Every push to `main` automatically redeploys via GitHub Pages.

## Project Structure

```text
.
├── index.html           # Main standalone website (HTML, CSS, JS, and SEO/GEO JSON-LD)
├── favicon.svg          # Vector monogram icon
├── robots.txt           # Search & AI crawler directives
├── sitemap.xml          # XML sitemap for Google & Bing
├── llms.txt             # Structured Markdown summary for AI search engines (GEO)
└── images/              # Optimized WebP page photos + JPEG Open Graph cover
    ├── hero-dog.webp
    ├── og-cover.jpg     # 1200×630 JPEG for WhatsApp / social link previews
    ├── lifestyle-pair-1.webp
    ├── lifestyle-pair-2.webp
    ├── dog-dam.webp
    ├── dog-sire.webp
    ├── standards-home.webp
    ├── community-1.webp
    └── community-2.webp
```

## Updating Business & Contact Details

All editable placeholders in `index.html` and `llms.txt` are marked in square brackets (`[...]`) so they are easy to find and replace:

1. **Breed & parent dogs:** Replace `[Primary Breed]`, `[Dam Name]`, `[Sire Name]`, `[Year]`, `[Weight / Coat]`, and `[Registry]` in `index.html` (both page copy and JSON-LD schema) and `llms.txt`.
2. **Upcoming litters:** Update `[Season & Year]` and `[Breed / Pairing]` entries under `#litters`.
3. **Contact information:** Update `Location`, `Phone / WhatsApp` (`tel:` link), `Email` (`mailto:` link), and `Calls & Visits` under `#contact`, inside the `<script type="application/ld+json">` `LocalBusiness` block, and in `llms.txt`.
4. **Inquiry form recipient:** Update `CONTACT_EMAIL` near the top of the `<script>` block in `index.html` so the inquiry form's **Open in Email App** button targets your real email address.
5. **Custom domain (optional):** When attaching a custom domain, replace `https://turtlestrades.github.io/tatina-breeding/` in `index.html` (canonical, Open Graph, Twitter, JSON-LD), `robots.txt`, `sitemap.xml`, and `llms.txt`.
6. **Photos:** Replace any image in `images/` (keeping the same filenames or updating `src`, `width`, `height`, and `alt` attributes in `index.html`).

## SEO & GEO Launch Checklist

Once your real breed, location, and contact details are filled in:
- Submit `sitemap.xml` in **Google Search Console** and **Bing Webmaster Tools** (Bing feeds ChatGPT Search).
- Create or link a **Google Business Profile** with matching Name, City/Address, Phone, and Website URL, and add its URL plus social links to `"sameAs"` in the `LocalBusiness` JSON-LD block.

## Local Preview

Open `index.html` directly in a browser, or run a local static server from the repository root:

```bash
python3 -m http.server 8765
```

Then visit http://127.0.0.1:8765/.
