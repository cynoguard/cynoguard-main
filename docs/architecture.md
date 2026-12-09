# CynoGuard Website Architecture

This document describes the public marketing site as it exists in this repository.

## 1. Purpose

This repository is the public front door for CynoGuard. It explains the product, shows pricing, answers common questions, and sends visitors to sign-up or sign-in. It does not contain the customer console or any backend logic.

## 2. System context

```mermaid
flowchart LR
  Visitor[Visitor] --> Site[CynoGuard Website]
  Site --> Home[/ landing page/]
  Site --> Pricing[/pricing/]
  Home --> Sections[Hero, features, pricing, FAQ, CTA]
  Site -->|sign-in and sign-up links| Console[CynoGuard Console]
  Site -->|contact links| Sales[Sales contact]
```

## 3. Runtime and layout

- **Framework:** Next.js 16 App Router, React 19, TypeScript.
- **Root layout:** `src/app/layout.tsx` renders the navbar, the page, and the footer inside a full-width `<main>`.
- **Metadata:** title template, description, keywords, robots directives, and `metadataBase` set to `https://cynoguard.com`.
- **Fonts:** self-hosted font files in `public/fonts`, exposed through `public/fonts/index.ts`.
- **Images:** brand and product imagery in `public/images`.

The site is statically renderable. There is no database, API client, or runtime environment variable on `main`.

## 4. Routes

| Route | File | Contents |
| --- | --- | --- |
| `/` | `src/app/(home)/page.tsx` | Landing page |
| `/pricing` | `src/app/(pages)/pricing/page.tsx` | Pricing page |

The `(home)` route group has its own layout for page metadata. The root layout supplies the shared chrome.

The navbar also links to `/products`, `/docs`, `/integrations`, `/blog`, and `/signin`. Those routes are not present in this repository on `main`; the links either belong to another surface or are placeholders awaiting implementation.

## 5. Page composition

The landing page is a linear composition of section components:

| Section | Component | Role |
| --- | --- | --- |
| Hero | `src/components/landing/Hero.tsx` | Headline, positioning, primary call to action |
| Hero image | `src/components/landing/HeroImage.tsx` | Product visual |
| Feature grid | `src/components/landing/FeaturesGrid.tsx` | Bento-style capability overview |
| Feature detail | `src/components/landing/FeaturesSub.tsx` | Supporting feature explanation |
| Pricing | `src/components/landing/Pricing.tsx` | Plan comparison |
| FAQ | `src/components/landing/FAQ.tsx` | Accordion of common questions |
| Final CTA | `src/components/landing/SignupCTA.tsx` | Closing sign-up prompt |

Shared chrome:

- `src/components/shared/NavBar.tsx` — logo, primary links, sign-in, contact-sales button.
- `src/components/shared/Footer.tsx` — footer links and brand.

Reusable primitives live in `src/components/ui` (`accordion`, `bento-grid`, `button`, `card`).

## 6. Styling

- Tailwind CSS 4 through PostCSS.
- Global styles and theme tokens in `src/app/globals.css`.
- Component variants use `class-variance-authority` and `tailwind-merge` through `src/lib/utils.ts`.
- Radix primitives back the accordion.
- Framer Motion is available for section animation.

## 7. Sanity CMS status

`package.json` includes Sanity and `next-sanity` dependencies, and `src/sanity/structure.ts` defines a document-list structure helper. The Sanity studio configuration, schemas, and client are **not** committed on this `main` branch. Do not assume CMS-backed content is wired up here.

## 8. Deployment

- Production domain: `https://cynoguard.com`.
- Expected host: Vercel, using the standard Next.js build (`npm run build`).
- No environment variables are required on `main`.
- No deployment configuration file is committed; Next.js defaults apply.

## 9. Security considerations

- The site handles no user data and has no server state.
- External links and sign-in URLs should use HTTPS.
- Third-party scripts should be reviewed before being added; the site currently ships only first-party assets.
- SEO metadata is public by design; do not put sensitive values in metadata.

## 10. Known limitations and refactor targets

- Navbar links to routes that do not exist on this branch.
- Sanity dependencies and the structure helper are present without a working studio or content client.
- Open Graph and Twitter metadata blocks are commented out and need real images.
- No tests or lint-strictness checks beyond the default Next.js ESLint config.
- The repository has a `dev` integration branch and several feature branches; `main` is the production site.

## 11. Related repositories

| Repository | Role |
| --- | --- |
| [cynoguard-server](https://github.com/cynoguard/cynoguard-server) | API and monitoring engine |
| [cynoguard-console](https://github.com/cynoguard/cynoguard-console) | Customer-facing security console |
| [cynoguard-main](https://github.com/cynoguard/cynoguard-main) | Public marketing website (this repo) |
| [cynoguard-client-sdk](https://github.com/cynoguard/cynoguard-client-sdk) | Browser bot-detection snippet |
| [cynoguard-verify](https://github.com/cynoguard/cynoguard-verify) | Hosted verification surface |
| [cynoguard-dev](https://github.com/cynoguard/cynoguard-dev) | Internal development workspace |
