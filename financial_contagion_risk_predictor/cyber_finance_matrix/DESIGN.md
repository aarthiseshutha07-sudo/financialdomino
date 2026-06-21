---
name: Cyber Finance Matrix
colors:
  surface: '#0b1326'
  surface-dim: '#0b1326'
  surface-bright: '#31394d'
  surface-container-lowest: '#060e20'
  surface-container-low: '#131b2e'
  surface-container: '#171f33'
  surface-container-high: '#222a3d'
  surface-container-highest: '#2d3449'
  on-surface: '#dae2fd'
  on-surface-variant: '#bbcabf'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#86948a'
  outline-variant: '#3c4a42'
  surface-tint: '#4edea3'
  primary: '#4edea3'
  on-primary: '#003824'
  primary-container: '#10b981'
  on-primary-container: '#00422b'
  inverse-primary: '#006c49'
  secondary: '#ffb95f'
  on-secondary: '#472a00'
  secondary-container: '#ee9800'
  on-secondary-container: '#5b3800'
  tertiary: '#ffb3ad'
  on-tertiary: '#68000a'
  tertiary-container: '#ff7a73'
  on-tertiary-container: '#79000e'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#6ffbbe'
  primary-fixed-dim: '#4edea3'
  on-primary-fixed: '#002113'
  on-primary-fixed-variant: '#005236'
  secondary-fixed: '#ffddb8'
  secondary-fixed-dim: '#ffb95f'
  on-secondary-fixed: '#2a1700'
  on-secondary-fixed-variant: '#653e00'
  tertiary-fixed: '#ffdad7'
  tertiary-fixed-dim: '#ffb3ad'
  on-tertiary-fixed: '#410004'
  on-tertiary-fixed-variant: '#930013'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  data-mono-lg:
    fontFamily: JetBrains Mono
    fontSize: 18px
    fontWeight: '500'
    lineHeight: '1.2'
  data-mono-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-caps:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  container-padding: 24px
  gutter: 16px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style
The design system is engineered for "Financial Domino," a high-stakes dashboard where systemic risk and institutional health are monitored in real-time. The brand personality is authoritative, precise, and vigilantly technical—evoking the feeling of a mission-control center for global capital.

The visual style employs a **Cyber-Finance** aesthetic, blending **Glassmorphism** with high-density utility. It prioritizes data integrity and rapid pattern recognition through:
- **Translucent surfaces** that suggest depth and layers of data processing.
- **Luminescent accents** that draw the eye to critical volatility.
- **Strict geometric precision** to maintain order amidst complex information.
- **Information Density:** Designed for power users who require maximum data visibility with minimal scrolling.

## Colors
The palette is rooted in a deep, nocturnal space to reduce eye strain during long-term monitoring while allowing status colors to "pop" with maximum contrast.

- **Primary (Steady Teal):** Used for healthy metrics, growth, and stable nodes. It represents the "safe" state of the domino chain.
- **Secondary (Emergency Amber):** Reserved for warnings, liquidity stress, and cautionary trends.
- **Tertiary (Critical Red):** Used exclusively for high-risk alerts, system failures, and imminent domino collapses.
- **Neutral (Deep Charcoal):** The foundation of the UI, providing the base for the glassmorphic layers.
- **Accents:** Subtle cyan and violet may be used sparingly for non-critical data categories to differentiate asset classes.

## Typography
The typography strategy prioritizes legibility of numerical values. 

**Inter** is the primary typeface for interface labels, headings, and instructional text, chosen for its exceptional clarity in digital environments. 

**JetBrains Mono** is utilized for all financial figures, timestamps, and ticker symbols. The monospaced nature ensures that fluctuating numbers do not cause "jitter" in the UI when they update, allowing users to track changes in value by position.

On mobile, `display-lg` should scale down to `headline-md` to preserve horizontal real estate.

## Layout & Spacing
This design system utilizes a **Fixed Grid** model for desktop to ensure complex data visualizations remain consistent. 

- **Grid:** A 12-column system with 16px gutters.
- **Margins:** 24px outer margins to frame the "terminal" feel.
- **Density:** High-density spacing. Padding within cards is kept tight (12px to 16px) to maximize the amount of information visible "above the fold."
- **Breakpoints:** 
  - **Desktop (1440px+):** Full 12-column dashboard.
  - **Tablet (768px - 1439px):** Reflows to a 6-column grid; sidebars collapse into icons.
  - **Mobile (<767px):** Single column stack; data tables convert to simplified list cards.

## Elevation & Depth
Depth is not communicated through traditional shadows, but through **Tonal Layering** and **Backdrop Blurs**.

- **Level 0 (Base):** Deepest charcoal (#020617).
- **Level 1 (Panels):** Semi-transparent glass (`rgba(30, 41, 59, 0.7)`) with a 12px backdrop blur.
- **Level 2 (Modals/Popovers):** Higher opacity glass with a thin 1px border using a light-source gradient (top-left to bottom-right).
- **Glow Effects:** Critical elements (Tertiary color) use an outer "bloom" effect (0px 0px 8px rgba(239, 68, 68, 0.4)) to simulate an emergency light source.

## Shapes
The shape language is "Soft" yet disciplined. While the overall vibe is technical and sharp, subtle rounding on panels (4px to 8px) prevents the UI from feeling dated or hostile. 

- **Standard Buttons/Inputs:** 4px radius (Soft).
- **Data Cards:** 8px radius (rounded-lg).
- **Status Pills:** Fully rounded (pill-shaped) to distinguish them from interactive buttons.

## Components
- **Buttons:** Primary buttons use a solid Steady Teal with black text for maximum contrast. Ghost buttons use glowing borders (1px solid Teal) with no fill.
- **Data Tiles:** These are the heart of the system. Each tile features a 1px border. If the metric is failing, the border color shifts to Emergency Amber or Critical Red.
- **Status Chips:** Small, condensed labels with a subtle background tint and a high-contrast dot indicator.
- **Inputs:** Dark backgrounds with a thin bottom-border that lights up (glows) when focused. Use JetBrains Mono for numeric input.
- **The "Domino" Graph:** A custom component representing institutional links. Nodes are circles connected by thin lines that pulse with light to show data flow speed.
- **Sparklines:** Compact, no-axis line charts embedded within data tables to show 24-hour volatility trends without consuming vertical space.