# AEROFOIL — Sains di Balik Daya Angkat Pesawat

An interactive, web-based slide deck (in Indonesian) about aerofoils and the aerodynamics of lift, styled as an "Aviation Blue" cockpit HUD / engineering blueprint.

## Slides
1. **Judul** — title, subtitle, and a *Mulai Presentasi* button over a live airflow background.
2. **Konsep Dasar** — what an aerofoil is, plus a real-time wind-tunnel animation (upper flow visibly faster than lower flow) with live velocity / pressure-coefficient readouts.
3. **Anatomi Aerofoil** — NACA 2412 diagram with glowing hotspots (Leading Edge, Trailing Edge, Upper/Lower Camber, Chord Line, Mean Camber Line, Max Thickness) that highlight on hover/tap.
4. **Angle of Attack & Stall** — slider-driven simulator; past ~15° the flow separates and the wake breaks into swirling turbulence. Live C<sub>L</sub>, C<sub>D</sub>, L/D and a lift-curve chart.
5. **Kesimpulan** — Bernoulli's principle, Newton's third law, the lift equation and modern-flight applications.

Navigation: on-screen Prev/Next, dots, ←/→ (also PageUp/PageDown/Space), Home/End, swipe on touch devices, `F` for fullscreen. Top progress bar and "Slide n / 5" indicator. The URL hash (`#1`–`#5`) keeps your place on reload.

## Technology
- One self-contained file: `public/index.html`
- HTML5, Tailwind CSS (CDN), vanilla JavaScript
- HTML5 Canvas airflow simulation based on potential flow around a Joukowski aerofoil (Kutta condition), with a vortex-shedding model for stall
- Inline SVG for the anatomy diagram (NACA 4-digit equations)

## Run locally
No build step. Open `public/index.html` in a browser, or serve the folder:

```bash
npx serve public
# or
netlify dev
```

## Deploy
`netlify.toml` publishes the `public/` directory. You can also drag `public/index.html` straight into Netlify Drop.

Content source: Modul 3.3 Aerofoils (A1.3/A1.4), Politeknik Negeri Batam, 2024.
