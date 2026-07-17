# Project Notes — Context, Progress & Roadmap

Internal handoff doc for picking this work back up (with another agent or later). Not linked from the public README on purpose — this is working notes, not user-facing content.

## Context

- This repo is **Forest47**'s (Mohammad Mahadi Hasan) personal, re-themed presentation of **team_se7en**'s hackathon project, **Wastopia** (a blockchain + IoT waste-management platform). It started as a copy of teammate Ahmad Maruf Hossain's own personal presentation site (same page structure/effects), then was re-skinned with a new identity, color system, and content.
- Stack: Next.js 15 (App Router, Turbopack), React 19, TypeScript, plain CSS via custom properties in `src/app/globals.css` — **no Tailwind or Framer Motion**, despite the original inherited README claiming both.
- Team: team_se7en — Najib Hossain Nahin (Team Lead), Ahmad Maruf Hossain, Mohammad Mahadi Hasan (Forest47), Sadia Noman Tonni, Md. Masud Parves. Recognition: *Best Emerging Team – Blockchain Category*, UIU CSE FEST 2025.
- GitHub: [HasanGMS0047/Project-Wastopia](https://github.com/HasanGMS0047/Project-Wastopia) (public). `gh` CLI is already authenticated as `HasanGMS0047` in this environment.
- Live: [project-wastopia-five.vercel.app](https://project-wastopia-five.vercel.app/) — set as the repo's homepage field and linked in the README. **Open question:** it hasn't been verified whether this Vercel project auto-deploys from pushes to this GitHub repo, or was deployed independently. Check the Vercel dashboard before assuming `git push` goes live automatically.
- Key files: `src/app/page.tsx` (all page content/sections), `src/app/globals.css` (theme/colors/animations), `src/app/layout.tsx` (metadata + theme-init script), `public/assets/` (logos, team photo, whitepaper, poster images).
- No git repo existed at the start of this work — it was `git init`'d from scratch in this environment.

## Progress (done)

- **Identity/branding:** header now shows Forest47 / Mohammad Mahadi Hasan / team_se7en. Personal logo recolored from the original red/black hooded-figure image to green via a hue-rotate script (`public/assets/forest47-logo.png`); `favicon.ico` and `src/app/icon.png` regenerated from it.
- **Theme:** full color system rebuilt in `globals.css` — black/green dark mode, white/green light mode. All hardcoded indigo/pink/purple/blue accent colors were remapped to green (with one lime accent for background variety).
- **Links:** "Back to Portfolio" and the old GitHub pill (renamed "Portfolio") now point to `https://mohammad-mahadi-hasan-portfolio.vercel.app/`.
- **Content additions:**
  - "Team_Se7en" pill added to the hero tag row.
  - Official Wastopia wordmark logo (`public/assets/Wastopia Logo.png`) added as a small white badge next to the "Wastopia" page title.
  - New **Team** section added using `public/assets/Team Members.jpg`, with a caption naming all 5 members.
- **Footer/metadata:** footer credit and `<title>`/description in `layout.tsx` updated to the new identity.
- **Privacy:** `public/assets/471719536_..._n.png` (a UIU registration-portal screenshot showing teammates' phone numbers/emails) was **excluded via `.gitignore`** — it still exists locally but was never committed/pushed.
- **Repo setup:** initialized git, created the public GitHub repo, pushed. Rewrote `README.md` with accurate stack info, setup steps, project structure, team table, and light/dark screenshots (`docs/screenshot-light.png`, `docs/screenshot-dark.png`). Added the live Vercel link to both the repo's homepage field and the README.

## Roadmap / Not done yet

These were surfaced while surveying `public/assets/` but intentionally **not** added — the user picked only the Team section from the options offered. Revisit if asked to keep going:

- **"How it Works" section** — `public/assets/FINAL BIN.jpg` is a clean, labeled isometric diagram of the SmartBin hardware with a numbered interaction flow. Good candidate for a dedicated section.
- **Pitch visuals** — `public/assets/Poster/Problem Statement.png`, `Status Quo.png`, `Solution Features.drawio.png`, and `Risk & Mitigation.png` are polished, opaque-background infographics that could replace/supplement the current text-only bullet sections.
- **Go-to-Market Strategy.png / Revenue Stream.png** (in `public/assets/Poster/`) — good content but exported with transparent backgrounds and dark text that may be invisible in dark mode. Would need a fixed white-card wrapper before adding.
- **Team Se7en_Posterboard.pdf** — currently unlinked anywhere on the site; could sit next to the existing "View Whitepaper" pill.
- **License** — no `LICENSE` file exists; README just has a soft "reach out before reusing" note. Add a real license if the user wants one.

### Asset cleanup candidates (flagged, not acted on)

- `public/assets/Landscape Poster A0.png` — **not Wastopia content at all**; it's a poster for an unrelated project called "IPBlockchainPro," almost certainly misplaced in this folder. Recommended for deletion.
- `public/assets/Poster/fefe.png` — a rougher, transparent-background draft superseded by `Problem Statement.png`.
- `public/assets/Minimalist Black Subscribe Button Animation Youtube Banner.png` — unrelated YouTube banner template.
- `public/assets/my-logo.png` — the original (pre-recolor) logo; unused now that `forest47-logo.png` replaced it everywhere.
- `public/assets/tpLogo.png` — near-duplicate of `Wastopia Logo.png`; only the latter is currently referenced.
- `src/app/page.module.css` and `src/components/ProjectCard.tsx` — appear to be unused create-next-app/template leftovers not referenced by `src/app/page.tsx`. Worth confirming and removing if truly dead.
- No automated tests or CI are configured.
