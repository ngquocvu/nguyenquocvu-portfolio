# 🎮 Project Plan: nguyenquocvu.com Portfolio (NES Neon Retro UI)

This document outlines the architecture, design tokens, component specifications, and phased roadmap for building the retro-themed personal portfolio website for **nguyenquocvu.com**.

---

## 🌌 Project Overview

The objective is to build a responsive, visually stunning portfolio site that showcases full-stack development skills using a **Retro NES Neon** arcade/CRT aesthetic. 

### Core Pillars
1. **NES Neon Aesthetic**: High-contrast dark backgrounds paired with vibrant, glowing neon cyan, pink, and green accents.
2. **Interactive Elements**: Immersive typewriter prompts, 3D tactile buttons, pixel-art panels, and toggleable scanline/CRT screen overlays.
3. **Modern Foundations**: Fast, clean implementation using Next.js 16 (App Router), React 19, TypeScript, and Tailwind CSS v4.

---

## 🛠️ Tech Stack & System Architecture

```mermaid
graph TD
    User([User Browser]) <--> |HTTP / JSON| NextJS[Next.js App Router v16.2.x]
    NextJS --> |Styling| TWv4[Tailwind CSS v4 & PostCSS]
    NextJS --> |Layout & Pages| React19[React 19 Server & Client Components]
    NextJS --> |Deployment| Vercel[Vercel Platform]
```

### Stack Breakdown
- **Framework**: Next.js 16.2.10 (App Router)
- **UI & Components**: React 19.2.4 (Server-side rendering by default, client components for interactions)
- **Styling**: Tailwind CSS v4 (incorporating CSS `@theme` declarations instead of standard `tailwind.config.js`)
- **Type Safety**: TypeScript 5.x
- **Deployment**: Vercel (integrated with GitHub CI/CD)

---

## 🎨 Visual Design System (NES Neon Theme)

Tailwind CSS v4 handles configuration directly inside the main CSS file using the `@theme` directive.

### 1. Theme Configuration (`app/globals.css`)
```css
@import "tailwindcss";

@theme {
  /* NES Neon Color System */
  --color-crt-bg: #0a0a0c;       /* Deep CRT screen glass charcoal */
  --color-crt-primary: #00f0ff;  /* Arcade Neon Electric Cyan */
  --color-crt-accent-1: #ff007c; /* Arcade Neon Punchy Pink */
  --color-crt-accent-2: #39ff14; /* Arcade Neon Lime Green */
  --color-crt-border: #3a3a4a;   /* Retro panel mid-gray border */
  
  /* Fonts */
  --font-retro-primary: var(--font-press-start);
  --font-retro-mono: var(--font-vt323);
}
```

### 2. Fonts Configuration
Using `next/font/google` in `app/layout.tsx` to pull pixel-art fonts:
- **Primary Headers**: `Press Start 2P` (`Press_Start_2P` from Google Fonts)
- **Body & Code**: `VT323` or `Share Tech Mono`

---

## 🧱 Component Specifications

### 1. Scanline & CRT Screen Overlay (`app/components/CrtOverlay.tsx`)
- **CRT Glass Curve**: Subtle outer border-radius and inner shadows to simulate a curved physical monitor screen.
- **Scanlines**: A repeating linear gradient on a fixed overlay with low opacity (`0.1` or lower) that allows the content behind it to show through.
- **CRT Flicker**: A very subtle keyframe animation changing brightness (between `0.98` and `1.02`) to emulate phosphor refresh.
- **Toggle Button**: A control to switch the scanlines/flicker ON/OFF for users who prefer standard static text.

### 2. RetroButton (`app/components/RetroButton.tsx`)
- **3D Isometric Pressed Effect**:
  - Unpressed: Thick solid shadow offset (`box-shadow: 4px 4px 0px var(--crt-border)`).
  - Pressed (`active` state): Translate element down and right by `4px`, and reduce shadow to `0px`.
- **NES Neon Accent Borders**: Customizable border and text colors utilizing `--color-crt-primary`, `--color-crt-accent-1`, or `--color-crt-accent-2`.

