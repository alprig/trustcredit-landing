# PRD: Trust Credit — Landing Page

## Introduction

Trust Credit — companie de creditare investițională din Moldova. Modelul de business: atrage investiții private de la persoane fizice și juridice, direcționează capitalul spre proiecte/afaceri la dobânzi fixe. Investitorii primesc venit pasiv lunar; împrumutații obțin acces rapid la capital fără birocrație bancară.

**Problema:** Situl actual (trustcredit.md) este slab — fără cifre de încredere, fără rate transparente, design primitiv, CTA doar "sună-ne". Nu vinde.

**Soluție:** Landing page premium, dark theme, dual-audience — o pagină care vorbește simultan investitorului și împrumutatului, construiește încredere prin cifre și transparență, convertește prin calculator interactiv și CTA clar.

---

## Goals

- Converti vizitatorii în leads pentru ambele segmente: investitori și împrumutați
- Construi încredere printr-un design premium și cifre reale
- Depăși vizual orice competitor din Moldova (Fagura, OTP, etc.)
- Mobile-first, performanță Lighthouse >90
- Limbă: **Română** (varianta principală)

---

## Target Audiences

### Investitori (segment primar)
- Vârstă: 30–60 ani, venit mediu-înalt
- Dorință: randament mai mare decât banca (12–20% anual)
- Frici: pierderea capitalului, lipsă de transparență, escrocerie
- Decizie bazată pe: cifre, reputație, reglementare, recenzii

### Împrumutați (segment secundar)
- Antreprenori mici, persoane fizice cu proiecte
- Dorință: capital rapid fără birocrazie bancară
- Frici: dobânzi mari ascunse, respingere, timp lung de aprobare
- Decizie bazată pe: viteză, claritate condiții, suma disponibilă

---

## Design System

### Culori
```
Background:      #050A14   (near-black navy)
Surface:         #0D1929   (dark navy)
Card:            #0F2040   (deep blue)
Border:          #1A3060   (subtle border)
Accent Gold:     #C9A84C   (primary accent)
Accent Light:    #E8C97A   (hover gold)
Text Primary:    #FFFFFF
Text Secondary:  #8A9BB0
Text Muted:      #4A5C70
Success:         #22C55E
```

### Tipografie
- **Display / Headings**: Playfair Display (serif) — lux, autoritate financiară
- **Body / UI**: Plus Jakarta Sans (sans-serif) — modern, lizibil

### Efecte vizuale
- Glassmorphism cards: `backdrop-blur-md`, `bg-white/5`, `border border-white/10`
- Gradient mesh în hero: radial gradients suprapuse animat subtil
- Scroll animations: Framer Motion `fadeInUp`, `staggerChildren`
- Gold glow pe butoane și accente: `box-shadow: 0 0 20px rgba(201,168,76,0.3)`
- Particle ambient în hero (Canvas sau tsparticles — subtil, nu distrăgător)

### Componente reutilizabile
- `Button` — primary (gold), secondary (outline), ghost
- `Card` — glassmorphism, cu hover lift
- `Badge` — pill, colored
- `SectionHeader` — eyebrow text + headline + subheadline
- `StatCard` — număr mare animat (counter), label
- `ProjectCard` — tip, sumă, dobândă, termen, status badge
- `TestimonialCard` — avatar, nume, rol, citat
- `AccordionItem` — FAQ expand/collapse

---

## Site Architecture

```
/ (index page)
├── <Header />          — logo, nav, CTA
├── <Hero />            — headline, dual CTA, trust signal, bg animation
├── <TrustStats />      — 4 cifre cheie animate
├── <HowItWorks />      — tabs: Investitor | Împrumutat, 3 pași fiecare
├── <ForInvestors />    — beneficii, calculator interactiv
├── <ActiveProjects />  — grid carduri proiecte exemplu
├── <ForBorrowers />    — beneficii împrumutați, tipuri credit
├── <WhyUs />          — 6 diferențiatori grid
├── <Testimonials />    — 3 testimoniale
├── <FAQ />            — accordion, tabs: Investitori | Împrumutați
├── <FinalCTA />       — bold CTA section
└── <Footer />         — nav, contact, legal
```

