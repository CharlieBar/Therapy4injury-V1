# THERAPY FOR INJURY — Claude Code Build Plan

## Project Summary

Build **Therapy for Injury** — a healthcare content website for injury treatment, physical therapy, and pain management serving Chicago and Arlington Heights. Built with **Next.js 15 (App Router)** and **Tailwind CSS 4**, using **"The Restoration Protocol"** design system (Swiss International × Industrial Safety aesthetic).

**Site URL**: therapyforinjury.com
**Primary Goal**: Establish topical authority in injury recovery → convert visitors to clinic patients
**Design**: Dark-first, industrial, Safety Orange (#ff4d00) accent, Syne + Inter typography

---

## Tech Stack

```
Framework:        Next.js 15 (App Router, Server Components, TypeScript)
Styling:          Tailwind CSS 4 (utility-first, CSS variables)
Typography:       Syne (display/headlines) + Inter (body/UI)
Icons:            Lucide React
Animation:        Framer Motion (optional, for page transitions + scroll reveals)
Content:          MDX via @next/mdx + contentlayer or next-mdx-remote
Search:           Pagefind (static search, zero-JS)
Forms:            React Hook Form + Zod validation
Email:            ConvertKit API integration
Analytics:        GA4 + Google Search Console
Maps:             Google Maps Embed (location pages)
Hosting:          Netlify (or Vercel)
CI/CD:            GitHub Actions → Netlify deploy
```

---

## The Restoration Protocol — Design System Reference

### Colors

```
DARK MODE (default):
  Background (Asphalt):     #0f1115
  Surface (Carbon):         #16191e
  Text (Concrete):          #e0e0e0
  Muted Text:               #b0b0b0
  Subtle/Disabled:          #606060
  Accent (Safety Orange):   #ff4d00
  Borders:                  rgba(255, 255, 255, 0.1)

LIGHT MODE:
  Background:               #ffffff
  Surface:                  #f5f5f5
  Text:                     #0f1115
  Muted Text:               #555555
  Accent:                   #ff4d00 (unchanged)
  Borders:                  rgba(0, 0, 0, 0.1)

SEMANTIC:
  Evidence Strong:          #6EC8A0 (green)
  Evidence Moderate:        #F5A623 (amber)
  Evidence Limited:         #606060 (gray)
```

### Typography

```
Display: Syne 700/800 — Headlines, big numbers, nav items (tracking-tight)
Body:    Inter 300/400/600 — Paragraphs, labels, UI (tracking-wide for uppercase)
```

### Key Design Rules

- **Borders, not shadows** — 1px solid rgba borders for separation
- **rounded-sm** — Slightly rounded, mostly sharp corners
- **Vitality Pulse hover** — scale(1.02) + translateY(-4px) + orange border on hover
- **Cubic-bezier(0.175, 0.885, 0.32, 1.275)** — Bouncy, alive easing
- **Asymmetrical layouts** — 7-8 col content / 4-5 col sidebar
- **Dark mode first** — Light mode is the variant, not the default

---

## Project Structure

```
therapy-for-injury/
├── src/
│   ├── app/
│   │   ├── layout.tsx                    # Root layout (fonts, metadata, theme)
│   │   ├── page.tsx                      # Homepage
│   │   ├── globals.css                   # Tailwind + Restoration Protocol tokens
│   │   ├── not-found.tsx                 # Custom 404
│   │   │
│   │   ├── (marketing)/                  # Marketing pages group
│   │   │   ├── about/page.tsx
│   │   │   ├── contact/page.tsx
│   │   │   └── privacy/page.tsx
│   │   │
│   │   ├── conditions/                   # Hub pages + articles
│   │   │   ├── page.tsx                  # All conditions index
│   │   │   ├── back-pain/
│   │   │   │   ├── page.tsx              # Hub: Back & Spine
│   │   │   │   ├── herniated-disc-treatment/page.tsx
│   │   │   │   ├── sciatica-relief/page.tsx
│   │   │   │   └── ...
│   │   │   ├── neck-shoulder/
│   │   │   │   ├── page.tsx              # Hub: Neck & Shoulder
│   │   │   │   └── ...
│   │   │   ├── chronic-pain/
│   │   │   │   ├── page.tsx              # Hub: Chronic Pain
│   │   │   │   └── ...
│   │   │   └── ...
│   │   │
│   │   ├── sports-injuries/              # Sports injury pillar
│   │   │   ├── page.tsx                  # Hub: Sports Injuries
│   │   │   ├── running/
│   │   │   │   ├── runners-knee/page.tsx
│   │   │   │   └── ...
│   │   │   └── ...
│   │   │
│   │   ├── workers-comp/                 # Workers' comp pillar
│   │   │   ├── page.tsx                  # Hub: Workers' Comp
│   │   │   ├── back-injury-guide-illinois/page.tsx
│   │   │   └── ...
│   │   │
│   │   ├── auto-accidents/               # Auto accident pillar
│   │   │   ├── page.tsx
│   │   │   └── ...
│   │   │
│   │   ├── treatments/                   # Treatment guides
│   │   │   ├── page.tsx                  # Hub: Treatment Options
│   │   │   ├── physical-therapy/page.tsx
│   │   │   ├── chiropractic/page.tsx
│   │   │   ├── acupuncture/page.tsx
│   │   │   └── ...
│   │   │
│   │   ├── tools/                        # Interactive tools
│   │   │   ├── page.tsx                  # Tools index
│   │   │   ├── injury-identifier/page.tsx
│   │   │   ├── recovery-timeline/page.tsx
│   │   │   ├── treatment-comparison/page.tsx
│   │   │   ├── workers-comp-navigator/page.tsx
│   │   │   ├── provider-matcher/page.tsx
│   │   │   ├── insurance-checker/page.tsx
│   │   │   ├── pain-journal/page.tsx
│   │   │   └── exercise-library/page.tsx
│   │   │
│   │   ├── locations/                    # Local SEO pages
│   │   │   ├── page.tsx                  # All locations
│   │   │   ├── chicago/page.tsx
│   │   │   ├── arlington-heights/page.tsx
│   │   │   ├── schaumburg/page.tsx
│   │   │   ├── palatine/page.tsx
│   │   │   └── ...
│   │   │
│   │   ├── blog/                         # Blog
│   │   │   ├── page.tsx                  # Blog index
│   │   │   └── [slug]/page.tsx           # Dynamic blog posts
│   │   │
│   │   └── api/                          # API routes
│   │       ├── contact/route.ts
│   │       ├── newsletter/route.ts
│   │       ├── quiz-results/route.ts
│   │       └── search/route.ts
│   │
│   ├── components/
│   │   ├── ui/                           # Base UI (Restoration Protocol)
│   │   │   ├── button.tsx                # Primary + Secondary + Ghost
│   │   │   ├── card.tsx                  # Service cards with Vitality Pulse
│   │   │   ├── badge.tsx                 # Tags (orange tint)
│   │   │   ├── input.tsx                 # Form inputs (orange focus ring)
│   │   │   ├── accordion.tsx             # FAQ accordion
│   │   │   ├── callout.tsx               # Left-border callout boxes
│   │   │   ├── evidence-box.tsx          # Color-coded treatment evidence
│   │   │   ├── timeline.tsx              # Treatment timeline steps
│   │   │   ├── breadcrumb.tsx            # Uppercase breadcrumbs
│   │   │   ├── table-of-contents.tsx     # Collapsible TOC
│   │   │   └── theme-toggle.tsx          # Dark/Light mode switch
│   │   │
│   │   ├── layout/                       # Layout components
│   │   │   ├── header.tsx                # Sticky nav bar
│   │   │   ├── footer.tsx                # Site footer
│   │   │   ├── mobile-nav.tsx            # Mobile hamburger menu
│   │   │   ├── sidebar.tsx               # Sticky article sidebar
│   │   │   └── article-layout.tsx        # Article page wrapper (content + sidebar)
│   │   │
│   │   ├── sections/                     # Page sections (reusable)
│   │   │   ├── hero.tsx                  # Homepage hero
│   │   │   ├── hub-hero.tsx              # Hub page hero
│   │   │   ├── article-hero.tsx          # Article hero with author/date
│   │   │   ├── quick-stats.tsx           # 3-column stat grid
│   │   │   ├── service-grid.tsx          # Bento-style service cards
│   │   │   ├── testimonials.tsx          # Patient stories
│   │   │   ├── cta-section.tsx           # Bottom CTA ("Pain Persistence Protocol")
│   │   │   ├── newsletter-signup.tsx     # Email capture
│   │   │   ├── related-articles.tsx      # Internal linking cards
│   │   │   ├── faq-section.tsx           # FAQ with accordion + schema
│   │   │   ├── clinic-cta.tsx            # Book appointment CTA
│   │   │   ├── tool-promo.tsx            # Tool promotion cards
│   │   │   └── location-cards.tsx        # Location page cards
│   │   │
│   │   ├── tools/                        # Interactive tool components
│   │   │   ├── injury-quiz/
│   │   │   │   ├── quiz-container.tsx
│   │   │   │   ├── body-selector.tsx     # Clickable body map
│   │   │   │   ├── question-step.tsx
│   │   │   │   └── results.tsx
│   │   │   ├── recovery-calculator/
│   │   │   │   ├── calculator-form.tsx
│   │   │   │   ├── timeline-chart.tsx
│   │   │   │   └── milestone-cards.tsx
│   │   │   ├── treatment-comparison/
│   │   │   │   ├── comparison-table.tsx
│   │   │   │   └── filter-controls.tsx
│   │   │   ├── workers-comp-nav/
│   │   │   │   ├── wizard.tsx
│   │   │   │   └── checklist.tsx
│   │   │   └── exercise-library/
│   │   │       ├── search-filter.tsx
│   │   │       └── exercise-card.tsx
│   │   │
│   │   ├── content/                      # Content-specific components
│   │   │   ├── mdx-components.tsx        # Custom MDX renderers
│   │   │   ├── author-card.tsx           # Author bio with credentials
│   │   │   ├── medical-reviewer.tsx      # Reviewer badge
│   │   │   ├── citation.tsx              # Source citation component
│   │   │   └── internal-link-card.tsx    # Styled internal link
│   │   │
│   │   └── seo/                          # SEO components
│   │       ├── json-ld.tsx               # Structured data (Article, FAQ, LocalBusiness)
│   │       ├── breadcrumb-schema.tsx
│   │       └── og-image.tsx              # Dynamic OG image generation
│   │
│   ├── content/                          # MDX content files
│   │   ├── articles/
│   │   │   ├── back-pain/
│   │   │   │   ├── herniated-disc-treatment.mdx
│   │   │   │   └── ...
│   │   │   ├── sports-injuries/
│   │   │   └── ...
│   │   ├── blog/
│   │   │   ├── first-72-hours-after-car-accident.mdx
│   │   │   └── ...
│   │   └── authors/
│   │       ├── dr-smith.json
│   │       └── ...
│   │
│   ├── lib/
│   │   ├── utils.ts                      # cn() helper, formatDate, etc.
│   │   ├── fonts.ts                      # Syne + Inter config
│   │   ├── constants.ts                  # Site metadata, nav links, clinic info
│   │   ├── content.ts                    # MDX content loading utilities
│   │   ├── schema.ts                     # Zod schemas for forms
│   │   └── seo.ts                        # SEO metadata helpers
│   │
│   ├── hooks/
│   │   ├── use-dark-mode.ts              # Dark/light mode toggle
│   │   ├── use-scroll-spy.ts             # TOC active section tracking
│   │   ├── use-media-query.ts            # Responsive breakpoints
│   │   └── use-intersection.ts           # Scroll-triggered animations
│   │
│   ├── styles/
│   │   └── restoration-protocol.css      # Custom CSS tokens + animations
│   │
│   └── types/
│       ├── index.ts                      # Shared types
│       ├── article.ts                    # Article frontmatter types
│       └── tools.ts                      # Tool data types
│
├── public/
│   ├── images/
│   │   ├── hero/
│   │   ├── conditions/
│   │   ├── tools/
│   │   ├── locations/
│   │   ├── authors/
│   │   └── icons/
│   ├── fonts/                            # Self-hosted Syne + Inter (optional)
│   ├── downloads/                        # PDF lead magnets
│   │   ├── recovery-checklist.pdf
│   │   ├── workers-comp-guide-illinois.pdf
│   │   └── post-accident-checklist.pdf
│   ├── favicon.ico
│   ├── robots.txt
│   └── sitemap.xml                       # Auto-generated
│
├── tailwind.config.ts                    # Restoration Protocol theme
├── next.config.ts                        # MDX, images, redirects
├── tsconfig.json
├── package.json
└── .env.local                            # API keys (ConvertKit, GA4, etc.)
```

---

## Phase 1: Foundation (Weeks 1–3)

### 1.1 Project Setup

```bash
npx create-next-app@latest therapy-for-injury --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
cd therapy-for-injury

# Core dependencies
npm install clsx tailwind-merge lucide-react framer-motion

# Content
npm install @next/mdx @mdx-js/loader @mdx-js/react gray-matter reading-time

# Forms
npm install react-hook-form @hookform/resolvers zod

# SEO
npm install next-sitemap

# Fonts
npm install @fontsource-variable/syne @fontsource-variable/inter
```

### 1.2 Tailwind Config — Restoration Protocol Theme

```typescript
// tailwind.config.ts
import type { Config } from "tailwindcss";

const config: Config = {
  darkMode: "class",
  content: ["./src/**/*.{js,ts,jsx,tsx,mdx}"],
  theme: {
    extend: {
      colors: {
        asphalt: "#0f1115",
        concrete: "#e0e0e0",
        carbon: "#16191e",
        "safety-orange": "#ff4d00",
        "evidence-strong": "#6EC8A0",
        "evidence-moderate": "#F5A623",
        "evidence-limited": "#606060",
      },
      fontFamily: {
        syne: ["var(--font-syne)", "system-ui", "sans-serif"],
        inter: ["var(--font-inter)", "system-ui", "sans-serif"],
      },
      borderRadius: {
        sm: "2px",
      },
      transitionTimingFunction: {
        vitality: "cubic-bezier(0.175, 0.885, 0.32, 1.275)",
      },
      animation: {
        "vitality-pulse": "vitality-pulse 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275)",
      },
    },
  },
  plugins: [require("@tailwindcss/typography")],
};
export default config;
```

### 1.3 Global CSS — Restoration Protocol Tokens

```css
/* src/app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --color-asphalt: #0f1115;
    --color-concrete: #e0e0e0;
    --color-carbon: #16191e;
    --color-safety-orange: #ff4d00;
    --color-text-primary: #e0e0e0;
    --color-text-secondary: #b0b0b0;
    --color-text-muted: #606060;
    --color-border-subtle: rgba(255, 255, 255, 0.1);
    --color-border-active: #ff4d00;
  }

  .light {
    --color-asphalt: #ffffff;
    --color-concrete: #0f1115;
    --color-carbon: #f5f5f5;
    --color-text-primary: #0f1115;
    --color-text-secondary: #555555;
    --color-text-muted: #999999;
    --color-border-subtle: rgba(0, 0, 0, 0.1);
  }
}

/* Vitality Pulse hover for cards */
@layer utilities {
  .vitality-hover {
    @apply hover:scale-[1.02] hover:-translate-y-1 transition-all duration-300
      ease-[cubic-bezier(0.175,0.885,0.32,1.275)] hover:border-[#ff4d00];
  }

  .link-underline-grow {
    @apply relative;
  }
  .link-underline-grow::after {
    content: "";
    @apply absolute bottom-0 left-0 w-0 h-0.5 bg-[#ff4d00] transition-all duration-300;
  }
  .link-underline-grow:hover::after {
    @apply w-full;
  }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

### 1.4 Font Configuration

```typescript
// src/lib/fonts.ts
import { Syne, Inter } from "next/font/google";

export const syne = Syne({
  subsets: ["latin"],
  variable: "--font-syne",
  weight: ["700", "800"],
  display: "swap",
});

export const inter = Inter({
  subsets: ["latin"],
  variable: "--font-inter",
  weight: ["300", "400", "600"],
  display: "swap",
});
```

### 1.5 Root Layout

```typescript
// src/app/layout.tsx
import { syne, inter } from "@/lib/fonts";
import "./globals.css";

export const metadata = {
  title: {
    default: "Therapy for Injury | Chicago Physical Therapy & Pain Management",
    template: "%s | Therapy for Injury",
  },
  description: "Straight answers about injury recovery. Evidence-based guides for physical therapy, pain management, and rehabilitation in Chicago and Arlington Heights.",
  metadataBase: new URL("https://therapyforinjury.com"),
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={`dark ${syne.variable} ${inter.variable}`}>
      <body className="font-inter antialiased bg-asphalt text-concrete">
        {children}
      </body>
    </html>
  );
}
```

### 1.6 Build Core UI Components

Build all components from Section 5 of the Restoration Protocol guide:

| Component | Key Specs |
|-----------|-----------|
| `button.tsx` | Primary (orange bg), Secondary (orange border), Ghost. Syne font, uppercase, tracking-widest, ArrowUpRight icon animation |
| `card.tsx` | Carbon bg, white/10 border, rounded-sm, Vitality Pulse hover |
| `badge.tsx` | orange/10 bg, orange text, orange/30 border, Inter xs semibold |
| `input.tsx` | Asphalt bg, white/10 border, orange focus ring, uppercase placeholder |
| `accordion.tsx` | Chevron rotation, smooth expand, dark bg question / lighter answer |
| `callout.tsx` | Left 2px orange border, carbon bg, emoji + bold label |
| `evidence-box.tsx` | Green/amber/gray coded, treatment name + description |
| `breadcrumb.tsx` | Inter uppercase tracking-wide, orange hover, slash separators |
| `table-of-contents.tsx` | Collapsible, Syne heading, Inter links, orange chevron |
| `theme-toggle.tsx` | Sun/Moon icons, fixed top-right, orange color |

### 1.7 Build Layout Components

| Component | Key Specs |
|-----------|-----------|
| `header.tsx` | Sticky top-0 z-40, carbon bg, logo + nav + theme toggle + CTA button |
| `footer.tsx` | Asphalt bg, 4-column grid, newsletter signup, clinic info, social links |
| `mobile-nav.tsx` | Full-screen overlay, slide-in, orange accents |
| `sidebar.tsx` | Sticky on desktop (1024px+), flows below content on mobile |
| `article-layout.tsx` | 2/3 + 1/3 grid, breadcrumbs, hero, content area + sidebar |

---

## Phase 2: Content Pages (Weeks 4–7)

### 2.1 Homepage

Sections to build (in order):
1. **Hero** — Syne 64px headline "INJURED? GET ANSWERS THAT ACTUALLY HELP.", subtle grid bg pattern, dual CTAs (primary: "FIND YOUR INJURY", secondary: "BOOK CONSULTATION")
2. **Quick Stats** — 3-column: "12+ Conditions Covered", "8 Interactive Tools", "2 Chicago Locations" (large orange numbers)
3. **Content Pillars Grid** — Bento-style cards linking to 8 hub pages, varying card sizes
4. **Featured Tools** — Highlight 3 tools (Injury Quiz, Recovery Calculator, Workers' Comp Nav)
5. **Trust Section** — Evidence-based approach explanation, credentials
6. **Testimonials** — Patient recovery stories (carousel or grid)
7. **Location CTA** — Chicago + Arlington Heights clinic cards with maps
8. **Newsletter** — Email signup with lead magnet offer
9. **Bottom CTA** — "PAIN PERSISTENCE PROTOCOL" full-width section

### 2.2 Hub Pages (8 total)

Each hub page follows the same template:
- Hub hero with Syne headline + description
- Subtopic navigation cards (bento grid)
- Featured articles list
- Related tools promo
- FAQ section (with schema)
- Clinic CTA

Hub pages to build:
1. `/conditions/back-pain/` — Back & Spine Conditions
2. `/conditions/neck-shoulder/` — Neck & Shoulder
3. `/conditions/chronic-pain/` — Chronic Pain Management
4. `/sports-injuries/` — Sports & Athletic Injuries
5. `/workers-comp/` — Work Injuries & Workers' Comp (Illinois)
6. `/auto-accidents/` — Auto Accident Injuries
7. `/treatments/` — Treatment Options (PT, Chiro, Acupuncture, etc.)
8. `/treatments/physical-therapy/` — Physical Therapy Guide

### 2.3 Article Pages

Article template components:
- **Article Hero** — Breadcrumbs, category badge, Syne H1, author + medical reviewer, updated date, reading time
- **Quick Stats Bar** — 3 key numbers (orange accent)
- **Table of Contents** — Collapsible, scroll-spy active state
- **Article Body** — MDX rendered with custom components (callouts, evidence boxes, timelines)
- **Treatment Options** — Color-coded evidence cards with Vitality Pulse hover
- **FAQ Accordion** — Schema-ready
- **Sticky Sidebar** — Newsletter, injury quiz CTA, clinic booking, related articles
- **Bottom CTA** — "Pain Persistence Protocol" re-engagement
- **Author Footer** — Bio, credentials, review dates

### 2.4 MDX Component System

Custom MDX components to override default rendering:

```typescript
// src/components/content/mdx-components.tsx
const components = {
  h2: RestorationH2,        // Syne bold, orange left accent
  h3: RestorationH3,        // Syne bold, smaller
  a: InternalLink,          // Orange hover, underline-grow animation
  blockquote: Callout,      // Left orange border callout
  table: ComparisonTable,   // Styled comparison table
  // Custom components available in MDX:
  EvidenceBox,              // Color-coded treatment evidence
  Timeline,                 // Step-by-step timeline
  QuickStats,               // 3-column stat bar
  ClinicCTA,                // Inline clinic booking
  ToolPromo,                // Tool promotion card
  Citation,                 // Source citation
};
```

### 2.5 Location Pages

For each location (Chicago, Arlington Heights, Schaumburg, Palatine, etc.):
- LocalBusiness schema markup
- Clinic address, phone, hours
- Google Maps embed
- Services offered at this location
- Local testimonials
- Directions / parking info
- Insurance accepted
- NAP consistency

---

## Phase 3: Interactive Tools (Weeks 8–12)

### Priority Tools (Build First)

#### 3.1 Injury Identifier Quiz
- Multi-step wizard UI
- Clickable SVG body map (front + back views)
- Symptom selection → condition suggestions
- Results page with recommended next steps
- Email capture for detailed results
- Share results URL

#### 3.2 Recovery Timeline Calculator
- Injury type + severity input
- Personalized milestone timeline (Recharts or custom SVG)
- Phase-by-phase breakdown
- PDF download of timeline
- CTA to book evaluation

#### 3.3 Workers' Comp Navigator (Illinois)
- Step-by-step wizard
- Filing deadline calculator
- Required documentation checklist (downloadable PDF)
- Provider selection guidance
- Common denial reasons + appeal process
- Employer communication templates

#### 3.4 Treatment Comparison Tool
- Side-by-side comparison cards
- Evidence strength ratings (green/amber/gray)
- Cost estimates, recovery time, success rates
- Filterable by condition
- Shareable URL

### Secondary Tools (Build Later)

#### 3.5 Provider Matcher
- Quiz-based: injury type → recommended provider type
- PT vs. Chiropractor vs. Orthopedist decision tree

#### 3.6 Insurance Coverage Checker
- Insurance type selection → coverage estimates
- Common PT/chiro coverage details
- Out-of-pocket cost calculator

#### 3.7 Pain Tracking Journal
- Daily pain level logging (1-10 scale)
- Activity and trigger tracking
- Trend visualization over time
- Export to PDF for doctor visits
- LocalStorage persistence

#### 3.8 Exercise Library
- Searchable database of rehab exercises
- Filter by body part, condition, difficulty
- Video/illustration for each exercise
- Printable routine builder

---

## Phase 4: SEO & Performance (Weeks 13–14)

### 4.1 Structured Data (JSON-LD)

Implement for every relevant page:

| Schema Type | Pages |
|-------------|-------|
| `Article` | All article pages (headline, author, datePublished, dateModified, publisher) |
| `FAQPage` | Any page with FAQ section |
| `LocalBusiness` | Location pages (address, phone, hours, geo) |
| `BreadcrumbList` | All pages |
| `MedicalWebPage` | Condition/treatment articles |
| `HowTo` | Exercise guides, step-by-step content |
| `Organization` | Site-wide (about page, footer) |

### 4.2 Dynamic Sitemap

```typescript
// next-sitemap.config.js
module.exports = {
  siteUrl: "https://therapyforinjury.com",
  generateRobotsTxt: true,
  changefreq: "weekly",
  priority: 0.7,
  transform: async (config, path) => {
    // Hub pages get highest priority
    if (path === "/" || path.match(/^\/(conditions|sports-injuries|workers-comp|treatments|auto-accidents)$/)) {
      return { loc: path, priority: 1.0, changefreq: "weekly" };
    }
    // Tool pages
    if (path.startsWith("/tools/")) {
      return { loc: path, priority: 0.9, changefreq: "monthly" };
    }
    // Location pages
    if (path.startsWith("/locations/")) {
      return { loc: path, priority: 0.8, changefreq: "monthly" };
    }
    return { loc: path, priority: 0.7, changefreq: "weekly" };
  },
};
```

### 4.3 Dynamic OG Images

Generate Open Graph images on-the-fly using Next.js ImageResponse API:
- Restoration Protocol dark bg with orange accent
- Syne headline text
- Category badge
- Site logo
- Consistent branded look across all shares

### 4.4 Performance Targets

| Metric | Target |
|--------|--------|
| Lighthouse Performance | 95+ |
| LCP | < 2.5s |
| FID / INP | < 100ms |
| CLS | < 0.1 |
| Total JS bundle | < 100kb first load |
| Time to Interactive | < 3s |

**Optimization strategies:**
- Server Components by default (only `"use client"` for interactive parts)
- next/image for all images (AVIF + WebP, lazy loading)
- Lucide icons (tree-shakeable, inline SVG)
- Pagefind for search (zero-JS static index)
- Font subsetting via next/font
- CSS-only animations where possible (reserve Framer for page transitions)

---

## Phase 5: Lead Generation & Email (Weeks 15–16)

### 5.1 Lead Magnets (PDF Downloads)

| Lead Magnet | Persona | Capture Point |
|-------------|---------|---------------|
| Post-Accident Documentation Checklist | Jennifer (car accident) | Auto accident articles |
| Illinois Workers' Comp Rights Guide | Manuel (warehouse worker) | Workers' comp hub + articles |
| Recovery Exercise Guide (Back Pain) | David (chronic pain) | Back pain articles |
| Youth Sports Injury Parent Guide | Maria (concerned parent) | Sports injury articles |
| What to Expect at Your First PT Visit | Sarah (weekend warrior) | PT guide articles |

### 5.2 ConvertKit Integration

- Newsletter signup forms (sidebar, footer, inline)
- Lead magnet delivery automation
- Quiz result email sequences
- Welcome email sequence (5-part educational drip)
- Tag subscribers by interest (back pain, sports, workers comp, etc.)

### 5.3 Conversion Points

| Location | CTA Type | Goal |
|----------|----------|------|
| Sidebar (sticky) | Newsletter + Quiz + Booking | Email capture + tool engagement + appointment |
| Article inline | Lead magnet download | Email capture |
| Article bottom | "Pain Persistence Protocol" section | Booking or quiz |
| Tool results | Email for detailed report | Email capture |
| Location pages | Book appointment + Call now | Direct conversion |
| Exit intent popup | Lead magnet offer | Email capture |

---

## Phase 6: Blog & Social (Weeks 17–20)

### 6.1 Blog System

- MDX-based blog posts with frontmatter (title, date, author, category, excerpt, featuredImage)
- Blog index with category filter
- Pagination
- Related posts
- Author pages
- RSS feed (`/blog/feed.xml`)

### 6.2 Social Sharing

- OG tags on every page
- Twitter Card tags
- Share buttons (non-JS fallback)
- Social-optimized excerpts in metadata

---

## Phase 7: Testing & Launch (Weeks 21–24)

### 7.1 Accessibility Audit

- [ ] axe DevTools scan — zero critical/serious issues
- [ ] Keyboard navigation — all interactive elements reachable
- [ ] Screen reader testing (NVDA + VoiceOver)
- [ ] Color contrast — all text meets 4.5:1 (Restoration Protocol already passes)
- [ ] Focus indicators — visible orange ring on all focusable elements
- [ ] Alt text — all images
- [ ] Form labels — all inputs
- [ ] prefers-reduced-motion respected
- [ ] prefers-color-scheme respected (if auto dark/light)

### 7.2 Cross-Browser Testing

- Chrome, Firefox, Safari, Edge (latest)
- iOS Safari, Android Chrome
- Test dark mode + light mode in each

### 7.3 Performance Audit

- Lighthouse (Performance, Accessibility, Best Practices, SEO) — all 90+
- Core Web Vitals (real user monitoring via Search Console)
- Bundle analysis (next/bundle-analyzer)

### 7.4 SEO Pre-Launch

- [ ] All pages have unique title + description
- [ ] Canonical URLs set
- [ ] Sitemap submitted to Google Search Console
- [ ] robots.txt correct
- [ ] Schema markup validated (Google Rich Results Test)
- [ ] Internal linking audit (5-8 links per article)
- [ ] 404 page exists and is helpful
- [ ] Redirect map for any changed URLs

---

## Skills Needed to Build This Website

### Technical Skills

| Skill | What For | Proficiency Needed |
|-------|----------|-------------------|
| **Next.js 15 (App Router)** | Entire framework — routing, server components, API routes, metadata, image optimization | Advanced |
| **TypeScript** | Type-safe components, content types, form schemas | Intermediate-Advanced |
| **Tailwind CSS 4** | All styling, responsive design, custom theme config, dark mode | Advanced |
| **React 18+** | Interactive components, hooks, state management, client components | Advanced |
| **MDX** | Article content system, custom component rendering | Intermediate |
| **Framer Motion** | Page transitions, scroll animations, micro-interactions | Intermediate |
| **HTML/CSS** | Semantic markup, accessibility, custom animations | Advanced |
| **SVG** | Body map for injury quiz, custom icons, illustrations | Intermediate |
| **Zod** | Form validation schemas | Basic-Intermediate |

### Design & UX Skills

| Skill | What For |
|-------|----------|
| **Design System Implementation** | Translating Restoration Protocol specs into reusable Tailwind components |
| **Responsive Design** | Mobile-first layouts, breakpoint management |
| **Dark Mode Design** | Primary dark theme + light variant |
| **Accessibility (WCAG 2.1 AA)** | Contrast, keyboard nav, ARIA, focus management |
| **Interaction Design** | Vitality Pulse hover states, micro-animations, form UX |
| **Typography** | Syne + Inter pairing, scale management, readability |

### Content & SEO Skills

| Skill | What For |
|-------|----------|
| **On-Page SEO** | Title tags, meta descriptions, heading hierarchy, keyword placement |
| **Schema Markup (JSON-LD)** | Article, FAQ, LocalBusiness, BreadcrumbList, MedicalWebPage |
| **Local SEO** | Location pages, NAP consistency, Google Business Profile |
| **Content Strategy** | Hub-spoke architecture, internal linking, content calendars |
| **Medical/Health Content Writing** | Evidence-based writing, citation formatting, lay-friendly explanations |
| **Copywriting** | CTAs, headlines, conversion copy (honest, not salesy) |

### Infrastructure & DevOps Skills

| Skill | What For |
|-------|----------|
| **Git/GitHub** | Version control, branching, PRs |
| **Netlify (or Vercel)** | Deployment, environment variables, build config |
| **ConvertKit API** | Newsletter integration, lead magnet delivery |
| **Google Analytics 4** | Event tracking, conversion tracking |
| **Google Search Console** | Sitemap submission, performance monitoring |
| **CI/CD** | Automated builds, preview deployments |

### Claude Code Skills (from this project)

These are the Claude AI skills relevant during development:

| Skill | Location | Use Case |
|-------|----------|----------|
| **nextjs-tailwind-builder** | `/mnt/skills/user/nextjs-tailwind-builder/` | Core build patterns — components, layouts, animations, design tokens |
| **frontend-design** | `/mnt/skills/public/frontend-design/` | High-quality UI design principles and patterns |
| **award-winning-design** | `/mnt/skills/user/award-winning-design/` | Hero sections, landing pages, visual impact |
| **seo-optimized-content** | `/mnt/skills/user/seo-optimized-content/` | On-page SEO, meta tags, heading structure, local SEO |
| **seo-blog-writer-local** | `/mnt/skills/user/seo-blog-writer-local/` | Blog posts targeting local keywords, internal linking |
| **service-page-generator** | `/mnt/skills/user/service-page-generator/` | Location and service pages with conversion CTAs |
| **human-writing-style** | `/mnt/skills/user/human-writing-style/` | Natural, non-AI-sounding content writing |
| **doc-coauthoring** | `/mnt/skills/examples/doc-coauthoring/` | Documentation, technical specs, decision docs |
| **canvas-design** | `/mnt/skills/examples/canvas-design/` | Infographics, visual assets, posters |
| **pdf** | `/mnt/skills/public/pdf/` | Lead magnet PDF generation |

---

## Build Order Checklist

### Sprint 1: Foundation (Week 1-2)
- [ ] Project init (Next.js + TypeScript + Tailwind)
- [ ] Tailwind config with Restoration Protocol theme
- [ ] Global CSS with tokens + utility classes
- [ ] Font setup (Syne + Inter via next/font)
- [ ] Root layout with dark mode default
- [ ] All base UI components (`/components/ui/`)
- [ ] Header + Footer + Mobile Nav
- [ ] Article layout wrapper (content + sidebar grid)
- [ ] Theme toggle (dark/light)

### Sprint 2: Homepage + Hub Templates (Week 3-4)
- [ ] Homepage (all 9 sections)
- [ ] Hub page template
- [ ] First 2 hub pages (Back Pain + Sports Injuries)
- [ ] Location page template
- [ ] Chicago + Arlington Heights location pages

### Sprint 3: Article System (Week 5-7)
- [ ] MDX setup and configuration
- [ ] Custom MDX components (callouts, evidence boxes, timelines)
- [ ] Article page template (hero, TOC, sidebar, FAQ, CTA)
- [ ] Author card + Medical reviewer badge
- [ ] JSON-LD schema components
- [ ] First 5 articles written and published
- [ ] Internal linking implemented

### Sprint 4: Interactive Tools (Week 8-12)
- [ ] Injury Identifier Quiz (body map + wizard)
- [ ] Recovery Timeline Calculator
- [ ] Workers' Comp Navigator (Illinois)
- [ ] Treatment Comparison Tool
- [ ] Tools index page

### Sprint 5: Remaining Content (Week 13-16)
- [ ] Remaining 6 hub pages
- [ ] 15+ more articles across all pillars
- [ ] Blog system (index, posts, categories, RSS)
- [ ] Lead magnets (5 PDFs)
- [ ] ConvertKit integration
- [ ] Newsletter forms throughout site

### Sprint 6: Polish + Launch (Week 17-20)
- [ ] Remaining location pages
- [ ] OG image generation
- [ ] Sitemap + robots.txt
- [ ] Full accessibility audit + fixes
- [ ] Performance optimization
- [ ] Cross-browser testing
- [ ] SEO audit (schema validation, heading hierarchy, internal links)
- [ ] GA4 + Search Console setup
- [ ] Launch

### Post-Launch (Ongoing)
- [ ] Secondary tools (Provider Matcher, Insurance Checker, Pain Journal, Exercise Library)
- [ ] Content expansion (target 50+ articles in year 1)
- [ ] Spanish-language workers' comp content
- [ ] Blog cadence (2-4 posts/month)
- [ ] Social media integration
- [ ] A/B testing CTAs
- [ ] Monitor Core Web Vitals + Search Console

---

## Key Reminders for Claude Code

1. **Dark mode first** — Asphalt (#0f1115) is the default background
2. **Syne for headlines, Inter for body** — Never swap these
3. **Safety Orange (#ff4d00) is the ONLY accent** — No teal, no coral, no gradients
4. **Borders, not shadows** — 1px solid rgba(255,255,255,0.1) in dark mode
5. **rounded-sm everywhere** — Sharp-ish corners, not rounded-lg
6. **Vitality Pulse on all interactive cards** — scale(1.02) + translateY(-4px) + orange border
7. **Uppercase tracking-widest for labels** — Inter semibold, 12px
8. **The user is an "Industrial Athlete"** — Not a passive patient
9. **Patient-first content** — Evidence-based, honest, no fear-mongering
10. **Always add JSON-LD schema** — Article, FAQ, LocalBusiness on every relevant page
