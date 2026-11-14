# Design Document: Interactive 3D Spatial Storytelling Redesign

**Date:** 2026-11-15  
**Project:** Anupam Nath - Senior Performance Creative Strategist Portfolio  
**Target:** `index.html` (Styles, Interactive Scripts, and 3D Canvas Layer)  

---

## 1. Intent & Strategic Objective
Transform the portfolio from a flat, static layout into an immersive **Interactive 3D Spatial Storytelling Experience** that visually captivates DTC founders and CMOs within the first 3 seconds, while strictly preserving **100% of the verified copywriting, metrics, and brand case studies**.

---

## 2. Goals, Non-Goals, and Anti-Goals

### Goals
- **Interactive 3D Storytelling Hero Scene:** Integrate an ultra-lightweight, 60fps GPU-accelerated interactive WebGL / Canvas 3D scene behind the Hero (interactive floating 3D geometric nodes and kinetic depth waves reacting to cursor motion).
- **Physics-Based 3D Card Tilt & Specular Glare:** Implement 3D perspective tracking (`perspective: 1200px`, `transform-style: preserve-3d`) on all Case Study cards, Video Reel frames, and Vault Archetype cards, with real-time specular light reflection that shifts with mouse movement.
- **Dimensional Layering (`translateZ` Elevation):** Badges, metric pills, and CTA buttons physically lift into the 3rd dimension (`translateZ: 25px - 40px`) above the card surface during hover.
- **Ambient Spatial Lighting & Frosted Glass Surfaces:** Layer dynamic ambient glow backlights behind video reels and use refined VisionOS-style frosted glass surfaces (`backdrop-filter: blur(20px)`).
- **Zero Copy Changes:** Every headline, case study description, Biddy Co 6-phase modal breakdown, and metric (5+ years, 450+ briefs, 25+ brands, 44.6% thumbstop) remains completely unchanged.
- **High Performance & Mobile Fallback:** Silky 60fps performance on modern desktop GPUs, with clean, touch-friendly tilt/depth handling on mobile devices.

### Non-Goals
- Altering any text, case study narratives, or numbers.
- Replacing existing video files or static images.

### Anti-Goals
- Adding heavy 50MB 3D meshes that cause page lag or delay video playback.
- Over-the-top gimmicks that distract from the direct-response creative work.

---

## 3. Architecture & Technical Components

### A. Interactive 3D WebGL / Canvas Hero Layer
- A dedicated `<canvas id="hero3DCanvas">` positioned absolutely behind the hero content.
- Renders an interactive 3D particle/node mesh representing neural creative connections and audience signals.
- Physics-based mouse interaction: Gentle organic displacement with elastic return.

### B. CSS 3D Perspective & Preserved Depth
- Set `perspective: 1200px` on parent containers (`.cs-card`, `.vault-item-card`, `.hero-profile-card`).
- Apply `transform-style: preserve-3d` to cards.
- Add `translateZ` on child layers:
  - Video Frame: `transform: translateZ(20px)`
  - Badges & Metric Pills: `transform: translateZ(32px)`
  - Specular Glare Overlay: dynamic radial gradient shifting with mouse X/Y.

### C. 3D Tilt JavaScript Engine
- Vanilla requestAnimationFrame (rAF) loop tracking cursor coordinates relative to card center.
- Calculates `rotateX` (up to ±12deg) and `rotateY` (up to ±14deg).
- Smooth spring interpolation (damping factor `0.1`) for fluid movement and instant auto-centering on mouse leave.
- Automatic touch-safe fallback for mobile touchscreens.

---

## 4. Verification & Testing Plan
1. **Visual & 3D Depth Check:** Verify tilt, specular glare, and `translateZ` layer separation across all 4 Case Studies and 11 Archetype cards.
2. **Copy & Content Integrity Check:** Confirm zero text differences across all sections and all 11 `CREATIVES_DB` modal dossiers.
3. **Asset & Video Playback Check:** Verify that all 5 video reels (`frankly_ai_living_artwork.mp4`, `tpf_hyperlocal_navi_mumbai.mp4`, `hide_and_leather_b1g2_meme_ad.mp4`, `threesixty_luxury_bar_craft.mp4`, `honest_energy_reels_ad.mp4`) autoplay, hover-preview, and stream with audio controls in theater mode.
4. **Performance & Responsiveness:** Test on mobile (375px) and desktop (1440px) ensuring 60fps with zero layout shifting.
5. **Git & Vercel Deployment:** Push to GitHub `origin main` and verify 200 OK live on Vercel.
