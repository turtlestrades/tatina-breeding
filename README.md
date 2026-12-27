# Sachin Chauhan — Dog Breeding Website

Static website for **Sachin Chauhan**'s home-raised dog breeding program, focused on parent dog profiles, home-raising standards, upcoming litters, and direct puppy inquiries (no e-commerce shop or cart).

## Live Preview (GitHub Pages)

- **Site root:** https://turtlestrades.github.io/tatina-breeding/
- **Direct page:** https://turtlestrades.github.io/tatina-breeding/breeding.html

Every push to `main` automatically redeploys via GitHub Pages.

## Project Structure

```text
.
├── breeding.html        # Main standalone website (HTML, CSS, and JS)
├── index.html           # Root redirect to ./breeding.html for GitHub Pages
└── images/              # Local dog and lifestyle photography
    ├── hero-dog.jpg
    ├── lifestyle-pair-1.jpg
    ├── lifestyle-pair-2.jpg
    ├── dog-dam.jpg
    ├── dog-sire.jpg
    ├── standards-home.jpg
    ├── community-1.jpg
    └── community-2.jpg
```

## Updating Business & Contact Details

All editable placeholders in `breeding.html` are marked in square brackets (`[...]`) so they are easy to find and replace:

1. **Breed & parent dogs:** Replace `[Primary Breed]`, `[Dam Name]`, `[Sire Name]`, `[Year]`, `[Weight / Coat]`, and `[Registry]`.
2. **Upcoming litters:** Update `[Season & Year]` and `[Breed / Pairing]` entries under `#litters`.
3. **Contact information:** Update the `Location`, `Phone / WhatsApp` (`tel:` link), `Email` (`mailto:` link), and `Calls & Visits` fields under `#contact`.
4. **Inquiry form recipient:** Update `CONTACT_EMAIL` near the top of the `<script>` block in `breeding.html` so the inquiry form's **Open in Email App** button targets your real email address.
5. **Photos:** Replace any image in `images/` (keeping the same filenames or updating the `src`, `width`, `height`, and `alt` attributes in `breeding.html`).

## Local Preview

Open `breeding.html` directly in a browser, or run a local static server from the repository root:

```bash
python3 -m http.server 8765
```

Then visit http://127.0.0.1:8765/breeding.html.
