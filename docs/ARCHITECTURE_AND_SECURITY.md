# Architecture & Security Design — Arya Chova Pratama Portfolio (`t2xart.github.io`)

Authored per `/fullstack-guardian` (Frontend, Edge/Static Hosting, Security perspectives), `/archify`, and `/design-taste-frontend`.

## 1. System Overview

- **Static Portfolio Surface (`index.html`)**: Built on `design-taste-frontend` (`tasteskill 2.5.1`) using the dealt `green-black-bone` palette and `IBM Plex Sans` + `IBM Plex Mono` typography.
- **Interactive 3D Stage (`assets/objects/product-render`)**: Real-time WebGL2 raymarched 3D render of the **GambutGuard ESP32 Field Station** (`gambutguard-node.json`, 30 parts) with pre-rendered WebP/PNG fallback posters and automatic reduced-motion degradation.
- **Interactive Architecture Explorer (`diagrams/systems-architecture.html`)**: Standalone dark/light explorable Archify diagram covering GambutGuard IoT, Chronic-Disease ML (NHANES + SHAP), MoriCut WebGL2 Photobooth, and Tanya Arya AI education.
- **Profile Integration (`t2xart/t2xart`)**: Camo-safe dual-theme animated SVGs (3D isometric hero + Archify architecture walkthrough) inside GitHub's Profile `README.md`, linking out to `https://t2xart.github.io` for live WebGL 3D interaction.

## 2. Three-Perspective Checklist

### Frontend
- Zero layout shift: `gambutguard-node` pre-renders WebP/PNG fallback stills before the live WebGL2 canvas mounts.
- Accessibility: semantic `<header>`, `<main>`, `<section>`, `<footer>`, skip link, keyboard-focusable controls, `prefers-reduced-motion` static fallback, and WCAG AA contrast (`>= 7:1` body ink `#e3e2da` on `#161c1a`).
- Responsive breakpoints verified at `1440`, `1024`, `820`, `768`, `390`, and `320` px.

### Static Hosting & Deployment
- Pure static output served over HTTPS via GitHub Pages (`t2xart.github.io`) with zero server-side secrets or runtime database dependencies.
- Local-only assets: all fonts, icons (`assets/icons/`), UI fragments, and 3D specs resolve from the repository with zero runtime third-party icon CDNs.

### Security
- External links use `rel="noopener noreferrer"` when opening new tabs.
- Zero inline event handlers (`onclick`, `onload`) and zero untrusted HTML interpolation (`innerHTML` on user input).
- No hardcoded credentials, API keys, or tokens anywhere in client files or `.archify/` metadata.
- GitHub Profile README (`t2xart/t2xart`) uses scriptless, Camo-safe standalone SVGs inside `<picture>` tags so GitHub sanitization preserves both Light and Dark theme visuals safely.
