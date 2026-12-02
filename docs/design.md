# Design System & UI/UX Specification

**Brand:** Pixelpanga Tech — Pixel Compression  
**Design Paradigm:** Modern Playful SaaS / Soft Neumorphic & Glassmorphic Micro-Interactions  
**Typography:** Nunito (Google Fonts)

---

## 1. Design Philosophy

Pixel Compression marries utility with delight. While image compression tools are often utilitarian and sterile, Pixel Compression delivers a warm, inviting experience ("Small files. Big smiles.") through:
- **Friendly Geometry:** Soft pill shapes (`border-radius: 99px`) and generous 20px–24px card corner radii.
- **Vibrant Color Harmony:** Deep royal purple primary accents paired with clean neutral surfaces.
- **Dynamic Physics & Micro-Interactions:** Subtle floating animations, responsive hover scaling, sparkling accents, and an interactive trailing cursor.

---

## 2. Color Palette & Token Architecture

The design system is constructed entirely on CSS Custom Properties with full native Light and Dark theme support.

### Light Theme Tokens
| Token | Hex Value | Semantic Usage |
| :--- | :--- | :--- |
| `--bg` | `#ffffff` | Primary canvas & backdrop |
| `--card` | `#ffffff` | Elevated surface containers |
| `--text` | `#1e1b4b` | High-contrast heading & body text |
| `--text-muted` | `#6b7280` | Secondary descriptions & meta labels |
| `--primary` | `#8b5cf6` | Brand purple accent & active states |
| `--primary-hover` | `#7c3aed` | Button & interactive hover state |
| `--primary-light` | `#ede9fe` | Soft purple badge & dropzone tints |
| `--border` | `#f3f4f6` | Hairline dividers & card outlines |
| `--success` | `#10b981` | Positive compression outcome indicator |
| `--success-bg` | `#ecfdf5` | Savings summary banner background |
| `--danger` | `#ef4444` | Errors & invalid format warnings |
| `--danger-bg` | `#fef2f2` | Negative savings / error alert backdrop |

### Dark Theme Tokens (`[data-theme="dark"]`)
| Token | Hex Value | Semantic Usage |
| :--- | :--- | :--- |
| `--bg` | `#0f172a` | Deep slate night canvas |
| `--card` | `#1e293b` | Midnight elevated surfaces |
| `--text` | `#f8fafc` | Crisp high-legibility light text |
| `--text-muted` | `#94a3b8` | Subdued slate secondary labels |
| `--border` | `#334155` | Subtle dark boundary lines |
| `--primary-light` | `#312e81` | Indigo container backdrops |
| `--success-bg` | `#064e3b` | Deep forest green success badge |
| `--danger-bg` | `#7f1d1d` | Crimson error background |

---

## 3. Typography Scale

Font Family: `'Nunito', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`

| Role | Size | Weight | Tracking | Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Hero Title** | 46px | 800 (ExtraBold) | -1px | Main slogan ("Small files. Big smiles.") |
| **Section Title**| 24px | 800 (ExtraBold) | -0.5px | Dropzone & settings headers |
| **Summary Title**| 28px | 800 (ExtraBold) | 0px | Aggregate savings indicator |
| **Body Primary** | 15px | 600 (SemiBold) | Normal | Controls, list item labels, filenames |
| **Subtext / Meta**| 13px | 600 (SemiBold) | Normal | File sizes, formats, timestamps |
| **Buttons / Links**| 16px | 700 (Bold) | Normal | CTAs, hyperlinks, segmented buttons |

---

## 4. Layout & Grid Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ Header: [Logo + Title]                 [Theme Switch Light/Dark]│
├─────────────────────────────────────────────────────────────┤
│ Hero Section: Slogan & Subtitle                             │
├──────────────────────────────────────┬──────────────────────┤
│ Left Column (1fr)                    │ Right Column (400px) │
│                                      │ (Sticky Sidebar)     │
│  ┌────────────────────────────────┐  │  ┌────────────────┐  │
│  │ Dropzone (Height: 490px)       │  │  │ Format Picker  │  │
│  │ Floating illustration          │  │  │ Resize W / H   │  │
│  │ "Choose images" hyperlink      │  │  │ Keep Size Flag │  │
│  └────────────────────────────────┘  │  │ "Compress" CTA │  │
│                                      │  └────────────────┘  │
│  ┌────────────────────────────────┐  │                      │
│  │ Processed Items List           │  │                      │
│  │ [Thumbnail | Meta | Badges]    │  │                      │
│  └────────────────────────────────┘  │                      │
│                                      │                      │
│  ┌────────────────────────────────┐  │                      │
│  │ Aggregate Savings Banner       │  │                      │
│  │ "Download All (ZIP)" Link      │  │                      │
│  └────────────────────────────────┘  │                      │
├──────────────────────────────────────┴──────────────────────┤
│ Footer: © [Dynamic Year] Pixelpanga Tech. All rights reserved. │
└─────────────────────────────────────────────────────────────┘
```

- **Container Width:** `max-width: 1200px` centered with dynamic padding.
- **Two-Column Grid:** `grid-template-columns: 1fr 400px; gap: 30px;`
- **Sticky Alignment:** The right settings card maintains `position: sticky; top: 20px;` so controls stay accessible regardless of list length.
- **Responsive Breakpoint (≤ 900px):** Switches into a unified single-column layout (`grid-template-columns: 1fr`).

---

## 5. Animation & Motion Design

### 5.1. Keyframe Specifications
- **Floating Illustration (`@keyframes float`):**
  Gentle sine-wave translation (`translateY(0px)` to `translateY(-8px)`) running infinitely on a 3.5s ease-in-out cycle.
- **Pop-In Entrance (`@keyframes popIn`):**
  Elastic cubic-bezier scale (`cubic-bezier(0.16, 1, 0.3, 1)`) from `scale(0.9)` and `opacity: 0` to full presence. Applied to items, summary banners, and alerts.
- **Twinkling Sparkle (`@keyframes twinkle`):**
  Subtle rotation and scale pulse on action button icons to draw visual focus.
- **Micro-Interactions on Buttons:**
  - Elevating lift (`translateY(-2px)`)
  - Glow bloom shadow (`0 8px 25px rgba(139, 92, 246, 0.35)`)
  - Icon scale pulse (`transform: scale(1.2)`)

### 5.2. Cute Trailing Cursor
A bespoke interactive circular tracker follows user cursor movement across the viewport:
- Default state: 36px diameter outline in `--primary`.
- Interactive state: Expands smoothly to 48px with a soft translucent lavender fill (`rgba(139, 92, 246, 0.1)`) whenever hovering over buttons, links, inputs, or dropzones.

---

## 6. Components Library

1. **Upload Dropzone (`.upload-area`):**
   - Dashed border with high-contrast active state.
   - Accepts keyboard navigation (`Enter` / `Space`).
   - Supports drag-and-drop and OS clipboard paste (`Ctrl+V`).

2. **Segmented Control (`#fmt-seg`):**
   - Sliding pill aesthetic for format selection (WebP, JPG, PNG).
   - Instant visual feedback on active toggle.

3. **Item Progress Row (`.item-row`):**
   - Thumbnail preview (`.item-img`) with rounded corners.
   - Size comparison badge showing compression percentage (`-X%` or `+X%`).
   - Direct download and delete actions.

4. **Savings Summary Card (`#sum`):**
   - Highlights total megabytes saved across all processed items.
   - Quick one-click "Download all (ZIP)" trigger.

5. **Dynamic Footer:**
   - Client-side auto-updating year via `new Date().getFullYear()`.
   - Clean centered copyright attribution.
