# Autópatika — Business Website

A fast, accessible, fully responsive website for **Autópatika**, a tire and car service shop in Zalaegerszeg, Hungary (in business since 1992). Built with **Next.js 16 (App Router)**, **React 19**, **TypeScript** and **Tailwind CSS v4**, and deployed on **Vercel** with automatic CI/CD and privacy-friendly analytics.

**🔗 Live site: [www.autopatika.com](https://www.autopatika.com/)**

<p>
  <img src="docs/hero.webp" width="1831" alt="Autópatika website on desktop and mobile" />
</p>
## Background

The project started as a university assignment: a static HTML/CSS site for a local business. After the first version was well received, I decided to see how far I could take it and rebuilt it from scratch as a production-grade Next.js application for a **real client**. It has been live since July 2026 and is actively maintained.

It was also the project where I learned Git, GitHub and the Vercel deployment workflow in practice, so the commit history shows that learning curve — it is a real, honest record of an evolving project.

## Lighthouse

Measured on the production site:

| Performance | Accessibility | Best Practices | SEO | Agentic browsing |
|:-----------:|:-------------:|:--------------:|:---:|:----------------:|
| **100** | **96** | **100** | **100** | **2 / 2** |

## Features

- **Multipage site** — Home, Services, and Contact pages with a shared, responsive Navbar and Footer (mobile menu, scroll-aware styling).
- **Services catalogue** — six service sections (tires, alloy wheels, tire storage, wheel alignment, quick service and repairs, retail) with in-page anchor navigation and **image galleries** using a lightbox that is wired to `next/image`.
- **Brand logo showcase** — ~40 tire, wheel and accessory brands as optimized SVG/PNG logos, each linking to the manufacturer.
- **Contact form without a backend** — submissions go through [Web3Forms](https://web3forms.com/), protected by a hidden honeypot field and a client-side arithmetic captcha. It has loading, success and error states.
- **Third-party booking and shop integrations** — outbound links to the online appointment system and the wheel/tire webshop, plus App Store / Google Play badges for the shop's mobile app.
- **Embedded Google Maps, click-to-call and click-to-mail links**, opening hours and accepted payment methods.
- **Vercel Web Analytics** for page-view insight without cookies.
- **Hungarian-language content** with `lang="hu"` and per-page semantic markup.

## Tech Stack

| Area | Choice |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19 |
| Language | TypeScript 5 |
| Styling | Tailwind CSS v4 (design tokens via `@theme` in CSS) |
| UI libraries | `lucide-react` (icons), `yet-another-react-lightbox` (galleries) |
| Forms | Web3Forms (serverless email delivery) |
| Analytics | `@vercel/analytics` |
| Hosting / CI/CD | Vercel (Git integration) |
| Tooling | ESLint 9 + `eslint-config-next` |

## Engineering Notes

- **Performance** — all raster images go through `next/image` (automatic resizing, modern formats, lazy loading) with correct `sizes` hints; the hero and above-the-fold images use `priority`. The logos are SVGs, and the app icon is an SVG too. The result is a Lighthouse performance score of 100 despite ~20 MB of source media.
- **Design system** — brand colors are defined once as Tailwind v4 theme tokens (`brand-darkblue`, `brand-green`, …) in `globals.css` and used everywhere, so a rebranding is a few-line change.
- **Content as data** — the Services page is driven by a `servicesData` array (id, title, content, images). Adding a service or a gallery is a data change, not a layout change.
- **Security hardening** — `next/image` is configured with `contentDispositionType: 'attachment'` and a restrictive `contentSecurityPolicy` (`script-src 'none'; sandbox`) so the SVG support cannot be abused; all external links use `rel="noopener noreferrer"`; secrets live in environment variables and `.env*` files are git-ignored; the `postcss` dependency is pinned via `overrides` to patch a reported `npm audit` vulnerability.
- **Accessibility** — descriptive `alt` text on all images, `lang="hu"`, `aria-label` on the icon-only menu button, and strong color contrast on brand colors.
- **SEO** — Next.js Metadata API (title and description), semantic headings, Hungarian `lang` attribute, crawlable server-rendered HTML.

## CI/CD & Deployment

The repository is connected to Vercel through its Git integration. There is no separate pipeline to maintain:

1. **Pull request or feature branch** → Vercel builds a **Preview Deployment** with its own URL, so changes can be checked on a real device before they go live.
2. **Merge / push to `main`** → Vercel runs `next build` (compilation and TypeScript type-checking) and promotes the result to **production**. A failed build is never promoted, so the live site stays on the last good version.
3. **Rollbacks** are one click in the Vercel dashboard.

Vercel Web Analytics is enabled and collects traffic data on the live site (`<Analytics />` in the root layout).

## Getting Started

**Requirements:** Node.js 20+ and npm.

```bash
git clone https://github.com/richardszb/autopatika-vercel.git
cd autopatika-vercel
npm install
```

Create a `.env.local` file in the project root:

```bash
# Public access key from https://web3forms.com (needed for the contact form)
NEXT_PUBLIC_WEB3FORMS_ACCESS_KEY=your_access_key_here
```

> Web3Forms access keys are designed to be public (they are only allowed to send mail to the address they were registered for), which is why it uses the `NEXT_PUBLIC_` prefix.

```bash
npm run dev     # start the dev server at http://localhost:3000
npm run build   # production build (also type-checks)
npm start       # serve the production build
npm run lint    # run ESLint
```

## Project Structure

```text
src/
├── app/
│   ├── layout.tsx            # Root layout: metadata, Navbar, Footer, Analytics
│   ├── page.tsx              # Home: hero, booking / webshop CTAs, mobile app badges
│   ├── szolgaltatasok/       # Services: data-driven sections + lightbox galleries
│   ├── elerhetoseg/          # Contact: form (Web3Forms), map, hours, payment methods
│   └── globals.css           # Tailwind v4 import + brand colour tokens
└── components/
    ├── Navbar.tsx            # Responsive navigation with mobile menu
    └── Footer.tsx            # Contact details and opening hours
public/media/                 # Photos, app icon, brand logos (SVG/PNG)
```

## What I Learned

- Moving from plain HTML/CSS/JS to a component-based architecture with the Next.js App Router, including the server/client component boundary.
- Optimizing for Core Web Vitals: image pipelines, `sizes`, priority loading, SVG usage.
- Shipping and maintaining a real product for a real customer: gathering requirements, iterating on feedback, and keeping content up to date.
- Git and GitHub workflow, deploying from Git, preview environments and production monitoring with Vercel.

## Possible Next Steps

- `sitemap.xml`, `robots.txt`, Open Graph tags and `LocalBusiness` JSON-LD structured data for richer search results.
- Moving the contact form behind a Next.js Route Handler with server-side validation and rate limiting.
- Automated checks (lint, type-check, Lighthouse CI) as a GitHub Actions gate.

## Author

[@richardszb](https://github.com/richardszb)

*This is a showcase of work for a real business. Brand names and logos belong to their respective owners.*
