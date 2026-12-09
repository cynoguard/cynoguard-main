# CynoGuard Website

The public marketing website for [CynoGuard](https://cynoguard.com). It introduces the product, explains the security features, presents pricing, and routes visitors toward sign-up.

## What this repository does

- Landing page assembled from hero, product, feature, pricing, FAQ, and call-to-action sections.
- Pricing page.
- Shared navigation and footer.
- SEO metadata for the public site.
- Links into the console and sign-up flow.

The customer console is a separate application; this repository is the public-facing site only.

## Architecture

```mermaid
flowchart LR
  Visitor[Visitor] --> Site[Next.js marketing site]
  Site --> Pages[App Router pages]
  Pages --> Sections[Landing section components]
  Pages --> UI[Shared UI primitives]
  Site -->|sign-up / sign-in links| Console[CynoGuard Console]
```

See [docs/architecture.md](docs/architecture.md) for page composition, components, and deployment notes.

## Tech stack

| Area | Choice |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4, shadcn/ui, Radix UI |
| Animation | Framer Motion |
| Icons | Lucide React, Tabler Icons |
| CMS packages | Sanity packages are listed in `package.json`; the studio is not wired into the current `main` branch |
| Deployment | Vercel |

## Quick start

Requirements: Node.js 20 or newer and npm.

```bash
git clone https://github.com/cynoguard/cynoguard-main.git
cd cynoguard-main
npm install
npm run dev
```

The site runs on `http://localhost:3000`. No environment variables are required on the current `main` branch.

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint |

## Project layout

```text
src/
  app/
    layout.tsx           root layout, navbar and footer
    (home)/              landing page route group
    (pages)/pricing/     pricing page
  components/
    landing/             hero, features, pricing, FAQ, CTA sections
    shared/              navbar and footer
    ui/                  shared primitives
  lib/                   utilities
  sanity/                Sanity structure helper
public/
  fonts/                 self-hosted font files
  images/                product and brand images
```

## Documentation

- [Architecture](docs/architecture.md)
- [Contributing](CONTRIBUTING.md)
- [License](LICENSE)

## Related repositories

| Repository | Role |
| --- | --- |
| [cynoguard-server](https://github.com/cynoguard/cynoguard-server) | API and monitoring engine |
| [cynoguard-console](https://github.com/cynoguard/cynoguard-console) | Customer-facing security console |
| [cynoguard-main](https://github.com/cynoguard/cynoguard-main) | Public marketing website (this repo) |
| [cynoguard-client-sdk](https://github.com/cynoguard/cynoguard-client-sdk) | Browser bot-detection snippet |
| [cynoguard-verify](https://github.com/cynoguard/cynoguard-verify) | Hosted verification surface |
| [cynoguard-dev](https://github.com/cynoguard/cynoguard-dev) | Internal development workspace |

## License

[MIT](LICENSE) © CynoGuard
