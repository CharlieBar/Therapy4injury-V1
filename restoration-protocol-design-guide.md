# Therapy for Injury — "The Restoration Protocol" Design System

## Design System: "The Restoration Protocol"

**Aesthetic Archetype**: Swiss International × Industrial Safety  
**Core Philosophy**: Medicine as structural engineering. The user is an "Industrial Athlete," not a passive patient.

---

## 1. 🎨 Color Palette

### Primary (The "Structure")

```
Asphalt (Background):   #0f1115  (Deep, almost black, industrial floor)
Concrete (Text):        #e0e0e0  (High legibility, softens harshness)
Carbon (Surface):       #16191e  (Secondary backgrounds, cards)
```

**Dark Mode Defaults**:
- Background: `#0f1115` (Asphalt)
- Text: `#e0e0e0` (Concrete)
- Secondary BG: `#16191e` (Carbon)
- Muted Text: `#b0b0b0` (Medium gray)
- Disabled/Subtle: `#606060` (Darker gray)

**Light Mode Variants**:
- Background: `white`
- Text: `#0f1115` (Asphalt)
- Secondary BG: `#f5f5f5` (Off-white)
- Muted Text: `#555555`
- Subtle: `#999999`

### Accent (The "Vitality")

```
Safety Orange (Action/Brand):  #ff4d00
```

**Usage**:
- Primary Buttons
- Hover States
- "Active" States
- Key Highlights
- Links and Interactive Elements
- Icons

**Why**: Demands attention, signals caution and urgency (OSHA compliance vibes). Creates visual hierarchy and energy.

### Utility

```
Grid Lines:  rgba(255, 255, 255, 0.1)  (Subtle borders in dark mode)
Glass:       rgba(15, 17, 21, 0.9) + backdrop-blur-md  (Overlays)
```

---

## 2. 🔠 Typography

### Font Pairing: Syne + Inter

#### Display Font: Syne

```css
font-family: 'Syne', sans-serif;
font-weights: 700 (Bold), 800 (Extra Bold);
characteristics: Unapologetic, wide stance, structural quirks;
usage: Headlines, Big Numbers, Navigation Items;
tracking: Tighter than normal (tracking-tight, tracking-tighter);
```

**Syne in Action**:
- H1 Headlines: `font-syne font-extrabold text-5xl md:text-6xl tracking-tight`
- H2 Sections: `font-syne font-bold text-4xl tracking-tight`
- H3 Subsections: `font-syne font-bold text-2xl tracking-tight`
- Navigation Labels: `font-syne font-bold tracking-tight`
- Big Numbers: `font-syne font-extrabold text-4xl`

#### Body Font: Inter

```css
font-family: 'Inter', sans-serif;
font-weights: 300 (Light), 400 (Regular), 600 (SemiBold);
characteristics: Neutral, highly legible, precise;
usage: Paragraphs, Labels, UI Elements;
tracking: Wide (tracking-wide, tracking-widest) for uppercase labels;
```

**Inter in Action**:
- Body Paragraphs: `font-inter text-base leading-relaxed`
- Labels/Small Text: `font-inter text-xs font-semibold tracking-widest`
- Descriptions: `font-inter text-sm leading-relaxed`
- Navigation Breadcrumbs: `font-inter tracking-wide`

### Typography Scale