---

## User Stories

### Epic 1: Fundație + Design System

#### US-001: Scaffold proiect + Design System
**Agent:** MiniMax
**Description:** Ca arhitect, vreau un proiect Next.js configurat cu design system complet pentru ca toți agenții să lucreze consistent.

**Acceptance Criteria:**
- [ ] `npx create-next-app@latest` cu TypeScript, Tailwind CSS, App Router
- [ ] `tailwind.config.ts` — culori custom, fonturi, animații definite
- [ ] `app/layout.tsx` — fonturi Google (Playfair Display + Plus Jakarta Sans) conectate via `next/font`
- [ ] `components/ui/` — Button, Card, Badge, SectionHeader, StatCard (componente de bază)
- [ ] `lib/utils.ts` — `cn()` helper (clsx + tailwind-merge)
- [ ] Framer Motion instalat și configurat
- [ ] `npm run dev` pornește fără erori
- [ ] `npm run typecheck` — 0 erori TypeScript
- [ ] `npm run build` — build reușit

#### US-002: Header + Navigation
**Agent:** MiniMax
**Description:** Ca vizitator, vreau un header clar cu logo și navigare pentru a înțelege imediat ce oferă compania.

**Acceptance Criteria:**
- [ ] Logo "Trust Credit" cu icon (SVG simplu sau text styled)
- [ ] Nav links: Investitori, Împrumutați, Despre noi, Contact — smooth scroll
- [ ] CTA button "Investește acum" — gold, prominent
- [ ] Sticky header cu backdrop-blur la scroll
- [ ] Mobile: hamburger menu cu drawer animat
- [ ] Active section highlight în nav la scroll (Intersection Observer)
- [ ] `npm run typecheck` — 0 erori

---

### Epic 2: Hero + Conversie Primară

#### US-003: Hero Section
**Agent:** MiniMax
**Description:** Ca vizitator, vreau să înțeleg în 3 secunde ce face compania și de ce mă interesează.

