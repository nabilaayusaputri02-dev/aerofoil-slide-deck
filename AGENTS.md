# AGENTS.md

## Architecture
- Static site, no build step. Everything lives in **`public/index.html`** (the user explicitly asked for a single file). `netlify.toml` publishes `public/`.
- Tailwind via CDN (`cdn.tailwindcss.com`) with an inline `tailwind.config` defining theme colors: `navy #0A192F`, `panel #112240`, `beam #38BDF8`, `ink #F8FAFC`, `haze #8BA3C7`. Fonts: Chakra Petch (display), IBM Plex Sans (body), JetBrains Mono (HUD readouts).
- Custom CSS in the `<style>` block: blueprint grid background, `.hud-card` (corner brackets), `.btn-hud`, slide transitions (`.slide`, `.active`, `.is-before`, `[data-reveal]` staggered with `--d`), SVG hotspot states, range slider styling.

## Script sections (inline, numbered comments)
1. **Aerodynamics core**: Joukowski map (`MU_X`, `MU_Y`, `RAD`, `BETA`), inverse map `toZeta`, `velAtZeta` (potential flow + Kutta circulation), illustrative `clOf`/`cdOf`/`severity` models. `ALPHA_CRIT = 15`.
2. **`FlowSim` class**: particle streamlines on two stacked canvases (trail canvas faded with `destination-out` so the CSS grid shows through; overlay canvas for the aerofoil and annotations). Modes: `hero`, `basic`, `aoa`. Stall = separated-wake velocity damping + shed Lamb-Oseen vortices + noise; turbulent particles render amber/red.
3. Sim instances (`hero`, `tunnel`, `aoaSim`), mapped to slide indices in `SIMS`. Only the active slide's sim animates.
4. Slide 4 controls (`setAoA`) and C<sub>L</sub>-α chart. The readout card shows the worked formula L/D = C<sub>L</sub> ÷ C<sub>D</sub> (`.frac` fractions), computed from the rounded displayed values (C<sub>L</sub> 2 dp, C<sub>D</sub> 3 dp) so the arithmetic checks out; at 0° it reads 0.25 ÷ 0.006 = 41.7 (user's reference values).
5. Slide 3 anatomy SVG generated from NACA 2412 equations; `PARTS` holds the term copy; hotspots and term buttons share `data-part`.
6. Deck navigation (`go(i)`, dots + progress bar), keyboard (ignored while a range input is focused so arrows move the slider), swipe, fullscreen, URL hash.

## Conventions
- All user-facing copy is in technical English (switched from Indonesian at the user's request). Title subtitle: "How Wing Shape Creates Lift".
- No NACA labels in visible copy (the NACA 2412 equations still drive the slide 3 SVG internally), and no slide-count text (no "SLIDE 05" stat, no "SLIDE n / N" counter; nav uses dots only).
- Keep the file self-contained (no local assets, no bundler).
- The attached source PDF is not published (training material); it is only cited on slide 5.