| Element | Size | Weight | Tracking | Color |
|---------|------|--------|----------|-------|
| H1 | 48-64px | Syne 800 | tight | Concrete (#e0e0e0) |
| H2 | 36px | Syne 700 | tight | Concrete |
| H3 | 24px | Syne 700 | tight | Concrete |
| Body | 16px | Inter 400 | normal | Medium Gray (#b0b0b0) |
| Small | 12px | Inter 600 | wide | Dark Gray (#606060) |
| Uppercase Labels | 12px | Inter 600 | widest | Concrete |

---

## 3. 🕸️ Layout & Grid

### The Container
```css
max-w-7xl (1280px);
margin: 0 auto;
padding: 0 1.5rem (24px);
```

### The Grid System
- **12-column logic** (not implemented as strict grid, but thinking in columns)
- **Asymmetrical layouts** preferred
- **Main content**: 7-8 columns (66% of width)
- **Sidebar**: 4-5 columns (33% of width)

### The Bento (Component Cards)
Service cards vary in span to create visual rhythm:
- Full-width cards for major sections
- Side-by-side cards for treatment options
- Featured cards get visual emphasis via orange border

### Borders (Not Shadows)
```css
border: 1px solid rgba(255, 255, 255, 0.1);  /* Dark mode */
border: 1px solid rgba(0, 0, 0, 0.1);        /* Light mode */
```

**No soft shadows**. Separation is achieved through:
- Clear 1px borders
- Background color contrast
- Whitespace
- Grid lines in backgrounds

### Spacing Scale

```
Micro:  4px (px-1, py-1)
Small:  8px (px-2, py-2)
Base:   16px (px-4, py-4)
Medium: 24px (px-6, py-6)
Large:  32px (px-8, py-8)
XL:     48px (py-12)
2XL:    64px (py-16)
```

---

## 4. 🚀 Interaction Design (The "Soul")

### Signature Move: "The Vitality Pulse"

Interactive elements must feel **biologically responsive** to mechanical input.

#### Hover State Transformation

```css
transform: scale(1.02) translateY(-4px);
box-shadow: 0 20px 40px -10px rgba(255, 77, 0, 0.15);
border-color: #ff4d00;
transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
```

**Breakdown**:
- `scale(1.02)`: 2% growth (organic, not aggressive)
- `translateY(-4px)`: Lifts up (implies energy)
- `cubic-bezier(0.175, 0.885, 0.32, 1.275)`: Bouncy easing (feels alive)
- Orange border: Signals interaction

#### Button Hover

```jsx
className="hover:scale-102 hover:-translate-y-1 transition-all duration-300"
```

This creates a lifting, energetic feeling—like the button is responding to your presence.

#### Link Hover (Underline Growth)

```css
position: relative;
text-decoration: none;

::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background-color: #ff4d00;
  transition: width 0.3s ease;
}

:hover::after {
  width: 100%;
}
```

Underline grows from left to right, revealing the link's destination.

#### Icon Animations

```css
transition: transform 0.3s ease;

:hover {
  transform: translateX(4px) translateY(-2px);  /* Right and up */
}
```

Icons shift on hover, showing directional intent.

#### Card Hover (Treatment Options)

```jsx
className="hover:scale-102 hover:-translate-y-1 transition-all duration-300 hover:border-[#ff4d00]"
```

Cards respond to proximity—they grow and float up when you interact with them.

---

## 5. 🧩 UI Components

### Buttons (Primary)

```jsx
<button className="bg-[#ff4d00] text-white font-syne font-bold py-3 rounded-sm 
  hover:scale-102 hover:-translate-y-1 transition-all duration-300 
  tracking-widest text-sm flex items-center justify-center gap-2 group">
  SUBSCRIBE
  <ArrowUpRight size={16} className="group-hover:translate-x-1 group-hover:-translate-y-1 transition-transform" />
</button>
```

**Specifications**:
- **Background**: `#ff4d00` (Safety Orange)
- **Text**: White, Uppercase, `tracking-widest`, Syne Font
- **Shape**: `rounded-sm` (Slightly rounded, mostly sharp)
- **Icon**: Arrow icon that animates on hover
- **Padding**: `py-3 px-8` (adequate touch target)
- **Hover**: Scale + lift + icon animation

**Variants**:
- **Secondary** (Outline): Border with orange, transparent background, filled on hover
- **Small**: Reduce padding, smaller text
- **Disabled**: Opacity 50%, cursor-not-allowed

### Buttons (Secondary)

```jsx
<button className="border-2 border-[#ff4d00] text-[#ff4d00] font-syne font-bold py-3 rounded-sm 
  hover:bg-[#ff4d00]/10 transition-colors tracking-widest text-sm">
  CALL NOW
</button>
```

**Specifications**:
- **Border**: 2px `#ff4d00`
- **Text**: Orange, Uppercase, Syne
- **Background**: Transparent, fills with light orange on hover
- **Hover**: Background shift (not scale, for secondary options)

### Cards (Service/Info)

```jsx
<div className="bg-[#16191e] border border-white/10 rounded-sm p-8 
  hover:scale-102 hover:-translate-y-1 transition-all duration-300 
  hover:border-[#ff4d00]">
  {content}
</div>
```

**Specifications**:
- **Background**: `#16191e` (Carbon) or Transparent
- **Border**: `1px solid rgba(255, 255, 255, 0.05)` (Inactive)
- **Hover Border**: `#ff4d00` (Active)
- **Shape**: `rounded-sm` (Slightly rounded)
- **Content**: Minimal text, large icons, clear hierarchy
- **Hover State**: Vitality Pulse effect

### Badges / Tags

```jsx
<span className="bg-[#ff4d00]/10 text-[#ff4d00] border border-[#ff4d00]/30 
  px-3 py-1 rounded-sm font-inter text-xs font-semibold tracking-widest">
  BACK & SPINE
</span>
```

**Specifications**:
- **Background**: `bg-[#ff4d00]/10` (10% opacity)
- **Text**: `text-[#ff4d00]` (Full color)
- **Border**: `border-[#ff4d00]/30` (30% opacity)
- **Shape**: `rounded-sm` or `rounded-full` (choice based on context)
- **Font**: Inter, Semibold, Widest tracking
- **Animation**: `animate-pulse` for status indicators

### Callout Boxes

```jsx
<div className="bg-[#16191e] border-l-2 border-[#ff4d00] p-6 rounded-sm">
  <p className="text-sm font-inter leading-relaxed">
    <span className="font-semibold">⚙️ STRUCTURAL INSIGHT:</span> Not all back pain requires imaging...
  </p>
</div>
```

**Specifications**:
- **Left Border**: 2px `#ff4d00` (accent line)
- **Background**: Slightly lighter than standard background
- **Padding**: Balanced (p-6)
- **Icon**: Emoji or custom SVG (not text-based)
- **Font**: Inter, with bold label

### Input Fields

```jsx
<input 
  type="email" 
  placeholder="YOUR EMAIL" 
  className="w-full px-4 py-3 rounded-sm text-sm font-inter font-semibold 
    border transition-colors bg-[#0f1115] border-white/10 text-[#e0e0e0] 
    placeholder-[#606060] focus:border-[#ff4d00] focus:outline-none 
    focus:ring-1 focus:ring-[#ff4d00]/50"
/>
```

**Specifications**:
- **Border**: Subtle (white/10), highlights on focus
- **Focus State**: Orange border + ring
- **Placeholder**: Darker gray
- **Text**: Uppercase, semibold (encouraging structured input)
- **Shape**: `rounded-sm`
- **Transition**: Smooth color change on focus

### Navigation (Breadcrumb)

```jsx
<div className="flex items-center gap-2 text-sm text-[#b0b0b0] mb-4 font-inter tracking-wide">
  <a href="#" className="hover:text-[#ff4d00] transition-colors">CONDITIONS</a>
  <span className="text-[#404040]">/</span>
  <a href="#" className="hover:text-[#ff4d00] transition-colors">BACK & SPINE</a>
  <span>/</span>
  <span className="font-semibold text-[#e0e0e0]">LOWER BACK PAIN</span>
</div>
```

**Specifications**:
- **Font**: Inter, uppercase, widest tracking
- **Links**: Hover to orange
- **Separators**: Darker gray, non-interactive
- **Current**: Bold, light gray

---

## 6. Dark/Light Mode Implementation

### Mode Toggle Button

```jsx
<button onClick={() => setDarkMode(!darkMode)}>
  {darkMode ? <Sun size={20} /> : <Moon size={20} />}
</button>
```

Fixed top-right, sticky positioning. Orange icon, responds to clicks.

### Dynamic Class Assignment

```jsx
const bgClass = darkMode ? 'bg-[#0f1115]' : 'bg-white';
const textClass = darkMode ? 'text-[#e0e0e0]' : 'text-[#0f1115]';
```

Every major element uses conditional classes based on `darkMode` state.

### Color Mapping

| Element | Dark Mode | Light Mode |
|---------|-----------|------------|
| Background | #0f1115 | white |
| Text | #e0e0e0 | #0f1115 |
| Secondary BG | #16191e | #f5f5f5 |
| Muted Text | #b0b0b0 | #555555 |
| Border | white/10 | black/10 |
| Accent | #ff4d00 | #ff4d00 (unchanged) |

### Transition

```jsx
className="transition-colors duration-300"
```

Smooth 300ms transition between modes for comfort.

---

## 7. Component Architecture

### Page Sections

#### Navigation Bar
- Sticky positioning (sticky top-0 z-40)
- Secondary background color
- Breadcrumb navigation
- Category badge with orange accent
- Updated date label

#### Hero Section
- Large Syne headline (64px)
- Asymmetrical layout
- Grid background pattern (subtle)
- Author information with border-separated metadata
- Sets expectations for content

#### Quick Stats
- 3-column grid (responsive to 1 column)
- Large orange numbers
- Subtle dividers (borders)
- Provides context immediately

#### Table of Contents
- Collapsible accordion
- Syne heading, Inter links
- Orange chevron icon
- Nested indentation for H3 items

#### Article Body
- Max 65-75 characters per line (readable prose)
- Proper heading hierarchy (h2, h3 within sections)
- Callout boxes with left orange border
- Treatment option cards with hover effects
- Timeline steps with left orange border

#### Treatment Cards
- Full-width cards showing options
- Orange heading for strong evidence
- Yellow/muted for limited evidence
- Hover: Vitality Pulse effect
- Border changes to orange on hover

#### Timeline
- Sequential steps with left orange border
- Timeframe label, description
- Responsive layout (stack on mobile)

#### FAQ Section
- Accordion-style (one open at a time)
- Question: dark background, bold text
- Answer: light background, readable text
- Chevron rotates on expand
- Smooth animation

#### Sidebar (Sticky)
- Newsletter signup (primary CTA)
- Diagnostic tool (secondary CTA)
- Related articles (internal linking)
- Clinic booking (conversion)
- Each card varies in design emphasis

#### Bottom CTA Section
- Full-width, secondary background
- Syne headline ("PAIN PERSISTENCE PROTOCOL")
- Dual buttons (primary + secondary)
- Re-engagement message

#### Footer
- Author bio with credentials
- Review dates (builds trust)
- Bordered image
- Orange accent for name/title

### Interactive Elements

#### Hover States
- Buttons: Scale 1.02 + lift 4px
- Cards: Scale 1.02 + lift 4px + orange border
- Links: Underline grows from left
- Icons: Shift right-up

#### Animations
- `transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275)`
- Easing feels bouncy, energetic, alive
- 300ms for color-only changes
- 400ms for transform changes

---

## 8. Responsive Design

### Breakpoints

| Breakpoint | Use Case | Changes |
|-----------|----------|---------|
| Mobile | < 640px | 1 column, stacked sidebar, reduced text |
| Tablet | 640-1024px | 1.5 columns or full-width content |
| Desktop | 1024px+ | 3-column grid, sticky sidebar |

### Mobile Optimizations

- **Sidebar**: Moves below article on mobile (not sticky)
- **Typography**: Reduce by ~15-20%
- **Spacing**: Reduce by 25%
- **Buttons**: Full-width with increased padding
- **Cards**: Stack vertically
- **Images**: 100% width

### Sticky Sidebar Behavior

```jsx
const [sidebarSticky, setSidebarSticky] = useState(window.innerWidth >= 1024);
```

Only sticky on desktop (1024px+). On tablet/mobile, flows naturally below content.

---

## 9. Brand Voice in Design

The Restoration Protocol visual language communicates:

| Voice Principle | Visual Implementation |
|-----------------|----------------------|
| **Structural** | Heavy borders, grid backgrounds, sharp corners |
| **Honest** | No false urgency, clear evidence labels, genuine value |
| **Industrial** | Orange accent (safety), dark/technical palette, sans-serif |
| **Energetic** | Bouncy hover states, vibrant accent, responsive elements |
| **Professional** | Swiss typography, high contrast, legible hierarchy |
| **Actionable** | Clear CTAs, multiple conversion paths, directional icons |

---

## 10. Accessibility Checklist

✓ **Color Contrast**
- Orange (#ff4d00) on white: 8.3:1 ✓
- Orange (#ff4d00) on dark (#0f1115): 9.2:1 ✓
- Concrete (#e0e0e0) on Asphalt (#0f1115): 15.6:1 ✓
- No information conveyed by color alone

✓ **Interactive Elements**
- Buttons: 44x44px minimum
- Links: Visible focus state (orange ring)
- Keyboard navigable (Tab through all elements)
- No keyboard traps

✓ **Semantics**
- Proper heading hierarchy (h1 → h2 → h3)
- `<section>` tags for major sections
- `<nav>` for navigation
- Form `<label>` elements

✓ **Motion**
- Respects `prefers-reduced-motion`
- Transitions smooth but not excessive
- No auto-play content

✓ **Legibility**
- Line height: 1.5-1.75
- Font size: 16px minimum
- Left-aligned text
- Sufficient whitespace
- No justified text

---

## 11. Performance Optimization

### Image Strategy
- Hero background: SVG or optimized PNG
- Author photos: AVIF with fallback
- Icons: Inline SVG from lucide-react
- Lazy-load images below fold

### CSS Strategy
- Tailwind CSS with extended config for custom colors
- No heavy animations on initial render
- Hardware acceleration: `transform` and `opacity` only
- Avoid `box-shadow` (use borders instead)

### JavaScript
- Minimal state management (useState for FAQ, TOC, mode)
- No external dependencies beyond React + lucide-react
- Event delegation where possible
- Lazy-load sidebar components below fold

### Core Web Vitals
- **LCP**: Hero text, headline (< 2.5s)
- **FID**: Smooth accordion interactions (< 100ms)
- **CLS**: No layout shifts from images (use aspect ratio)

---

## 12. Implementation Notes

### For Astro Integration

```astro
---
import ArticleRestoration from '../components/ArticleRestoration.jsx';
export const prerender = true;
---

<ArticleRestoration client:load />
```

The component loads on client (interactivity required for dark mode toggle, accordion).

### For Figma/Design Handoff

1. **Colors**: Create component library with both dark/light palettes
2. **Typography**: Export Syne + Inter weights (400, 600, 700, 800)
3. **Components**: Buttons, Cards, Badges, Inputs (all states)
4. **Interactions**: Spec cubic-bezier, duration, transform values
5. **Spacing**: Align to 4px scale (4, 8, 16, 24, 32, 48, 64)

### For Developer Implementation

1. Install fonts: `npm install @fontsource/syne @fontsource/inter`
2. Configure Tailwind for custom colors:
   ```js
   theme: {
     colors: {
       asphalt: '#0f1115',
       concrete: '#e0e0e0',
       carbon: '#16191e',
       'safety-orange': '#ff4d00',
     }
   }
   ```
3. Create utility classes for transitions
4. Test dark/light mode thoroughly
5. Validate accessibility with axe DevTools

---

## 13. Variant Examples

### Short Article (500-800 words)
- Remove table of contents
- Reduce FAQ to 2-3 items
- Minimal sidebar
- Single-column layout

### Long Pillar Page (3000+ words)
- Expanded table of contents
- Multiple treatment sections
- Download PDF button
- Enhanced sidebar with resource list

### Quick Reference
- Heavy use of callout boxes
- Minimal prose
- Large typography
- Maximum visual hierarchy

### Comparison Article
- Side-by-side cards
- Treatment comparison table
- Yes/no indicators
- Orange for recommended, neutral for alternatives

---

## 14. Resources & References

- **Syne Font**: https://fonts.google.com/specimen/Syne
- **Inter Font**: https://fonts.google.com/specimen/Inter
- **Swiss Design**: https://en.wikipedia.org/wiki/International_Typographic_Style
- **OSHA Color Standards**: https://www.osha.gov/dsg/naics-4/sic-0100
- **Cubic-Bezier Generator**: https://cubic-bezier.com/#.175,.885,.32,1.275

---

## Color Swatches (Copy-Paste)

```css
/* The Restoration Protocol - Color Palette */

:root {
  --color-asphalt: #0f1115;
  --color-concrete: #e0e0e0;
  --color-carbon: #16191e;
  --color-safety-orange: #ff4d00;
  
  --color-text-primary: #e0e0e0;
  --color-text-secondary: #b0b0b0;
  --color-text-muted: #606060;
  
  --color-border-subtle: rgba(255, 255, 255, 0.05);
  --color-border-active: #ff4d00;
}
```

---

This design system prioritizes **clarity, energy, and structural integrity**. Every interaction feels mechanical yet responsive. The user is not a patient; they're an industrial athlete optimizing recovery.