### 3. RetroCard / Panel (`app/components/RetroPanel.tsx`)
- Classic RPG dialogue-box styling.
- Features double pixel-borders using outline-offset or double border-styles.
- Background defaults to `--color-crt-bg` with low-opacity glassmorphic overlays.

---

## 🗺️ Implementation Roadmap

| Phase | Title | Key Tasks | Estimated Effort |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Foundation & Theme Setup | Clean up defaults, configure fonts, define NES Neon CSS tokens in Tailwind v4 theme, prepare HTML meta. | 1.0 Day |
| **Phase 2** | Core UI Elements | Build `CrtOverlay`, `RetroButton`, `RetroPanel`, and layout containers. | 1.5 Days |
| **Phase 3** | Content & Sections | Build Hero/Terminal, About (Skills/Exp), Projects Showcase (cards + demo links), and Contact panel. | 2.0 Days |
| **Phase 4** | Interactions & Polish | Implement CRT scanline toggle, responsive check, pixel-perfect layout adjustments, micro-animations. | 1.0 Day |
| **Phase 5** | SEO & Vercel Deploy | SEO titles/metadata, build verification, setting up Git and Vercel CD pipelines. | 0.5 Day |

---

## 📋 Detailed Task Checklist

### 1. Setup & Design Token Setup
- [ ] Install Google Fonts `Press Start 2P` and `VT323` using `next/font/google` in `app/layout.tsx`.
- [ ] Configure `app/globals.css` with Tailwind v4 `@theme` and retro variables.
- [ ] Create folder structure: `app/components/`, `app/data/`.
- [ ] Set up default site metadata in `app/layout.tsx` (Description, title for nguyenquocvu.com).

### 2. Retro UI Foundations
- [ ] Develop `CrtOverlay` component using CSS gradients and optional animation toggle.
- [ ] Implement `RetroButton` component with 3D pressed translate transformations and neon shadows.
- [ ] Build `RetroPanel` wrapping container for retro RPG-like dialog structures.
- [ ] Ensure all interactive controls have unique, descriptive `id` properties.

### 3. Website Sections
- [ ] **Hero Area / Terminal**: Simulates a command line greeting `Welcome to Vu's Portfolio. Execute command...` with a typewriter animation.
- [ ] **About & Skills**: Grid display of tools (React, Node, Next.js, etc.) with custom retro badges.
- [ ] **Projects Showcase**: Interactive list/grid of portfolio items with NES Neon tags and "Launch Project" 3D buttons.
- [ ] **Contact Panel**: Fast-action form/email link (`mailto:`) styled as a retro transmissions terminal.

### 4. Accessibility & Responsiveness
- [ ] Ensure text colors maintain adequate contrast against `#0a0a0c` CRT background.
- [ ] Use flexible Tailwind flexbox/grid layouts (`grid-cols-1 md:grid-cols-2`) for phone compatibility.
- [ ] Add an toggle command or button to disable scanline overlays for users with visual fatigue or accessibility needs.

### 5. Build & Deployment
- [ ] Run `npm run build` locally to verify Next.js static asset compiler runs clean with no lint errors.
- [ ] Deploy repository to GitHub.
- [ ] Create project on Vercel, attach GitHub repository, and verify automated preview/production builds.

---

## ⚠️ Risks & Mitigation

> [!WARNING]
> **Tailwind v4 Configuration Errors**: Traditional `tailwind.config.js` is not supported/read in Tailwind CSS v4. Attempting to create one will result in silent configuration failures or build crashes.
> *Mitigation*: Configure all colors, fonts, and animation properties exclusively in `app/globals.css` using the `@theme` directive.

> [!IMPORTANT]
> **Visual Fatigue from Scanlines**: Dynamic CRT flickers and scanlines can cause screen glare or strain for some visitors.
> *Mitigation*: Always provide a visible toggle (e.g. "CRT SCREEN FX: [ON]/[OFF]") that sets a state in localStorage to disable/enable the scanline overlay.