**Visual Direction:**
- Full viewport height (min-h-screen)
- Background: dark gradient mesh (#050A14 → #0D1929) cu geometric shapes animat subtil (CSS keyframes)
- Layout: text stânga/centru, vizual dreapta (sau centrat cu vizual jos)
- Particle ambient — canvas cu 30-50 puncte conectate, opacity 0.15, auriu

**Acceptance Criteria:**
- [ ] Eyebrow badge: "Investiții private securizate · Moldova"
- [ ] Headline (Playfair Display 64-72px): "Banii tăi lucrează pentru tine" cu gradient gold pe cuvântul cheie
- [ ] Subheadline: "Investiți de la 10 000 MDL și obțineți până la 20% randament anual. Fără birocrație. Fără surprize."
- [ ] Dual CTA: [Investește acum →] (gold) + [Solicită credit] (outline)
- [ ] Trust signal: "Peste 50 mln MDL administrați · 200+ investitori · 5 ani pe piață"
- [ ] Background animation funcțional și performant (no jank)
- [ ] Framer Motion: fade-in staggered pe elemente (delay 0.1s între ele)
- [ ] Mobile: layout vertical, font scale down, particle dezactivat pe mobile (perf)
- [ ] `npm run typecheck` — 0 erori

---

### Epic 3: Secțiuni Informaționale

#### US-004: Trust Stats + How It Works
**Agent:** MiniMax
**Description:** Ca vizitator, vreau să văd dovezi numerice și să înțeleg procesul pas cu pas.

**Trust Stats (imediat sub hero):**
- 4 StatCard-uri animate (counter de la 0 la valoare la viewport entry):
  - "50 mln MDL+" — Capital administrat
  - "200+" — Investitori activi
  - "150+" — Proiecte finanțate
  - "5 ani" — Experiență pe piață
- Background: dark surface (#0D1929), separator gold line

**How It Works:**
- 2 tab-uri: "Sunt Investitor" | "Vreau Credit"
- Fiecare tab: 3 pași cu icon (Lucide), număr pas, titlu, descriere
- Investitor: (1) Înregistrare → (2) Alegem proiectul → (3) Primești dobânda lunar
- Împrumutat: (1) Depui cerere online → (2) Aprobare în 24h → (3) Primești banii
- Animație: tab switch smooth, step cards fade-in staggered
- [ ] `npm run typecheck` — 0 erori

#### US-005: For Investors + Calculator
**Agent:** MiniMax
**Description:** Ca potențial investitor, vreau să calculez câștigul meu și să fiu convins că merită.

**For Investors:**
- Section header: "De ce să investești cu Trust Credit?"
- 3 feature cards (glassmorphism):
  - 🏆 "Randament 12–20% anual" — cu explicație
  - 🛡 "Capital protejat" — cum e securizat
  - 📅 "Plăți lunare stabile" — predictibilitate
- Stats inline: "Investitorii noștri câștigă în medie 15.8% anual"

**Calculator Interactiv:**
- Slider: Sumă de investiție (10 000 – 500 000 MDL, step 5 000)
- Slider: Termen (6 – 24 luni)
- Output în timp real (fără submit):
  - Venit lunar estimat: X MDL
  - Venit total pentru termen: X MDL
  - Randament efectiv: X%
- Design: dark card cu gold accents, animație smooth pe cifre
- CTA sub calculator: "Investește această sumă →" (gold)
- Formulă: `venit_lunar = suma * (rata/12)` unde rata = 0.15 (15% default)
- [ ] Calculator funcțional cu state management corect
- [ ] `npm run typecheck` — 0 erori

#### US-006: Active Projects + For Borrowers
**Agent:** MiniMax

**Active Projects:**
- Section header: "Proiecte active pentru investiții"
- 3–4 ProjectCard-uri (date exemplu):
  ```
  | Sector        | Sumă       | Dobândă | Termen  | Status     |
  |---------------|------------|---------|---------|------------|
  | Imobiliare    | 250 000 MDL| 16%     | 18 luni | 🟢 Deschis |
  | Agri-business | 180 000 MDL| 14%     | 12 luni | 🟢 Deschis |
  | Retail        | 120 000 MDL| 18%     | 24 luni | 🟡 80% finanțat |
  | Construcții   | 350 000 MDL| 15%     | 24 luni | 🟢 Deschis |
  ```
- Card hover: subtle lift + gold border glow
- CTA: "Vezi toate proiectele →" (ghost button)

**For Borrowers:**
- Light contrast section (sau dark diferit — pentru ritm vizual)
- Headline: "Ai nevoie de capital? Procesul e simplu."
- 3 beneficii cu icon: ⚡ Rapid (aprobare 24h), 📄 Simplu (documente minime), 💰 Flexibil (6–24 luni)
- Tipuri de credite:
  - Credit de consum: 10 000 – 100 000 MDL
  - Credit business: 100 000 – 500 000 MDL
  - Finanțare proiect: negociabil
- CTA: "Solicită credit acum →"
- [ ] `npm run typecheck` — 0 erori

---

### Epic 4: Social Proof + Conversie Finală

#### US-007: Why Us + Testimonials
**Agent:** MiniMax

**Why Trust Credit (6 cards grid):**
- ✅ Licențiați și reglementați
- 🔍 Transparență totală — rapoarte lunare
- ⚡ Aprobare rapidă — 24 ore
- 🔒 Investiții securizate prin gaj
- 🤝 Abordare personalizată
- 📊 Portofoliu diversificat

**Testimonials (3 carduri):**
```
"Am investit 50 000 MDL și în 12 luni am primit dobânda lunar, exact cum s-a promis. Profesionalism total."
— Alexandru P., Chișinău · Investitor din 2022

"Credit aprobat în 18 ore. Am putut lansa afacerea fără să pierd oportunitatea."
— Maria C., Bălți · Antreprenor

"Randamentul de 17% anual depășește orice depozit bancar. Recomand oricui are capital de investit."
— Victor M., Chișinău · Investitor din 2021
```
- Avatar: inițiale în cerc gold
- Stars: 5/5 (5 stele gold)
- [ ] `npm run typecheck` — 0 erori

#### US-008: FAQ + Footer
**Agent:** MiniMax

**FAQ (accordion, 2 tab-uri: Investitori | Împrumutați):**

Investitori:
- Care este randamentul minim garantat?
- Cum e protejat capitalul meu?
- Pot retrage banii înainte de termen?
- Care e suma minimă de investiție?
- Cum primesc plățile lunare?

Împrumutați:
- Ce documente sunt necesare?
- În cât timp se aprobă creditul?
- Care sunt dobânzile?
- Pot rambursa anticipat?
- Ce tipuri de garanții acceptați?

**Final CTA Section:**
- Dark dramatic, full-width
- Headline: "Gata să îți faci banii să lucreze?"
- Subheadline: "Alătură-te celor 200+ investitori care câștigă lunar"
- Dual CTA: [Investește acum] [Solicită credit]
- Trust: "Fără comisioane ascunse · Licențiați în Moldova"

**Footer:**
- Logo + tagline: "Investiții inteligente. Rezultate reale."
- Coloane: Companie (Despre noi, Echipă, Cariere), Servicii (Investiții, Credite, Calculator), Suport (FAQ, Contact, Politica confidențialității)
- Contact: telefon, email, adresă Chișinău
- Social: LinkedIn, Facebook, Instagram icons
- Copyright: "© 2024 Trust Credit SRL. Toate drepturile rezervate."
- Background: dark cu abstract geometric element (line art gold)
- [ ] `npm run typecheck` — 0 erori

---

### Epic 5: Polish + Performance

#### US-009: Mobile Responsiveness + Animations Polish
**Agent:** MiniMax

**Acceptance Criteria:**
- [ ] Toate secțiunile perfect responsive la: 375px, 768px, 1280px, 1440px+
- [ ] Scroll animations funcționale pe mobile (reduced motion respectat)
- [ ] Calculator funcțional pe touch (sliders)
- [ ] Header hamburger menu
- [ ] Lighthouse Performance score >85 pe mobile
- [ ] Lighthouse Accessibility score >90
- [ ] `npm run build` — 0 erori, 0 warnings critice
- [ ] `npm run typecheck` — 0 erori

---

## Sprint Plan

| Sprint | US | Agent | Prioritate |
|--------|-----|-------|-----------|
| Sprint 1 | US-001, US-002, US-003 | MiniMax | P0 — Fundație |
| Sprint 2 | US-004, US-005, US-006 | MiniMax | P1 — Conținut |
| Sprint 3 | US-007, US-008 | MiniMax | P1 — Social proof |
| Sprint 4 | US-009 | MiniMax | P2 — Polish |

---

## Agenți

- **MiniMax** — tot frontEnd: Next.js, componente, animații, design
- **Claude (Arhitect)** — PRD, Issues, code review, decizii de design
- Backend: nu e necesar pentru v1 — formularele trimit la WhatsApp/email

---

## Technical Constraints

- Next.js 15 + App Router + TypeScript strict
- Tailwind CSS v3 cu config custom
- Framer Motion pentru animații
- Lucide Icons pentru iconografie
- Next/font pentru Google Fonts (nu CDN extern)
- Static export (`output: 'export'` în next.config.ts) — deploy pe Vercel/Netlify
- Nicio dependență de backend pentru v1
- `npm run typecheck` trebuie să treacă după fiecare US

---

## Referințe

- Site actual (slab): https://trustcredit.md/
- Referință design (Fagura): https://fagura.com/
- Design system inspirație: Stripe, Linear dark themes
- Fonturi: Google Fonts — Playfair Display, Plus Jakarta Sans
