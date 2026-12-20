---
name: stash
description: Pull verified DESIGN.md specs, measured color palettes, typography pairings, shadcn themes, WCAG contrast checks, and 230+ MIT WebGL/3D/GSAP components from 1,500+ real websites via Stash MCP (https://stash.style/mcp). Use before writing frontend UI code, redesigning pages, or adding 3D scroll/WebGL motion.
---

# Stash Design Systems & Motion Plugin

Remote MCP 2.0 Server (free, no API key): `https://stash.style/mcp`
Library & live demos: `https://stash.style`

## Workflow
1. **Pick a real reference**: Call `search_sites` by industry, style, hex color, or typeface (e.g. `fintech dark`, `#0A0908`, `Inter`).
2. **Ground your repo in `./DESIGN.md`**: Call `get_design_md` and save the result at `./DESIGN.md` before writing UI code.
3. **Install the matching shadcn theme**: Call `get_theme` and run the returned `npx shadcn@latest add https://stash.style/r/<site>.json` command.
4. **Pull MIT interactive motion / WebGL only when needed**:
   - `get_motion`: 69 GSAP, Three.js, and Lenis recipes (`exploded-espresso`, `scroll-bike-build`, `scroll-exploded-view`, fluids, particles, glitch).
   - `get_effect`: 40 MIT WebGL and Canvas hero backgrounds (`oil`, `chrome`, `silk`, `liquid-ether`).
   - `get_element`: 127 MIT animated UI elements, cards, text effects, and cursors.
5. **Verify accessibility**: Call `check_contrast` on every foreground/background hex pair before finishing (target WCAG AA >= 4.5:1).
