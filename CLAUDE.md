# Trust Credit Landing — Project Context

## Ce este
Landing page premium pentru Trust Credit (trustcredit.md) — companie de creditare investițională din Moldova. Dark theme, dual-audience (investitori + împrumutați), design de nivel internațional.

## Stivă tehnică
- **Frontend:** Next.js 15 + TypeScript + Tailwind CSS + Framer Motion → `/` (rădăcină)
- **Deploy:** Vercel / Netlify (static export)
- **Fără backend** pentru v1

## Arhitectura componentelor
```
app/
├── layout.tsx          — fonturi, metadata globală
├── page.tsx            — asamblare secțiuni
└── globals.css         — variabile CSS, reset

components/
├── layout/
│   ├── Header.tsx
│   └── Footer.tsx
├── sections/
│   ├── Hero.tsx
│   ├── TrustStats.tsx
│   ├── HowItWorks.tsx
│   ├── ForInvestors.tsx
│   ├── Calculator.tsx
│   ├── ActiveProjects.tsx
│   ├── ForBorrowers.tsx
│   ├── WhyUs.tsx
│   ├── Testimonials.tsx
│   ├── FAQ.tsx
│   └── FinalCTA.tsx
└── ui/
    ├── Button.tsx
    ├── Card.tsx
    ├── Badge.tsx
    ├── SectionHeader.tsx
    ├── StatCard.tsx
    └── AccordionItem.tsx

lib/
└── utils.ts            — cn() helper
```

## Design System
```
Culori:
  Background:   #050A14
  Surface:      #0D1929
  Card:         #0F2040
  Border:       #1A3060
  Gold:         #C9A84C
  Gold Light:   #E8C97A
  Text:         #FFFFFF
  Muted:        #8A9BB0

Fonturi:
  Display:  Playfair Display (serif) — headings
  Body:     Plus Jakarta Sans (sans) — UI, text

Efecte:
  Glassmorphism: backdrop-blur-md + bg-white/5 + border border-white/10
  Gold glow: box-shadow 0 0 20px rgba(201,168,76,0.3)
  Scroll anim: Framer Motion fadeInUp + staggerChildren
```

## Roluri agenți
- **Eu (Claude)** — arhitect: creez Issues, review, decizii. COD NU SCRIU.
- **MiniMax** — scrie tot Next.js frontend (toate componentele, animații, design)
- **GLM** — nu e necesar pentru v1 (fără backend)

## Workflow
1. Eu creez GitHub Issue (Task)
2. MiniMax preia task-ul, scrie cod în branch-ul `feature/US-XXX`
3. Deschide PR, linkuiește la Issue
4. Eu fac review → merge → task-ul următor

## Comenzi
```bash
npm run dev        # localhost:3000
npm run typecheck  # TypeScript check — OBLIGATORIU după fiecare schimbare
npm run build      # build static
npm run lint       # ESLint
```

## Reguli stricte pentru agenți
- ÎNTOTDEAUNA `npm run typecheck` după orice modificare TypeScript
- Componente în `/components/`, nu în `/app/`
- Toate textele în **română** (content)
- Animații cu Framer Motion (nu CSS animations pentru scroll)
- Icons: Lucide React exclusiv
- `cn()` din `lib/utils.ts` pentru class merging
- Nicio hardcodare de culori inline — DOAR din Tailwind config

## PRD complet
`tasks/01-prd-trustcredit.md`

## Status curent
Vezi `STATUS.md`

---

## Cum funcționează sesiunea

**Eu — orchestrator.** Spawning agenți prin Agent tool, ei scriu cod autonom în branch-uri izolate, deschid PR.

### Comenzi
- `sprint` — lansez sprintul curent: citesc Issues, spawning MiniMax, el scrie cod și deschide PR
- `review` — fac review la PR-urile deschise
- `status` — arăt ce e gata, ce e în lucru, ce e blocat
