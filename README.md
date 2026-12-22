Here is your **final, production-ready `index.html`**—a complete, zero-dependency, single-file portfolio with every requested feature polished and all edge cases fixed.

### Final Polish & Fixes Included
- **Zero broken placeholders or 404s**:
  - **Built-in Printable Resume Modal**: Clicking **Resume** opens a crisp, single-page resume built strictly from your verified details with a **Save / Print as PDF** button (clean A4/Letter print stylesheet). If you later add a PDF file (`./Nitin-Kumar-Resume.pdf`), just paste its path into `PROFILE_CONFIG` at the top of `<script>` and it automatically switches to direct download.
  - **Smart LinkedIn Toggle**: Add your real LinkedIn URL once in `PROFILE_CONFIG.linkedinUrl` and LinkedIn automatically appears in the Hero, Contact section, and Footer—hidden cleanly until then so visitors never hit a dead link.
- **Bug fixes from draft**:
  - Fixed avatar stacking so your portrait cleanly covers the `NK` monogram when `./assets/profile-IJGFLDHP.png` loads, and gracefully falls back to `NK` if missing.
  - Added cached-image failure handling (`complete && naturalWidth === 0`) for project cards and the 3D cylinder.
  - Added inline SVG `NK` favicon, Open Graph preview tags, dynamic `<meta name="theme-color">`, safe `localStorage` handling, toast feedback on email copy, and `Escape` / `aria-expanded` accessibility support.
- **Full Feature Set**: Dark/Light mode, live **Emerald / Blue / Purple / Gold** accent switcher, filterable Bento project grid, **3D rotating project cylinder** (drag, swipe, keyboard arrows, pause on hover), Project Detail modal, interactive **Daily Punch Analysis dashboard** (animated KPI bars, hover tooltips, live Late List search & status filter), Skills, About & Now, Timeline, and Email Message Composer.

---

### Final `index.html`

