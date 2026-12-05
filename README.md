# Naraya

**A community-verified cafe directory for students and remote workers in Magelang.**

Find a quiet place to finish a thesis chapter, a 24-hour spot for a deadline, or a table with power outlets and Wi-Fi — before you leave campus.

**Live site:** [naraya.app](https://www.naraya.app)

> This repository is a public showcase (README and screenshots only). The application source lives in a private repo.

## The problem

Students and remote workers in Magelang often pick a cafe by guesswork: Will there be a power outlet? Is the Wi-Fi usable? Is it quiet enough to write? Is it still open after midnight? Is there a musola? Generic maps and review apps rarely answer those questions.

Naraya is built around those practical needs (*nugas* and *kerkom*) for neighborhoods such as Tuguran, Cacaban, Mertoyudan, Menowo, and Sidotopo.

## Features

- **Discover and filter.** Browse the catalog and filter by area, Wi-Fi, power outlets, 24-hour opening, quiet zones, musola, and price. Search by cafe name or street. Filter state is stored in the URL so lists are shareable.
- **Curated collections.** Editorial lists for real student scenarios, including *Tenang Skripsian*, *24 Jam*, *5 Menit dari Kampus Tuguran*, *Hemat Kantong Mahasiswa*, *Rapat & Kerkom Tim*, *Nyaman & Ada Musola*, *Semi-Outdoor Udara Segar*, and *Cacaban and Calm*.
- **Cafe profiles.** Each listing includes a photo gallery, address and price tier, weekly hours, a structured facility matrix (utilities, work and privacy, comfort, social spaces, indoor/outdoor types), a community accuracy check, and a one-tap link to Google Maps.
- **Community reviews.** Signed-in users rate five aspects — Wi-Fi, outlets, comfort, price, and service — and leave a written review.
- **Side-by-side comparison.** Add two to four cafes to a persistent compare dock and review facilities in a comparison matrix.
- **Accounts and saved places.** Sign in with Google or email to bookmark cafes and update a basic profile (name, avatar, preferred area).
- **Community intake.** Visitors can request a new place or send product feedback through embedded forms.
- **Trust and legal pages.** Privacy policy, terms of service, and community review guidelines are published on the site.

## Screenshots

### Home (desktop)

![Naraya homepage on desktop, showing the hero, search, and curated collections](home-desktop.png)

### Cafe profile (desktop)

![Cafe profile for Ruang Singgah Coffee & Space, with gallery, facilities, and reviews](cafe-desktop.png)

### Home (mobile)

![Naraya homepage on a mobile viewport](home-mobile.png)

## Tech stack

Confirmed from the application repository and the live deployment:

| Layer | Tools |
| --- | --- |
| App | [Next.js](https://nextjs.org) 16 (App Router), [React](https://react.dev) 19, TypeScript |
| Styling & UI | Tailwind CSS v4, [shadcn/ui](https://ui.shadcn.com) (coss.com UI) on Base UI, Hugeicons, Motion |
| Data & auth | [Supabase](https://supabase.com) (Postgres, Auth with Google and email, Row Level Security) |
| Client state & validation | Zustand, Zod |
| Tooling & hosting | Bun, [Vercel](https://vercel.com) |
| Community forms | [Tally](https://tally.so) |

## How it was built

Naraya was designed and shipped with AI-assisted, “vibe coding” workflows. The private repo includes Cursor rules, an `AGENTS.md` router, and agent skills, alongside written product flows, a design system, and a database/security spec. Those documents keep features, UI, and data rules consistent while iterating quickly with coding agents.

## Author

**Reyhan Daryl** — designer and builder, Magelang.

- GitHub: [reyhandaryl](https://github.com/reyhandaryl)
- X: [@reyhandaryl](https://x.com/reyhandaryl)
