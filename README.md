# UI Styles

67 UI design styles, each as a standalone HTML/CSS page you can open in a browser. No build step, no framework.

**Live gallery:** https://harsh8050.github.io/ui-styles/

Reference: the style demos on [uistyleguide.com](https://www.uistyleguide.com/#styles).

## Structure

```
ui-styles/
├── index.html                 # gallery of every style with live previews, search and category filter
├── shared/
│   └── base.css               # reset + defaults shared by all styles
└── styles/
    ├── 01-minimalism-swiss-style/
    │   ├── index.html         # the full demo page
    │   └── style.css          # only the CSS this style needs
    ├── 02-neumorphism/
    └── ...                    # 67 folders, numbered in the reference site's order
```

Each style folder depends only on `shared/base.css` (plus Google Fonts). The CSS uses Tailwind-style utility class names, compiled down to plain CSS, so nothing needs installing.

## Styles

| # | Style | Category | Key traits | Page |
|---|-------|----------|------------|------|
| 01 | Minimalism & Swiss Style | Modern SaaS | Clean, Simple, Spacious | [open](styles/01-minimalism-swiss-style/index.html) |
| 02 | Neumorphism | Modern SaaS | Soft UI, Embossed, Debossed | [open](styles/02-neumorphism/index.html) |
| 03 | Glassmorphism | Modern SaaS | Frosted glass, Transparent, Blurred background | [open](styles/03-glassmorphism/index.html) |
| 04 | Vibrant & Block-based | Modern SaaS | Bold, Energetic, Playful | [open](styles/04-vibrant-block-based/index.html) |
| 05 | Dark Mode (OLED) | Modern SaaS | Dark theme, Low light, High contrast | [open](styles/05-dark-mode-oled/index.html) |
| 06 | Claymorphism | Modern SaaS | Soft 3D, Chunky, Playful | [open](styles/06-claymorphism/index.html) |
| 07 | Aurora UI | Modern SaaS | Vibrant gradients, Smooth blend, Northern Lights effect | [open](styles/07-aurora-ui/index.html) |
| 08 | Flat Design | Modern SaaS | 2D, Minimalist, Bold colors | [open](styles/08-flat-design/index.html) |
| 09 | Soft UI Evolution | Modern SaaS | Evolved soft UI, Better contrast, Modern aesthetics | [open](styles/09-soft-ui-evolution/index.html) |
| 10 | Bento Box Grid | Modern SaaS | Modular cards, Asymmetric grid, Varied sizes | [open](styles/10-bento-box-grid/index.html) |
| 11 | Dimensional Layering | Modern SaaS | Depth, Overlapping, Z-index | [open](styles/11-dimensional-layering/index.html) |
| 12 | Swiss Modernism 2.0 | Modern SaaS | Grid system, Helvetica, Modular | [open](styles/12-swiss-modernism-2/index.html) |
| 13 | Bento Grids | Modern SaaS | Apple-style, Modular, Cards | [open](styles/13-bento-grids/index.html) |
| 14 | Editorial Grid / Magazine | Modern SaaS | Magazine layout, Asymmetric grid, Editorial typography | [open](styles/14-editorial-grid-magazine/index.html) |
| 15 | Retro-Futurism | Retro & Nostalgia | Vintage sci-fi, 80s aesthetic, Neon glow | [open](styles/15-retro-futurism/index.html) |
| 16 | Skeuomorphism | Retro & Nostalgia | Realistic, Texture, Depth | [open](styles/16-skeuomorphism/index.html) |
| 17 | Y2K Aesthetic | Retro & Nostalgia | Neon pink, Chrome, Metallic | [open](styles/17-y2k-aesthetic/index.html) |
| 18 | Vaporwave | Retro & Nostalgia | Synthwave, Retro-futuristic, 80s-90s | [open](styles/18-vaporwave/index.html) |
| 19 | Pixel Art | Retro & Nostalgia | Retro, 8-bit, 16-bit | [open](styles/19-pixel-art/index.html) |
| 20 | Vintage Analog / Retro Film | Retro & Nostalgia | Film grain, VHS, Cassette tape | [open](styles/20-vintage-analog-retro-film/index.html) |
| 21 | 3D & Hyperrealism | Gaming & Entertainment | Depth, Realistic textures, 3D models | [open](styles/21-3d-hyperrealism/index.html) |
| 22 | Cyberpunk UI | Gaming & Entertainment | Neon, Dark mode, Terminal | [open](styles/22-cyberpunk-ui/index.html) |
| 23 | 3D Product Preview | Gaming & Entertainment | 360 product view, Rotatable, Zoomable | [open](styles/23-3d-product-preview/index.html) |
| 24 | Chromatic Aberration / RGB Split | Gaming & Entertainment | RGB split, Color fringing, Glitch | [open](styles/24-chromatic-aberration-rgb-split/index.html) |
| 25 | Accessible & Ethical | Accessibility & Ethical | High contrast, Large text, Keyboard navigation | [open](styles/25-accessible-ethical/index.html) |
| 26 | Inclusive Design | Accessibility & Ethical | Accessible, Color-blind friendly, High contrast | [open](styles/26-inclusive-design/index.html) |
| 27 | E-Ink / Paper | Accessibility & Ethical | Paper-like, Matte, High contrast | [open](styles/27-e-ink-paper/index.html) |
| 28 | Brutalism | Experimental & Artistic | Raw, Unpolished, Stark | [open](styles/28-brutalism/index.html) |
| 29 | Liquid Glass | Experimental & Artistic | Flowing glass, Morphing, Smooth transitions | [open](styles/29-liquid-glass/index.html) |
| 30 | Neubrutalism | Experimental & Artistic | Bold borders, Black outlines, Primary colors | [open](styles/30-neubrutalism/index.html) |
| 31 | Memphis Design | Experimental & Artistic | 80s, Geometric, Playful | [open](styles/31-memphis-design/index.html) |
| 32 | Exaggerated Minimalism | Experimental & Artistic | Bold minimalism, Oversized typography, High contrast | [open](styles/32-exaggerated-minimalism/index.html) |
| 33 | Gen Z Chaos / Maximalism | Experimental & Artistic | Chaos, Clutter, Stickers | [open](styles/33-gen-z-chaos-maximalism/index.html) |
| 34 | Anti-Polish / Raw Aesthetic | Experimental & Artistic | Hand-drawn, Collage, Scanned textures | [open](styles/34-anti-polish-raw-aesthetic/index.html) |
| 35 | Gradient Mesh / Aurora Evolved | Experimental & Artistic | Complex gradients, Mesh gradients, Multi-color blend | [open](styles/35-gradient-mesh-aurora-evolved/index.html) |
| 36 | Organic Biophilic | Nature & Organic | Nature, Organic shapes, Green | [open](styles/36-organic-biophilic/index.html) |
| 37 | Biomimetic / Organic 2.0 | Nature & Organic | Nature-inspired, Cellular, Fluid | [open](styles/37-biomimetic-organic-2/index.html) |
| 38 | Nature Distilled | Nature & Organic | Muted earthy, Skin tones, Wood | [open](styles/38-nature-distilled/index.html) |
| 39 | Motion-Driven | Motion & Interactive | Animation-heavy, Microinteractions, Smooth transitions | [open](styles/39-motion-driven/index.html) |
| 40 | Micro-interactions | Motion & Interactive | Small animations, Gesture-based, Tactile feedback | [open](styles/40-micro-interactions/index.html) |
| 41 | Kinetic Typography | Motion & Interactive | Motion text, Animated type, Moving letters | [open](styles/41-kinetic-typography/index.html) |
| 42 | Parallax Storytelling | Motion & Interactive | Scroll-driven, Narrative, Layered scrolling | [open](styles/42-parallax-storytelling/index.html) |
| 43 | Tactile Digital / Deformable UI | Motion & Interactive | Jelly buttons, Clay, Squishy | [open](styles/43-tactile-digital-deformable-ui/index.html) |
| 44 | Interactive Cursor Design | Motion & Interactive | Custom cursor, Cursor as tool, Hover effects | [open](styles/44-interactive-cursor-design/index.html) |
| 45 | Zero Interface | Futuristic & Tech | Minimal visible UI, Voice-first, Gesture-based | [open](styles/45-zero-interface/index.html) |
| 46 | AI-Native UI | Futuristic & Tech | Chatbot, Conversational, Voice | [open](styles/46-ai-native-ui/index.html) |
| 47 | HUD / Sci-Fi FUI | Futuristic & Tech | Futuristic, Technical, Wireframe | [open](styles/47-hud-scifi-fui/index.html) |
| 48 | Spatial UI (VisionOS) | Futuristic & Tech | Glass, Depth, Immersion | [open](styles/48-spatial-ui-visionos/index.html) |
| 49 | Voice-First Multimodal | Futuristic & Tech | Voice UI, Multimodal, Audio feedback | [open](styles/49-voice-first-multimodal/index.html) |
| 50 | Hero-Centric Design | Landing Page Styles | Hero section, Bold imagery, Full-screen | [open](styles/50-hero-centric-design/index.html) |
| 51 | Conversion-Optimized | Landing Page Styles | CTA focused, Lead capture, Urgency | [open](styles/51-conversion-optimized/index.html) |
| 52 | Feature-Rich Showcase | Landing Page Styles | Feature grid, Comparison tables, Interactive demos | [open](styles/52-feature-rich-showcase/index.html) |
| 53 | Minimal & Direct | Landing Page Styles | Single focus, Clean, Fast loading | [open](styles/53-minimal-direct/index.html) |
| 54 | Social Proof-Focused | Landing Page Styles | Testimonials, Reviews, Case studies | [open](styles/54-social-proof-focused/index.html) |
| 55 | Interactive Product Demo | Landing Page Styles | Live demo, Interactive preview, Try before buy | [open](styles/55-interactive-product-demo/index.html) |
| 56 | Trust & Authority | Landing Page Styles | Professional, Credentials, Certifications | [open](styles/56-trust-authority/index.html) |
| 57 | Storytelling-Driven | Landing Page Styles | Narrative flow, Scroll story, Emotional journey | [open](styles/57-storytelling-driven/index.html) |
| 58 | Data-Dense Dashboard | BI & Analytics | Information density, Multi-panel, Compact tables | [open](styles/58-data-dense-dashboard/index.html) |
| 59 | Heatmap Dashboard | BI & Analytics | Color intensity, Geographic data, Behavior patterns | [open](styles/59-heatmap-dashboard/index.html) |
| 60 | Executive Dashboard | BI & Analytics | KPI cards, High-level metrics, Clean layout | [open](styles/60-executive-dashboard/index.html) |
| 61 | Real-Time Monitoring | BI & Analytics | Live data, Streaming, Alerts | [open](styles/61-realtime-monitoring/index.html) |
| 62 | Drill-Down Analytics | BI & Analytics | Hierarchical, Expandable, Detail on demand | [open](styles/62-drill-down-analytics/index.html) |
| 63 | Comparative Analysis Dashboard | BI & Analytics | Side-by-side, Benchmarking, A/B comparison | [open](styles/63-comparative-analysis-dashboard/index.html) |
| 64 | Predictive Analytics | BI & Analytics | Forecasting, ML insights, Confidence intervals | [open](styles/64-predictive-analytics/index.html) |
| 65 | User Behavior Analytics | BI & Analytics | Funnels, User flows, Session replay | [open](styles/65-user-behavior-analytics/index.html) |
| 66 | Financial Dashboard | BI & Analytics | P&L, Balance sheet, Cash flow | [open](styles/66-financial-dashboard/index.html) |
| 67 | Sales Intelligence Dashboard | BI & Analytics | Pipeline, Quota tracking, Lead scoring | [open](styles/67-sales-intelligence-dashboard/index.html) |

## Notes

- Pages are plain HTML/CSS. Hover effects and CSS animations work; anything the reference demo drove with JavaScript stays in its initial state.
- Every page was checked element by element (position, size, colours, fonts, shadows, borders, blur) against the reference demo at 1280×800.

## View locally

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```