```html
<!doctype html>
<html lang="en" data-theme="dark" data-accent="emerald">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="theme-color" content="#080c13" id="metaThemeColor" />
  <meta name="description" content="Nitin Kumar — Executive, Process Coordinator & Web App Builder moving into Data & Analytics. Portfolio of live web apps, APIs, and reporting dashboards." />
  <meta property="og:title" content="Nitin Kumar | Portfolio" />
  <meta property="og:description" content="I turn messy processes into working software. Web apps, APIs, and data reporting dashboards." />
  <meta property="og:type" content="website" />
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0%25' stop-color='%232dd4bf'/%3E%3Cstop offset='100%25' stop-color='%2338bdf8'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='64' height='64' rx='16' fill='url(%23g)'/%3E%3Ctext x='50%25' y='54%25' dominant-baseline='middle' text-anchor='middle' font-family='Arial,sans-serif' font-weight='700' font-size='26' fill='%23080c13'%3ENK%3C/text%3E%3C/svg%3E" />
  <title>Nitin Kumar | Portfolio</title>

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600&family=Plus+Jakarta+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet" />

  <style>
    /* ===========================
       THEME & ACCENT TOKENS
    ============================ */
    :root {
      --font-sans: "Plus Jakarta Sans", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      --font-display: "Space Grotesk", "Plus Jakarta Sans", sans-serif;
      --font-mono: "JetBrains Mono", ui-monospace, SFMono-Regular, monospace;

      --radius-sm: 10px;
      --radius-md: 16px;
      --radius-lg: 24px;
      --radius-xl: 32px;
      --max-w: 1180px;
      --nav-h: 70px;
      --ease: cubic-bezier(0.22, 1, 0.36, 1);
    }

    [data-theme="dark"] {
      --bg: #080c13;
      --bg-elev: #0f1622;
      --bg-card: #121a28;
      --bg-card-hover: #162032;
      --bg-glass: rgba(8, 12, 19, 0.82);
      --bg-soft: rgba(255, 255, 255, 0.045);
      --text: #f1f5f9;
      --text-2: #9fb0c7;
      --text-3: #6c7f99;
      --border: rgba(148, 163, 184, 0.14);
      --border-strong: rgba(148, 163, 184, 0.28);
      --shadow: 0 24px 60px -28px rgba(0, 0, 0, 0.78);
      --grid-line: rgba(148, 163, 184, 0.06);
      --btn-bg: #f1f5f9;
      --btn-text: #080c13;
    }
    [data-theme="light"] {
      --bg: #f6f8fb;
      --bg-elev: #eef2f7;
      --bg-card: #ffffff;
      --bg-card-hover: #fbfcfe;
      --bg-glass: rgba(246, 248, 251, 0.86);
      --bg-soft: rgba(15, 23, 42, 0.04);
      --text: #0f172a;
      --text-2: #475569;
      --text-3: #64748b;
      --border: rgba(15, 23, 42, 0.10);
      --border-strong: rgba(15, 23, 42, 0.22);
      --shadow: 0 20px 50px -28px rgba(15, 23, 42, 0.18);
      --grid-line: rgba(15, 23, 42, 0.045);
      --btn-bg: #0f172a;
      --btn-text: #ffffff;
    }

    /* Accent Palettes */
    [data-theme="dark"][data-accent="emerald"] {
      --accent: #2dd4bf; --accent-2: #0d9488; --accent-grad-2: #38bdf8;
      --accent-soft: rgba(45, 212, 191, 0.13); --accent-glow: rgba(45, 212, 191, 0.26);
      --accent-border: rgba(45, 212, 191, 0.34); --accent-ink: #042f2c;
    }
    [data-theme="light"][data-accent="emerald"] {
      --accent: #0f766e; --accent-2: #0d9488; --accent-grad-2: #0284c7;
      --accent-soft: rgba(15, 118, 110, 0.10); --accent-glow: rgba(15, 118, 110, 0.18);
      --accent-border: rgba(15, 118, 110, 0.30); --accent-ink: #ffffff;
    }
    [data-theme="dark"][data-accent="blue"] {
      --accent: #60a5fa; --accent-2: #2563eb; --accent-grad-2: #22d3ee;
      --accent-soft: rgba(96, 165, 250, 0.14); --accent-glow: rgba(59, 130, 246, 0.28);
      --accent-border: rgba(96, 165, 250, 0.36); --accent-ink: #071936;
    }
    [data-theme="light"][data-accent="blue"] {
      --accent: #1d4ed8; --accent-2: #2563eb; --accent-grad-2: #0284c7;
      --accent-soft: rgba(29, 78, 216, 0.10); --accent-glow: rgba(29, 78, 216, 0.18);
      --accent-border: rgba(29, 78, 216, 0.30); --accent-ink: #ffffff;
    }
    [data-theme="dark"][data-accent="purple"] {
      --accent: #c084fc; --accent-2: #9333ea; --accent-grad-2: #f472b6;
      --accent-soft: rgba(192, 132, 252, 0.14); --accent-glow: rgba(168, 85, 247, 0.28);
      --accent-border: rgba(192, 132, 252, 0.36); --accent-ink: #24083b;
    }
    [data-theme="light"][data-accent="purple"] {
      --accent: #7e22ce; --accent-2: #9333ea; --accent-grad-2: #db2777;
      --accent-soft: rgba(126, 34, 206, 0.10); --accent-glow: rgba(126, 34, 206, 0.18);
      --accent-border: rgba(126, 34, 206, 0.30); --accent-ink: #ffffff;
    }
    [data-theme="dark"][data-accent="gold"] {
      --accent: #fbbf24; --accent-2: #d97706; --accent-grad-2: #fb923c;
      --accent-soft: rgba(251, 191, 36, 0.14); --accent-glow: rgba(245, 158, 11, 0.26);
      --accent-border: rgba(251, 191, 36, 0.36); --accent-ink: #2c1a03;
    }
    [data-theme="light"][data-accent="gold"] {
      --accent: #b45309; --accent-2: #d97706; --accent-grad-2: #ea580c;
      --accent-soft: rgba(180, 83, 9, 0.10); --accent-glow: rgba(180, 83, 9, 0.18);
      --accent-border: rgba(180, 83, 9, 0.30); --accent-ink: #ffffff;
    }

    /* ===========================
       BASE RESET
    ============================ */
    *, *::before, *::after { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: var(--font-sans);
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
      transition: background 0.3s ease, color 0.3s ease;
      overflow-x: hidden;
    }
    img { max-width: 100%; display: block; }
    a { color: inherit; }
    button { font: inherit; color: inherit; cursor: pointer; }
    :focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
    ::selection { background: var(--accent-soft); color: var(--accent); }
    [hidden] { display: none !important; }

    .bg-mesh {
      position: fixed;
      inset: 0;
      z-index: -1;
      pointer-events: none;
      background-image:
        radial-gradient(60% 45% at 85% -5%, var(--accent-glow), transparent 65%),
        radial-gradient(45% 40% at 8% 12%, var(--accent-soft), transparent 65%),
        linear-gradient(to right, var(--grid-line) 1px, transparent 1px),
        linear-gradient(to bottom, var(--grid-line) 1px, transparent 1px);
      background-size: auto, auto, 56px 56px, 56px 56px;
    }

    .scroll-bar {
      position: fixed;
      top: 0;
      left: 0;
      height: 2.5px;
      width: 0%;
      background: linear-gradient(90deg, var(--accent), var(--accent-grad-2));
      z-index: 110;
      transition: width 0.08s linear;
    }

    .container {
      width: 100%;
      max-width: var(--max-w);
      margin: 0 auto;
      padding: 0 clamp(16px, 4vw, 36px);
    }

    /* ===========================
       NAVBAR
    ============================ */
    .nav {
      position: sticky;
      top: 0;
      z-index: 60;
      height: var(--nav-h);
      background: var(--bg-glass);
      backdrop-filter: blur(14px) saturate(140%);
      -webkit-backdrop-filter: blur(14px) saturate(140%);
      border-bottom: 1px solid var(--border);
    }
    .nav-inner {
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }
    .brand {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      text-decoration: none;
      font-weight: 700;
      font-family: var(--font-display);
      letter-spacing: -0.02em;
      font-size: 15.5px;
      flex: none;
    }
    .brand-mark {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      display: grid;
      place-items: center;
      font-size: 12px;
      font-family: var(--font-mono);
      font-weight: 600;
      color: var(--accent-ink);
      background: linear-gradient(135deg, var(--accent), var(--accent-grad-2));
      box-shadow: 0 6px 18px -6px var(--accent-glow);
    }
    .nav-links {
      display: none;
      align-items: center;
      gap: 2px;
      padding: 4px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--bg-soft);
    }
    .nav-link {
      padding: 7px 13px;
      border-radius: 999px;
      text-decoration: none;
      font-size: 12.5px;
      font-weight: 500;
      color: var(--text-2);
      white-space: nowrap;
      transition: color 0.2s ease, background 0.2s ease;
    }
    .nav-link:hover { color: var(--text); }
    .nav-link.active {
      color: var(--text);
      background: var(--bg-card);
      box-shadow: 0 1px 4px rgba(0, 0, 0, 0.16);
    }
    .nav-actions {
      display: flex;
      align-items: center;
      gap: 7px;
      flex: none;
    }

    .accent-picker {
      display: flex;
      align-items: center;
      gap: 5px;
      padding: 5px 7px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--bg-soft);
    }
    .swatch {
      width: 15px;
      height: 15px;
      border-radius: 50%;
      border: 2px solid transparent;
      padding: 0;
      transition: transform 0.2s ease;
    }
    .swatch:hover { transform: scale(1.18); }
    .swatch.active { border-color: var(--text); transform: scale(1.12); }
    .swatch[data-set-accent="emerald"] { background: #14b8a6; }
    .swatch[data-set-accent="blue"] { background: #3b82f6; }
    .swatch[data-set-accent="purple"] { background: #a855f7; }
    .swatch[data-set-accent="gold"] { background: #f59e0b; }

    .icon-btn {
      width: 36px;
      height: 36px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--bg-soft);
      display: grid;
      place-items: center;
      transition: border-color 0.2s ease, background 0.2s ease, transform 0.2s ease;
    }
    .icon-btn:hover {
      border-color: var(--border-strong);
      background: var(--bg-card);
      transform: translateY(-1px);
    }
    .nav-cta {
      display: none;
      align-items: center;
      gap: 6px;
      height: 36px;
      padding: 0 14px;
      border-radius: 10px;
      border: 0;
      background: var(--btn-bg);
      color: var(--btn-text);
      text-decoration: none;
      font-size: 12.5px;
      font-weight: 600;
      white-space: nowrap;
      transition: transform 0.2s var(--ease), opacity 0.2s ease;
    }
    .nav-cta:hover { transform: translateY(-1px); opacity: 0.92; }

    .mobile-toggle { display: grid; }
    .mobile-drawer {
      display: none;
      position: fixed;
      inset: var(--nav-h) 0 0 0;
      z-index: 55;
      background: var(--bg);
      padding: 20px clamp(16px, 4vw, 36px);
      flex-direction: column;
      gap: 10px;
      border-top: 1px solid var(--border);
      overflow-y: auto;
    }
    .mobile-drawer.open { display: flex; }
    .mobile-drawer a, .mobile-drawer button.drawer-btn {
      width: 100%;
      padding: 14px 16px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: var(--bg-card);
      text-decoration: none;
      font-weight: 600;
      font-size: 15px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      text-align: left;
    }
    @media (min-width: 960px) {
      .nav-links { display: flex; }
      .nav-cta { display: inline-flex; }
      .mobile-toggle { display: none; }
    }
    @media (max-width: 480px) {
      .brand-name { display: none; }
      .swatch { width: 13px; height: 13px; }
      .accent-picker { gap: 4px; padding: 5px 6px; }
      .icon-btn { width: 34px; height: 34px; }
    }

    /* ===========================
       BUTTONS & CHIPS
    ============================ */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      height: 44px;
      padding: 0 20px;
      border-radius: 12px;
      border: 1px solid transparent;
      font-size: 13.5px;
      font-weight: 600;
      text-decoration: none;
      white-space: nowrap;
      transition: transform 0.22s var(--ease), box-shadow 0.22s ease, background 0.22s ease, border-color 0.22s ease;
    }
    .btn:active { transform: translateY(0); }
    .btn-primary {
      background: var(--btn-bg);
      color: var(--btn-text);
      box-shadow: 0 12px 26px -14px var(--accent-glow);
    }
    .btn-primary:hover { transform: translateY(-2px); opacity: 0.94; }
    .btn-accent {
      background: var(--accent);
      color: var(--accent-ink);
      box-shadow: 0 10px 24px -12px var(--accent-glow);
    }
    .btn-accent:hover { transform: translateY(-2px); filter: brightness(1.06); }
    .btn-ghost {
      background: var(--bg-soft);
      border-color: var(--border);
      color: var(--text);
    }
    .btn-ghost:hover {
      border-color: var(--border-strong);
      background: var(--bg-card);
      transform: translateY(-2px);
    }

    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 9px;
      padding: 6px 14px;
      border-radius: 999px;
      border: 1px solid var(--accent-border);
      background: var(--accent-soft);
      color: var(--accent);
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 500;
      letter-spacing: 0.04em;
      text-transform: uppercase;
    }
    .pulse-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--accent);
      box-shadow: 0 0 0 0 var(--accent-glow);
      animation: pulse 2.4s infinite;
    }
    @keyframes pulse {
      0% { box-shadow: 0 0 0 0 var(--accent-glow); }
      70% { box-shadow: 0 0 0 9px transparent; }
      100% { box-shadow: 0 0 0 0 transparent; }
    }

    /* ===========================
       HERO
    ============================ */
    .hero {
      padding: clamp(34px, 6vw, 68px) 0 clamp(28px, 5vw, 52px);
    }
    .hero-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 24px;
      align-items: stretch;
    }
    @media (min-width: 920px) {
      .hero-grid {
        grid-template-columns: minmax(0, 1.35fr) minmax(310px, 0.85fr);
        gap: 30px;
      }
    }
    .hero-main {
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: clamp(24px, 4vw, 46px);
      border-radius: var(--radius-xl);
      background: var(--bg-card);
      border: 1px solid var(--border);
      box-shadow: var(--shadow);
      position: relative;
      overflow: hidden;
    }
    .hero-main::after {
      content: "";
      position: absolute;
      top: -90px;
      right: -90px;
      width: 280px;
      height: 280px;
      border-radius: 50%;
      background: radial-gradient(circle, var(--accent-glow), transparent 68%);
      pointer-events: none;
    }
    .hero-main > * { position: relative; z-index: 1; }
    .hero-meta-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px 16px;
      margin-bottom: 22px;
    }
    .hero-loc {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 13px;
      color: var(--text-2);
    }
    .hero-title {
      margin: 0;
      font-family: var(--font-display);
      font-size: clamp(38px, 6.4vw, 66px);
      line-height: 1.02;
      letter-spacing: -0.04em;
      font-weight: 700;
    }
    .gradient-text {
      background: linear-gradient(115deg, var(--accent) 10%, var(--accent-grad-2) 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }
    .hero-tagline {
      margin: 14px 0 0;
      font-family: var(--font-display);
      font-size: clamp(19px, 2.5vw, 24px);
      line-height: 1.3;
      letter-spacing: -0.02em;
      color: var(--text);
      font-weight: 500;
    }
    .hero-lede {
      margin: 14px 0 0;
      max-width: 56ch;
      font-size: 15.5px;
      color: var(--text-2);
      line-height: 1.68;
    }
    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 26px;
    }
    .hero-socials {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      margin-top: 22px;
      padding-top: 20px;
      border-top: 1px solid var(--border);
    }
    .social-chip {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 7px 13px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--bg-soft);
      text-decoration: none;
      font-size: 12.5px;
      font-weight: 500;
      color: var(--text-2);
      transition: all 0.2s ease;
    }
    .social-chip:hover {
      color: var(--accent);
      border-color: var(--accent-border);
      background: var(--accent-soft);
      transform: translateY(-1px);
    }

    /* Hero Side Card */
    .hero-side {
      display: flex;
      flex-direction: column;
      gap: 14px;
    }
    .profile-card {
      flex: 1;
      padding: 24px;
      border-radius: var(--radius-xl);
      background: var(--bg-card);
      border: 1px solid var(--border);
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      gap: 18px;
    }
    .profile-top {
      display: flex;
      align-items: center;
      gap: 15px;
    }
    /* Fixed absolute overlay so photo cleanly covers NK fallback */
    .avatar {
      position: relative;
      width: 78px;
      height: 78px;
      border-radius: 20px;
      overflow: hidden;
      flex: none;
      border: 2px solid var(--accent-border);
      background: linear-gradient(135deg, var(--bg-elev), var(--bg));
      display: grid;
      place-items: center;
      box-shadow: 0 12px 26px -12px rgba(0, 0, 0, 0.55);
    }
    .avatar img {
      position: absolute;
      inset: 0;
      z-index: 2;
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: 50% 25%;
    }
    .avatar-fallback {
      position: relative;
      z-index: 1;
      font-family: var(--font-display);
      font-size: 25px;
      font-weight: 700;
      color: var(--accent);
      letter-spacing: 0.04em;
    }
    .profile-id h2 { margin: 0; font-family: var(--font-display); font-size: 20px; letter-spacing: -0.02em; }
    .profile-id p { margin: 3px 0 0; font-size: 13px; color: var(--text-2); }
    .profile-list { margin: 0; padding: 0; list-style: none; display: grid; gap: 9px; }
    .profile-list li {
      padding: 11px 14px;
      border-radius: var(--radius-sm);
      background: var(--bg-soft);
      border: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      gap: 2px;
    }
    .profile-list span {
      font-family: var(--font-mono);
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--text-3);
    }
    .profile-list strong { font-size: 13px; font-weight: 600; color: var(--text); }

    .stats-strip { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
    .stat-tile {
      padding: 16px 18px;
      border-radius: var(--radius-md);
      background: var(--bg-card);
      border: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      gap: 3px;
    }
    .stat-num {
      font-family: var(--font-display);
      font-size: 29px;
      font-weight: 700;
      line-height: 1.05;
      letter-spacing: -0.03em;
      color: var(--text);
    }
    .stat-num.accent { color: var(--accent); }
    .stat-label {
      font-family: var(--font-mono);
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--text-3);
    }

    /* ===========================
       SECTIONS
    ============================ */
    section.sec {
      padding: clamp(50px, 6.5vw, 84px) 0;
      border-top: 1px solid var(--border);
      scroll-margin-top: var(--nav-h);
    }
    .sec-head { display: flex; flex-direction: column; gap: 10px; margin-bottom: 28px; }
    .sec-head-row {
      display: flex;
      flex-wrap: wrap;
      align-items: flex-end;
      justify-content: space-between;
      gap: 18px;
      margin-bottom: 28px;
    }
    .sec-kicker {
      font-family: var(--font-mono);
      font-size: 11.5px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: var(--accent);
      margin: 0;
    }
    .sec-title {
      margin: 0;
      font-family: var(--font-display);
      font-size: clamp(28px, 4.2vw, 42px);
      line-height: 1.08;
      letter-spacing: -0.03em;
      font-weight: 700;
    }
    .sec-lede { margin: 4px 0 0; max-width: 62ch; font-size: 15px; color: var(--text-2); }

    /* ===========================
       FILTERABLE BENTO PROJECTS
    ============================ */
    .filter-bar { display: flex; flex-wrap: wrap; gap: 8px; }
    .filter-btn {
      padding: 8px 15px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--bg-soft);
      color: var(--text-2);
      font-size: 12.5px;
      font-weight: 600;
      transition: all 0.2s ease;
    }
    .filter-btn:hover { color: var(--text); border-color: var(--border-strong); }
    .filter-btn.active {
      background: var(--accent);
      color: var(--accent-ink);
      border-color: var(--accent);
    }

    .projects-grid { display: grid; grid-template-columns: 1fr; gap: 20px; }
    @media (min-width: 720px) { .projects-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
    @media (min-width: 1024px) {
      .projects-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
      .project-card.featured {
        grid-column: span 2;
        display: grid;
        grid-template-columns: 1.08fr 1fr;
      }
    }

    .project-card {
      display: flex;
      flex-direction: column;
      border-radius: var(--radius-lg);
      background: var(--bg-card);
      border: 1px solid var(--border);
      overflow: hidden;
      transition: transform 0.3s var(--ease), border-color 0.25s ease, box-shadow 0.3s ease;
      cursor: pointer;
    }
    .project-card:hover {
      transform: translateY(-5px);
      border-color: var(--accent-border);
      background: var(--bg-card-hover);
      box-shadow: var(--shadow);
    }
    .project-card.hidden { display: none; }

    .project-media {
      position: relative;
      aspect-ratio: 16 / 10;
      background: #0d1420;
      overflow: hidden;
    }
    @media (min-width: 1024px) {
      .project-card.featured .project-media { aspect-ratio: auto; min-height: 290px; }
    }
    .project-media img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: 50% 0%;
      transition: transform 0.55s var(--ease);
    }
    .project-card:hover .project-media img { transform: scale(1.05); }

    .mock-preview {
      width: 100%;
      height: 100%;
      padding: 18px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      color: #f8fafc;
    }
    .mock-badge {
      align-self: flex-start;
      max-width: calc(100% - 48px);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      font-family: var(--font-mono);
      font-size: 9.5px;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      padding: 4px 9px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.18);
      backdrop-filter: blur(6px);
    }
    .mock-title { font-family: var(--font-display); font-size: 19px; font-weight: 700; letter-spacing: -0.02em; margin: 0; }
    .mock-sub { font-size: 11.5px; opacity: 0.82; margin: 3px 0 0; }
    .mock-ui-bars { display: flex; align-items: flex-end; gap: 6px; height: 54px; margin-top: 10px; }
    .mock-ui-bars i {
      flex: 1;
      border-radius: 4px 4px 2px 2px;
      background: linear-gradient(180deg, var(--accent), rgba(255, 255, 255, 0.12));
      display: block;
    }

    .media-overlay {
      position: absolute;
      inset: 0;
      pointer-events: none;
      background: linear-gradient(to top, rgba(8, 12, 19, 0.6), transparent 55%);
    }
    .card-num {
      position: absolute;
      top: 12px;
      right: 12px;
      font-family: var(--font-mono);
      font-size: 10.5px;
      font-weight: 600;
      padding: 4px 9px;
      border-radius: 999px;
      background: rgba(8, 12, 19, 0.72);
      color: #f8fafc;
      border: 1px solid rgba(255, 255, 255, 0.18);
      backdrop-filter: blur(6px);
    }
    .card-cat-chip {
      position: absolute;
      top: 12px;
      left: 12px;
      font-family: var(--font-mono);
      font-size: 10px;
      font-weight: 600;
      padding: 4px 9px;
      border-radius: 999px;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      backdrop-filter: blur(6px);
    }
    .chip-live { background: rgba(16, 185, 129, 0.24); color: #6ee7b7; border: 1px solid rgba(110, 231, 183, 0.35); }
    .chip-code { background: rgba(56, 189, 248, 0.22); color: #7dd3fc; border: 1px solid rgba(125, 211, 252, 0.35); }
    .chip-data { background: rgba(245, 158, 11, 0.22); color: #fcd34d; border: 1px solid rgba(252, 211, 77, 0.35); }

    .project-body { padding: 20px 22px 22px; display: flex; flex-direction: column; gap: 10px; flex: 1; }
    .project-body h3 { margin: 0; font-family: var(--font-display); font-size: 18.5px; line-height: 1.25; letter-spacing: -0.02em; }
    .project-card.featured .project-body h3 { font-size: 22px; }
    .project-desc { margin: 0; font-size: 13.5px; color: var(--text-2); line-height: 1.6; }
    .project-result { display: inline-flex; align-items: center; gap: 7px; font-size: 12px; font-weight: 600; color: var(--accent); margin: 2px 0 0; }
    .project-result::before { content: ""; width: 6px; height: 6px; border-radius: 50%; background: currentColor; flex: none; }
    .tag-row { display: flex; flex-wrap: wrap; gap: 6px; margin: 4px 0 0; padding: 0; list-style: none; }
    .tag-row li {
      font-family: var(--font-mono);
      font-size: 10px;
      padding: 3px 8px;
      border-radius: 6px;
      background: var(--bg-soft);
      border: 1px solid var(--border);
      color: var(--text-2);
    }
    .project-foot {
      margin-top: auto;
      padding-top: 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      border-top: 1px solid var(--border);
    }
    .project-link {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 13px;
      font-weight: 600;
      text-decoration: none;
      color: var(--text);
      transition: color 0.2s ease;
    }
    .project-link:hover { color: var(--accent); }
    .details-hint { font-family: var(--font-mono); font-size: 10.5px; color: var(--text-3); }

    /* ===========================
       3D ROTATING PROJECT CYLINDER
    ============================ */
    .orbit {
      --orbit-w: 204px;
      --orbit-h: 266px;
      --orbit-step: 45deg;
      --orbit-r: calc(var(--orbit-w) * 1.3037);
      margin-top: 6px;
      outline: none;
    }
    @media (min-width: 560px) { .orbit { --orbit-w: 242px; --orbit-h: 294px; } }
    @media (min-width: 920px) { .orbit { --orbit-w: 292px; --orbit-h: 332px; } }
    .orbit-viewport { position: relative; overflow: hidden; border-radius: var(--radius-xl); padding: 12px 0 8px; }
    .orbit-stage {
      position: relative;
      height: calc(var(--orbit-h) + 52px);
      perspective: 1150px;
      perspective-origin: 50% 50%;
      touch-action: pan-y;
      cursor: grab;
      user-select: none;
      -webkit-user-select: none;
    }
    .orbit-stage:active { cursor: grabbing; }
    .orbit-ring, .orbit-spin { position: absolute; inset: 0; transform-style: preserve-3d; }
    .orbit-ring { transform: translateZ(calc(-1 * var(--orbit-r))); z-index: 1; }
    .orbit-item {
      position: absolute;
      top: 50%;
      left: 50%;
      width: var(--orbit-w);
      height: var(--orbit-h);
      margin-top: calc(var(--orbit-h) * -0.5);
      margin-left: calc(var(--orbit-w) * -0.5);
      transform-style: preserve-3d;
      transform: rotateY(calc(var(--orbit-i) * var(--orbit-step))) translateZ(var(--orbit-r));
      will-change: opacity;
    }
    .orbit-card {
      display: flex;
      flex-direction: column;
      width: 100%;
      height: 100%;
      border-radius: 20px;
      overflow: hidden;
      background: var(--bg-card);
      border: 1px solid var(--border-strong);
      box-shadow: var(--shadow);
      color: var(--text);
      text-decoration: none;
      transition: border-color 0.25s ease, box-shadow 0.25s ease;
    }
    .orbit-card:hover { border-color: var(--accent); box-shadow: 0 24px 54px -22px var(--accent-glow); }
    .orbit-media {
      position: relative;
      aspect-ratio: 16 / 10;
      margin: 7px 7px 0;
      border-radius: 14px;
      overflow: hidden;
      background: #0d1420;
      flex: none;
    }
    .orbit-media img { width: 100%; height: 100%; object-fit: cover; object-position: 50% 0%; -webkit-user-drag: none; }
    .orbit-media .mock-preview { padding: 11px 12px; }
    .orbit-media .mock-title { font-size: 14.5px; }
    .orbit-media .mock-sub { font-size: 10px; }
    .orbit-media .mock-ui-bars { height: 28px; margin-top: 6px; }
    .orbit-num {
      position: absolute;
      top: 8px;
      right: 8px;
      padding: 2px 7px;
      border-radius: 999px;
      background: rgba(8, 12, 19, 0.8);
      color: #fff;
      font-family: var(--font-mono);
      font-size: 9.5px;
      font-weight: 600;
      border: 1px solid rgba(255, 255, 255, 0.18);
    }
    .orbit-body { flex: 1; display: flex; flex-direction: column; gap: 6px; padding: 13px 15px 15px; min-height: 0; }
    .orbit-name { font-family: var(--font-display); font-size: 16.5px; font-weight: 700; line-height: 1.18; letter-spacing: -0.02em; }
    .orbit-blurb {
      font-size: 12px;
      line-height: 1.48;
      color: var(--text-2);
      display: -webkit-box;
      -webkit-line-clamp: 3;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }
    .orbit-tag {
      align-self: flex-start;
      margin-top: auto;
      padding: 3px 9px;
      border-radius: 999px;
      font-family: var(--font-mono);
      font-size: 9.5px;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      border: 1px solid var(--accent-border);
      background: var(--accent-soft);
      color: var(--accent);
    }
    .orbit-fade {
      position: absolute;
      inset: 0;
      z-index: 2;
      pointer-events: none;
      background: linear-gradient(90deg, var(--bg) 0%, transparent 14%, transparent 86%, var(--bg) 100%);
    }
    .orbit-bar { display: flex; align-items: center; justify-content: center; gap: 14px; margin-top: 12px; }
    .orbit-arrow {
      width: 44px;
      height: 44px;
      border-radius: 999px;
      border: 1px solid var(--border-strong);
      background: var(--bg-card);
      color: var(--text);
      font-size: 16px;
      display: grid;
      place-items: center;
      transition: all 0.2s ease;
    }
    .orbit-arrow:hover { background: var(--accent); border-color: var(--accent); color: var(--accent-ink); transform: scale(1.05); }
    .orbit-count {
      margin: 0;
      display: flex;
      align-items: center;
      gap: 8px;
      font-family: var(--font-mono);
      font-size: 11.5px;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--text-2);
    }
    .orbit-count b { color: var(--text); }
    .orbit-now { color: var(--accent); max-width: 18ch; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
    .orbit-hint { text-align: center; margin: 8px 0 0; font-family: var(--font-mono); font-size: 11px; color: var(--text-3); }

    /* ===========================
       DASHBOARD SECTION
    ============================ */
    .dash-shell {
      border-radius: var(--radius-xl);
      padding: clamp(18px, 3.2vw, 30px);
      background: linear-gradient(155deg, #0d1522 0%, #090e17 65%, #070b12 100%);
      border: 1px solid rgba(148, 163, 184, 0.18);
      color: #f1f5f9;
      box-shadow: 0 30px 70px -30px rgba(0, 0, 0, 0.72);
      position: relative;
      overflow: hidden;
    }
    .dash-shell::before {
      content: "";
      position: absolute;
      inset: 0;
      pointer-events: none;
      background:
        radial-gradient(50% 60% at 92% 0%, var(--accent-glow), transparent 60%),
        radial-gradient(45% 55% at 5% 100%, rgba(251, 113, 133, 0.08), transparent 60%);
    }
    .dash-shell > * { position: relative; z-index: 1; }
    .dash-top {
      display: flex;
      flex-wrap: wrap;
      align-items: flex-start;
      justify-content: space-between;
      gap: 14px;
      padding-bottom: 20px;
      border-bottom: 1px solid rgba(148, 163, 184, 0.14);
    }
    .dash-top h3 { margin: 0; font-family: var(--font-display); font-size: 22px; letter-spacing: -0.02em; }
    .dash-top p { margin: 4px 0 0; font-family: var(--font-mono); font-size: 11.5px; color: #94a3b8; }
    .sample-chip {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 6px 12px;
      border-radius: 999px;
      background: var(--accent-soft);
      border: 1px solid var(--accent-border);
      color: var(--accent);
      font-family: var(--font-mono);
      font-size: 10.5px;
      font-weight: 600;
      letter-spacing: 0.1em;
      text-transform: uppercase;
    }
    .sample-chip::before { content: ""; width: 6px; height: 6px; border-radius: 50%; background: var(--accent); }

    .kpi-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; margin-top: 20px; }
    @media (min-width: 820px) { .kpi-grid { grid-template-columns: repeat(5, minmax(0, 1fr)); } }
    .kpi-card {
      padding: 15px 16px;
      border-radius: 14px;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(148, 163, 184, 0.14);
    }
    .kpi-label { margin: 0; font-family: var(--font-mono); font-size: 10px; letter-spacing: 0.09em; text-transform: uppercase; color: #94a3b8; }
    .kpi-value { margin: 8px 0 0; font-family: var(--font-display); font-size: 28px; font-weight: 700; line-height: 1; font-variant-numeric: tabular-nums; color: #fff; }
    .kpi-sub { margin: 6px 0 0; font-size: 11px; color: #64748b; display: flex; justify-content: space-between; gap: 6px; }
    .kpi-sub b { color: #94a3b8; font-weight: 600; }
    .kpi-bar { margin-top: 10px; height: 4px; border-radius: 999px; background: rgba(255, 255, 255, 0.08); overflow: hidden; }
    .kpi-bar span { display: block; height: 100%; width: 0; border-radius: 999px; background: linear-gradient(90deg, var(--accent-2), var(--accent)); transition: width 1.1s var(--ease); }
    .kpi-bar.warn span { background: linear-gradient(90deg, #be123c, #fb7185); }
    .kpi-bar.muted span { background: linear-gradient(90deg, #64748b, #94a3b8); }

    .charts-grid { display: grid; grid-template-columns: 1fr; gap: 14px; margin-top: 14px; }
    @media (min-width: 820px) {
      .charts-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .chart-wide { grid-column: 1 / -1; }
    }
    .chart-box { padding: 18px 20px; border-radius: 16px; background: rgba(255, 255, 255, 0.032); border: 1px solid rgba(148, 163, 184, 0.12); }
    .chart-head { display: flex; flex-wrap: wrap; align-items: baseline; justify-content: space-between; gap: 8px; margin-bottom: 14px; }
    .chart-head h4 { margin: 0; font-size: 13.5px; font-weight: 600; color: #f8fafc; }
    .chart-head span { font-family: var(--font-mono); font-size: 11px; color: #64748b; }

    .bars-wrap { display: grid; grid-template-columns: repeat(7, minmax(0, 1fr)); gap: clamp(6px, 1.5vw, 14px); height: 190px; align-items: end; padding-top: 26px; }
    .bar-col { position: relative; height: 100%; display: flex; flex-direction: column; justify-content: flex-end; align-items: center; gap: 8px; }
    .bar-track { width: 100%; flex: 1; display: flex; align-items: flex-end; position: relative; }
    .bar-fill { width: 100%; border-radius: 6px 6px 2px 2px; background: linear-gradient(180deg, var(--accent), var(--accent-2)); transform: scaleY(0); transform-origin: bottom; transition: transform 0.9s var(--ease), filter 0.2s ease; }
    .dash-shell.in-view .bar-fill { transform: scaleY(1); }
    .bar-col.is-late .bar-fill { background: linear-gradient(180deg, #fb7185, #9f1239); }
    .bar-col:hover .bar-fill { filter: brightness(1.18); }
    .bar-val { position: absolute; left: 0; right: 0; bottom: calc(var(--bh) + 6px); text-align: center; font-family: var(--font-mono); font-size: 10px; color: #cbd5e1; }
    .bar-lbl { font-family: var(--font-mono); font-size: 10px; color: #64748b; }
    .bar-col.is-late .bar-lbl { color: #fda4af; }
    .bar-tip {
      position: absolute;
      top: -10px;
      left: 50%;
      transform: translate(-50%, -8px);
      padding: 5px 9px;
      border-radius: 8px;
      background: #020617;
      border: 1px solid rgba(148, 163, 184, 0.3);
      font-family: var(--font-mono);
      font-size: 10px;
      white-space: nowrap;
      color: #f8fafc;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.18s ease, transform 0.18s ease;
      z-index: 5;
    }
    .bar-col:hover .bar-tip { opacity: 1; transform: translate(-50%, -14px); }

    .trend-meta { display: flex; align-items: baseline; gap: 8px; margin-bottom: 6px; }
    .trend-meta strong { font-family: var(--font-display); font-size: 28px; line-height: 1; color: #fff; }
    .trend-meta span { font-family: var(--font-mono); font-size: 11px; color: var(--accent); }
    .trend-svg { width: 100%; height: auto; display: block; }
    .trend-path { stroke-dasharray: 100; stroke-dashoffset: 100; transition: stroke-dashoffset 1.4s var(--ease); }
    .dash-shell.in-view .trend-path { stroke-dashoffset: 0; }
    .trend-axis { display: flex; justify-content: space-between; font-family: var(--font-mono); font-size: 10px; color: #64748b; margin-top: 6px; }

    .site-list { margin: 0; padding: 0; list-style: none; display: grid; gap: 12px; }
    .site-list li { display: grid; grid-template-columns: 64px minmax(0, 1fr) 44px; align-items: center; gap: 10px; font-size: 12.5px; }
    .site-track { height: 8px; border-radius: 999px; background: rgba(255, 255, 255, 0.08); overflow: hidden; }
    .site-fill { display: block; height: 100%; width: 0; border-radius: 999px; background: linear-gradient(90deg, var(--accent-2), var(--accent)); transition: width 1s var(--ease); }
    .site-val { text-align: right; font-family: var(--font-mono); font-size: 11.5px; color: #cbd5e1; }

    .late-controls { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; }
    .late-search {
      flex: 1;
      min-width: 140px;
      padding: 7px 11px;
      border-radius: 8px;
      border: 1px solid rgba(148, 163, 184, 0.2);
      background: rgba(255, 255, 255, 0.04);
      color: #f8fafc;
      font-size: 12px;
      font-family: var(--font-mono);
      outline: none;
    }
    .late-search:focus { border-color: var(--accent); }
    .mini-filter {
      padding: 6px 10px;
      border-radius: 8px;
      border: 1px solid rgba(148, 163, 184, 0.2);
      background: transparent;
      color: #94a3b8;
      font-size: 11px;
      font-weight: 600;
    }
    .mini-filter.active { background: var(--accent-soft); border-color: var(--accent-border); color: var(--accent); }
    .late-table { margin: 0; padding: 0; list-style: none; }
    .late-table li {
      display: grid;
      grid-template-columns: 70px 70px minmax(0, 1fr);
      align-items: center;
      gap: 10px;
      padding: 9px 0;
      border-top: 1px solid rgba(148, 163, 184, 0.10);
      font-family: var(--font-mono);
      font-size: 12px;
    }
    .late-table li:first-child { border-top: 0; }
    .late-badge {
      justify-self: end;
      padding: 2px 9px;
      border-radius: 999px;
      font-size: 10px;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      border: 1px solid rgba(251, 191, 36, 0.35);
      color: #fde68a;
      background: rgba(245, 158, 11, 0.12);
    }
    .late-badge.strong { border-color: rgba(251, 113, 133, 0.45); color: #fda4af; background: rgba(251, 113, 133, 0.14); }
    .late-empty { padding: 14px 0; font-size: 12px; color: #64748b; text-align: center; }

    .how-list { margin: 0; padding: 0; list-style: none; display: grid; gap: 12px; }
    .how-list li { display: grid; grid-template-columns: 32px minmax(0, 1fr); gap: 12px; align-items: start; font-size: 13px; color: #cbd5e1; line-height: 1.55; }
    .how-num {
      width: 28px; height: 28px; border-radius: 8px; display: grid; place-items: center;
      font-family: var(--font-mono); font-size: 11px; font-weight: 600;
      color: var(--accent); background: var(--accent-soft); border: 1px solid var(--accent-border);
    }
    .dash-foot { margin: 18px 0 0; font-family: var(--font-mono); font-size: 11px; color: #64748b; }

    /* ===========================
       SKILLS, ABOUT, TIMELINE
    ============================ */
    .skills-grid { display: grid; grid-template-columns: 1fr; gap: 18px; }
    @media (min-width: 780px) { .skills-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); } }
    .skill-card {
      padding: 26px; border-radius: var(--radius-lg); background: var(--bg-card); border: 1px solid var(--border);
      display: flex; flex-direction: column; gap: 12px; transition: transform 0.25s var(--ease), border-color 0.25s ease;
    }
    .skill-card:hover { transform: translateY(-4px); border-color: var(--accent-border); }
    .skill-icon {
      width: 44px; height: 44px; border-radius: 12px; display: grid; place-items: center;
      background: var(--accent-soft); color: var(--accent); border: 1px solid var(--accent-border);
    }
    .skill-label { margin: 4px 0 0; font-family: var(--font-mono); font-size: 10.5px; text-transform: uppercase; letter-spacing: 0.12em; color: var(--accent); }
    .skill-card h3 { margin: 0; font-family: var(--font-display); font-size: 21px; letter-spacing: -0.02em; }
    .skill-card p.desc { margin: 0; font-size: 14px; color: var(--text-2); }
    .skill-card .tag-row { margin-top: auto; padding-top: 8px; }

    .about-grid { display: grid; grid-template-columns: 1fr; gap: 20px; }
    @media (min-width: 860px) { .about-grid { grid-template-columns: 1.2fr 0.8fr; } }
    .bento-box { padding: clamp(22px, 3vw, 30px); border-radius: var(--radius-lg); background: var(--bg-card); border: 1px solid var(--border); }
    .bento-box h3 { margin: 0 0 12px; font-family: var(--font-display); font-size: 21px; letter-spacing: -0.02em; }
    .bento-box p { margin: 0 0 14px; font-size: 14.5px; color: var(--text-2); line-height: 1.7; }
    .facts-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 10px; margin-top: 18px; }
    .fact-item { padding: 13px 15px; border-radius: var(--radius-sm); background: var(--bg-soft); border: 1px solid var(--border); }
    .fact-item span { display: block; font-family: var(--font-mono); font-size: 10px; text-transform: uppercase; letter-spacing: 0.1em; color: var(--text-3); }
    .fact-item strong { display: block; margin-top: 4px; font-size: 13.5px; font-weight: 600; color: var(--text); word-break: break-word; }

    .now-list { display: grid; gap: 12px; margin-top: 10px; }
    .now-item { padding: 15px 16px; border-radius: var(--radius-sm); background: var(--bg-soft); border: 1px solid var(--border); border-left: 3px solid var(--accent); }
    .now-item span { font-family: var(--font-mono); font-size: 10px; font-weight: 600; text-transform: uppercase; letter-spacing: 0.12em; color: var(--accent); }
    .now-item p { margin: 5px 0 0; font-size: 13.5px; color: var(--text); line-height: 1.55; }

    .timeline { margin: 0; padding: 0 0 0 26px; list-style: none; position: relative; display: grid; gap: 20px; }
    .timeline::before { content: ""; position: absolute; left: 7px; top: 10px; bottom: 10px; width: 2px; background: linear-gradient(180deg, var(--accent), var(--border)); }
    .timeline li { position: relative; padding: 20px 24px; border-radius: var(--radius-md); background: var(--bg-card); border: 1px solid var(--border); }
    .timeline li::before {
      content: ""; position: absolute; left: -25px; top: 26px; width: 14px; height: 14px;
      border-radius: 50%; background: var(--bg); border: 3px solid var(--accent); box-shadow: 0 0 0 5px var(--accent-soft);
    }
    .tl-when { font-family: var(--font-mono); font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: 0.1em; color: var(--accent); margin: 0 0 6px; }
    .timeline h3 { margin: 0; font-family: var(--font-display); font-size: 19px; letter-spacing: -0.02em; }
    .tl-where { margin: 4px 0 0; font-size: 13.5px; font-weight: 600; color: var(--text-2); }
    .tl-note { margin: 8px 0 0; font-size: 14px; color: var(--text-2); }

    /* ===========================
       CONTACT
    ============================ */
    .contact-shell {
      display: grid; grid-template-columns: 1fr; gap: 24px;
      padding: clamp(24px, 4vw, 44px); border-radius: var(--radius-xl);
      background: var(--bg-card); border: 1px solid var(--border); box-shadow: var(--shadow);
    }
    @media (min-width: 860px) { .contact-shell { grid-template-columns: 1.05fr 0.95fr; gap: 38px; } }
    .contact-methods { display: grid; gap: 10px; margin-top: 22px; }
    .contact-row {
      width: 100%; display: flex; align-items: center; justify-content: space-between; gap: 12px;
      padding: 13px 16px; border-radius: var(--radius-sm); background: var(--bg-soft);
      border: 1px solid var(--border); text-decoration: none; text-align: left;
      transition: border-color 0.2s ease, transform 0.2s ease;
    }
    .contact-row:hover { border-color: var(--accent); transform: translateX(3px); }
    .contact-row span { font-family: var(--font-mono); font-size: 10px; text-transform: uppercase; letter-spacing: 0.1em; color: var(--text-3); display: block; }
    .contact-row strong { font-size: 14px; color: var(--text); word-break: break-word; }

    .msg-form { display: grid; gap: 14px; padding: 22px; border-radius: var(--radius-lg); background: var(--bg-soft); border: 1px solid var(--border); }
    .msg-form h3 { margin: 0; font-family: var(--font-display); font-size: 19px; }
    .field { display: grid; gap: 6px; }
    .field label { font-family: var(--font-mono); font-size: 10.5px; text-transform: uppercase; letter-spacing: 0.1em; color: var(--text-2); }
    .field input, .field textarea {
      width: 100%; padding: 11px 13px; border-radius: 10px; border: 1px solid var(--border);
      background: var(--bg-card); color: var(--text); font-family: var(--font-sans); font-size: 14px; outline: none; transition: border-color 0.2s ease;
    }
    .field input:focus, .field textarea:focus { border-color: var(--accent); }
    .field textarea { resize: vertical; min-height: 98px; }
    .form-note { margin: 0; font-size: 12px; color: var(--text-3); }

    /* ===========================
       FOOTER & TOAST
    ============================ */
    footer { padding: 28px 0 42px; border-top: 1px solid var(--border); margin-top: 24px; }
    .footer-inner { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 14px; }
    .footer-links { display: flex; flex-wrap: wrap; align-items: center; gap: 18px; }
    .footer-links a, .footer-links button {
      background: transparent; border: 0; padding: 0; text-decoration: none;
      font-size: 13px; color: var(--text-2); transition: color 0.2s ease;
    }
    .footer-links a:hover, .footer-links button:hover { color: var(--accent); }
    .footer-copy { font-family: var(--font-mono); font-size: 11px; color: var(--text-3); margin: 0; }

    .toast {
      position: fixed;
      bottom: 22px;
      left: 50%;
      transform: translate(-50%, 20px);
      z-index: 120;
      padding: 10px 18px;
      border-radius: 999px;
      background: var(--btn-bg);
      color: var(--btn-text);
      font-family: var(--font-mono);
      font-size: 12px;
      font-weight: 600;
      box-shadow: 0 14px 34px -10px rgba(0, 0, 0, 0.55);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.22s ease, transform 0.22s var(--ease);
    }
    .toast.show { opacity: 1; transform: translate(-50%, 0); }

    /* ===========================
       MODALS (PROJECT + RESUME)
    ============================ */
    .modal-backdrop {
      position: fixed; inset: 0; z-index: 95;
      background: rgba(4, 7, 13, 0.74); backdrop-filter: blur(8px);
      display: none; align-items: center; justify-content: center; padding: 16px;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: 100%; max-width: 640px; max-height: 90vh; overflow-y: auto;
      border-radius: var(--radius-xl); background: var(--bg-card); border: 1px solid var(--border-strong);
      box-shadow: 0 30px 90px -20px rgba(0, 0, 0, 0.8); padding: 26px; position: relative;
      animation: pop 0.25s var(--ease);
    }
    .modal-resume { max-width: 780px; padding: 0; overflow: hidden; display: flex; flex-direction: column; }
    @keyframes pop { from { opacity: 0; transform: scale(0.96) translateY(10px); } to { opacity: 1; transform: scale(1) translateY(0); } }
    .modal-close {
      position: absolute; top: 14px; right: 14px; z-index: 4;
      width: 36px; height: 36px; border-radius: 50%; border: 1px solid var(--border-strong);
      background: var(--bg-card); display: grid; place-items: center; font-size: 18px;
    }
    .modal-media { border-radius: var(--radius-md); overflow: hidden; aspect-ratio: 16 / 9; margin-bottom: 18px; border: 1px solid var(--border); }
    .modal-media img { width: 100%; height: 100%; object-fit: cover; object-position: 50% 0%; }
    .modal h3 { margin: 8px 0 10px; font-family: var(--font-display); font-size: 26px; letter-spacing: -0.02em; }
    .modal p.desc { color: var(--text-2); font-size: 14.5px; margin: 0 0 14px; line-height: 1.68; }
    .modal-actions { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 20px; padding-top: 16px; border-top: 1px solid var(--border); }

    /* Printable Paper Resume Sheet */
    .resume-toolbar {
      display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px;
      padding: 14px 58px 14px 20px; background: var(--bg-elev); border-bottom: 1px solid var(--border);
    }
    .resume-toolbar strong { font-family: var(--font-display); font-size: 15px; }
    .resume-scroll { padding: 20px; overflow-y: auto; max-height: calc(90vh - 68px); background: var(--bg-elev); }
    .resume-sheet {
      background: #ffffff; color: #111827; padding: clamp(24px, 4vw, 40px);
      border-radius: 12px; box-shadow: 0 10px 30px -12px rgba(0,0,0,0.28);
      font-family: var(--font-sans); line-height: 1.48;
    }
    .rs-head { border-bottom: 2px solid #0f172a; padding-bottom: 12px; margin-bottom: 16px; }
    .rs-head h2 { margin: 0; font-family: var(--font-display); font-size: 28px; color: #0f172a; letter-spacing: -0.02em; }
    .rs-role { margin: 3px 0 0; font-size: 13.5px; font-weight: 600; color: #0f766e; }
    .rs-contact { margin: 8px 0 0; font-size: 12px; color: #475569; }
    .rs-sec { margin-top: 15px; }
    .rs-sec h4 {
      margin: 0 0 6px; font-family: var(--font-mono); font-size: 10.5px; font-weight: 700;
      text-transform: uppercase; letter-spacing: 0.12em; color: #0f172a; border-bottom: 1px solid #e2e8f0; padding-bottom: 4px;
    }
    .rs-sec p { margin: 0; font-size: 12.5px; color: #334155; }
    .rs-item { margin-top: 8px; }
    .rs-item-head { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 4px 12px; font-size: 13px; color: #0f172a; }
    .rs-item-head span { font-family: var(--font-mono); font-size: 11px; color: #64748b; }
    .rs-list { margin: 5px 0 0; padding-left: 18px; font-size: 12.2px; color: #334155; display: grid; gap: 3px; }
    .rs-skills { display: grid; gap: 4px; font-size: 12.3px; color: #334155; }
    .rs-skills b { color: #0f172a; }

    /* Scroll Reveal */
    .reveal { opacity: 0; transform: translateY(20px); transition: opacity 0.65s var(--ease), transform 0.65s var(--ease); }
    .reveal.in-view { opacity: 1; transform: none; }

    @media (prefers-reduced-motion: reduce) {
      .reveal { opacity: 1; transform: none; transition: none; }
      .pulse-dot { animation: none; }
      .bar-fill, .trend-path, .kpi-bar span, .site-fill { transition: none !important; }
      .bar-fill { transform: scaleY(1) !important; }
      .trend-path { stroke-dashoffset: 0 !important; }
    }

    /* Clean Print Stylesheet (Prints ONLY the Resume Sheet) */
    @media print {
      @page { size: A4; margin: 12mm; }
      body { background: #fff !important; color: #111827 !important; overflow: visible !important; }
      body > *:not(#resumeModal) { display: none !important; }
      #resumeModal {
        display: block !important; position: static !important; background: #fff !important;
        padding: 0 !important; backdrop-filter: none !important;
      }
      #resumeModal .modal-resume {
        max-width: none !important; max-height: none !important; box-shadow: none !important;
        border: 0 !important; border-radius: 0 !important; overflow: visible !important;
      }
      .resume-toolbar, #resumeClose { display: none !important; }
      .resume-scroll { padding: 0 !important; max-height: none !important; overflow: visible !important; background: #fff !important; }
      .resume-sheet { padding: 0 !important; box-shadow: none !important; border-radius: 0 !important; }
    }
  </style>
</head>
<body>
  <div class="bg-mesh" aria-hidden="true"></div>
  <div class="scroll-bar" id="scrollBar" aria-hidden="true"></div>

  <!-- NAVBAR -->
  <header class="nav">
    <div class="container nav-inner">
      <a href="#top" class="brand">
        <span class="brand-mark">NK</span>
        <span class="brand-name">Nitin Kumar</span>
      </a>

      <nav class="nav-links" aria-label="Primary navigation">
        <a class="nav-link active" href="#work">Work</a>
        <a class="nav-link" href="#orbit">3D View</a>
        <a class="nav-link" href="#dashboard">Dashboard</a>
        <a class="nav-link" href="#skills">Skills</a>
        <a class="nav-link" href="#about">About</a>
        <a class="nav-link" href="#contact">Contact</a>
      </nav>

      <div class="nav-actions">
        <div class="accent-picker" role="group" aria-label="Accent color theme">
          <button type="button" class="swatch active" data-set-accent="emerald" title="Emerald" aria-label="Emerald accent"></button>
          <button type="button" class="swatch" data-set-accent="blue" title="Blue" aria-label="Blue accent"></button>
          <button type="button" class="swatch" data-set-accent="purple" title="Purple" aria-label="Purple accent"></button>
          <button type="button" class="swatch" data-set-accent="gold" title="Gold" aria-label="Gold accent"></button>
        </div>

        <button type="button" class="icon-btn" id="themeToggle" aria-label="Toggle dark/light mode" title="Toggle Dark/Light Mode">
          <svg id="themeIcon" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></svg>
        </button>

        <button type="button" class="nav-cta" data-open-resume>
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          Resume
        </button>

        <button type="button" class="icon-btn mobile-toggle" id="mobileToggle" aria-label="Open menu" aria-expanded="false">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
            <line x1="4" y1="7" x2="20" y2="7"></line>
            <line x1="4" y1="12" x2="20" y2="12"></line>
            <line x1="4" y1="17" x2="20" y2="17"></line>
          </svg>
        </button>
      </div>
    </div>
  </header>

  <div class="mobile-drawer" id="mobileDrawer" aria-label="Mobile menu">
    <a href="#work">Work <span>→</span></a>
    <a href="#orbit">Work in 3D <span>→</span></a>
    <a href="#dashboard">Dashboard <span>→</span></a>
    <a href="#skills">Skills <span>→</span></a>
    <a href="#about">About &amp; Now <span>→</span></a>
    <a href="#path">Experience &amp; Education <span>→</span></a>
    <a href="#contact">Contact <span>→</span></a>
    <button type="button" class="drawer-btn" data-open-resume>View / Print Resume <span>↓</span></button>
  </div>

  <main id="top" class="container">
    <!-- HERO -->
    <section class="hero">
      <div class="hero-grid">
        <div class="hero-main reveal in-view">
          <div class="hero-meta-row">
            <span class="status-pill">
              <span class="pulse-dot" aria-hidden="true"></span>
              Open to data &amp; analytics roles
            </span>
            <span class="hero-loc">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
              Noida, India
            </span>
          </div>

          <h1 class="hero-title">
            Nitin <span class="gradient-text">Kumar</span>
          </h1>
          <p class="hero-tagline">I turn messy processes into working software.</p>
          <p class="hero-lede">
            Process coordinator at EPACK Prefab in Noida. I build the web apps that fix what I see at work, and I ship them myself: QR ordering for a 12-table restaurant, a small-business ledger, a live weather app. Now moving into data and analytics.
          </p>

          <div class="hero-actions">
            <button type="button" class="btn btn-accent" data-open-resume>
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
              Resume / PDF
            </button>
            <a class="btn btn-primary" href="mailto:nc971194@gmail.com">
              Email me <span aria-hidden="true">↗</span>
            </a>
            <a class="btn btn-ghost" href="#work">
              Explore work <span aria-hidden="true">↓</span>
            </a>
          </div>

          <div class="hero-socials">
            <a class="social-chip" data-linkedin-link hidden target="_blank" rel="noopener noreferrer">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z"/></svg>
              LinkedIn
            </a>
            <a class="social-chip" href="https://github.com/KumarNitin2026" target="_blank" rel="noopener noreferrer">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2A10 10 0 0 0 2 12c0 4.42 2.87 8.17 6.84 9.5.5.08.66-.23.66-.5v-1.69c-2.77.6-3.36-1.34-3.36-1.34-.46-1.16-1.11-1.47-1.11-1.47-.91-.62.07-.6.07-.6 1 .07 1.53 1.03 1.53 1.03.87 1.52 2.34 1.07 2.91.83.09-.65.35-1.09.63-1.34-2.22-.25-4.55-1.11-4.55-4.92 0-1.11.38-2 1.03-2.71-.1-.25-.45-1.29.1-2.64 0 0 .84-.27 2.75 1.02.79-.22 1.65-.33 2.5-.33.85 0 1.71.11 2.5.33 1.91-1.29 2.75-1.02 2.75-1.02.55 1.35.2 2.39.1 2.64.65.71 1.03 1.6 1.03 2.71 0 3.82-2.34 4.66-4.57 4.91.36.31.69.92.69 1.85V21c0 .27.16.59.67.5C19.14 20.16 22 16.42 22 12A10 10 0 0 0 12 2z"/></svg>
              GitHub
            </a>
            <button type="button" class="social-chip" id="copyEmailBtn">
              <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></svg>
              <span id="copyEmailLabel">Copy email</span>
            </button>
            <a class="social-chip" href="tel:+916395317103">
              <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
              Call
            </a>
          </div>
        </div>

        <aside class="hero-side reveal in-view">
          <div class="profile-card">
            <div class="profile-top">
              <div class="avatar">
                <span class="avatar-fallback" aria-hidden="true">NK</span>
                <img src="./assets/profile-IJGFLDHP.png" alt="Nitin Kumar" id="heroAvatarImg" />
              </div>
              <div class="profile-id">
                <h2>Nitin Kumar</h2>
                <p>Process Coordinator &amp; Builder</p>
              </div>
            </div>

            <ul class="profile-list">
              <li>
                <span>Current Role</span>
                <strong>Executive, Process Coordinator (MDO)</strong>
              </li>
              <li>
                <span>Company</span>
                <strong>EPACK Prefab Technologies, Noida</strong>
              </li>
              <li>
                <span>Education</span>
                <strong>MBA (2026–2028) · Manipal University Jaipur</strong>
              </li>
              <li>
                <span>Focus</span>
                <strong>Data, Analytics &amp; Practical Web Apps</strong>
              </li>
            </ul>

            <button type="button" class="btn btn-ghost" data-open-resume style="width:100%;">
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="12" y1="18" x2="12" y2="12"/><polyline points="9 15 12 18 15 15"/></svg>
              Save Resume (PDF)
            </button>
          </div>

          <div class="stats-strip">
            <div class="stat-tile">
              <span class="stat-num" data-count="8">0</span>
              <span class="stat-label">Apps built</span>
            </div>
            <div class="stat-tile">
              <span class="stat-num accent" data-count="5">0</span>
              <span class="stat-label">Live now</span>
            </div>
            <div class="stat-tile">
              <span class="stat-num">2025</span>
              <span class="stat-label">Graduated</span>
            </div>
            <div class="stat-tile">
              <span class="stat-num" data-count="1200">0</span>
              <span class="stat-label">Daily rows tracked</span>
            </div>
          </div>
        </aside>
      </div>
    </section>

    <!-- SELECTED WORK -->
    <section id="work" class="sec">
      <div class="sec-head-row reveal">
        <div>
          <p class="sec-kicker">01 · Selected Work</p>
          <h2 class="sec-title">Projects built &amp; shipped</h2>
          <p class="sec-lede">
            Eight builds, five of them live on the web. Click any card for the full breakdown, or jump straight to the live site or source code.
          </p>
        </div>

        <div class="filter-bar" role="tablist" aria-label="Filter projects">
          <button type="button" class="filter-btn active" data-filter="all">All (8)</button>
          <button type="button" class="filter-btn" data-filter="live">Live Sites (5)</button>
          <button type="button" class="filter-btn" data-filter="code">Source Code (2)</button>
          <button type="button" class="filter-btn" data-filter="data">Analytics (1)</button>
        </div>
      </div>

      <div class="projects-grid" id="projectsGrid"></div>
    </section>

    <!-- 3D ROTATING PROJECT CYLINDER -->
    <section id="orbit" class="sec">
      <div class="sec-head reveal">
        <p class="sec-kicker">01 · In the round</p>
        <h2 class="sec-title">Work in 3D</h2>
        <p class="sec-lede">
          The same eight builds standing on a turning cylinder. Drag it, swipe it, or use the arrows to bring any project round to the front.
        </p>
      </div>

      <div class="orbit reveal" id="orbitRoot" tabindex="0" role="group" aria-label="All projects on a turning 3D cylinder">
        <div class="orbit-viewport">
          <div class="orbit-stage" id="orbitStage">
            <div class="orbit-ring">
              <div class="orbit-spin" id="orbitSpin"></div>
            </div>
            <span class="orbit-fade" aria-hidden="true"></span>
          </div>
        </div>

        <div class="orbit-bar">
          <button type="button" class="orbit-arrow" id="orbitPrev" aria-label="Previous project">←</button>
          <p class="orbit-count">
            <b id="orbitIdx">01</b> / <span id="orbitTotal">08</span>
            <span class="orbit-now" id="orbitNow">Mid Night Cafe</span>
          </p>
          <button type="button" class="orbit-arrow" id="orbitNext" aria-label="Next project">→</button>
        </div>
        <p class="orbit-hint">Hover to pause · Drag or swipe to spin · Click a card to inspect</p>
      </div>
    </section>

    <!-- INTERACTIVE DASHBOARD -->
    <section id="dashboard" class="sec">
      <div class="sec-head reveal">
        <p class="sec-kicker">02 · Analytics Showcase</p>
        <h2 class="sec-title">A dashboard I built</h2>
        <p class="sec-lede">
          At work I turn a daily attendance export of about 1,200 rows into a report: who came in on time, who was late, and which site they belong to. This is that report rebuilt as an interactive page. Every number below is made up, and no real name, code, or site appears here.
        </p>
      </div>

      <div class="dash-shell reveal" id="dashShell">
        <div class="dash-top">
          <div>
            <h3>Daily punch analysis</h3>
            <p>18 Dec 2026 · 1,184 expected records · Cutoff 09:05</p>
          </div>
          <span class="sample-chip">Sample data</span>
        </div>

        <div class="kpi-grid">
          <div class="kpi-card">
            <p class="kpi-label">Records expected</p>
            <p class="kpi-value" data-dash-count="1184">0</p>
            <p class="kpi-sub"><span>daily export rows</span><b>100%</b></p>
            <div class="kpi-bar"><span data-width="100%"></span></div>
          </div>
          <div class="kpi-card">
            <p class="kpi-label">Punched in</p>
            <p class="kpi-value" data-dash-count="1138">0</p>
            <p class="kpi-sub"><span>of 1,184 expected</span><b>96.1%</b></p>
            <div class="kpi-bar"><span data-width="96.1%"></span></div>
          </div>
          <div class="kpi-card">
            <p class="kpi-label">On time</p>
            <p class="kpi-value" data-dash-count="924">0</p>
            <p class="kpi-sub"><span>of 1,138 punched in</span><b>81.2%</b></p>
            <div class="kpi-bar"><span data-width="81.2%"></span></div>
          </div>
          <div class="kpi-card">
            <p class="kpi-label">Late after 09:05</p>
            <p class="kpi-value" data-dash-count="214">0</p>
            <p class="kpi-sub"><span>of 1,138 punched in</span><b>18.8%</b></p>
            <div class="kpi-bar warn"><span data-width="18.8%"></span></div>
          </div>
          <div class="kpi-card">
            <p class="kpi-label">No punch</p>
            <p class="kpi-value" data-dash-count="46">0</p>
            <p class="kpi-sub"><span>of 1,184 expected</span><b>3.9%</b></p>
            <div class="kpi-bar muted"><span data-width="3.9%"></span></div>
          </div>
        </div>

        <div class="charts-grid">
          <div class="chart-box chart-wide">
            <div class="chart-head">
              <h4>Punch-ins by hour</h4>
              <span>1,138 of 1,184 expected · peak at 08:00 (402)</span>
            </div>
            <div class="bars-wrap" id="hourlyBars"></div>
          </div>

          <div class="chart-box">
            <div class="chart-head">
              <h4>On-time rate</h4>
              <span>Last 14 days · average 78.9%</span>
            </div>
            <div class="trend-meta">
              <strong>81%</strong>
              <span>today · 18 Dec</span>
            </div>
            <div id="trendChart"></div>
          </div>

          <div class="chart-box">
            <div class="chart-head">
              <h4>Punch-ins by site</h4>
              <span>1,138 punch-ins across five groups</span>
            </div>
            <ul class="site-list" id="siteBars"></ul>
          </div>

          <div class="chart-box">
            <div class="chart-head">
              <h4>Late list</h4>
              <span>4 shown of 214 late punch-ins</span>
            </div>
            <div class="late-controls">
              <input type="text" class="late-search" id="lateSearch" placeholder="Search code (e.g. E027)..." aria-label="Search late list by code" />
              <button type="button" class="mini-filter active" data-late="all">All</button>
              <button type="button" class="mini-filter" data-late="Late">Late</button>
              <button type="button" class="mini-filter" data-late="Very late">Very late</button>
            </div>
            <ul class="late-table" id="lateList"></ul>
          </div>

          <div class="chart-box">
            <div class="chart-head">
              <h4>How the sheet works</h4>
              <span>Three things do the work</span>
            </div>
            <ul class="how-list">
              <li><span class="how-num">01</span><span>Cutoff cell, <strong>09:05</strong>, sets what counts as late across the entire report.</span></li>
              <li><span class="how-num">02</span><span>Formulas rebuild every tab automatically from the morning's raw file.</span></li>
              <li><span class="how-num">03</span><span>Search box finds any single person by name or employee code instantly.</span></li>
            </ul>
          </div>
        </div>

        <p class="dash-foot">Built in Google Sheets. No real employee record appears on this page.</p>
      </div>
    </section>

    <!-- SKILLS -->
    <section id="skills" class="sec">
      <div class="sec-head reveal">
        <p class="sec-kicker">03 · Skills</p>
        <h2 class="sec-title">What I can do</h2>
        <p class="sec-lede">What I actually use, not everything I have read about.</p>
      </div>

      <div class="skills-grid">
        <article class="skill-card reveal">
          <div class="skill-icon">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><rect x="3" y="4" width="18" height="16" rx="2"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
          </div>
          <p class="skill-label">Front end</p>
          <h3>Interfaces that hold up on a phone</h3>
          <p class="desc">Plain HTML, CSS and JavaScript when one file is enough. React and Vite when the app grows past that.</p>
          <ul class="tag-row"><li>HTML</li><li>CSS</li><li>JavaScript</li><li>React</li><li>Vite</li></ul>
        </article>

        <article class="skill-card reveal">
          <div class="skill-icon">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><ellipse cx="12" cy="5" rx="9" ry="3"/><path d="M21 12c0 1.66-4 3-9 3s-9-1.34-9-3"/><path d="M3 5v14c0 1.66 4 3 9 3s9-1.34 9-3V5"/></svg>
          </div>
          <p class="skill-label">Data</p>
          <h3>The data behind the app</h3>
          <p class="desc">Tables, queries and reports. I work in Google Sheets every day and am learning SQL for analyst work.</p>
          <ul class="tag-row"><li>Google Sheets formulas</li><li>SQL (learning)</li><li>Supabase</li><li>MongoDB</li></ul>
        </article>

        <article class="skill-card reveal">
          <div class="skill-icon">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg>
          </div>
          <p class="skill-label">Back end &amp; shipping</p>
          <h3>From laptop to live URL</h3>
          <p class="desc">Small Node APIs, then the deploy path that puts the work online and keeps it there.</p>
          <ul class="tag-row"><li>Node.js</li><li>Express</li><li>Git</li><li>GitHub Pages</li></ul>
        </article>
      </div>
    </section>

    <!-- ABOUT & NOW -->
    <section id="about" class="sec">
      <div class="sec-head reveal">
        <p class="sec-kicker">04 · About &amp; Now</p>
        <h2 class="sec-title">Who I am &amp; what I'm doing right now</h2>
      </div>

      <div class="about-grid">
        <div class="bento-box reveal">
          <h3>About me</h3>
          <p>I work in the MDO department at EPACK Prefab Technologies in Noida, coordinating processes and keeping track of site engineers and the reports that come out of it.</p>
          <p>The rest of the time I build. Every app here started with a specific problem, usually one I could see from where I work. I design them, write them and put them online myself, then keep them running.</p>

          <div class="facts-grid">
            <div class="fact-item"><span>Current role</span><strong>Executive, Process Coordinator (MDO)</strong></div>
            <div class="fact-item"><span>Company</span><strong>EPACK Prefab Technologies, Noida</strong></div>
            <div class="fact-item"><span>Studying</span><strong>MBA, Manipal University Jaipur (2026–2028)</strong></div>
            <div class="fact-item"><span>Graduated</span><strong>Jaypee University, Anoopshahr, 2025</strong></div>
            <div class="fact-item"><span>Working toward</span><strong>Data and analytics roles</strong></div>
            <div class="fact-item"><span>Code</span><strong>github.com/KumarNitin2026</strong></div>
          </div>
        </div>

        <div class="bento-box reveal">
          <h3>Right now</h3>
          <div class="now-list">
            <div class="now-item"><span>Learning</span><p>SQL, and the Google Sheets formulas I use at work every day.</p></div>
            <div class="now-item"><span>Studying</span><p>MBA, Manipal University Jaipur, 2026 to 2028. Second semester now.</p></div>
            <div class="now-item"><span>Building</span><p>Small web apps, one at a time. All of them are on GitHub.</p></div>
          </div>
        </div>
      </div>
    </section>

    <!-- EXPERIENCE & EDUCATION -->
    <section id="path" class="sec">
      <div class="sec-head reveal">
        <p class="sec-kicker">05 · Experience &amp; Education</p>
        <h2 class="sec-title">My path so far</h2>
      </div>

      <ol class="timeline">
        <li class="reveal">
          <p class="tl-when">2026 to now</p>
          <h3>Executive, Process Coordinator (MDO)</h3>
          <p class="tl-where">EPACK Prefab Technologies, Noida</p>
          <p class="tl-note">Process coordination for the MDO department, site engineer tracking and the reports that come out of it.</p>
        </li>
        <li class="reveal">
          <p class="tl-when">2026 to 2028</p>
          <h3>MBA, online</h3>
          <p class="tl-where">Manipal University Jaipur</p>
          <p class="tl-note">In progress, second semester. The goal is a move into data and analytics work.</p>
        </li>
        <li class="reveal">
          <p class="tl-when">2025</p>
          <h3>Graduated</h3>
          <p class="tl-where">Jaypee University, Anoopshahr</p>
          <p class="tl-note">Started building web apps on my own after that, and have kept shipping them since.</p>
        </li>
      </ol>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="sec">
      <div class="contact-shell reveal">
        <div>
          <p class="sec-kicker">06 · Contact</p>
          <h2 class="sec-title" style="margin-top:8px;">Let's talk about data work, or a build.</h2>
          <p class="sec-lede" style="margin-top:12px;">
            Email is the fastest way to reach me. Happy to talk about data roles, web work, or any of the apps above.
          </p>

          <div class="contact-methods">
            <a class="contact-row" href="mailto:nc971194@gmail.com">
              <div><span>Email</span><strong>nc971194@gmail.com</strong></div>
              <span aria-hidden="true">↗</span>
            </a>
            <a class="contact-row" href="tel:+916395317103">
              <div><span>Phone</span><strong>+91 63953 17103</strong></div>
              <span aria-hidden="true">↗</span>
            </a>
            <a class="contact-row" data-linkedin-link hidden target="_blank" rel="noopener noreferrer">
              <div><span>LinkedIn</span><strong data-linkedin-label>LinkedIn Profile</strong></div>
              <span aria-hidden="true">↗</span>
            </a>
            <a class="contact-row" href="https://github.com/KumarNitin2026" target="_blank" rel="noopener noreferrer">
              <div><span>GitHub</span><strong>github.com/KumarNitin2026</strong></div>
              <span aria-hidden="true">↗</span>
            </a>
            <button type="button" class="contact-row" data-open-resume>
              <div><span>Resume</span><strong>View / Save as PDF</strong></div>
              <span aria-hidden="true">↓</span>
            </button>
            <div class="contact-row" style="pointer-events:none;">
              <div><span>Location</span><strong>Noida, Uttar Pradesh, India</strong></div>
            </div>
          </div>
        </div>

        <form class="msg-form" id="contactForm">
          <h3>Send a quick message</h3>
          <div class="field">
            <label for="senderName">Your name</label>
            <input id="senderName" type="text" placeholder="e.g. Ananya Sharma" required />
          </div>
          <div class="field">
            <label for="senderSubject">Subject</label>
            <input id="senderSubject" type="text" placeholder="Data Analyst role / Project inquiry" required />
          </div>
          <div class="field">
            <label for="senderMsg">Message</label>
            <textarea id="senderMsg" placeholder="Hi Nitin, I saw your portfolio and..." required></textarea>
          </div>
          <button type="submit" class="btn btn-accent" style="width:100%;">
            Open in email app <span aria-hidden="true">→</span>
          </button>
          <p class="form-note">Opens your default email client pre-addressed to nc971194@gmail.com.</p>
        </form>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-inner">
      <div class="footer-links">
        <strong style="font-family:var(--font-display);">Nitin Kumar</strong>
        <a href="mailto:nc971194@gmail.com">Email</a>
        <a data-linkedin-link hidden target="_blank" rel="noopener noreferrer">LinkedIn</a>
        <a href="https://github.com/KumarNitin2026" target="_blank" rel="noopener noreferrer">GitHub</a>
        <button type="button" data-open-resume>Resume</button>
        <a href="#top">Back to top ↑</a>
      </div>
      <p class="footer-copy">Project links and screenshots checked 18 Dec 2026.</p>
    </div>
  </footer>

  <!-- TOAST -->
  <div class="toast" id="toast" role="status" aria-live="polite"></div>

  <!-- PROJECT DETAIL MODAL -->
  <div class="modal-backdrop" id="projectModal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal">
      <button type="button" class="modal-close" id="modalClose" aria-label="Close modal">×</button>
      <div class="modal-media" id="modalMedia"></div>
      <p class="sec-kicker" id="modalKicker"></p>
      <h3 id="modalTitle"></h3>
      <p class="desc" id="modalDesc"></p>
      <p class="project-result" id="modalResult"></p>
      <ul class="tag-row" id="modalTags" style="margin-top:14px;"></ul>
      <div class="modal-actions">
        <a class="btn btn-accent" id="modalLink" href="#" target="_blank" rel="noopener noreferrer">Open project ↗</a>
        <button type="button" class="btn btn-ghost" id="modalDismiss">Close</button>
      </div>
    </div>
  </div>

  <!-- BUILT-IN PRINTABLE RESUME MODAL -->
  <div class="modal-backdrop" id="resumeModal" role="dialog" aria-modal="true" aria-labelledby="resumeModalTitle">
    <div class="modal modal-resume">
      <button type="button" class="modal-close" id="resumeClose" aria-label="Close resume">×</button>
      <div class="resume-toolbar">
        <strong id="resumeModalTitle">Nitin Kumar — Resume</strong>
        <div style="display:flex;gap:8px;flex-wrap:wrap;">
          <a class="btn btn-ghost" id="resumeDirectLink" hidden download style="height:36px;padding:0 14px;font-size:12.5px;">Download PDF ↓</a>
          <button type="button" class="btn btn-accent" id="resumePrintBtn" style="height:36px;padding:0 14px;font-size:12.5px;">Save / Print PDF ↓</button>
        </div>
      </div>
      <div class="resume-scroll">
        <article class="resume-sheet">
          <div class="rs-head">
            <h2>Nitin Kumar</h2>
            <p class="rs-role">Executive, Process Coordinator (MDO) · Open to Data &amp; Analytics Roles</p>
            <p class="rs-contact">Noida, Uttar Pradesh, India · nc971194@gmail.com · +91 63953 17103 · github.com/KumarNitin2026</p>
          </div>

          <div class="rs-sec">
            <h4>Summary</h4>
            <p>Process coordinator at EPACK Prefab Technologies in Noida coordinating MDO processes, site engineer tracking, and daily operational reporting (~1,200 rows/day). Independently designs, builds, and ships web apps and automated Google Sheets dashboards while pursuing an online MBA to transition into data and analytics roles.</p>
          </div>

          <div class="rs-sec">
            <h4>Experience</h4>
            <div class="rs-item">
              <div class="rs-item-head"><strong>Executive, Process Coordinator (MDO) — EPACK Prefab Technologies, Noida</strong><span>2026 – Present</span></div>
              <ul class="rs-list">
                <li>Coordinate processes for the MDO department and track site engineers across locations.</li>
                <li>Transform daily ~1,200-row attendance exports into structured morning reports tracking on-time, late, and no-punch metrics by site and hour.</li>
              </ul>
            </div>
          </div>

          <div class="rs-sec">
            <h4>Education</h4>
            <div class="rs-item">
              <div class="rs-item-head"><strong>MBA (Online) — Manipal University Jaipur</strong><span>2026 – 2028</span></div>
              <p>In progress, second semester. Focused on moving into data and analytics work.</p>
            </div>
            <div class="rs-item">
              <div class="rs-item-head"><strong>Graduated — Jaypee University, Anoopshahr</strong><span>2025</span></div>
            </div>
          </div>

          <div class="rs-sec">
            <h4>Selected Projects</h4>
            <ul class="rs-list">
              <li><strong>Daily Punch Analysis Dashboard</strong> (Google Sheets, Formulas, KPI + Charts, Search) — Rebuilds daily ~1,200-row attendance exports using a 09:05 cutoff cell and employee code search.</li>
              <li><strong>Mid Night Cafe: QR Table Ordering</strong> (React, Supabase) — End-to-end ordering for a 12-table restaurant with live kitchen screen, in-app billing, and admin menu page.</li>
              <li><strong>MyBooks: Company Accounts</strong> — Browser-based small-business accounting: ledger, journal entries, inventory, staff salary, P&amp;L, and balance sheet.</li>
              <li><strong>Weather App</strong> (Open-Meteo API) — Live city weather with hourly strip and 7-day forecast using zero-cost, keyless API data.</li>
              <li><strong>User Authentication API</strong> (Node.js, Express, MongoDB) — Signup, login, and email verification backend.</li>
              <li><strong>Countdown Timer</strong> — Single-HTML-file live timer with reload persistence and audio alert; zero external libraries.</li>
              <li><strong>BikeCare Hub</strong> — Two-wheeler workshop website with services, price guide, and booking form.</li>
            </ul>
          </div>

          <div class="rs-sec">
            <h4>Skills</h4>
            <div class="rs-skills">
              <div><b>Front End:</b> HTML, CSS, JavaScript, React, Vite</div>
              <div><b>Data:</b> Google Sheets formulas, SQL (learning), Supabase, MongoDB</div>
              <div><b>Back End &amp; Shipping:</b> Node.js, Express, Git, GitHub Pages</div>
            </div>
          </div>
        </article>
      </div>
    </div>
  </div>

  <script>
    /* =======================================================
       QUICK CONFIG — Edit these 2 lines anytime to activate
       your LinkedIn link and/or a custom uploaded PDF resume.
    ======================================================== */
    const PROFILE_CONFIG = {
      linkedinUrl: "",   // e.g. "https://www.linkedin.com/in/your-handle"
      resumeUrl: ""      // e.g. "./Nitin-Kumar-Resume.pdf"
    };

    const PROJECTS = [
      {
        number: "01",
        short: "Mid Night Cafe",
        category: "live",
        catLabel: "Live site",
        title: "Mid Night Cafe: QR table ordering",
        blurb: "QR table ordering that lands on a live kitchen screen.",
        what: "A guest scans the QR on the table, picks dishes and pays. The order lands on a live kitchen screen, the bill is generated in the app, and the owner changes the menu and prices from an admin page.",
        result: "Built for a 12-table restaurant",
        tags: ["React", "Supabase", "Live kitchen screen", "Billing"],
        href: "https://kumarnitin2026.github.io/-mid-night-cafe-/",
        linkLabel: "Live site",
        photo: "./assets/midnight-cafe-MBW27VXB.png",
        alt: "Mid Night Cafe ordering app with table picker and dish list",
        featured: true,
        themeBg: "linear-gradient(135deg, #271a24, #0f172a 70%)"
      },
      {
        number: "02",
        short: "Countdown Timer",
        category: "live",
        catLabel: "Live site",
        title: "Countdown Timer",
        blurb: "A live countdown in one HTML file that survives a reload.",
        what: "Set a target time and the page counts down live in hours, minutes and seconds. It keeps running after a reload, shows how much has passed, and beeps when time is up.",
        result: "One HTML file, no libraries",
        tags: ["One HTML file", "No libraries", "Saves the timer"],
        href: "https://kumarnitin2026.github.io/countdown-timer/",
        linkLabel: "Live site",
        photo: "./assets/countdown-HCZ7I3EB.png",
        alt: "Countdown timer showing 59 minutes left against a target time",
        themeBg: "linear-gradient(135deg, #0f2a30, #090d16 75%)"
      },
      {
        number: "03",
        short: "MyBooks",
        category: "live",
        catLabel: "Live site",
        title: "MyBooks: company accounts",
        blurb: "Small-business accounts in the browser, ledger to balance sheet.",
        what: "A small business keeps its books in the browser: ledger, journal entries, stock, staff salary, profit and loss, and a balance sheet.",
        result: "Full accounts without a spreadsheet",
        tags: ["Ledger", "Inventory", "P&L"],
        href: "https://kumarnitin2026.github.io/-my-book-app/",
        linkLabel: "Live site",
        photo: "./assets/mybooks-VOK4HLJG.png",
        alt: "MyBooks login screen",
        themeBg: "linear-gradient(135deg, #16243d, #0c1220 75%)"
      },
      {
        number: "04",
        short: "Weather App",
        category: "live",
        catLabel: "Live site",
        title: "Weather App",
        blurb: "Live city weather on free Open-Meteo data, no key and no bill.",
        what: "Live weather for any city, with an hourly strip and a 7-day forecast. It runs on free Open-Meteo data, so no key and no bill.",
        result: "Live, with no API key or cost",
        tags: ["Open-Meteo API", "7-day forecast"],
        href: "https://kumarnitin2026.github.io/weather-app-/",
        linkLabel: "Live site",
        photo: "./assets/weather-app-SXYQLKTD.png",
        alt: "Weather app showing the Greater Noida forecast",
        themeBg: "linear-gradient(135deg, #0c3148, #0b1120 75%)"
      },
      {
        number: "05",
        short: "BikeCare Hub",
        category: "code",
        catLabel: "GitHub",
        title: "BikeCare Hub",
        blurb: "A workshop site with services, prices and a booking form.",
        what: "A two-wheeler workshop site: the services on offer, a price guide, and a booking form for a service slot.",
        result: "Source open on GitHub",
        tags: ["Booking form", "Price guide"],
        href: "https://github.com/KumarNitin2026/Bikecare-hub-",
        linkLabel: "Code on GitHub",
        photo: "./assets/bikecare-hub-PPAT653H.png",
        alt: "BikeCare Hub homepage with a service booking button",
        themeBg: "linear-gradient(135deg, #2b2114, #0f131b 75%)"
      },
      {
        number: "06",
        short: "Wedding Invitation",
        category: "live",
        catLabel: "Live site",
        title: "Digital Wedding Invitation",
        blurb: "An animated family wedding card with music and photo albums.",
        what: "An animated invitation card for a family wedding: the date is revealed on a tap, music plays, and each function has its own photo album.",
        result: "Live, built for the family wedding",
        tags: ["Animation", "Music", "Photo album"],
        href: "https://kumarnitin2026.github.io/sonam-weds-puneet-",
        linkLabel: "Live site",
        photo: "./assets/wedding-invite-QXX2HYHM.png",
        alt: "Wedding invitation page with a gold card and falling petals",
        themeBg: "linear-gradient(135deg, #3c2224, #140f15 75%)"
      },
      {
        number: "07",
        short: "User Auth API",
        category: "code",
        catLabel: "GitHub",
        title: "User Authentication API",
        blurb: "Signup, login and email verification for a Node backend.",
        what: "Signup, login and email verification for a Node backend, with the user records kept in MongoDB.",
        result: "Source open on GitHub",
        tags: ["Node.js", "Express", "MongoDB"],
        href: "https://github.com/KumarNitin2026/User-Authentication",
        linkLabel: "Code on GitHub",
        glyph: "API",
        themeBg: "linear-gradient(135deg, #132c2a, #0a0f18 75%)"
      },
      {
        number: "08",
        short: "Punch Dashboard",
        category: "data",
        catLabel: "Sample data",
        title: "Daily Punch Analysis dashboard",
        blurb: "A 1,200-row attendance export rebuilt into a morning report.",
        what: "A morning attendance export goes in; a finished report comes out. Formulas rebuild the tabs, a cutoff cell sets what counts as late, charts update themselves, and a search box finds one person by name or code.",
        result: "Rebuilt every morning from a 1,200-row export",
        tags: ["Google Sheets", "Formulas", "KPI + charts", "Search"],
        href: "#dashboard",
        linkLabel: "See sample dashboard",
        glyph: "KPI",
        featured: true,
        isInternal: true,
        themeBg: "linear-gradient(135deg, #0d2b2b, #0c1220 75%)"
      }
    ];

    const HOURLY_DATA = [
      { label: "06", time: "06:00", value: 38 },
      { label: "07", time: "07:00", value: 146 },
      { label: "08", time: "08:00", value: 402 },
      { label: "09", time: "09:00", value: 338 },
      { label: "09:05+", time: "after 09:05", value: 168, late: true },
      { label: "10", time: "10:00", value: 34 },
      { label: "11", time: "11:00", value: 12 }
    ];
    const TREND_DATA = [74, 76, 75, 79, 81, 78, 77, 80, 82, 79, 78, 81, 83, 81];
    const SITE_DATA = [
      { label: "Site A", value: 371 },
      { label: "Site B", value: 290 },
      { label: "Site C", value: 235 },
      { label: "Site D", value: 161 },
      { label: "Others", value: 81 }
    ];
    const LATE_LIST = [
      { code: "E014", time: "09:12", tag: "Late" },
      { code: "E027", time: "09:34", tag: "Very late" },
      { code: "E041", time: "09:08", tag: "Late" },
      { code: "E063", time: "10:02", tag: "Very late" }
    ];

    /* Safe storage helpers */
    function readStore(key, fallback) {
      try { return localStorage.getItem(key) || fallback; } catch { return fallback; }
    }
    function writeStore(key, val) {
      try { localStorage.setItem(key, val); } catch {}
    }

    /* Toast helper */
    const toastEl = document.getElementById("toast");
    let toastTimer = null;
    function showToast(msg) {
      toastEl.textContent = msg;
      toastEl.classList.add("show");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toastEl.classList.remove("show"), 2200);
    }

    /* Apply LinkedIn links automatically if configured */
    if (PROFILE_CONFIG.linkedinUrl) {
      document.querySelectorAll("[data-linkedin-link]").forEach(el => {
        el.href = PROFILE_CONFIG.linkedinUrl;
        el.hidden = false;
      });
      const lbl = document.querySelector("[data-linkedin-label]");
      if (lbl) lbl.textContent = PROFILE_CONFIG.linkedinUrl.replace(/^https?:\/\/(www\.)?/, "");
    }

    /* Avatar safe fallback */
    const heroAvatarImg = document.getElementById("heroAvatarImg");
    if (heroAvatarImg) {
      const hideAvatar = () => heroAvatarImg.remove();
      heroAvatarImg.addEventListener("error", hideAvatar, { once: true });
      if (heroAvatarImg.complete && heroAvatarImg.naturalWidth === 0) hideAvatar();
    }

    /* ===========================
       THEME & ACCENT PERSISTENCE
    ============================ */
    const html = document.documentElement;
    const metaTheme = document.getElementById("metaThemeColor");
    const themeToggle = document.getElementById("themeToggle");
    const themeIcon = document.getElementById("themeIcon");
    const swatches = document.querySelectorAll(".swatch");

    function applyTheme(theme) {
      html.setAttribute("data-theme", theme);
      metaTheme.setAttribute("content", theme === "dark" ? "#080c13" : "#f6f8fb");
      themeIcon.innerHTML = theme === "dark"
        ? '<circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M6.34 17.66l-1.41 1.41M19.07 4.93l-1.41 1.41"/>'
        : '<path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/>';
      writeStore("nk-theme", theme);
    }
    applyTheme(readStore("nk-theme", "dark"));
    themeToggle.addEventListener("click", () => {
      applyTheme(html.getAttribute("data-theme") === "dark" ? "light" : "dark");
    });

    function setAccent(name) {
      html.setAttribute("data-accent", name);
      writeStore("nk-accent", name);
      swatches.forEach(s => s.classList.toggle("active", s.dataset.setAccent === name));
    }
    setAccent(readStore("nk-accent", "emerald"));
    swatches.forEach(s => s.addEventListener("click", () => setAccent(s.dataset.setAccent)));

    /* ===========================
       MOBILE MENU & SCROLL SPY
    ============================ */
    const mobileToggle = document.getElementById("mobileToggle");
    const mobileDrawer = document.getElementById("mobileDrawer");
    function setDrawer(open) {
      mobileDrawer.classList.toggle("open", open);
      mobileToggle.setAttribute("aria-expanded", String(open));
      document.body.style.overflow = open ? "hidden" : "";
    }
    mobileToggle.addEventListener("click", () => setDrawer(!mobileDrawer.classList.contains("open")));
    mobileDrawer.querySelectorAll("a, button").forEach(el => el.addEventListener("click", () => setDrawer(false)));

    const scrollBar = document.getElementById("scrollBar");
    const navLinks = Array.from(document.querySelectorAll(".nav-link"));
    const sections = navLinks.map(l => document.querySelector(l.getAttribute("href"))).filter(Boolean);

    window.addEventListener("scroll", () => {
      const top = window.scrollY;
      const height = document.documentElement.scrollHeight - window.innerHeight;
      scrollBar.style.width = `${height > 0 ? (top / height) * 100 : 0}%`;

      let current = sections[0]?.id;
      for (const s of sections) {
        if (s.getBoundingClientRect().top <= 150) current = s.id;
      }
      navLinks.forEach(l => l.classList.toggle("active", l.getAttribute("href") === `#${current}`));
    }, { passive: true });

    /* ===========================
       COPY EMAIL BUTTON
    ============================ */
    const copyEmailBtn = document.getElementById("copyEmailBtn");
    const copyEmailLabel = document.getElementById("copyEmailLabel");
    copyEmailBtn.addEventListener("click", async () => {
      try {
        await navigator.clipboard.writeText("nc971194@gmail.com");
      } catch {
        const inp = document.createElement("input");
        inp.value = "nc971194@gmail.com";
        document.body.appendChild(inp);
        inp.select();
        document.execCommand("copy");
        inp.remove();
      }
      copyEmailLabel.textContent = "Copied!";
      showToast("Copied nc971194@gmail.com");
      setTimeout(() => copyEmailLabel.textContent = "Copy email", 2000);
    });

    /* ===========================
       SHARED PREVIEW HELPER
    ============================ */
    function buildMockPreview(p) {
      const bars = p.number === "08"
        ? [28, 52, 95, 78, 46, 22, 12]
        : [35, 62, 48, 84, 58, 74, 42];
      const barHtml = bars.map(h => `<i style="height:${h}%"></i>`).join("");
      return `
        <div class="mock-preview" style="background:${p.themeBg}">
          <span class="mock-badge">${p.glyph || p.tags[0]}</span>
          <div>
            <p class="mock-title">${p.short}</p>
            <p class="mock-sub">${p.result}</p>
            <div class="mock-ui-bars" aria-hidden="true">${barHtml}</div>
          </div>
        </div>
      `;
    }

    function wireImageFallback(img, project) {
      const swap = () => {
        if (img.parentNode) img.outerHTML = buildMockPreview(project);
      };
      img.addEventListener("error", swap, { once: true });
      if (img.complete && img.naturalWidth === 0) swap();
    }

    /* ===========================
       RENDER BENTO PROJECTS
    ============================ */
    const projectsGrid = document.getElementById("projectsGrid");
    projectsGrid.innerHTML = PROJECTS.map((p, idx) => {
      const chipCls = p.category === "live" ? "chip-live" : p.category === "code" ? "chip-code" : "chip-data";
      const mediaContent = p.photo
        ? `<img src="${p.photo}" alt="${p.alt}" loading="lazy" data-fallback="${idx}" />`
        : buildMockPreview(p);
      const linkAttrs = p.isInternal ? "" : `target="_blank" rel="noopener noreferrer"`;
      return `
        <article class="project-card reveal ${p.featured ? "featured" : ""}" data-category="${p.category}" data-idx="${idx}">
          <div class="project-media">
            ${mediaContent}
            <span class="media-overlay" aria-hidden="true"></span>
            <span class="card-cat-chip ${chipCls}">${p.catLabel}</span>
            <span class="card-num">${p.number}</span>
          </div>
          <div class="project-body">
            <h3>${p.title}</h3>
            <p class="project-desc">${p.what}</p>
            <p class="project-result">${p.result}</p>
            <ul class="tag-row">${p.tags.map(t => `<li>${t}</li>`).join("")}</ul>
            <div class="project-foot">
              <a class="project-link" href="${p.href}" ${linkAttrs} onclick="event.stopPropagation();">
                ${p.linkLabel} <span aria-hidden="true">${p.isInternal ? "↓" : "↗"}</span>
              </a>
              <span class="details-hint">View details</span>
            </div>
          </div>
        </article>
      `;
    }).join("");

    projectsGrid.querySelectorAll("img[data-fallback]").forEach(img => {
      wireImageFallback(img, PROJECTS[Number(img.dataset.fallback)]);
    });
    projectsGrid.querySelectorAll(".project-card").forEach(card => {
      card.addEventListener("click", () => openModal(Number(card.dataset.idx)));
    });

    document.querySelectorAll(".filter-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".filter-btn").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        const filter = btn.dataset.filter;
        projectsGrid.querySelectorAll(".project-card").forEach(card => {
          card.classList.toggle("hidden", filter !== "all" && card.dataset.category !== filter);
        });
      });
    });

    /* ===========================
       3D ROTATING PROJECT CYLINDER
    ============================ */
    const orbitRoot = document.getElementById("orbitRoot");
    const orbitStage = document.getElementById("orbitStage");
    const orbitSpin = document.getElementById("orbitSpin");
    const orbitIdxEl = document.getElementById("orbitIdx");
    const orbitTotalEl = document.getElementById("orbitTotal");
    const orbitNowEl = document.getElementById("orbitNow");

    const count = PROJECTS.length;
    const stepDeg = 360 / count;
    const radiusMult = 1.08 / (2 * Math.tan(Math.PI / count));
    orbitRoot.style.setProperty("--orbit-step", `${stepDeg.toFixed(3)}deg`);
    orbitRoot.style.setProperty("--orbit-r", `calc(var(--orbit-w) * ${radiusMult.toFixed(4)})`);
    orbitTotalEl.textContent = String(count).padStart(2, "0");

    orbitSpin.innerHTML = PROJECTS.map((p, i) => `
      <div class="orbit-item" style="--orbit-i:${i}" data-orbit-index="${i}">
        <a class="orbit-card" href="${p.href}" draggable="false" data-orbit-open="${i}" aria-label="${p.short}. ${p.blurb}">
          <span class="orbit-media">
            ${p.photo ? `<img src="${p.photo}" alt="${p.alt}" loading="lazy" draggable="false" data-orbit-fb="${i}" />` : buildMockPreview(p)}
            <span class="orbit-num">${p.number}</span>
          </span>
          <span class="orbit-body">
            <span class="orbit-name">${p.short}</span>
            <span class="orbit-blurb">${p.blurb}</span>
            <span class="orbit-tag">${p.tags[0]}</span>
          </span>
        </a>
      </div>
    `).join("");

    orbitSpin.querySelectorAll("img[data-orbit-fb]").forEach(img => {
      wireImageFallback(img, PROJECTS[Number(img.dataset.orbitFb)]);
    });

    const orbitItems = Array.from(orbitSpin.querySelectorAll(".orbit-item"));
    let angle = 0;
    let targetAngle = null;
    let isDragging = false;
    let isHovering = false;
    let didDrag = false;
    let lastActiveIdx = 0;
    const reducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)");

    function updateOrbitVisuals() {
      orbitSpin.style.transform = `rotateY(${angle.toFixed(2)}deg)`;
      orbitItems.forEach((item, i) => {
        const cos = Math.cos(((angle + i * stepDeg) * Math.PI) / 180);
        item.style.opacity = cos <= 0.02 ? "0" : Math.min(1, 0.16 + cos * 1.12).toFixed(3);
        item.style.pointerEvents = cos > 0.08 ? "auto" : "none";
      });
      const active = ((Math.round(-angle / stepDeg) % count) + count) % count;
      if (active !== lastActiveIdx) {
        lastActiveIdx = active;
        orbitIdxEl.textContent = String(active + 1).padStart(2, "0");
        orbitNowEl.textContent = PROJECTS[active].short;
      }
    }

    function stepOrbit(dir) {
      const snapped = targetAngle !== null ? targetAngle : Math.round(angle / stepDeg) * stepDeg;
      targetAngle = snapped - dir * stepDeg;
    }

    document.getElementById("orbitPrev").addEventListener("click", () => stepOrbit(-1));
    document.getElementById("orbitNext").addEventListener("click", () => stepOrbit(1));

    orbitStage.addEventListener("pointerenter", () => isHovering = true);
    orbitStage.addEventListener("pointerleave", () => isHovering = false);
    orbitStage.addEventListener("dragstart", e => e.preventDefault());

    orbitStage.addEventListener("pointerdown", e => {
      if (e.pointerType === "mouse" && e.button !== 0) return;
      const startX = e.clientX, startY = e.clientY, startAngle = angle;
      let dxMax = 0, dyMax = 0;
      didDrag = false; isDragging = true; targetAngle = null;

      const onMove = ev => {
        const dx = ev.clientX - startX, dy = ev.clientY - startY;
        dxMax = Math.max(dxMax, Math.abs(dx));
        dyMax = Math.max(dyMax, Math.abs(dy));
        if (dxMax < 6 || dxMax < dyMax) return;
        didDrag = true;
        angle = startAngle + dx * 0.45;
        updateOrbitVisuals();
      };
      const onUp = () => {
        window.removeEventListener("pointermove", onMove);
        window.removeEventListener("pointerup", onUp);
        window.removeEventListener("pointercancel", onUp);
        isDragging = false;
        if (didDrag) targetAngle = Math.round(angle / stepDeg) * stepDeg;
        setTimeout(() => didDrag = false, 240);
      };
      window.addEventListener("pointermove", onMove, { passive: true });
      window.addEventListener("pointerup", onUp);
      window.addEventListener("pointercancel", onUp);
    });

    orbitSpin.querySelectorAll("[data-orbit-open]").forEach(link => {
      link.addEventListener("click", e => {
        e.preventDefault();
        if (!didDrag) openModal(Number(link.dataset.orbitOpen));
      });
    });

    orbitRoot.addEventListener("keydown", e => {
      if (e.key === "ArrowRight") { e.preventDefault(); stepOrbit(1); }
      if (e.key === "ArrowLeft") { e.preventDefault(); stepOrbit(-1); }
    });

    let lastTs = performance.now();
    function tickOrbit(ts) {
      const dt = Math.min(ts - lastTs, 64);
      lastTs = ts;
      if (targetAngle !== null) {
        const diff = targetAngle - angle;
        if (Math.abs(diff) < 0.2) { angle = targetAngle; targetAngle = null; }
        else { angle += diff * Math.min(1, dt / 110); }
      } else if (!reducedMotion.matches && !isDragging && !isHovering) {
        angle -= (360 / 34000) * dt;
        if (angle < -36000) angle += 36000;
      }
      updateOrbitVisuals();
      requestAnimationFrame(tickOrbit);
    }
    requestAnimationFrame(tickOrbit);

    /* ===========================
       PROJECT MODAL & RESUME MODAL
    ============================ */
    const projectModal = document.getElementById("projectModal");
    const modalMedia = document.getElementById("modalMedia");
    const modalKicker = document.getElementById("modalKicker");
    const modalTitle = document.getElementById("modalTitle");
    const modalDesc = document.getElementById("modalDesc");
    const modalResult = document.getElementById("modalResult");
    const modalTags = document.getElementById("modalTags");
    const modalLink = document.getElementById("modalLink");

    function openModal(idx) {
      const p = PROJECTS[idx];
      if (!p) return;
      modalKicker.textContent = `Project ${p.number} · ${p.catLabel}`;
      modalTitle.textContent = p.title;
      modalDesc.textContent = p.what;
      modalResult.textContent = p.result;
      modalTags.innerHTML = p.tags.map(t => `<li>${t}</li>`).join("");
      modalLink.textContent = `${p.linkLabel} ${p.isInternal ? "↓" : "↗"}`;
      modalLink.href = p.href;
      if (p.isInternal) {
        modalLink.removeAttribute("target");
        modalLink.removeAttribute("rel");
      } else {
        modalLink.setAttribute("target", "_blank");
        modalLink.setAttribute("rel", "noopener noreferrer");
      }
      if (p.photo) {
        modalMedia.innerHTML = `<img src="${p.photo}" alt="${p.alt}" />`;
        wireImageFallback(modalMedia.querySelector("img"), p);
      } else {
        modalMedia.innerHTML = buildMockPreview(p);
      }
      projectModal.classList.add("open");
      document.body.style.overflow = "hidden";
    }
    function closeProjectModal() {
      projectModal.classList.remove("open");
      document.body.style.overflow = "";
    }
    document.getElementById("modalClose").addEventListener("click", closeProjectModal);
    document.getElementById("modalDismiss").addEventListener("click", closeProjectModal);
    projectModal.addEventListener("click", e => { if (e.target === projectModal) closeProjectModal(); });
    modalLink.addEventListener("click", () => { if (modalLink.getAttribute("href").startsWith("#")) closeProjectModal(); });

    /* Resume Modal / Direct PDF */
    const resumeModal = document.getElementById("resumeModal");
    const resumeDirectLink = document.getElementById("resumeDirectLink");
    if (PROFILE_CONFIG.resumeUrl) {
      resumeDirectLink.href = PROFILE_CONFIG.resumeUrl;
      resumeDirectLink.hidden = false;
    }
    function openResume() {
      if (PROFILE_CONFIG.resumeUrl) {
        const a = document.createElement("a");
        a.href = PROFILE_CONFIG.resumeUrl;
        a.setAttribute("download", "");
        a.target = "_blank";
        a.rel = "noopener noreferrer";
        a.click();
        return;
      }
      resumeModal.classList.add("open");
      document.body.style.overflow = "hidden";
    }
    function closeResume() {
      resumeModal.classList.remove("open");
      document.body.style.overflow = "";
    }
    document.querySelectorAll("[data-open-resume]").forEach(btn => btn.addEventListener("click", openResume));
    document.getElementById("resumeClose").addEventListener("click", closeResume);
    resumeModal.addEventListener("click", e => { if (e.target === resumeModal) closeResume(); });
    document.getElementById("resumePrintBtn").addEventListener("click", () => window.print());

    window.addEventListener("keydown", e => {
      if (e.key !== "Escape") return;
      if (projectModal.classList.contains("open")) closeProjectModal();
      if (resumeModal.classList.contains("open")) closeResume();
      if (mobileDrawer.classList.contains("open")) setDrawer(false);
    });

    /* ===========================
       DASHBOARD CHARTS & SEARCH
    ============================ */
    const maxHour = Math.max(...HOURLY_DATA.map(d => d.value));
    document.getElementById("hourlyBars").innerHTML = HOURLY_DATA.map((d, i) => {
      const h = Math.max((d.value / maxHour) * 100, 4).toFixed(1);
      return `
        <div class="bar-col ${d.late ? "is-late" : ""}" style="--bh:${h}%">
          <span class="bar-tip">${d.time} · ${d.value} punch-ins</span>
          <span class="bar-track">
            <span class="bar-fill" style="height:${h}%; transition-delay:${i * 70}ms"></span>
            <span class="bar-val">${d.value}</span>
          </span>
          <span class="bar-lbl">${d.label}</span>
        </div>
      `;
    }).join("");

    const step = 304 / (TREND_DATA.length - 1);
    const pts = TREND_DATA.map((v, i) => [+(8 + i * step).toFixed(1), +(12 + (1 - (v - 70) / 16) * 76).toFixed(1)]);
    const lineD = pts.map(([x, y], i) => `${i === 0 ? "M" : "L"}${x} ${y}`).join(" ");
    const areaD = `${lineD} L312 92 L8 92 Z`;
    const lastPt = pts[pts.length - 1];
    document.getElementById("trendChart").innerHTML = `
      <svg class="trend-svg" viewBox="0 0 320 100" role="img" aria-label="On-time rate over the last 14 days">
        <defs>
          <linearGradient id="trendGrad" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" style="stop-color:var(--accent); stop-opacity:0.35"/>
            <stop offset="100%" style="stop-color:var(--accent); stop-opacity:0"/>
          </linearGradient>
        </defs>
        <path d="${areaD}" fill="url(#trendGrad)" />
        <path class="trend-path" d="${lineD}" pathLength="100" fill="none" style="stroke:var(--accent)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" />
        ${pts.map(([x, y], i) => `
          <g>
            <circle cx="${x}" cy="${y}" r="8" fill="transparent"><title>Day ${i + 1}: ${TREND_DATA[i]}% on time</title></circle>
            <circle cx="${x}" cy="${y}" r="${i === pts.length - 1 ? 4 : 2.3}" style="fill:${i === pts.length - 1 ? "#ffffff" : "var(--accent)"}"></circle>
          </g>
        `).join("")}
        <circle cx="${lastPt[0]}" cy="${lastPt[1]}" r="7" style="fill:var(--accent)" opacity="0.24"></circle>
      </svg>
      <div class="trend-axis"><span>5 Dec</span><span>11 Dec</span><span>18 Dec</span></div>
    `;

    const maxSite = Math.max(...SITE_DATA.map(s => s.value));
    document.getElementById("siteBars").innerHTML = SITE_DATA.map((s, i) => `
      <li>
        <span>${s.label}</span>
        <span class="site-track"><span class="site-fill" data-width="${((s.value / maxSite) * 100).toFixed(1)}%" style="transition-delay:${i * 80}ms"></span></span>
        <span class="site-val">${s.value}</span>
      </li>
    `).join("");

    let lateStatusFilter = "all";
    const lateSearch = document.getElementById("lateSearch");
    const lateList = document.getElementById("lateList");

    function renderLateList() {
      const q = lateSearch.value.trim().toLowerCase();
      const filtered = LATE_LIST.filter(item => {
        const matchTag = lateStatusFilter === "all" || item.tag === lateStatusFilter;
        const matchQuery = !q || item.code.toLowerCase().includes(q) || item.time.includes(q);
        return matchTag && matchQuery;
      });
      if (!filtered.length) {
        lateList.innerHTML = `<li class="late-empty" style="display:block;">No matching sample record found.</li>`;
        return;
      }
      lateList.innerHTML = filtered.map(item => `
        <li>
          <span>${item.code}</span>
          <span style="color:#94a3b8;">${item.time}</span>
          <span class="late-badge ${item.tag === "Very late" ? "strong" : ""}">${item.tag}</span>
        </li>
      `).join("");
    }
    lateSearch.addEventListener("input", renderLateList);
    document.querySelectorAll(".mini-filter").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".mini-filter").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        lateStatusFilter = btn.dataset.late;
        renderLateList();
      });
    });
    renderLateList();

    /* ===========================
       SCROLL REVEAL & COUNT-UP
    ============================ */
    function animateNumber(el, target) {
      if (reducedMotion.matches) { el.textContent = target.toLocaleString("en-US"); return; }
      const start = performance.now(), dur = 1100;
      const tick = now => {
        const t = Math.min((now - start) / dur, 1);
        el.textContent = Math.round(target * (1 - Math.pow(1 - t, 3))).toLocaleString("en-US");
        if (t < 1) requestAnimationFrame(tick);
      };
      requestAnimationFrame(tick);
    }

    document.querySelectorAll("[data-count]").forEach(el => animateNumber(el, Number(el.dataset.count)));

    const io = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (!entry.isIntersecting) return;
        const el = entry.target;
        el.classList.add("in-view");
        if (el.id === "dashShell") {
          el.querySelectorAll("[data-dash-count]").forEach(n => animateNumber(n, Number(n.dataset.dashCount)));
          el.querySelectorAll("[data-width]").forEach(bar => bar.style.width = bar.dataset.width);
        }
        io.unobserve(el);
      });
    }, { threshold: 0.14 });
    document.querySelectorAll(".reveal").forEach(el => io.observe(el));

    /* ===========================
       CONTACT FORM -> MAILTO
    ============================ */
    document.getElementById("contactForm").addEventListener("submit", e => {
      e.preventDefault();
      const name = document.getElementById("senderName").value.trim();
      const subject = document.getElementById("senderSubject").value.trim();
      const msg = document.getElementById("senderMsg").value.trim();
      const body = `${msg}\n\n— ${name}`;
      window.location.href = `mailto:nc971194@gmail.com?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
    });
  </script>
</body>
</html>
```

### Publishing Checklist
1. Save the file above as **`index.html`**.
2. Place your existing **`assets/`** folder next to it so your real portrait and screenshots load automatically (otherwise the built-in styled previews and `NK` badge display cleanly).
3. *(Optional)* Open `<script>` near the bottom and fill in `PROFILE_CONFIG` to activate your LinkedIn link everywhere and/or attach your custom PDF resume:
   ```js
   const PROFILE_CONFIG = {
     linkedinUrl: "https://www.linkedin.com/in/your-handle",
     resumeUrl: "./Nitin-Kumar-Resume.pdf"
   };
   ```
