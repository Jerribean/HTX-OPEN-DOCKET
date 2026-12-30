<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HTX // OPEN DOCKET — Public Case Triage & Transparency</title>
  <style>
    /* =====================================================================
       1. DESIGN TOKENS — LIQUID GLASS (DARK & LIGHT THEMES)
       ===================================================================== */
    :root {
      --ease-fluid: cubic-bezier(0.22, 1, 0.36, 1);
      --radius-xl: 22px;
      --radius-lg: 16px;
      --radius-md: 12px;
      --radius-pill: 9999px;
      --font-sans: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      --font-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Monaco, Consolas, "Liberation Mono", monospace;

      /* Tier accent colors */
      --p1: #ff4d6d;
      --p2: #ff7aa2;
      --p3: #ff9f1c;
      --p4: #a855f7;
      --p5: #06b6d4;
      --p6: #3b82f6;
      --p7: #10b981;
    }

    html[data-theme="dark"] {
      --bg-base: #07090f;
      --bg-elevated: rgba(16, 22, 38, 0.56);
      --glass-bg: rgba(18, 25, 44, 0.44);
      --glass-bg-hover: rgba(26, 36, 62, 0.58);
      --glass-bg-strong: rgba(11, 16, 29, 0.84);
      --glass-border: rgba(255, 255, 255, 0.12);
      --glass-border-top: rgba(255, 255, 255, 0.28);
      --glass-shadow: 0 14px 40px -12px rgba(0, 0, 0, 0.65), inset 0 1px 0 rgba(255, 255, 255, 0.14);
      --text-primary: #f1f5f9;
      --text-secondary: #94a3b8;
      --text-muted: #64748b;
      --input-bg: rgba(9, 13, 24, 0.58);
      --pill-bg: rgba(255, 255, 255, 0.14);
      --pill-border: rgba(255, 255, 255, 0.28);
      --divider: rgba(255, 255, 255, 0.08);
      --orb-1: rgba(0, 229, 255, 0.24);
      --orb-2: rgba(139, 92, 246, 0.26);
      --orb-3: rgba(236, 72, 153, 0.18);
      --accent: #38bdf8;
      --accent-soft: rgba(56, 189, 248, 0.16);
      --success: #34d399;
      --success-soft: rgba(52, 211, 153, 0.16);
      --warn: #fbbf24;
      --warn-soft: rgba(251, 191, 36, 0.16);
      --danger: #fb7185;
      --danger-soft: rgba(251, 113, 133, 0.16);
      --backdrop: rgba(3, 6, 14, 0.68);
      --scroll-thumb: rgba(255, 255, 255, 0.18);
    }

    html[data-theme="light"] {
      --bg-base: #eef2f9;
      --bg-elevated: rgba(255, 255, 255, 0.72);
      --glass-bg: rgba(255, 255, 255, 0.60);
      --glass-bg-hover: rgba(255, 255, 255, 0.84);
      --glass-bg-strong: rgba(255, 255, 255, 0.90);
      --glass-border: rgba(15, 23, 42, 0.10);
      --glass-border-top: rgba(255, 255, 255, 0.96);
      --glass-shadow: 0 14px 36px -14px rgba(15, 23, 42, 0.14), inset 0 1px 0 rgba(255, 255, 255, 0.92);
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --text-muted: #64748b;
      --input-bg: rgba(255, 255, 255, 0.72);
      --pill-bg: rgba(255, 255, 255, 0.92);
      --pill-border: rgba(15, 23, 42, 0.12);
      --divider: rgba(15, 23, 42, 0.08);
      --orb-1: rgba(56, 189, 248, 0.30);
      --orb-2: rgba(129, 140, 248, 0.25);
      --orb-3: rgba(148, 163, 184, 0.28);
      --accent: #0284c7;
      --accent-soft: rgba(2, 132, 199, 0.12);
      --success: #059669;
      --success-soft: rgba(5, 150, 105, 0.12);
      --warn: #d97706;
      --warn-soft: rgba(217, 119, 6, 0.12);
      --danger: #e11d48;
      --danger-soft: rgba(225, 29, 72, 0.12);
      --backdrop: rgba(15, 23, 42, 0.38);
      --scroll-thumb: rgba(15, 23, 42, 0.18);
    }

    /* =====================================================================
       2. RESET & BASE LAYOUT
       ===================================================================== */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      background: var(--bg-base);
      color: var(--text-primary);
      font-family: var(--font-sans);
      min-height: 100vh;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
      transition: background-color 0.45s var(--ease-fluid), color 0.35s var(--ease-fluid);
    }

    button, input, select {
      font-family: inherit;
      color: inherit;
    }

    button {
      cursor: pointer;
    }

    a {
      color: var(--accent);
      text-decoration: none;
    }
    a:hover {
      text-decoration: underline;
    }

    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: var(--scroll-thumb);
      border-radius: 9999px;
    }

    /* Ambient Drifting Orbs */
    .ambient-bg {
      position: fixed;
      inset: 0;
      z-index: 0;
      pointer-events: none;
      overflow: hidden;
    }

    .orb {
      position: absolute;
      border-radius: 50%;
      filter: blur(88px);
      will-change: transform;
      animation: drift 24s ease-in-out infinite alternate;
    }
    .orb-1 {
      width: 46vw;
      height: 46vw;
      max-width: 640px;
      max-height: 640px;
      top: -12%;
      left: -8%;
      background: radial-gradient(circle, var(--orb-1), transparent 70%);
    }
    .orb-2 {
      width: 42vw;
      height: 42vw;
      max-width: 580px;
      max-height: 580px;
      bottom: -14%;
      right: -8%;
      background: radial-gradient(circle, var(--orb-2), transparent 70%);
      animation-delay: -8s;
      animation-duration: 28s;
    }
    .orb-3 {
      width: 34vw;
      height: 34vw;
      max-width: 460px;
      max-height: 460px;
      top: 38%;
      left: 42%;
      background: radial-gradient(circle, var(--orb-3), transparent 70%);
      animation-delay: -14s;
      animation-duration: 32s;
    }

    @keyframes drift {
      0% { transform: translate(0, 0) scale(1); }
      50% { transform: translate(4vw, 3vh) scale(1.06); }
      100% { transform: translate(-3vw, -2vh) scale(0.96); }
    }

    /* Liquid Glass Surface Utility */
    .glass {
      background: var(--glass-bg);
      backdrop-filter: blur(22px) saturate(160%);
      -webkit-backdrop-filter: blur(22px) saturate(160%);
      border: 1px solid var(--glass-border);
      border-top-color: var(--glass-border-top);
      box-shadow: var(--glass-shadow);
      transition: background-color 0.3s var(--ease-fluid), border-color 0.3s var(--ease-fluid), transform 0.3s var(--ease-fluid), box-shadow 0.3s var(--ease-fluid);
    }

    .glass-strong {
      background: var(--glass-bg-strong);
      backdrop-filter: blur(26px) saturate(175%);
      -webkit-backdrop-filter: blur(26px) saturate(175%);
      border: 1px solid var(--glass-border);
      border-top-color: var(--glass-border-top);
      box-shadow: var(--glass-shadow);
    }

    /* App Shell */
    .app-shell {
      position: relative;
      z-index: 1;
      max-width: 1280px;
      margin: 0 auto;
      padding: 20px 16px 48px;
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    @media (min-width: 640px) {
      .app-shell {
        padding: 28px 24px 56px;
        gap: 20px;
      }
    }

    /* =====================================================================
       3. TOP BAR / HEADER
       ===================================================================== */
    .top-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      padding: 16px 20px;
      border-radius: var(--radius-xl);
    }

    .brand-group {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .brand-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
    }

    .brand-title {
      margin: 0;
      font-size: 1.35rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      line-height: 1.1;
    }
    @media (min-width: 640px) {
      .brand-title { font-size: 1.6rem; }
    }

    .brand-slash {
      color: var(--accent);
      font-weight: 700;
    }

    .brand-sub {
      margin: 0;
      font-size: 0.82rem;
      color: var(--text-secondary);
    }

    .mode-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 10px;
      border-radius: var(--radius-pill);
      font-family: var(--font-mono);
      font-size: 0.68rem;
      font-weight: 700;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      background: var(--accent-soft);
      color: var(--accent);
      border: 1px solid color-mix(in srgb, var(--accent) 35%, transparent);
    }

    .mode-pill.is-live {
      background: var(--success-soft);
      color: var(--success);
      border-color: color-mix(in srgb, var(--success) 40%, transparent);
    }

    .mode-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: currentColor;
      animation: pulse 2s ease-in-out infinite;
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.45; transform: scale(1.28); }
    }

    .header-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
      padding: 9px 14px;
      border-radius: var(--radius-pill);
      font-size: 0.8rem;
      font-weight: 600;
      border: 1px solid var(--glass-border);
      background: var(--glass-bg);
      color: var(--text-primary);
      transition: transform 0.2s var(--ease-fluid), background-color 0.2s var(--ease-fluid), border-color 0.2s var(--ease-fluid);
      white-space: nowrap;
    }
    .btn:hover {
      background: var(--glass-bg-hover);
      border-color: var(--accent);
      transform: translateY(-1px);
    }
    .btn:active {
      transform: translateY(0) scale(0.98);
    }

    .btn-accent {
      background: var(--accent-soft);
      color: var(--accent);
      border-color: color-mix(in srgb, var(--accent) 40%, transparent);
    }
    .btn-accent:hover {
      background: color-mix(in srgb, var(--accent) 24%, transparent);
    }

    .btn-warn {
      background: var(--warn-soft);
      color: var(--warn);
      border-color: color-mix(in srgb, var(--warn) 42%, transparent);
    }

    .btn-active {
      background: var(--warn-soft);
      color: var(--warn);
      border-color: color-mix(in srgb, var(--warn) 50%, transparent);
    }

    .badge-count {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-width: 20px;
      height: 18px;
      padding: 0 6px;
      border-radius: var(--radius-pill);
      font-family: var(--font-mono);
      font-size: 0.7rem;
      background: var(--divider);
      color: var(--text-primary);
    }

    /* Live Mode Banner (shown only when CSV/JSON imported) */
    .live-banner {
      display: none;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
      padding: 10px 16px;
      border-radius: var(--radius-lg);
      background: var(--success-soft);
      border: 1px solid color-mix(in srgb, var(--success) 38%, transparent);
      font-size: 0.82rem;
    }
    .live-banner.show {
      display: flex;
    }

    /* =====================================================================
       4. KPI SUMMARY ROW
       ===================================================================== */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 12px;
    }
    @media (min-width: 820px) {
      .kpi-grid {
        grid-template-columns: repeat(4, minmax(0, 1fr));
        gap: 14px;
      }
    }

    .kpi-card {
      padding: 16px 18px;
      border-radius: var(--radius-lg);
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .kpi-label {
      font-size: 0.72rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-secondary);
    }

    .kpi-value {
      font-family: var(--font-mono);
      font-size: 1.55rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      line-height: 1.15;
    }

    .kpi-sub {
      font-size: 0.75rem;
      color: var(--text-muted);
    }

    /* =====================================================================
       5. FLOATING CATEGORY PILL BAR (WITH ANIMATED SLIDING INDICATOR)
       ===================================================================== */
    .pill-nav {
      position: sticky;
      top: 12px;
      z-index: 20;
    }

    .pill-scroll {
      border-radius: var(--radius-pill);
      padding: 6px;
      overflow-x: auto;
      scrollbar-width: none;
    }
    .pill-scroll::-webkit-scrollbar {
      display: none;
    }

    .pill-rail {
      position: relative;
      display: inline-flex;
      align-items: center;
      gap: 4px;
      min-width: max-content;
    }

    .pill-indicator {
      position: absolute;
      top: 0;
      bottom: 0;
      left: 0;
      border-radius: var(--radius-pill);
      background: var(--pill-bg);
      border: 1px solid var(--pill-border);
      box-shadow: 0 4px 16px -4px rgba(0, 0, 0, 0.25);
      transition: transform 0.4s var(--ease-fluid), width 0.4s var(--ease-fluid);
      pointer-events: none;
      z-index: 0;
    }

    .pill-btn {
      position: relative;
      z-index: 1;
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 8px 14px;
      border-radius: var(--radius-pill);
      border: none;
      background: transparent;
      color: var(--text-secondary);
      font-size: 0.8rem;
      font-weight: 600;
      white-space: nowrap;
      transition: color 0.25s var(--ease-fluid);
    }
    .pill-btn:hover,
    .pill-btn.active {
      color: var(--text-primary);
    }

    .tier-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      flex-shrink: 0;
    }

    .pill-count {
      font-family: var(--font-mono);
      font-size: 0.7rem;
      color: var(--text-muted);
      background: var(--divider);
      padding: 1px 6px;
      border-radius: var(--radius-pill);
    }

    /* =====================================================================
       6. TOOLBAR (SEARCH, STAGE, SORT, PER-PAGE, VIEW TOGGLE)
       ===================================================================== */
    .toolbar {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    @media (min-width: 960px) {
      .toolbar {
        flex-direction: row;
        align-items: center;
        justify-content: space-between;
      }
    }

    .search-wrap {
      position: relative;
      flex: 1;
      min-width: 240px;
    }

    .search-icon {
      position: absolute;
      left: 14px;
      top: 50%;
      transform: translateY(-50%);
      color: var(--text-muted);
      pointer-events: none;
    }

    .search-input {
      width: 100%;
      padding: 11px 38px 11px 40px;
      border-radius: var(--radius-pill);
      border: 1px solid var(--glass-border);
      background: var(--input-bg);
      color: var(--text-primary);
      font-size: 0.86rem;
      outline: none;
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      transition: border-color 0.25s var(--ease-fluid), box-shadow 0.25s var(--ease-fluid);
    }
    .search-input::placeholder {
      color: var(--text-muted);
    }
    .search-input:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px var(--accent-soft);
    }

    .clear-btn {
      position: absolute;
      right: 10px;
      top: 50%;
      transform: translateY(-50%);
      width: 24px;
      height: 24px;
      border-radius: 50%;
      border: none;
      background: var(--divider);
      color: var(--text-secondary);
      display: none;
      align-items: center;
      justify-content: center;
      font-size: 0.85rem;
    }
    .clear-btn.show {
      display: flex;
    }

    .toolbar-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .select-control {
      padding: 9px 12px;
      border-radius: var(--radius-pill);
      border: 1px solid var(--glass-border);
      background: var(--input-bg);
      color: var(--text-primary);
      font-size: 0.78rem;
      font-weight: 500;
      outline: none;
      cursor: pointer;
    }
    .select-control:focus {
      border-color: var(--accent);
    }

    .view-toggle {
      display: inline-flex;
      padding: 3px;
      border-radius: var(--radius-pill);
      border: 1px solid var(--glass-border);
      background: var(--input-bg);
      gap: 2px;
    }

    .view-btn {
      padding: 6px 12px;
      border-radius: var(--radius-pill);
      border: none;
      background: transparent;
      color: var(--text-secondary);
      font-size: 0.78rem;
      font-weight: 600;
      transition: all 0.2s var(--ease-fluid);
    }
    .view-btn.active {
      background: var(--pill-bg);
      color: var(--text-primary);
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.16);
    }

    /* =====================================================================
       7. CASE GRID & COMPACT DOCKET TABLE
       ===================================================================== */
    .case-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 14px;
    }
    @media (min-width: 680px) {
      .case-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }
    @media (min-width: 1060px) {
      .case-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
    }

    .case-card {
      padding: 18px;
      border-radius: var(--radius-lg);
      display: flex;
      flex-direction: column;
      gap: 12px;
      cursor: pointer;
      position: relative;
      overflow: hidden;
    }
    .case-card:hover {
      background: var(--glass-bg-hover);
      transform: translateY(-3px);
      border-color: color-mix(in srgb, var(--card-accent, var(--accent)) 45%, var(--glass-border));
    }

    .card-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .card-badges {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 6px;
    }

    .case-id {
      font-family: var(--font-mono);
      font-size: 0.74rem;
      font-weight: 700;
      padding: 3px 9px;
      border-radius: var(--radius-pill);
      background: var(--divider);
      color: var(--text-primary);
    }

    .tier-badge {
      font-family: var(--font-mono);
      font-size: 0.68rem;
      font-weight: 700;
      padding: 3px 8px;
      border-radius: var(--radius-pill);
      border: 1px solid currentColor;
    }

    .bookmark-btn {
      width: 30px;
      height: 30px;
      border-radius: 50%;
      border: 1px solid var(--glass-border);
      background: transparent;
      color: var(--text-muted);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      transition: all 0.2s var(--ease-fluid);
    }
    .bookmark-btn:hover {
      color: var(--warn);
      border-color: var(--warn);
    }
    .bookmark-btn.saved {
      background: var(--warn-soft);
      color: var(--warn);
      border-color: var(--warn);
    }

    .card-title {
      margin: 0;
      font-size: 0.98rem;
      font-weight: 700;
      line-height: 1.3;
    }

    .card-statute {
      font-family: var(--font-mono);
      font-size: 0.74rem;
      color: var(--accent);
      margin-top: 2px;
    }

    .card-meta {
      font-size: 0.78rem;
      color: var(--text-secondary);
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .card-footer {
      margin-top: auto;
      padding-top: 10px;
      border-top: 1px solid var(--divider);
      display: flex;
      flex-direction: column;
      gap: 7px;
    }

    .progress-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 0.72rem;
      color: var(--text-secondary);
    }

    .progress-track {
      height: 5px;
      border-radius: var(--radius-pill);
      background: var(--divider);
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      border-radius: var(--radius-pill);
      transition: width 0.5s var(--ease-fluid);
    }

    /* Compact Docket Table */
    .table-wrap {
      border-radius: var(--radius-lg);
      overflow: hidden;
    }

    .table-scroll {
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
      font-size: 0.8rem;
    }

    thead th {
      padding: 12px 14px;
      font-size: 0.7rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-secondary);
      border-bottom: 1px solid var(--divider);
      white-space: nowrap;
    }

    tbody tr {
      border-bottom: 1px solid var(--divider);
      cursor: pointer;
      transition: background-color 0.2s var(--ease-fluid);
    }
    tbody tr:last-child {
      border-bottom: none;
    }
    tbody tr:hover {
      background: var(--glass-bg-hover);
    }

    tbody td {
      padding: 12px 14px;
      vertical-align: middle;
    }

    .mono {
      font-family: var(--font-mono);
    }

    /* Empty State */
    .empty-state {
      padding: 48px 24px;
      border-radius: var(--radius-xl);
      text-align: center;
    }

    /* =====================================================================
       8. PAGINATION BAR
       ===================================================================== */
    .pagination-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 18px;
      border-radius: var(--radius-lg);
      font-size: 0.8rem;
      color: var(--text-secondary);
    }

    .page-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .page-input {
      width: 68px;
      padding: 6px 8px;
      border-radius: var(--radius-md);
      border: 1px solid var(--glass-border);
      background: var(--input-bg);
      color: var(--text-primary);
      font-family: var(--font-mono);
      font-size: 0.78rem;
      text-align: center;
      outline: none;
    }
    .page-input:focus {
      border-color: var(--accent);
    }

    .btn:disabled {
      opacity: 0.4;
      cursor: not-allowed;
      transform: none;
    }

    /* =====================================================================
       9. SLIDE-OVER DETAIL DRAWER
       ===================================================================== */
    .drawer-backdrop {
      position: fixed;
      inset: 0;
      z-index: 40;
      background: var(--backdrop);
      backdrop-filter: blur(4px);
      -webkit-backdrop-filter: blur(4px);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.3s var(--ease-fluid);
    }
    .drawer-backdrop.open {
      opacity: 1;
      pointer-events: auto;
    }

    .drawer {
      position: fixed;
      top: 0;
      right: 0;
      bottom: 0;
      z-index: 50;
      width: 100%;
      max-width: 540px;
      display: flex;
      flex-direction: column;
      transform: translateX(100%);
      transition: transform 0.42s var(--ease-fluid);
      border-left: 1px solid var(--glass-border);
    }
    .drawer.open {
      transform: translateX(0);
    }

    .drawer-header {
      padding: 18px 22px;
      border-bottom: 1px solid var(--divider);
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
    }

    .drawer-body {
      flex: 1;
      overflow-y: auto;
      padding: 20px 22px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .drawer-footer {
      padding: 16px 22px;
      border-top: 1px solid var(--divider);
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    .detail-box {
      padding: 14px 16px;
      border-radius: var(--radius-lg);
      background: var(--input-bg);
      border: 1px solid var(--glass-border);
    }

    .detail-label {
      font-size: 0.68rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
      margin-bottom: 4px;
    }

    .detail-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 10px;
    }

    /* Horizontal Case Progression Pipeline Stepper */
    .pipeline {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 4px;
      overflow-x: auto;
      padding: 8px 0 4px;
    }

    .pipe-step {
      flex: 1;
      min-width: 72px;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      position: relative;
      gap: 6px;
    }

    .pipe-dot {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      border: 2px solid var(--glass-border);
      background: var(--bg-base);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.65rem;
      font-weight: 700;
      z-index: 1;
      transition: all 0.3s var(--ease-fluid);
    }

    .pipe-step.done .pipe-dot {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
    }

    .pipe-step.current .pipe-dot {
      border-color: var(--accent);
      box-shadow: 0 0 0 4px var(--accent-soft);
      color: var(--accent);
    }

    .pipe-label {
      font-size: 0.66rem;
      line-height: 1.25;
      color: var(--text-muted);
    }
    .pipe-step.done .pipe-label,
    .pipe-step.current .pipe-label {
      color: var(--text-primary);
      font-weight: 600;
    }

    .timeline-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
      padding-left: 14px;
      border-left: 2px solid var(--divider);
    }

    .timeline-item {
      position: relative;
      font-size: 0.8rem;
    }
    .timeline-item::before {
      content: "";
      position: absolute;
      left: -19px;
      top: 5px;
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent);
    }

    .cjis-note {
      padding: 12px 14px;
      border-radius: var(--radius-md);
      background: var(--success-soft);
      border: 1px solid color-mix(in srgb, var(--success) 35%, transparent);
      color: var(--success);
      font-size: 0.76rem;
      line-height: 1.45;
    }

    /* =====================================================================
       10. MODALS (CSV/JSON IMPORTER & DATA PORTALS)
       ===================================================================== */
    .modal-overlay {
      position: fixed;
      inset: 0;
      z-index: 60;
      background: var(--backdrop);
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    .modal-overlay.open {
      display: flex;
    }

    .modal-card {
      width: 100%;
      max-width: 600px;
      max-height: 88vh;
      overflow-y: auto;
      border-radius: var(--radius-xl);
      padding: 24px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .modal-header {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
    }

    .modal-title {
      margin: 0;
      font-size: 1.2rem;
      font-weight: 700;
    }

    .dropzone {
      border: 2px dashed color-mix(in srgb, var(--accent) 45%, transparent);
      border-radius: var(--radius-lg);
      padding: 32px 20px;
      text-align: center;
      cursor: pointer;
      background: var(--accent-soft);
      transition: all 0.25s var(--ease-fluid);
    }
    .dropzone.dragover {
      border-color: var(--accent);
      transform: scale(1.01);
    }

    .portal-card {
      display: block;
      padding: 14px 16px;
      border-radius: var(--radius-lg);
      background: var(--input-bg);
      border: 1px solid var(--glass-border);
      color: var(--text-primary);
      text-decoration: none;
      transition: border-color 0.2s var(--ease-fluid), transform 0.2s var(--ease-fluid);
    }
    .portal-card:hover {
      border-color: var(--accent);
      transform: translateY(-1px);
      text-decoration: none;
    }

    .portal-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-weight: 700;
      font-size: 0.9rem;
      margin-bottom: 4px;
    }

    .portal-desc {
      margin: 0;
      font-size: 0.78rem;
      color: var(--text-secondary);
      line-height: 1.4;
    }

    /* Toast Notification */
    .toast {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translate(-50%, 16px);
      z-index: 80;
      padding: 10px 18px;
      border-radius: var(--radius-pill);
      font-size: 0.8rem;
      font-weight: 600;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s var(--ease-fluid), transform 0.3s var(--ease-fluid);
    }
    .toast.show {
      opacity: 1;
      transform: translate(-50%, 0);
    }

    .footer {
      padding-top: 14px;
      border-top: 1px solid var(--divider);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      font-size: 0.76rem;
      color: var(--text-muted);
    }

    .hidden { display: none !important; }
  </style>
</head>
<body>

  <!-- Ambient Liquid Glass Background Orbs -->
  <div class="ambient-bg" aria-hidden="true">
    <div class="orb orb-1"></div>
    <div class="orb orb-2"></div>
    <div class="orb orb-3"></div>
  </div>

  <!-- Main Application Shell -->
  <div class="app-shell">

    <!-- 1. Top Bar -->
    <header class="top-bar glass">
      <div class="brand-group">
        <div class="brand-row">
          <h1 class="brand-title">HTX <span class="brand-slash">//</span> OPEN DOCKET</h1>
          <span id="modePill" class="mode-pill">
            <span class="mode-dot"></span>
            <span id="modePillText">SIMULATED 264,371</span>
          </span>
        </div>
        <p class="brand-sub">CJIS-safe public open &amp; suspended case triage explorer for Houston, Texas.</p>
      </div>

      <div class="header-actions">
        <button id="watchlistBtn" type="button" class="btn" aria-pressed="false">
          <span>★ Watchlist</span>
          <span id="watchlistCount" class="badge-count">0</span>
        </button>
        <button id="importBtn" type="button" class="btn btn-accent">
          ↑ Import CSV/JSON
        </button>
        <button id="portalsBtn" type="button" class="btn">
          Data Portals
        </button>
        <button id="themeBtn" type="button" class="btn" aria-label="Switch Dark or Light Glass theme">
          <span id="themeBtnIcon">☀</span>
          <span id="themeBtnLabel">Light Glass</span>
        </button>
      </div>
    </header>

    <!-- Live Mode Banner (shown only when real CSV/JSON is loaded) -->
    <div id="liveBanner" class="live-banner">
      <span id="liveBannerText">Viewing imported dataset.</span>
      <button id="resetDemoBtn" type="button" class="btn btn-warn">Reset to 264,371 Simulated</button>
    </div>

    <!-- 2. KPI Summary Row -->
    <section class="kpi-grid" aria-label="Summary Metrics">
      <div class="kpi-card glass">
        <span class="kpi-label">Total Cases</span>
        <span id="kpiTotal" class="kpi-value">264,371</span>
        <span id="kpiTotalSub" class="kpi-sub">Across 7 priority tiers</span>
      </div>
      <div class="kpi-card glass">
        <span class="kpi-label">P1–P2 Urgent Count</span>
        <span id="kpiUrgent" class="kpi-value" style="color: var(--p1);">10,517</span>
        <span class="kpi-sub">Homicide &amp; SVU priority</span>
      </div>
      <div class="kpi-card glass">
        <span class="kpi-label">Audit Reopened Count</span>
        <span id="kpiReopened" class="kpi-value" style="color: var(--accent);">0</span>
        <span class="kpi-sub">Active post-2024 review</span>
      </div>
      <div class="kpi-card glass">
        <span class="kpi-label">Watchlist Saved Count</span>
        <span id="kpiWatchlist" class="kpi-value" style="color: var(--warn);">0</span>
        <span class="kpi-sub">Saved locally in browser</span>
      </div>
    </section>

    <!-- 3. Floating Category Pill Bar -->
    <nav class="pill-nav" aria-label="Priority Categories">
      <div class="pill-scroll glass-strong">
        <div id="pillRail" class="pill-rail">
          <div id="pillIndicator" class="pill-indicator"></div>
          <!-- Pills populated by JS -->
        </div>
      </div>
    </nav>

    <!-- 4. Toolbar -->
    <section class="toolbar" aria-label="Search and Filters">
      <div class="search-wrap">
        <span class="search-icon" aria-hidden="true">⌕</span>
        <input
          id="searchInput"
          type="text"
          class="search-input"
          placeholder="Search Case ID, Offense, Texas Penal Code (e.g. TPC § 22.02), District, Division..."
          autocomplete="off"
        />
        <button id="clearSearchBtn" type="button" class="clear-btn" aria-label="Clear search">×</button>
      </div>

      <div class="toolbar-controls">
        <select id="stageFilter" class="select-control" aria-label="Filter by progression stage">
          <option value="all">Stage: All</option>
          <option value="0">Intake</option>
          <option value="1">SL-Code Suspended</option>
          <option value="2">2024 Audit Reopened</option>
          <option value="3">Under Detective Review</option>
          <option value="4">Victim Contacted</option>
          <option value="5">Cleared</option>
        </select>

        <select id="sortSelect" class="select-control" aria-label="Sort cases">
          <option value="priority">Sort: Priority</option>
          <option value="newest">Sort: Newest</option>
          <option value="oldest">Sort: Oldest</option>
          <option value="id">Sort: Case ID</option>
        </select>

        <select id="perPageSelect" class="select-control" aria-label="Cases per page">
          <option value="24">24 / page</option>
          <option value="48">48 / page</option>
          <option value="96">96 / page</option>
        </select>

        <div class="view-toggle" role="group" aria-label="View mode">
          <button id="gridViewBtn" type="button" class="view-btn active">Grid</button>
          <button id="tableViewBtn" type="button" class="view-btn">Docket</button>
        </div>
      </div>
    </section>

    <!-- Main Results Workspace -->
    <main id="resultsArea" aria-live="polite"></main>

    <!-- Empty State -->
    <div id="emptyState" class="empty-state glass hidden">
      <h3 style="margin:0 0 6px;">No matching cases found</h3>
      <p style="margin:0 0 16px; color:var(--text-secondary); font-size:0.86rem;">Try adjusting your search query, category tier, stage filter, or Watchlist toggle.</p>
      <button id="clearFiltersBtn" type="button" class="btn btn-accent">Reset All Filters</button>
    </div>

    <!-- 5. Pagination Bar -->
    <div id="paginationBar" class="pagination-bar glass">
      <div id="paginationSummary">Showing 1–24 of 264,371</div>
      <div class="page-controls">
        <button id="prevBtn" type="button" class="btn">← Prev</button>
        <span id="pageIndicator" class="mono" style="font-size:0.78rem;">Page 1 of 11,016</span>
        <button id="nextBtn" type="button" class="btn">Next →</button>
        <label class="mono" style="font-size:0.74rem; display:inline-flex; align-items:center; gap:6px;">
          Go to
          <input id="pageJumpInput" type="number" min="1" value="1" class="page-input" aria-label="Go to page number" />
        </label>
      </div>
    </div>

    <!-- Footer -->
    <footer class="footer">
      <span class="mono">HTX // OPEN DOCKET · Self-Contained Civic Prototype</span>
      <span>Built for transparency, calm triage, and safer policing in Houston. Public/redacted schemas only.</span>
    </footer>
  </div>

  <!-- 6. Slide-Over Detail Drawer -->
  <div id="drawerBackdrop" class="drawer-backdrop"></div>
  <aside id="detailDrawer" class="drawer glass-strong" aria-hidden="true" aria-label="Case detail drawer">
    <div class="drawer-header">
      <div>
        <div id="drawerCaseId" class="mono" style="font-size:0.76rem; color:var(--accent); font-weight:700;"></div>
        <h2 id="drawerTitle" style="margin:4px 0 0; font-size:1.15rem; font-weight:700; line-height:1.25;"></h2>
      </div>
      <button id="closeDrawerBtn" type="button" class="btn" aria-label="Close detail drawer">✕</button>
    </div>
    <div id="drawerBody" class="drawer-body"></div>
    <div class="drawer-footer">
      <button id="drawerBookmarkBtn" type="button" class="btn" style="flex:1;"></button>
      <button id="drawerCopyBtn" type="button" class="btn btn-accent" style="flex:1;">Copy Case ID</button>
    </div>
  </aside>

  <!-- 7. Drag-and-Drop CSV/JSON Importer Modal -->
  <div id="importModal" class="modal-overlay" role="dialog" aria-modal="true" aria-labelledby="importModalTitle">
    <div class="modal-card glass-strong">
      <div class="modal-header">
        <div>
          <div class="mono" style="font-size:0.68rem; color:var(--accent); text-transform:uppercase; letter-spacing:0.06em;">Client-Side Parser · Zero Upload</div>
          <h2 id="importModalTitle" class="modal-title">Import CSV or JSON Dataset</h2>
        </div>
        <button id="closeImportBtn" type="button" class="btn" aria-label="Close importer modal">✕</button>
      </div>
      <p style="margin:0; font-size:0.84rem; color:var(--text-secondary); line-height:1.5;">
        Drop any real HPD NIBRS CSV or JSON file below. Common columns (<span class="mono">Incident</span>, <span class="mono">NIBRSDescription</span>, <span class="mono">RMSOccurrenceDate</span>, <span class="mono">ZIPCode</span>, <span class="mono">Beat</span>, <span class="mono">OffenseCount</span>) are auto-mapped locally in your browser.
      </p>
      <label id="dropzone" for="fileInput" class="dropzone">
        <input id="fileInput" type="file" accept=".csv,.json,text/csv,application/json" class="hidden" />
        <div style="font-size:1.8rem; margin-bottom:8px;">↑</div>
        <div style="font-weight:700; font-size:0.95rem;">Drag &amp; drop a .csv or .json file here</div>
        <div style="font-size:0.78rem; color:var(--text-secondary); margin-top:4px;">or click to browse from your device</div>
      </label>
      <div id="importStatus" class="mono" style="font-size:0.78rem; color:var(--accent); display:none;"></div>
    </div>
  </div>

  <!-- 8. Data Portals Modal -->
  <div id="portalsModal" class="modal-overlay" role="dialog" aria-modal="true" aria-labelledby="portalsModalTitle">
    <div class="modal-card glass-strong">
      <div class="modal-header">
        <div>
          <div class="mono" style="font-size:0.68rem; color:var(--accent); text-transform:uppercase; letter-spacing:0.06em;">Official Public Sources</div>
          <h2 id="portalsModalTitle" class="modal-title">Houston &amp; Harris County Data Portals</h2>
        </div>
        <button id="closePortalsBtn" type="button" class="btn" aria-label="Close portals modal">✕</button>
      </div>

      <a class="portal-card" href="https://www.houstontx.gov/police/cs/Houston_NIBRS_Crime_Data.htm" target="_blank" rel="noopener noreferrer">
        <div class="portal-head"><span>HPD NIBRS Crime Data</span><span class="mono" style="font-size:0.74rem; color:var(--accent);">CSV / XLSX ↗</span></div>
        <p class="portal-desc">Monthly incident-level exports from the Houston Police Department with Incident ID, NIBRSDescription, RMSOccurrenceDate, Beat, Street, and ZIPCode.</p>
      </a>

      <a class="portal-card" href="https://data.houstontx.gov" target="_blank" rel="noopener noreferrer">
        <div class="portal-head"><span>City of Houston Open Data Portal</span><span class="mono" style="font-size:0.74rem; color:var(--accent);">CSV / JSON ↗</span></div>
        <p class="portal-desc">Municipal repository for public safety datasets, 311 requests, and Department of Neighborhoods code enforcement logs.</p>
      </a>

      <a class="portal-card" href="https://www.hcdistrictclerk.com" target="_blank" rel="noopener noreferrer">
        <div class="portal-head"><span>Harris County District Clerk Bulk Data</span><span class="mono" style="font-size:0.74rem; color:var(--accent);">Bulk CSV ↗</span></div>
        <p class="portal-desc">Public criminal and civil court docket records including filing dates, case statuses, and court assignments.</p>
      </a>

      <a class="portal-card" href="https://www.houstontx.gov/police/public-information" target="_blank" rel="noopener noreferrer">
        <div class="portal-head"><span>HPD Public Information Act Requests</span><span class="mono" style="font-size:0.74rem; color:var(--accent);">Portal ↗</span></div>
        <p class="portal-desc">Official Texas Public Information Act request portal for aggregate clearance logs and suspended-report summaries.</p>
      </a>

      <div class="cjis-note">
        <strong>CJIS-Safe Notice:</strong> This interface operates strictly on public, redacted schemas (no PII, no victim identities, no non-public CJIS records, and no internal RMS credentials). All CSV/JSON imports stay 100% inside your local browser session.
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="toast glass-strong" role="status" aria-live="polite"></div>

  <script>
    (function () {
      'use strict';

      // ===================================================================
      // 1. CONSTANTS & PRIORITY TIERS (264,371 SL-Code Distribution)
      // ===================================================================
      const SIM_TOTAL = 264371;
      const STORAGE_THEME = 'htx_docket_theme_v3';
      const STORAGE_BOOKMARKS = 'htx_docket_bookmarks_v3';

      const STAGES = [
        'Intake',
        'SL-Code Suspended',
        '2024 Audit Reopened',
        'Under Detective Review',
        'Victim Contacted',
        'Cleared'
      ];

      const TIERS = [
        { id: 'all', label: 'All Cases', short: 'All Cases', code: 'ALL', color: '#38bdf8', count: SIM_TOTAL },
        { id: 'p1', label: 'Homicide & Missing Persons', short: 'P1 · Homicide', code: 'P1', color: '#ff4d6d', count: 6500 },
        { id: 'p2', label: 'Sexual Assault & SVU', short: 'P2 · SVU', code: 'P2', color: '#ff7aa2', count: 4017 },
        { id: 'p3', label: 'Aggravated Assault & Violent Crime', short: 'P3 · Assault', code: 'P3', color: '#ff9f1c', count: 109000 },
        { id: 'p4', label: 'Burglary & Robbery', short: 'P4 · Burglary', code: 'P4', color: '#a855f7', count: 26854 },
        { id: 'p5', label: 'Auto Theft & Grand Theft', short: 'P5 · Auto Theft', code: 'P5', color: '#06b6d4', count: 27000 },
        { id: 'p6', label: 'Fraud & Financial Crime', short: 'P6 · Fraud', code: 'P6', color: '#3b82f6', count: 68000 },
        { id: 'p7', label: 'Property & Misc. Incidents', short: 'P7 · Property', code: 'P7', color: '#10b981', count: 23000 },
      ];

      const TIER_MAP = {};
      const TIER_RANGES = [];
      let cursor = 0;
      for (const t of TIERS) {
        TIER_MAP[t.id] = t;
        if (t.id !== 'all') {
          TIER_RANGES.push({ id: t.id, start: cursor, end: cursor + t.count });
          cursor += t.count;
        }
      }

      const OFFENSE_CATALOG = {
        p1: [
          { title: 'Murder — Unresolved', statute: 'TPC § 19.02 Murder', desc: 'Intentionally or knowingly causing the death of an individual. Flagged for priority Homicide Division follow-up.' },
          { title: 'Capital Murder Investigation', statute: 'TPC § 19.03 Capital Murder', desc: 'Aggravated homicide offense under statutory review for witness re-interview and forensic leads.' },
          { title: 'Missing Person — High Risk', statute: 'TPC § 25.04 / Missing Adult', desc: 'High-risk disappearance logged for active location and database cross-check.' }
        ],
        p2: [
          { title: 'Sexual Assault — SVU Review', statute: 'TPC § 22.011 Sexual Assault', desc: 'Assigned to Special Victims Division for forensic kit tracking and victim advocacy outreach.' },
          { title: 'Aggravated Sexual Assault', statute: 'TPC § 22.021 Agg. Sexual Assault', desc: 'High-priority felony offense escalated in the 2024 supplemental personnel audit.' },
          { title: 'Indecency w/ Child Report', statute: 'TPC § 21.11 Indecency w/ Child', desc: 'Redacted juvenile-adjacent case record queued for SVU detective assignment.' }
        ],
        p3: [
          { title: 'Aggravated Assault', statute: 'TPC § 22.02 Aggravated Assault', desc: 'Assault involving serious bodily injury or a deadly weapon. Eligible for beat-level detective triage.' },
          { title: 'Family Violence Assault', statute: 'TPC § 22.01 Assault / Family Violence', desc: 'Domestic incident report flagged for follow-up safety planning and status update.' },
          { title: 'Deadly Conduct', statute: 'TPC § 22.05 Deadly Conduct', desc: 'Reckless conduct placing another in imminent danger of serious bodily injury.' }
        ],
        p4: [
          { title: 'Burglary of Habitation', statute: 'TPC § 30.02 Burglary', desc: 'Unauthorized entry into a residence with intent to commit theft or felony.' },
          { title: 'Aggravated Robbery', statute: 'TPC § 29.03 Aggravated Robbery', desc: 'Theft involving threats or use of a deadly weapon. Pending video canvass review.' },
          { title: 'Burglary of Building', statute: 'TPC § 30.02 Burglary', desc: 'Commercial or non-residential forced entry logged under Burglary & Theft.' }
        ],
        p5: [
          { title: 'Auto Theft — Passenger Vehicle', statute: 'TPC § 31.03 Theft', desc: 'Stolen motor vehicle entered into NCIC/TCIC; awaiting license-plate reader correlation.' },
          { title: 'Unauthorized Use of Vehicle', statute: 'TPC § 31.07 UUMV', desc: 'Operation of a motor-propelled vehicle without the owner’s effective consent.' },
          { title: 'Burglary of Motor Vehicle', statute: 'TPC § 30.04 Burglary of Vehicle', desc: 'Forced entry into a parked vehicle with property loss reported.' }
        ],
        p6: [
          { title: 'Forgery — Financial Instrument', statute: 'TPC § 32.21 Forgery', desc: 'Altered or fabricated check, document, or payment instrument submitted for review.' },
          { title: 'Fraudulent Use of ID', statute: 'TPC § 32.51 Identity Theft', desc: 'Unauthorized possession or use of identifying information.' },
          { title: 'Credit / Debit Card Abuse', statute: 'TPC § 32.31 Card Abuse', desc: 'Unauthorized financial transaction reported to Property & Financial Crimes.' }
        ],
        p7: [
          { title: 'Criminal Mischief — Property', statute: 'TPC § 28.03 Criminal Mischief', desc: 'Intentional damage or destruction of tangible property.' },
          { title: 'Theft — Misdemeanor / Misc', statute: 'TPC § 31.03 Theft', desc: 'Non-violent property theft below felony threshold.' },
          { title: 'Criminal Trespass', statute: 'TPC § 30.05 Criminal Trespass', desc: 'Unauthorized presence on private property after notice.' }
        ]
      };

      const LOCATIONS = [
        { division: 'Central Patrol', district: 'Downtown', beat: '1A10', zip: '77002' },
        { division: 'Central Patrol', district: 'Montrose', beat: '1A40', zip: '77006' },
        { division: 'North Patrol', district: 'Heights', beat: '2A50', zip: '77008' },
        { division: 'Eastside Patrol', district: 'East End', beat: '11H10', zip: '77012' },
        { division: 'South Central', district: 'Midtown', beat: '10H30', zip: '77004' },
        { division: 'South Central', district: 'Third Ward', beat: '10H40', zip: '77004' },
        { division: 'Westside Patrol', district: 'Galleria / Uptown', beat: '18F20', zip: '77056' },
        { division: 'Westside Patrol', district: 'Westchase', beat: '18F40', zip: '77042' },
        { division: 'North Belt', district: 'Greenspoint', beat: '22B30', zip: '77060' },
        { division: 'Southeast Patrol', district: 'South Park', beat: '14D20', zip: '77033' },
        { division: 'Southwest Patrol', district: 'Meyerland', beat: '15E30', zip: '77096' },
        { division: 'Northwest Patrol', district: 'Spring Branch', beat: '5F10', zip: '77055' }
      ];

      // ===================================================================
      // 2. DETERMINISTIC PRNG & LAZY CASE GENERATOR (ZERO-LAG 264,371 SCALE)
      // ===================================================================
      function hash32(n) {
        let x = (n + 1) | 0;
        x = Math.imul(x ^ (x >>> 16), 0x45d9f3b);
        x = Math.imul(x ^ (x >>> 16), 0x45d9f3b);
        x = x ^ (x >>> 16);
        return x >>> 0;
      }

      function generateSimCase(globalIndex) {
        let tierId = 'p7';
        let localIdx = globalIndex;
        for (const r of TIER_RANGES) {
          if (globalIndex >= r.start && globalIndex < r.end) {
            tierId = r.id;
            localIdx = globalIndex - r.start;
            break;
          }
        }
        const tier = TIER_MAP[tierId];
        const h1 = hash32(globalIndex * 3 + 11);
        const h2 = hash32(globalIndex * 7 + 23);
        const h3 = hash32(globalIndex * 13 + 37);

        const year = 2016 + (h1 % 11); // 2016–2026
        const month = 1 + (h2 % 12);
        const day = 1 + (h3 % 28);
        const dateFiled = `${year}-${String(month).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
        const seq = String((localIdx + 1) % 1000000).padStart(6, '0');
        const id = `HPD-${year}-${seq}`;

        const offenses = OFFENSE_CATALOG[tierId];
        const off = offenses[h1 % offenses.length];
        const loc = LOCATIONS[h2 % LOCATIONS.length];

        // Realistic stage distribution: P1-P2 pushed further through audit review
        let stageIdx;
        if (tierId === 'p1' || tierId === 'p2') {
          stageIdx = 2 + (h3 % 4); // 2..5
        } else {
          stageIdx = h3 % 6; // 0..5
        }

        const basePriority = 99 - (TIERS.findIndex(t => t.id === tierId) - 1) * 11;
        const priorityScore = Math.max(18, Math.min(99, basePriority - (h2 % 9)));

        const timeline = [
          { date: dateFiled, event: `Intake report logged — ${loc.division} (Beat ${loc.beat})` }
        ];
        if (stageIdx >= 1) timeline.push({ date: `${Math.min(2024, year + 1)}-02-14`, event: 'Assigned SL-Code (Suspended — Lack of Personnel)' });
        if (stageIdx >= 2) timeline.push({ date: '2024-07-31', event: 'Flagged & reopened under 2024 HPD supplemental audit' });
        if (stageIdx >= 3) timeline.push({ date: '2025-01-19', event: `Queued under Detective Review (${tier.label})` });
        if (stageIdx >= 4) timeline.push({ date: '2025-06-08', event: 'Victim / complainant notified (redacted outreach log)' });
        if (stageIdx >= 5) timeline.push({ date: '2026-03-12', event: 'Case cleared / administrative disposition recorded' });

        return {
          id,
          tierId,
          tierCode: tier.code,
          tierLabel: tier.label,
          tierColor: tier.color,
          title: off.title,
          statute: off.statute,
          summary: off.desc,
          division: loc.division,
          district: loc.district,
          beat: loc.beat,
          zip: loc.zip,
          dateFiled,
          stageIdx,
          stageLabel: STAGES[stageIdx],
          priorityScore,
          timeline,
          isSimulated: true
        };
      }

      // Compute deterministic approximate audit-reopened count for 264,371 simulation
      const SIM_REOPENED_COUNT = Math.round(
        6500 * 0.25 + 4017 * 0.25 + (SIM_TOTAL - 10517) * (1 / 6)
      );

      // ===================================================================
      // 3. STATE & PERSISTENCE
      // ===================================================================
      function loadBookmarks() {
        try {
          const raw = localStorage.getItem(STORAGE_BOOKMARKS);
          return raw ? new Set(JSON.parse(raw)) : new Set();
        } catch (e) {
          return new Set();
        }
      }

      function saveBookmarks() {
        try {
          localStorage.setItem(STORAGE_BOOKMARKS, JSON.stringify([...state.bookmarks]));
        } catch (e) { /* ignore storage quota errors */ }
      }

      const state = {
        theme: localStorage.getItem(STORAGE_THEME) || 'dark',
        mode: 'sim', // 'sim' | 'live'
        importedCases: [],
        importedCounts: {},
        activeTier: 'all',
        stageFilter: 'all',
        searchQuery: '',
        sortBy: 'priority',
        perPage: 24,
        page: 1,
        viewMode: 'grid',
        watchlistOnly: false,
        bookmarks: loadBookmarks(),
        bookmarkCache: new Map(), // caches full objects for watchlist view in sim mode
        selectedCase: null
      };

      // ===================================================================
      // 4. DOM REFERENCES
      // ===================================================================
      const $ = (id) => document.getElementById(id);

      const modePill = $('modePill');
      const modePillText = $('modePillText');
      const watchlistBtn = $('watchlistBtn');
      const watchlistCount = $('watchlistCount');
      const importBtn = $('importBtn');
      const portalsBtn = $('portalsBtn');
      const themeBtn = $('themeBtn');
      const themeBtnIcon = $('themeBtnIcon');
      const themeBtnLabel = $('themeBtnLabel');
      const liveBanner = $('liveBanner');
      const liveBannerText = $('liveBannerText');
      const resetDemoBtn = $('resetDemoBtn');

      const kpiTotal = $('kpiTotal');
      const kpiTotalSub = $('kpiTotalSub');
      const kpiUrgent = $('kpiUrgent');
      const kpiReopened = $('kpiReopened');
      const kpiWatchlist = $('kpiWatchlist');

      const pillRail = $('pillRail');
      const pillIndicator = $('pillIndicator');

      const searchInput = $('searchInput');
      const clearSearchBtn = $('clearSearchBtn');
      const stageFilter = $('stageFilter');
      const sortSelect = $('sortSelect');
      const perPageSelect = $('perPageSelect');
      const gridViewBtn = $('gridViewBtn');
      const tableViewBtn = $('tableViewBtn');

      const resultsArea = $('resultsArea');
      const emptyState = $('emptyState');
      const clearFiltersBtn = $('clearFiltersBtn');

      const paginationBar = $('paginationBar');
      const paginationSummary = $('paginationSummary');
      const prevBtn = $('prevBtn');
      const nextBtn = $('nextBtn');
      const pageIndicator = $('pageIndicator');
      const pageJumpInput = $('pageJumpInput');

      const drawerBackdrop = $('drawerBackdrop');
      const detailDrawer = $('detailDrawer');
      const closeDrawerBtn = $('closeDrawerBtn');
      const drawerCaseId = $('drawerCaseId');
      const drawerTitle = $('drawerTitle');
      const drawerBody = $('drawerBody');
      const drawerBookmarkBtn = $('drawerBookmarkBtn');
      const drawerCopyBtn = $('drawerCopyBtn');

      const importModal = $('importModal');
      const closeImportBtn = $('closeImportBtn');
      const dropzone = $('dropzone');
      const fileInput = $('fileInput');
      const importStatus = $('importStatus');

      const portalsModal = $('portalsModal');
      const closePortalsBtn = $('closePortalsBtn');

      const toast = $('toast');
      let toastTimer = null;

      // ===================================================================
      // 5. HELPERS (THEME, TOAST, CLIPBOARD, CSV PARSER)
      // ===================================================================
      function showToast(msg) {
        toast.textContent = msg;
        toast.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => toast.classList.remove('show'), 2400);
      }

      function applyTheme(theme) {
        state.theme = theme === 'light' ? 'light' : 'dark';
        document.documentElement.setAttribute('data-theme', state.theme);
        if (state.theme === 'light') {
          themeBtnIcon.textContent = '☾';
          themeBtnLabel.textContent = 'Dark Glass';
        } else {
          themeBtnIcon.textContent = '☀';
          themeBtnLabel.textContent = 'Light Glass';
        }
        try { localStorage.setItem(STORAGE_THEME, state.theme); } catch (e) {}
      }

      function copyText(text) {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        try {
          document.execCommand('copy');
          showToast(`Copied ${text}`);
        } catch (e) {
          showToast('Copy unavailable in this browser');
        }
        document.body.removeChild(ta);
      }

      // RFC-style CSV parser supporting quoted commas and escaped quotes
      function parseCSV(text) {
        const rows = [];
        let row = [];
        let field = '';
        let inQuotes = false;
        for (let i = 0; i < text.length; i++) {
          const c = text[i];
          const next = text[i + 1];
          if (inQuotes) {
            if (c === '"' && next === '"') {
              field += '"';
              i++;
            } else if (c === '"') {
              inQuotes = false;
            } else {
              field += c;
            }
          } else {
            if (c === '"') {
              inQuotes = true;
            } else if (c === ',') {
              row.push(field.trim());
              field = '';
            } else if (c === '\r' && next === '\n') {
              row.push(field.trim());
              rows.push(row);
              row = [];
              field = '';
              i++;
            } else if (c === '\n' || c === '\r') {
              row.push(field.trim());
              rows.push(row);
              row = [];
              field = '';
            } else {
              field += c;
            }
          }
        }
        if (field.length || row.length) {
          row.push(field.trim());
          rows.push(row);
        }
        if (rows.length < 2) return [];
        const headers = rows[0];
        const out = [];
        for (let r = 1; r < rows.length; r++) {
          if (rows[r].length === 1 && !rows[r][0]) continue;
          const obj = {};
          headers.forEach((h, idx) => { obj[h] = rows[r][idx] || ''; });
          out.push(obj);
        }
        return out;
      }

      function pickCol(obj, candidates) {
        const keys = Object.keys(obj);
        for (const c of candidates) {
          const k = keys.find(key => key.toLowerCase().includes(c.toLowerCase()));
          if (k && obj[k] !== '') return String(obj[k]).trim();
        }
        return '';
      }

      function classifyOffense(desc) {
        const s = desc.toLowerCase();
        if (s.includes('murder') || s.includes('homicide') || s.includes('manslaughter') || s.includes('missing')) return 'p1';
        if (s.includes('sexual') || s.includes('rape') || s.includes('indecency') || s.includes('svu')) return 'p2';
        if (s.includes('aggravated assault') || s.includes('assault') || s.includes('deadly conduct') || s.includes('weapon')) return 'p3';
        if (s.includes('robbery') || s.includes('burglary')) return 'p4';
        if (s.includes('auto') || s.includes('motor vehicle') || s.includes('uumv')) return 'p5';
        if (s.includes('fraud') || s.includes('forgery') || s.includes('identity') || s.includes('credit')) return 'p6';
        return 'p7';
      }

      function getTierCount(tierId) {
        if (state.mode === 'live') {
          return tierId === 'all' ? state.importedCases.length : (state.importedCounts[tierId] || 0);
        }
        return TIER_MAP[tierId] ? TIER_MAP[tierId].count : 0;
      }

      // ===================================================================
      // 6. QUERY & PAGINATION ENGINE
      // ===================================================================
      function matchesQueryAndStage(c, q, stageVal) {
        if (stageVal !== 'all' && String(c.stageIdx) !== stageVal) return false;
        if (!q) return true;
        return (
          c.id.toLowerCase().includes(q) ||
          c.title.toLowerCase().includes(q) ||
          c.statute.toLowerCase().includes(q) ||
          c.district.toLowerCase().includes(q) ||
          c.division.toLowerCase().includes(q) ||
          c.beat.toLowerCase().includes(q)
        );
      }

      function sortList(arr) {
        if (state.sortBy === 'newest') arr.sort((a, b) => b.dateFiled.localeCompare(a.dateFiled));
        else if (state.sortBy === 'oldest') arr.sort((a, b) => a.dateFiled.localeCompare(b.dateFiled));
        else if (state.sortBy === 'id') arr.sort((a, b) => a.id.localeCompare(b.id));
        else arr.sort((a, b) => b.priorityScore - a.priorityScore);
      }

      function getPageData() {
        const q = state.searchQuery.trim().toLowerCase();
        const st = state.stageFilter;

        // Live imported mode
        if (state.mode === 'live') {
          let list = state.importedCases.filter(c => {
            if (state.watchlistOnly && !state.bookmarks.has(c.id)) return false;
            if (state.activeTier !== 'all' && c.tierId !== state.activeTier) return false;
            return matchesQueryAndStage(c, q, st);
          });
          sortList(list);
          const total = list.length;
          const totalPages = Math.max(1, Math.ceil(total / state.perPage));
          state.page = Math.min(Math.max(1, state.page), totalPages);
          const start = (state.page - 1) * state.perPage;
          return { items: list.slice(start, start + state.perPage), total, totalPages, start };
        }

        // Watchlist filter in simulated mode
        if (state.watchlistOnly) {
          let list = [];
          state.bookmarks.forEach(id => {
            const c = state.bookmarkCache.get(id);
            if (!c) return;
            if (state.activeTier !== 'all' && c.tierId !== state.activeTier) return;
            if (matchesQueryAndStage(c, q, st)) list.push(c);
          });
          sortList(list);
          const total = list.length;
          const totalPages = Math.max(1, Math.ceil(total / state.perPage));
          state.page = Math.min(Math.max(1, state.page), totalPages);
          const start = (state.page - 1) * state.perPage;
          return { items: list.slice(start, start + state.perPage), total, totalPages, start };
        }

        // Simulated 264,371 lazy range
        let rStart = 0;
        let rEnd = SIM_TOTAL;
        if (state.activeTier !== 'all') {
          const found = TIER_RANGES.find(r => r.id === state.activeTier);
          if (found) { rStart = found.start; rEnd = found.end; }
        }

        // Fast O(perPage) slice when no search/stage filter is active
        if (!q && st === 'all') {
          const total = rEnd - rStart;
          const totalPages = Math.max(1, Math.ceil(total / state.perPage));
          state.page = Math.min(Math.max(1, state.page), totalPages);
          const start = (state.page - 1) * state.perPage;
          const items = [];
          for (let i = 0; i < state.perPage; i++) {
            const offset = start + i;
            if (offset >= total) break;
            const gIdx = state.sortBy === 'oldest' ? (rEnd - 1 - offset) : (rStart + offset);
            items.push(generateSimCase(gIdx));
          }
          if (state.sortBy === 'newest' || state.sortBy === 'id') sortList(items);
          return { items, total, totalPages, start };
        }

        // Bounded scan for instant client-side search/stage filtering at 60fps
        const matches = [];
        const scanCap = Math.min(rEnd - rStart, 24000);
        for (let i = 0; i < scanCap; i++) {
          const c = generateSimCase(rStart + i);
          if (matchesQueryAndStage(c, q, st)) {
            matches.push(c);
            if (matches.length >= 240) break;
          }
        }
        sortList(matches);
        const total = matches.length;
        const totalPages = Math.max(1, Math.ceil(total / state.perPage));
        state.page = Math.min(Math.max(1, state.page), totalPages);
        const start = (state.page - 1) * state.perPage;
        return { items: matches.slice(start, start + state.perPage), total, totalPages, start };
      }

      // ===================================================================
      // 7. RENDERING FUNCTIONS
      // ===================================================================
      function renderModeAndKPIs() {
        const isLive = state.mode === 'live';
        modePill.classList.toggle('is-live', isLive);
        modePillText.textContent = isLive ? `LIVE IMPORTED (${state.importedCases.length.toLocaleString()})` : 'SIMULATED 264,371';
        liveBanner.classList.toggle('show', isLive);
        if (isLive) {
          liveBannerText.textContent = `Showing ${state.importedCases.length.toLocaleString()} live imported records parsed locally in your browser.`;
        }

        if (isLive) {
          const total = state.importedCases.length;
          const urgent = state.importedCases.filter(c => c.tierId === 'p1' || c.tierId === 'p2').length;
          const reopened = state.importedCases.filter(c => c.stageIdx === 2).length;
          kpiTotal.textContent = total.toLocaleString();
          kpiTotalSub.textContent = 'Imported local dataset';
          kpiUrgent.textContent = urgent.toLocaleString();
          kpiReopened.textContent = reopened.toLocaleString();
        } else {
          kpiTotal.textContent = SIM_TOTAL.toLocaleString();
          kpiTotalSub.textContent = 'Across 7 priority tiers';
          kpiUrgent.textContent = (6500 + 4017).toLocaleString();
          kpiReopened.textContent = SIM_REOPENED_COUNT.toLocaleString();
        }

        kpiWatchlist.textContent = state.bookmarks.size.toLocaleString();
        watchlistCount.textContent = state.bookmarks.size.toLocaleString();
      }

      function renderPills() {
        pillRail.querySelectorAll('.pill-btn').forEach(b => b.remove());
        for (const tier of TIERS) {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = 'pill-btn' + (state.activeTier === tier.id ? ' active' : '');
          btn.dataset.tier = tier.id;
          btn.innerHTML = `
            <span class="tier-dot" style="background:${tier.color};"></span>
            <span>${tier.short}</span>
            <span class="pill-count">${getTierCount(tier.id).toLocaleString()}</span>
          `;
          btn.addEventListener('click', () => {
            state.activeTier = tier.id;
            state.page = 1;
            pillRail.querySelectorAll('.pill-btn').forEach(x => x.classList.toggle('active', x.dataset.tier === tier.id));
            positionPillIndicator();
            renderResults();
          });
          pillRail.appendChild(btn);
        }
        requestAnimationFrame(positionPillIndicator);
      }

      function positionPillIndicator() {
        const active = pillRail.querySelector(`.pill-btn[data-tier="${state.activeTier}"]`);
        if (!active) return;
        pillIndicator.style.width = `${active.offsetWidth}px`;
        pillIndicator.style.transform = `translateX(${active.offsetLeft}px)`;
      }

      function renderResults() {
        const { items, total, totalPages, start } = getPageData();

        if (total === 0) {
          resultsArea.innerHTML = '';
          emptyState.classList.remove('hidden');
          paginationBar.classList.add('hidden');
          return;
        }

        emptyState.classList.add('hidden');
        paginationBar.classList.remove('hidden');

        if (state.viewMode === 'grid') {
          const grid = document.createElement('div');
          grid.className = 'case-grid';

          for (const c of items) {
            const isSaved = state.bookmarks.has(c.id);
            const pct = Math.round(((c.stageIdx + 1) / STAGES.length) * 100);
            const card = document.createElement('article');
            card.className = 'case-card glass';
            card.style.setProperty('--card-accent', c.tierColor);
            card.innerHTML = `
              <div class="card-top">
                <div class="card-badges">
                  <span class="case-id">${c.id}</span>
                  <span class="tier-badge" style="color:${c.tierColor};">${c.tierCode}</span>
                </div>
                <button type="button" class="bookmark-btn ${isSaved ? 'saved' : ''}" data-bm="${c.id}" aria-label="Bookmark ${c.id}">
                  ${isSaved ? '★' : '☆'}
                </button>
              </div>
              <div>
                <h3 class="card-title">${escapeHtml(c.title)}</h3>
                <div class="card-statute">${escapeHtml(c.statute)}</div>
              </div>
              <div class="card-meta">
                <span>${escapeHtml(c.district)} · ${escapeHtml(c.division)} (Beat ${escapeHtml(c.beat)})</span>
                <span class="mono">Filed: ${escapeHtml(c.dateFiled)} · Score: ${c.priorityScore}</span>
              </div>
              <div class="card-footer">
                <div class="progress-row">
                  <span>${escapeHtml(c.stageLabel)}</span>
                  <span class="mono">Step ${c.stageIdx + 1}/${STAGES.length}</span>
                </div>
                <div class="progress-track">
                  <div class="progress-fill" style="width:${pct}%; background:${c.tierColor};"></div>
                </div>
              </div>
            `;
            card.addEventListener('click', (e) => {
              if (e.target.closest('[data-bm]')) {
                e.stopPropagation();
                toggleBookmark(c);
                return;
              }
              openDrawer(c);
            });
            grid.appendChild(card);
          }
          resultsArea.innerHTML = '';
          resultsArea.appendChild(grid);
        } else {
          const wrap = document.createElement('div');
          wrap.className = 'table-wrap glass';
          wrap.innerHTML = `
            <div class="table-scroll">
              <table>
                <thead>
                  <tr>
                    <th>Case ID</th>
                    <th>Tier</th>
                    <th>Offense &amp; Texas Penal Code</th>
                    <th>District / Beat</th>
                    <th>Stage</th>
                    <th>Filed</th>
                    <th>Score</th>
                    <th>Save</th>
                  </tr>
                </thead>
                <tbody>
                  ${items.map((c, idx) => {
                    const isSaved = state.bookmarks.has(c.id);
                    return `
                      <tr data-idx="${idx}">
                        <td class="mono" style="font-weight:700; white-space:nowrap;">${escapeHtml(c.id)}</td>
                        <td><span class="tier-badge" style="color:${c.tierColor};">${c.tierCode}</span></td>
                        <td>
                          <div style="font-weight:600;">${escapeHtml(c.title)}</div>
                          <div class="mono" style="font-size:0.72rem; color:var(--accent);">${escapeHtml(c.statute)}</div>
                        </td>
                        <td style="white-space:nowrap;">${escapeHtml(c.district)} (${escapeHtml(c.beat)})</td>
                        <td style="white-space:nowrap;">${escapeHtml(c.stageLabel)}</td>
                        <td class="mono" style="white-space:nowrap;">${escapeHtml(c.dateFiled)}</td>
                        <td class="mono" style="font-weight:700; color:${c.tierColor};">${c.priorityScore}</td>
                        <td>
                          <button type="button" class="bookmark-btn ${isSaved ? 'saved' : ''}" data-bm-row="${idx}" aria-label="Bookmark ${c.id}">
                            ${isSaved ? '★' : '☆'}
                          </button>
                        </td>
                      </tr>
                    `;
                  }).join('')}
                </tbody>
              </table>
            </div>
          `;
          wrap.querySelectorAll('tbody tr').forEach(tr => {
            tr.addEventListener('click', (e) => {
              const bm = e.target.closest('[data-bm-row]');
              const c = items[Number(tr.dataset.idx)];
              if (bm) {
                e.stopPropagation();
                toggleBookmark(c);
                return;
              }
              openDrawer(c);
            });
          });
          resultsArea.innerHTML = '';
          resultsArea.appendChild(wrap);
        }

        const end = Math.min(start + items.length, total);
        paginationSummary.textContent = `Showing ${(start + 1).toLocaleString()}–${end.toLocaleString()} of ${total.toLocaleString()}`;
        pageIndicator.textContent = `Page ${state.page.toLocaleString()} of ${totalPages.toLocaleString()}`;
        pageJumpInput.value = state.page;
        pageJumpInput.max = totalPages;
        prevBtn.disabled = state.page <= 1;
        nextBtn.disabled = state.page >= totalPages;
      }

      function escapeHtml(str) {
        return String(str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;');
      }

      // ===================================================================
      // 8. BOOKMARKING & DETAIL DRAWER
      // ===================================================================
      function toggleBookmark(caseObj) {
        if (state.bookmarks.has(caseObj.id)) {
          state.bookmarks.delete(caseObj.id);
          showToast(`Removed ${caseObj.id} from Watchlist`);
        } else {
          state.bookmarks.add(caseObj.id);
          state.bookmarkCache.set(caseObj.id, caseObj);
          showToast(`Saved ${caseObj.id} to Watchlist`);
        }
        saveBookmarks();
        renderModeAndKPIs();
        renderResults();
        if (state.selectedCase && state.selectedCase.id === caseObj.id) {
          updateDrawerBookmarkBtn(caseObj.id);
        }
      }

      function updateDrawerBookmarkBtn(id) {
        const saved = state.bookmarks.has(id);
        drawerBookmarkBtn.textContent = saved ? '★ Watching Case' : '☆ Bookmark to Watchlist';
        drawerBookmarkBtn.classList.toggle('btn-active', saved);
      }

      function openDrawer(c) {
        state.selectedCase = c;
        state.bookmarkCache.set(c.id, c);
        drawerCaseId.textContent = `${c.id} · ${c.tierCode} ${c.tierLabel}`;
        drawerTitle.textContent = c.title;

        drawerBody.innerHTML = `
          <div class="detail-box">
            <div class="detail-label">Texas Penal Code Citation</div>
            <div class="mono" style="font-size:0.95rem; font-weight:700; color:var(--accent);">${escapeHtml(c.statute)}</div>
            <p style="margin:8px 0 0; font-size:0.84rem; color:var(--text-secondary); line-height:1.5;">${escapeHtml(c.summary)}</p>
          </div>

          <div class="detail-grid">
            <div class="detail-box">
              <div class="detail-label">District &amp; Beat</div>
              <div style="font-weight:600; font-size:0.86rem;">${escapeHtml(c.district)}</div>
              <div class="mono" style="font-size:0.74rem; color:var(--text-secondary);">Beat ${escapeHtml(c.beat)} · ZIP ${escapeHtml(c.zip || 'N/A')}</div>
            </div>
            <div class="detail-box">
              <div class="detail-label">Division</div>
              <div style="font-weight:600; font-size:0.86rem;">${escapeHtml(c.division)}</div>
              <div class="mono" style="font-size:0.74rem; color:var(--text-secondary);">Priority Score: ${c.priorityScore}/100</div>
            </div>
            <div class="detail-box">
              <div class="detail-label">Date Filed</div>
              <div class="mono" style="font-weight:700; font-size:0.86rem;">${escapeHtml(c.dateFiled)}</div>
            </div>
            <div class="detail-box">
              <div class="detail-label">Current Stage</div>
              <div style="font-weight:700; font-size:0.84rem; color:${c.tierColor};">${escapeHtml(c.stageLabel)}</div>
            </div>
          </div>

          <div class="detail-box">
            <div class="detail-label">Case Progression Pipeline (${c.stageIdx + 1} / ${STAGES.length})</div>
            <div class="pipeline">
              ${STAGES.map((label, i) => {
                const cls = i < c.stageIdx ? 'done' : (i === c.stageIdx ? 'current' : '');
                return `
                  <div class="pipe-step ${cls}">
                    <div class="pipe-dot">${i < c.stageIdx ? '✓' : i + 1}</div>
                    <div class="pipe-label">${escapeHtml(label)}</div>
                  </div>
                `;
              }).join('')}
            </div>
          </div>

          <div class="detail-box">
            <div class="detail-label">Redacted Timeline Log</div>
            <div class="timeline-list">
              ${(c.timeline || []).map(t => `
                <div class="timeline-item">
                  <div class="mono" style="font-size:0.72rem; color:var(--accent); font-weight:700;">${escapeHtml(t.date)}</div>
                  <div style="color:var(--text-secondary);">${escapeHtml(t.event)}</div>
                </div>
              `).join('')}
            </div>
          </div>

          <div class="cjis-note">
            <strong>CJIS-Safe Notice:</strong> Redacted public schema only. No victim PII, witness details, or non-public CJIS records are stored or displayed.
          </div>
        `;

        updateDrawerBookmarkBtn(c.id);
        drawerBackdrop.classList.add('open');
        detailDrawer.classList.add('open');
        detailDrawer.setAttribute('aria-hidden', 'false');
      }

      function closeDrawer() {
        state.selectedCase = null;
        drawerBackdrop.classList.remove('open');
        detailDrawer.classList.remove('open');
        detailDrawer.setAttribute('aria-hidden', 'true');
      }

      // ===================================================================
      // 9. CSV / JSON IMPORTER
      // ===================================================================
      function handleFile(file) {
        if (!file) return;
        importStatus.style.display = 'block';
        importStatus.textContent = `Parsing ${file.name} locally...`;

        const reader = new FileReader();
        reader.onload = (e) => {
          try {
            const raw = String(e.target.result || '');
            let rows = [];
            if (file.name.toLowerCase().endsWith('.json')) {
              const parsed = JSON.parse(raw);
              rows = Array.isArray(parsed) ? parsed : (parsed.data || parsed.records || parsed.features || []);
            } else {
              rows = parseCSV(raw);
            }

            if (!rows.length) {
              importStatus.textContent = 'No records found. Verify your file has headers and rows.';
              return;
            }

            const counts = {};
            const mapped = rows.slice(0, 100000).map((r, i) => {
              const id = pickCol(r, ['Incident', 'CaseID', 'Case', 'Report', 'ID']) || `IMP-${String(i + 1).padStart(6, '0')}`;
              const desc = pickCol(r, ['NIBRSDescription', 'Offense', 'Description', 'Crime', 'Charge']) || 'Imported Public Incident';
              const rawDate = pickCol(r, ['RMSOccurrenceDate', 'OccurrenceDate', 'Date', 'Filed']) || '2026-01-01';
              const beat = pickCol(r, ['Beat', 'District', 'Precinct']) || 'N/A';
              const zip = pickCol(r, ['ZIPCode', 'Zip', 'Postal']) || '';
              const division = pickCol(r, ['Division', 'Agency', 'Premise']) || 'HPD Imported';
              const street = pickCol(r, ['StreetName', 'Address', 'Location', 'Block']) || 'Houston, TX';

              const tierId = classifyOffense(desc);
              const tier = TIER_MAP[tierId];
              counts[tierId] = (counts[tierId] || 0) + 1;

              const dateFiled = rawDate.slice(0, 10);
              const stageIdx = (i % 6);
              const priorityScore = Math.max(20, 99 - (TIERS.findIndex(t => t.id === tierId) - 1) * 11);

              return {
                id,
                tierId,
                tierCode: tier.code,
                tierLabel: tier.label,
                tierColor: tier.color,
                title: desc,
                statute: `NIBRS / Public Ref (${tier.code})`,
                summary: `Imported locally from ${file.name}. Automatically categorized under ${tier.label}.`,
                division,
                district: street,
                beat,
                zip,
                dateFiled,
                stageIdx,
                stageLabel: STAGES[stageIdx],
                priorityScore,
                timeline: [{ date: dateFiled, event: `Imported from ${file.name}` }],
                isSimulated: false
              };
            });

            state.mode = 'live';
            state.importedCases = mapped;
            state.importedCounts = counts;
            state.activeTier = 'all';
            state.page = 1;

            renderModeAndKPIs();
            renderPills();
            renderResults();
            importModal.classList.remove('open');
            showToast(`Loaded ${mapped.length.toLocaleString()} live records`);
          } catch (err) {
            importStatus.textContent = `Parse error: ${err.message}`;
          }
        };
        reader.readAsText(file);
      }

      // ===================================================================
      // 10. EVENT WIRING
      // ===================================================================
      themeBtn.addEventListener('click', () => {
        applyTheme(state.theme === 'dark' ? 'light' : 'dark');
        showToast(`Switched to ${state.theme === 'light' ? 'Light' : 'Dark'} Glass`);
      });

      watchlistBtn.addEventListener('click', () => {
        state.watchlistOnly = !state.watchlistOnly;
        state.page = 1;
        watchlistBtn.classList.toggle('btn-active', state.watchlistOnly);
        watchlistBtn.setAttribute('aria-pressed', String(state.watchlistOnly));
        showToast(state.watchlistOnly ? 'Showing Watchlist only' : 'Showing all cases');
        renderResults();
      });

      searchInput.addEventListener('input', (e) => {
        state.searchQuery = e.target.value;
        state.page = 1;
        clearSearchBtn.classList.toggle('show', Boolean(state.searchQuery));
        renderResults();
      });

      clearSearchBtn.addEventListener('click', () => {
        state.searchQuery = '';
        searchInput.value = '';
        state.page = 1;
        clearSearchBtn.classList.remove('show');
        renderResults();
        searchInput.focus();
      });

      stageFilter.addEventListener('change', (e) => {
        state.stageFilter = e.target.value;
        state.page = 1;
        renderResults();
      });

      sortSelect.addEventListener('change', (e) => {
        state.sortBy = e.target.value;
        state.page = 1;
        renderResults();
      });

      perPageSelect.addEventListener('change', (e) => {
        state.perPage = Number(e.target.value);
        state.page = 1;
        renderResults();
      });

      gridViewBtn.addEventListener('click', () => {
        state.viewMode = 'grid';
        gridViewBtn.classList.add('active');
        tableViewBtn.classList.remove('active');
        renderResults();
      });

      tableViewBtn.addEventListener('click', () => {
        state.viewMode = 'table';
        tableViewBtn.classList.add('active');
        gridViewBtn.classList.remove('active');
        renderResults();
      });

      prevBtn.addEventListener('click', () => {
        if (state.page > 1) {
          state.page--;
          renderResults();
          window.scrollTo({ top: 0, behavior: 'smooth' });
        }
      });

      nextBtn.addEventListener('click', () => {
        state.page++;
        renderResults();
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });

      pageJumpInput.addEventListener('change', (e) => {
        const val = parseInt(e.target.value, 10);
        if (!isNaN(val) && val >= 1) {
          state.page = val;
          renderResults();
        }
      });

      clearFiltersBtn.addEventListener('click', () => {
        state.activeTier = 'all';
        state.stageFilter = 'all';
        state.searchQuery = '';
        state.watchlistOnly = false;
        state.page = 1;
        searchInput.value = '';
        stageFilter.value = 'all';
        clearSearchBtn.classList.remove('show');
        watchlistBtn.classList.remove('btn-active');
        watchlistBtn.setAttribute('aria-pressed', 'false');
        renderPills();
        renderResults();
      });

      resetDemoBtn.addEventListener('click', () => {
        state.mode = 'sim';
        state.importedCases = [];
        state.importedCounts = {};
        state.activeTier = 'all';
        state.page = 1;
        renderModeAndKPIs();
        renderPills();
        renderResults();
        showToast('Reset to 264,371 simulated cases');
      });

      // Drawer events
      closeDrawerBtn.addEventListener('click', closeDrawer);
      drawerBackdrop.addEventListener('click', closeDrawer);
      drawerBookmarkBtn.addEventListener('click', () => {
        if (state.selectedCase) toggleBookmark(state.selectedCase);
      });
      drawerCopyBtn.addEventListener('click', () => {
        if (state.selectedCase) copyText(state.selectedCase.id);
      });

      // Modals events
      importBtn.addEventListener('click', () => {
        importStatus.style.display = 'none';
        importModal.classList.add('open');
      });
      closeImportBtn.addEventListener('click', () => importModal.classList.remove('open'));
      importModal.addEventListener('click', (e) => {
        if (e.target === importModal) importModal.classList.remove('open');
      });

      fileInput.addEventListener('change', (e) => handleFile(e.target.files[0]));
      dropzone.addEventListener('dragover', (e) => {
        e.preventDefault();
        dropzone.classList.add('dragover');
      });
      dropzone.addEventListener('dragleave', () => dropzone.classList.remove('dragover'));
      dropzone.addEventListener('drop', (e) => {
        e.preventDefault();
        dropzone.classList.remove('dragover');
        if (e.dataTransfer.files && e.dataTransfer.files[0]) handleFile(e.dataTransfer.files[0]);
      });

      portalsBtn.addEventListener('click', () => portalsModal.classList.add('open'));
      closePortalsBtn.addEventListener('click', () => portalsModal.classList.remove('open'));
      portalsModal.addEventListener('click', (e) => {
        if (e.target === portalsModal) portalsModal.classList.remove('open');
      });

      window.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
          closeDrawer();
          importModal.classList.remove('open');
          portalsModal.classList.remove('open');
        }
      });

      window.addEventListener('resize', () => requestAnimationFrame(positionPillIndicator));

      // ===================================================================
      // 11. BOOT
      // ===================================================================
      applyTheme(state.theme);
      renderModeAndKPIs();
      renderPills();
      renderResults();
    })();
  </script>
</body>
</html>
