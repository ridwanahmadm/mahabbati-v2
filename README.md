# Mahabbati v2

The WO-first Mahabbati website: a syar’i wedding organizer for khitbah, akad and walimah, with the ta’aruf app as a supporting page. It is built with Astro as a static site and deployed to GitHub Pages.

This repo was split out of [ridwanahmadm/Mahabbati](https://github.com/ridwanahmadm/Mahabbati), where the same design ran under `/v2/`. Here every route sits at the root.

## Pages

| Route | Contents |
|---|---|
| `/` | Hero, moments (khitbah, akad, walimah), package carousel, standards, portfolio, couple story, FAQ |
| `/layanan/` | All packages with every tier and price |
| `/layanan/<slug>/` | Package detail: items per tier, tier picker, WhatsApp message |
| `/aplikasi/` | Ta’aruf app: demos, verification, AI matchmaker, guide, membership, FAQ |
| `/tentang/` | About, contact, photo credits |

## Where content lives

- `src/data/packages.ts`: packages, tiers, prices and items (shared source with the main site).
- `src/data/v2.ts`: home copy, navigation, standards, portfolio, FAQ.
- `src/data/aplikasi.ts`: copy for the ta’aruf app page.
- `src/data/content.ts`: app FAQ and membership table.
- `src/data/site.ts`: WhatsApp, email, address, Instagram, store links, the Kelas link.
- `src/data/images.ts` with `src/assets/`: photos, app screens and photo credits.

## Design

`DESIGN.md` and `design.json` describe the system:
- the Mahabbati brand purple (#45445E primary, #69699E accent, #C9CFF2 lilac) on lavender paper;
- Libre Baskerville with Inter;
- an 8, 12, 16 and 24px radius scale;
- gold only as a hairline.

The tokens live in `src/styles/tokens.css`.

## Develop

```bash
npm install
npm run dev
```

```bash
npm run build
```

Every push to `main` builds and deploys to GitHub Pages through `.github/workflows/deploy-pages.yml`.

## Notes

- The pages carry `noindex, nofollow` until the client chooses this design as the main site. To lift it, remove the robots meta tag in `src/layouts/Layout.astro`.
- Portfolio photos are labelled illustrations from Unsplash and are credited on `/tentang/`. Replace them with real event photos when available.
- The Kelas pranikah link points to the main site (`KELAS_URL` in `src/data/site.ts`).
