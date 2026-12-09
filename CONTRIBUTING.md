# Contributing to CynoGuard Website

Thanks for your interest in improving CynoGuard. This guide explains how to set up the project, propose changes, and get them merged.

## Before you start

- Read the [README](README.md) and [architecture notes](docs/architecture.md).
- For anything larger than a small fix, open an issue first so the approach can be discussed.
- Never commit credentials, tokens, private keys, or customer data.

## Development setup

Requirements: Node.js 20 or newer and npm.

```bash
git clone https://github.com/cynoguard/cynoguard-main.git
cd cynoguard-main
npm install
npm run dev
```

The site runs on `http://localhost:3000`. No environment variables are required on the current `main` branch.

Useful commands:

```bash
npm run dev     # start the development server
npm run build   # production build
npm start       # run the production build
npm run lint    # run ESLint
```

## Branching

- Branch from `main`.
- Use a descriptive prefix: `feat/`, `fix/`, `docs/`, `chore/`, or `refactor/`.
- Keep one logical change per branch and pull request.

## Commits

- Write the subject in the imperative mood: `tighten hero spacing on mobile`.
- Keep the subject short; put context and reasoning in the body when it helps.
- Do not add generated attribution trailers.

## Pull requests

Before opening a PR:

- Rebase or merge the latest `main`.
- Run `npm run lint` and `npm run build`.
- Include screenshots for visual changes, at desktop and mobile widths.
- Check keyboard navigation and contrast for interactive elements.
- Describe what changed, why, and how you tested it.
- Link the related issue, if there is one.

Pull requests need review from a maintainer before merging.

## Code style

- Follow the App Router layout under `src/app`.
- Keep section components in `src/components/landing` and shared chrome in `src/components/shared`.
- Reuse the primitives in `src/components/ui`.
- Prefer plain semantic HTML and Tailwind utilities over new abstractions.
- Do not add a runtime dependency without discussing it in an issue first.

## Reporting bugs

Open an issue with:

- Steps to reproduce
- Expected and actual behaviour
- Browser and viewport size
- Screenshots (with anything sensitive removed)

## Security

Do not report security vulnerabilities in a public issue. Use the repository's **Security** tab and open a private advisory. If a credential has been exposed, rotate it immediately and tell the maintainers.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
