# ONE10 SPORTS — Design System Specification (`DESIGN.md`)

## 1. Brand Personality & Positioning
- **Brand**: ONE10 SPORTS (`https://one10sports.in/`)
- **Tagline**: `BEYOND LIMITS • BEYOND ORDINARY`
- **Tone**: Athletic, energetic, trustworthy, direct enquiry-focused sportswear and custom teamwear specialist across India.
- **Authenticity Guardrail**: Zero fabricated prices, stock numbers, customer testimonials, partner claims, or unverified statistics.

## 2. Visual Direction (Matched to Reference Color & Design System)
- **Aesthetic**: High-contrast light athletic storefront anchored by deep Forest Pitch Green (`#2D5016`), Championship Gold (`#FFD700`), crisp white cards (`#FFFFFF`), and subtle off-white canvas (`#F9FAFB`).
- **Dials**: ENERGY 2 / RHYTHM 2 / MOTION 1 (hover elevation, smooth carousel fades, clean section alternation).

## 3. Color Palette
| Token | Value | Usage |
| :--- | :--- | :--- |
| `--brand-green` | `#2D5016` | Primary brand color: section bands, category CTAs, headings on light surfaces, footer, icon badges |
| `--brand-green-hover` | `#1F3A0F` | Darker green hover states for primary buttons |
| `--brand-gold` | `#FFD700` | Championship accent: hero headline highlight, hero CTA buttons, frosted-card icons, tilted visual frames, active indicators |
| `--brand-gold-hover` | `#FACC15` | Hover state for gold buttons |
| `--brand-brown` | `#8B4513` | Supporting earthy sport accent |
| `--brand-whatsapp` | `#15803D` | Accessible WhatsApp CTA green (≥4.5:1 contrast with white text) |
| `--surface-canvas` | `#F9FAFB` | Page canvas (`bg-gray-50`) |
| `--surface-card` | `#FFFFFF` | Card, navbar, form, and modal surfaces |
| `--text-heading` | `#2D5016` / `#1F2937` | Primary green section titles and dark charcoal card titles |
| `--text-body` | `#4B5563` | Body copy on light surfaces |

## 4. Typography
- **Display / Headings**: `'Poppins', sans-serif` (weights 600, 700, 800, 900)
- **Body / UI**: `'Inter', system-ui, -apple-system, sans-serif` (weights 400, 500, 600, 700)

## 5. Layout & Component Standards
- **Sticky White Navbar**: Crisp white surface with subtle elevation shadow, brand emblem + title left, active underlined nav item, and high-contrast WhatsApp CTA right.
- **Full-Bleed Hero Slider**: Dark image backdrop (`bg-black`, image `opacity-70`) with left-to-right gradient scrim, gold pill eyebrow, white/gold headline, and gold + green action buttons.
- **Elevated White Cards**: `rounded-xl`, soft layered `shadow-lg`, subtle `border-gray-100`, hover lift (`-translate-y-1.5` + `shadow-2xl`).
- **Green Showcase Bands**: Solid `#2D5016` (`Why Choose`) and `#2D5016 → #166534` gradient (`Custom Teamwear`) with frosted `bg-white/10` cards and `#FFD700` accents.
- **Accessibility & Interactive States**: Native `<button>` controls, `:focus-visible` outlines, `Escape` modal dismissal, `:user-invalid`/`:user-valid` post-interaction form styling, `>=44px` mobile touch targets, and `prefers-reduced-motion` support.
