<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nidhish Vaishnav — @Nidhex</title>

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;1,400;1,500&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&family=Syne:wght@700;800&display=swap"
    rel="stylesheet"
  />

  <style>
    :root {
      --bg: #0d1117;
      --bg-deep: #090b10;
      --surface: #12161f;
      --border: #262c36;
      --border-strong: #3a4250;
      --text-primary: #f3f4f6;
      --text-secondary: #8b949e;
      --text-muted: #6b7280;
      --accent-blue: #38bdf8;
      --accent-violet: #a78bfa;
      --accent-amber: #fbbf24;
      --accent-lime: #a3e635;
      --ease-expo: cubic-bezier(0.16, 1, 0.3, 1);
      --ease-quart: cubic-bezier(0.25, 1, 0.5, 1);
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      background-color: var(--bg);
      color: var(--text-primary);
    }

    body {
      margin: 0;
      padding: 0 24px 64px;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background-color: var(--bg);
      color: var(--text-primary);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    .page-shell {
      max-width: 980px;
      margin: 0 auto;
    }

    h2 {
      border-bottom: 1px solid var(--border);
      padding-bottom: 8px;
      margin-top: 32px;
      font-weight: 600;
    }

    h3 {
      margin-bottom: 10px;
      font-weight: 600;
    }

    a {
      color: #58a6ff;
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    code, kbd {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.88em;
      background-color: rgba(110, 118, 129, 0.2);
      padding: 2px 6px;
      border-radius: 6px;
    }

    kbd {
      border: 1px solid var(--border);
      box-shadow: inset 0 -1px 0 var(--border);
    }

    pre.code-card {
      background-color: #161b22;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 18px 20px;
      overflow-x: auto;
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.9rem;
      line-height: 1.55;
      color: #e6edf3;
    }

    table {
      width: 100%;
      border-collapse: collapse;
    }

    td {
      padding: 10px;
    }

    img {
      max-width: 100%;
      height: auto;
    }

    /* ==================== THE DEVELOPER MINDSET ENGINE ==================== */
    .mindset-engine {
      position: relative;
      margin: 56px 0;
      padding: clamp(32px, 5vw, 56px) clamp(20px, 4vw, 48px);
      background: linear-gradient(180deg, var(--bg-deep) 0%, #0c0f17 100%);
      border: 1px solid var(--border);
      overflow: hidden;
    }

    /* Subtle editorial hairline grid corner marks */
    .mindset-engine::before,
    .mindset-engine::after {
      content: "";
      position: absolute;
      width: 14px;
      height: 14px;
      pointer-events: none;
    }
    .mindset-engine::before {
      top: 12px;
      left: 12px;
      border-top: 1px solid var(--border-strong);
      border-left: 1px solid var(--border-strong);
    }
    .mindset-engine::after {
      bottom: 12px;
      right: 12px;
      border-bottom: 1px solid var(--border-strong);
      border-right: 1px solid var(--border-strong);
    }

    /* Section Header */
    .me-header {
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      gap: 24px;
      padding-bottom: 24px;
      position: relative;
    }

    .me-meta {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      color: var(--text-muted);
      margin-bottom: 12px;
      opacity: 0;
      transform: translateY(8px);
      transition: opacity 0.7s var(--ease-expo) 0.1s, transform 0.7s var(--ease-expo) 0.1s;
    }

    .mindset-engine.is-inview .me-meta {
      opacity: 1;
      transform: translateY(0);
    }

    .me-meta-dot {
      width: 5px;
      height: 5px;
      border-radius: 50%;
      background: var(--accent-violet);
    }

    .me-title {
      margin: 0;
      display: flex;
      flex-wrap: wrap;
      align-items: baseline;
      gap: 0.28em;
      line-height: 0.98;
    }

    .me-title-serif {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-style: italic;
      font-weight: 400;
      font-size: clamp(2rem, 4.4vw, 3.35rem);
      color: var(--text-secondary);
      letter-spacing: 0.01em;
    }

    .me-title-sans {
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: clamp(2.1rem, 4.8vw, 3.6rem);
      color: var(--text-primary);
      letter-spacing: -0.03em;
    }

    .me-mask {
      display: inline-block;
      overflow: hidden;
      padding: 0.05em 0.02em 0.1em;
      margin: -0.05em -0.02em -0.1em;
    }

    .me-char {
      display: inline-block;
      transform: translateY(110%);
      opacity: 0;
      filter: blur(4px);
      transition:
        transform 0.85s var(--ease-expo) var(--d, 0ms),
        opacity 0.6s ease var(--d, 0ms),
        filter 0.75s var(--ease-expo) var(--d, 0ms);
    }

    .mindset-engine.is-inview .me-char {
      transform: translateY(0);
      opacity: 1;
      filter: blur(0);
    }

    /* Abstract Thought Orbit Symbol */
    .me-symbol {
      flex-shrink: 0;
      width: 56px;
      height: 56px;
      color: var(--text-secondary);
      opacity: 0;
      transform: scale(0.85) rotate(-18deg);
      transition: opacity 0.9s var(--ease-expo) 0.3s, transform 0.9s var(--ease-expo) 0.3s, color 0.3s ease;
    }

    .mindset-engine.is-inview .me-symbol {
      opacity: 1;
      transform: scale(1) rotate(0deg);
    }

    .me-symbol:hover {
      color: var(--text-primary);
      transform: rotate(25deg);
    }

    .me-separator {
      height: 1px;
      width: 100%;
      background: linear-gradient(90deg, var(--accent-violet) 0%, var(--accent-blue) 28%, var(--border) 60%, transparent 100%);
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 1.1s var(--ease-expo) 0.25s;
    }

    .mindset-engine.is-inview .me-separator {
      transform: scaleX(1);
    }

    /* ==================== QUOTE 01 — THE PHILOSOPHY ==================== */
    .philosophy-stage {
      position: relative;
      margin-top: clamp(32px, 5vw, 52px);
      padding: clamp(28px, 4.5vw, 48px) clamp(20px, 4vw, 40px);
      border: 1px solid var(--border);
      background-color: var(--surface);
      overflow: hidden;
      --mx: 50%;
      --my: 50%;
    }

    /* Subtle cursor-reactive spotlight */
    .philosophy-stage::before {
      content: "";
      position: absolute;
      inset: 0;
      background: radial-gradient(
        480px circle at var(--mx) var(--my),
        rgba(167, 139, 250, 0.085),
        rgba(56, 189, 248, 0.035) 45%,
        transparent 75%
      );
      opacity: 0;
      transition: opacity 0.4s ease;
      pointer-events: none;
    }

    .philosophy-stage:hover::before {
      opacity: 1;
    }

    .philosophy-label {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--text-muted);
      margin-bottom: 24px;
      position: relative;
      z-index: 1;
    }

    .philosophy-quote-mark {
      position: absolute;
      top: -12px;
      right: 24px;
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: clamp(7rem, 15vw, 12rem);
      line-height: 1;
      color: rgba(255, 255, 255, 0.04);
      pointer-events: none;
      user-select: none;
    }

    .philosophy-blockquote {
      margin: 0;
      position: relative;
      z-index: 1;
    }

    .philosophy-lead {
      display: block;
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-style: italic;
      font-weight: 400;
      font-size: clamp(1.5rem, 3.2vw, 2.35rem);
      color: var(--text-secondary);
      margin-bottom: 10px;
    }

    .philosophy-focal {
      display: block;
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: clamp(1.85rem, 5.1vw, 3.65rem);
      line-height: 1.02;
      letter-spacing: -0.03em;
      color: var(--text-primary);
      text-transform: uppercase;
    }

    .pw-mask {
      display: inline-block;
      overflow: hidden;
      vertical-align: bottom;
      padding: 0.04em 0.02em 0.08em;
      margin: -0.04em 0.16em -0.08em 0;
    }

    .pw-word {
      display: inline-block;
      transform: translateY(112%);
      opacity: 0;
      filter: blur(5px);
      transition:
        transform 0.9s var(--ease-expo) var(--wd, 0ms),
        opacity 0.65s ease var(--wd, 0ms),
        filter 0.8s var(--ease-expo) var(--wd, 0ms);
    }

    .mindset-engine.is-inview .pw-word {
      transform: translateY(0);
      opacity: 1;
      filter: blur(0);
    }

    .philosophy-focal .pw-mask:last-child .pw-word {
      color: var(--accent-blue);
    }

    .philosophy-attribution {
      margin-top: 26px;
      display: flex;
      align-items: center;
      gap: 14px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 12.5px;
      color: var(--text-secondary);
      position: relative;
      z-index: 1;
      opacity: 0;
      transform: translateY(8px);
      transition: opacity 0.8s var(--ease-expo) 0.75s, transform 0.8s var(--ease-expo) 0.75s;
    }

    .mindset-engine.is-inview .philosophy-attribution {
      opacity: 1;
      transform: translateY(0);
    }

    .philosophy-attribution-line {
      width: 32px;
      height: 1px;
      background-color: var(--border-strong);
    }

    /* ==================== QUOTE 02 — THE PERSONAL MANIFESTO ==================== */
    .manifesto-stage {
      margin-top: clamp(28px, 4vw, 40px);
      padding-top: 28px;
      border-top: 1px solid var(--border);
    }

    .manifesto-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 22px;
    }

    .manifesto-label {
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--text-muted);
    }

    .manifesto-cycle-btn {
      background: transparent;
      border: 1px solid var(--border);
      color: var(--text-secondary);
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      padding: 5px 12px;
      cursor: pointer;
      transition: border-color 0.25s ease, color 0.25s ease, background-color 0.25s ease;
    }

    .manifesto-cycle-btn:hover {
      border-color: var(--text-primary);
      color: var(--text-primary);
      background-color: rgba(255, 255, 255, 0.03);
    }

    .manifesto-flow {
      display: grid;
      grid-template-columns: 1fr auto 1fr auto 1fr auto 1fr;
      align-items: stretch;
      gap: 10px;
    }

    .manifesto-node {
      --node-accent: var(--accent-blue);
      position: relative;
      padding: 20px 16px 18px;
      border: 1px solid var(--border);
      background-color: rgba(18, 22, 31, 0.65);
      cursor: pointer;
      text-align: left;
      transition:
        border-color 0.35s var(--ease-quart),
        background-color 0.35s var(--ease-quart),
        transform 0.4s var(--ease-expo);
      opacity: 0;
      transform: translateY(16px);
    }

    .mindset-engine.is-inview .manifesto-node {
      opacity: 1;
      transform: translateY(0);
      transition:
        opacity 0.7s var(--ease-expo) var(--nd, 0ms),
        transform 0.7s var(--ease-expo) var(--nd, 0ms),
        border-color 0.3s ease,
        background-color 0.3s ease;
    }

    .manifesto-node[data-stage="0"] { --node-accent: var(--accent-blue); }
    .manifesto-node[data-stage="1"] { --node-accent: var(--accent-violet); }
    .manifesto-node[data-stage="2"] { --node-accent: var(--accent-amber); }
    .manifesto-node[data-stage="3"] { --node-accent: var(--accent-lime); }

    .manifesto-node::after {
      content: "";
      position: absolute;
      left: 0;
      top: 0;
      width: 100%;
      height: 2px;
      background-color: var(--node-accent);
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.4s var(--ease-expo);
    }

    .manifesto-node.is-active,
    .manifesto-node:hover,
    .manifesto-node:focus-visible {
      outline: none;
      border-color: var(--node-accent);
      background-color: rgba(255, 255, 255, 0.03);
      transform: translateY(-3px);
    }

    .manifesto-node.is-active::after,
    .manifesto-node:hover::after,
    .manifesto-node:focus-visible::after {
      transform: scaleX(1);
    }

    .node-index {
      display: block;
      font-family: 'JetBrains Mono', monospace;
      font-size: 10.5px;
      letter-spacing: 0.18em;
      color: var(--text-muted);
      margin-bottom: 10px;
      transition: color 0.3s ease;
    }

    .manifesto-node.is-active .node-index,
    .manifesto-node:hover .node-index {
      color: var(--node-accent);
    }

    .node-word {
      display: block;
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: clamp(1.15rem, 2.1vw, 1.5rem);
      letter-spacing: -0.02em;
      color: var(--text-primary);
      margin-bottom: 6px;
    }

    .node-desc {
      display: block;
      font-size: 12px;
      line-height: 1.45;
      color: var(--text-secondary);
    }

    .manifesto-arrow {
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--text-muted);
      font-family: 'JetBrains Mono', monospace;
      font-size: 16px;
      padding: 0 2px;
      transition: color 0.35s ease, transform 0.35s var(--ease-expo);
      user-select: none;
    }

    .manifesto-arrow.is-lit {
      color: var(--text-primary);
      transform: translateX(4px);
    }

    .manifesto-footer {
      margin-top: 20px;
      display: flex;
      justify-content: flex-end;
      font-family: 'JetBrains Mono', monospace;
      font-size: 12px;
      color: var(--text-secondary);
    }

    /* ==================== RESPONSIVE BREAKPOINTS ==================== */
    @media (max-width: 860px) {
      .manifesto-flow {
        grid-template-columns: 1fr;
        gap: 8px;
      }
      .manifesto-arrow {
        transform: rotate(90deg);
        padding: 2px 0;
      }
      .manifesto-arrow.is-lit {
        transform: rotate(90deg) translateX(4px);
      }
    }

    @media (max-width: 640px) {
      body {
        padding: 0 14px 48px;
      }
      td {
        display: block;
        width: 100% !important;
        text-align: center !important;
      }
      .me-symbol {
        display: none;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      .me-meta,
      .me-char,
      .me-symbol,
      .me-separator,
      .pw-word,
      .philosophy-attribution,
      .manifesto-node,
      .manifesto-arrow {
        transition: none !important;
        transform: none !important;
        filter: none !important;
        opacity: 1 !important;
      }
      .philosophy-stage::before {
        display: none;
      }
    }
  </style>
</head>
<body>
  <div class="page-shell">
    <a id="top"></a>

    <!-- ==================== HERO SECTION ==================== -->
    <div align="center">
      <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Neon Divider" />

      <br /><br />

      <sub><code>01 / PORTFOLIO</code> &nbsp;•&nbsp; <code>@NIDHEX</code> &nbsp;•&nbsp; <code>CSE '29</code></sub>

      <br /><br />

      <!-- Classy Animated Name Header (Syne Display Font, full width headroom to prevent clipping) -->
      <img
        src="https://readme-typing-svg.demolab.com?font=Syne&weight=800&size=34&duration=2800&pause=2400&color=F0F6FC&center=true&vCenter=true&repeat=true&width=1050&height=65&lines=Hey%2C+I'm+Nidhish+Vaishnav.;Nidhish+Vaishnav+%E2%80%A2+%40Nidhex"
        alt="Hey, I'm Nidhish Vaishnav"
      />

      <br />

      <!-- Classy Subtitle (Plus Jakarta Sans) -->
      <img
        src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=500&size=18&duration=2600&pause=1600&color=8B949E&center=true&vCenter=true&repeat=true&width=760&height=38&lines=Your+friendly+neighborhood+developer.;CSE+'29+%E2%80%A2+Java%2C+DSA+%26+Backend+Engineering;Learn+%E2%86%92+Build+%E2%86%92+Debug+%E2%86%92+Repeat"
        alt="Developer Tagline"
      />

      <br />

      <!-- Live Status HUD Badges -->
      <img src="https://img.shields.io/badge/SYSTEM-ONLINE-10b981?style=for-the-badge&logo=statuspage&logoColor=white" alt="System Online" />
      <img src="https://komarev.com/ghpvc/?username=Nidhex&label=PROFILE+VIEWS&color=6366f1&style=for-the-badge" alt="Profile Views" />
      <img src="https://img.shields.io/github/followers/Nidhex?label=Followers&style=for-the-badge&color=0ea5e9&logo=github" alt="GitHub Followers" />
      <img src="https://img.shields.io/badge/Focus-Java_%E2%80%A2_DSA_%E2%80%A2_Backend-8b5cf6?style=for-the-badge" alt="Current Focus" />
      <img src="https://img.shields.io/badge/Status-Open_to_Collaborate-f59e0b?style=for-the-badge" alt="Open to Collaborate" />

      <br /><br />

      <!-- Engineering Loop Pipeline -->
      <img src="https://img.shields.io/badge/01-LEARN-0ea5e9?style=for-the-badge" alt="Learn" />
      &nbsp;➔&nbsp;
      <img src="https://img.shields.io/badge/02-BUILD-6366f1?style=for-the-badge" alt="Build" />
      &nbsp;➔&nbsp;
      <img src="https://img.shields.io/badge/03-DEBUG-a855f7?style=for-the-badge" alt="Debug" />
      &nbsp;➔&nbsp;
      <img src="https://img.shields.io/badge/04-REPEAT-10b981?style=for-the-badge" alt="Repeat" />
    </div>

    <br />

    <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Neon Divider" />

    <br />

    <!-- ==================== WHOAMI (JAVA SPEC) ==================== -->
    <h2 align="left">⚡ <code>Nidhex.java</code> — At a Glance</h2>

    <pre class="code-card"><code>public class Nidhex {
    String name     = "Nidhish Vaishnav";
    String degree   = "B.Tech CSE '29";
    String[] focus  = {"Java", "Data Structures &amp; Algorithms", "Backend Development"};
    String[] stack  = {"C++", "JavaScript", "Node.js", "Express", "React", "MySQL", "MongoDB", "Azure"};
    String mindset  = "Build -&gt; Break -&gt; Debug -&gt; Rebuild";
    boolean openToCollab = true;
}</code></pre>

    <br />

    <!-- ==================== ABOUT ME ==================== -->
    <h2 align="left">👨‍💻 About Me</h2>

    <table>
      <tr>
        <td width="62%" valign="middle">
          <p align="left">
            🎓 <b>Computer Science &amp; Engineering Student</b> — <code>CSE '29</code><br /><br />
            ☕ <b>Currently Mastering:</b> <code>Java</code>, <code>DSA</code>, and <code>Backend Architecture</code><br /><br />
            💻 <b>What I Do:</b> Exploring code, solving algorithmic challenges, and shipping web &amp; backend projects<br /><br />
            🚀 <b>Engineering Mindset:</b> Learning by <i>building, breaking, debugging, and rebuilding</i> from first principles<br /><br />
            🔁 <b>Daily Loop:</b> <kbd>Learn</kbd> → <kbd>Build</kbd> → <kbd>Debug</kbd> → <kbd>Repeat</kbd><br /><br />
            🤝 <b>Open To:</b> Open-source backend tools, Java/Node.js APIs, and hackathon builds
          </p>
        </td>
        <td width="38%" align="center" valign="middle">
          <img
            src="https://user-images.githubusercontent.com/74038190/225813708-98b745f2-7d22-48cf-9150-083f1b00d6c9.gif"
            width="300"
            alt="Developer Coding"
          />
          <br />
          <sub><i>"First, solve the problem. Then, write the code."</i></sub>
        </td>
      </tr>
    </table>

    <br />

    <!-- Current Focus Pillars -->
    <div align="center">
      <table>
        <tr>
          <td align="center" width="33%" valign="top">
            <h3>☕ Java &amp; DSA</h3>
            <sub>Strengthening core problem-solving, OOP design, and algorithmic efficiency.</sub>
          </td>
          <td align="center" width="33%" valign="top">
            <h3>⚙️ Backend &amp; APIs</h3>
            <sub>Building scalable REST services with Node.js, Express, MySQL &amp; MongoDB.</sub>
          </td>
          <td align="center" width="33%" valign="top">
            <h3>🔐 Cloud &amp; Security</h3>
            <sub>Exploring Microsoft Azure fundamentals, auth flows, and resilient systems.</sub>
          </td>
        </tr>
      </table>
    </div>

    <br />

    <div align="center">
      <details>
        <summary><b>🕺 Click for a Developer Vibe Check</b></summary>
        <br />
        <img
          src="https://user-images.githubusercontent.com/74038190/212747107-5b654ba5-31c6-4366-b42b-51b822e9bc52.gif"
          width="240"
          alt="Dancing Vibe GIF"
        />
        <br />
        <sub><i>When the code finally compiles with 0 errors and 0 warnings.</i></sub>
      </details>
    </div>

    <br />

    <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Neon Divider" />

    <br />

    <!-- ==================== TECH ARSENAL ==================== -->
    <h2 align="left">⚔️ Tech Arsenal</h2>

    <div align="center">
      <table>
        <tr>
          <td align="center" width="33%" valign="top">
            <h3>💻 Languages</h3>
            <img src="https://skillicons.dev/icons?i=java,cpp,js&theme=dark" alt="Java, C++, JavaScript" />
            <br />
            <sub>Java • C++ • JavaScript</sub>
          </td>
          <td align="center" width="33%" valign="top">
            <h3>🌐 Frontend</h3>
            <img src="https://skillicons.dev/icons?i=html,css,react&theme=dark" alt="HTML5, CSS3, React" />
            <br />
            <sub>HTML5 • CSS3 • React</sub>
          </td>
          <td align="center" width="33%" valign="top">
            <h3>⚙️ Backend</h3>
            <img src="https://skillicons.dev/icons?i=nodejs,express&theme=dark" alt="Node.js, Express" />
            <br />
            <sub>Node.js • Express.js</sub>
          </td>
        </tr>
        <tr>
          <td align="center" width="33%" valign="top">
            <h3>🔐 Cloud &amp; Security</h3>
            <img src="https://skillicons.dev/icons?i=azure&theme=dark" alt="Microsoft Azure" />
            <br />
            <sub>Microsoft Azure</sub>
          </td>
          <td align="center" width="33%" valign="top">
            <h3>🗄️ Databases</h3>
            <img src="https://skillicons.dev/icons?i=mysql,mongodb&theme=dark" alt="MySQL, MongoDB" />
            <br />
            <sub>MySQL • MongoDB</sub>
          </td>
          <td align="center" width="33%" valign="top">
            <h3>🛠️ Tools &amp; IDEs</h3>
            <img src="https://skillicons.dev/icons?i=vscode,idea,git,github,npm&theme=dark" alt="VS Code, IntelliJ, Git, GitHub, npm" />
            <br />
            <sub>VS Code • IntelliJ • Git • GitHub • npm</sub>
          </td>
        </tr>
      </table>
    </div>

    <br />

    <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Neon Divider" />

    <br />

    <!-- ==================== GITHUB ANALYTICS ==================== -->
    <h2 align="left">📈 The Numbers &amp; Activity</h2>

    <div align="center">
      <img
        src="https://raw.githubusercontent.com/Nidhex/Nidhex/stats-output/stats.svg?hide_title=false&hide_rank=false&show_icons=true&include_all_commits=true&count_private=true&disable_animations=false&theme=dracula&locale=en&hide_border=false&order=1"
        height="175"
        alt="Nidhex GitHub Stats"
      />
      <img
        src="https://raw.githubusercontent.com/Nidhex/Nidhex/languages-output/languages.svg?locale=en&hide_title=false&layout=compact&card_width=320&langs_count=5&theme=dracula&hide_border=false&order=2"
        height="175"
        alt="Nidhex Top Languages"
      />

      <br /><br />

      <img
        src="https://streak-stats.demolab.com?user=Nidhex&theme=dracula&hide_border=false&border=44475a"
        alt="Nidhex GitHub Streak"
      />

      <br /><br />

      <picture>
        <source
          media="(prefers-color-scheme: dark)"
          srcset="https://raw.githubusercontent.com/Nidhex/Nidhex/pacman-output/pacman-contribution-graph-dark.svg?game=pacman"
        />
        <source
          media="(prefers-color-scheme: light)"
          srcset="https://raw.githubusercontent.com/Nidhex/Nidhex/pacman-output/pacman-contribution-graph.svg?game=pacman"
        />
        <img
          alt="Pacman Contribution Graph"
          src="https://raw.githubusercontent.com/Nidhex/Nidhex/pacman-output/pacman-contribution-graph.svg?game=pacman"
        />
      </picture>
    </div>

    <br />

    <!-- ==================== THE DEVELOPER MINDSET ENGINE ==================== -->
    <section class="mindset-engine" id="mindsetEngine" aria-labelledby="mindsetHeading">
      <div class="me-header">
        <div>
          <div class="me-meta">
            <span class="me-meta-dot" aria-hidden="true"></span>
            <span>THOUGHTS / 001</span>
            <span>•</span>
            <span>THE DEVELOPER MINDSET ENGINE</span>
          </div>
          <h2 id="mindsetHeading" class="me-title" style="border:none;margin:0;padding:0;">
            <span class="me-title-serif" data-split="chars">Developer</span>
            <span class="me-title-sans" data-split="chars">Thoughts</span>
          </h2>
        </div>

        <svg class="me-symbol" viewBox="0 0 64 64" fill="none" aria-hidden="true">
          <circle cx="32" cy="32" r="24" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" />
          <circle cx="32" cy="32" r="14" stroke="currentColor" stroke-width="1" opacity="0.65" />
          <circle cx="32" cy="8" r="2.5" fill="#a78bfa" />
          <circle cx="32" cy="32" r="2" fill="currentColor" />
        </svg>
      </div>

      <div class="me-separator" aria-hidden="true"></div>

      <!-- QUOTE 01: THE PHILOSOPHY -->
      <article class="philosophy-stage" id="philosophyStage">
        <div class="philosophy-label">
          <span>01 // THE PHILOSOPHY</span>
          <span>FIRST PRINCIPLES</span>
        </div>

        <span class="philosophy-quote-mark" aria-hidden="true">“</span>

        <blockquote class="philosophy-blockquote">
          <span class="philosophy-lead" data-split="words">Talk is cheap.</span>
          <span class="philosophy-focal" data-split="words">Show me the code.</span>
        </blockquote>

        <div class="philosophy-attribution">
          <span class="philosophy-attribution-line" aria-hidden="true"></span>
          <span>Linus Torvalds</span>
        </div>
      </article>

      <!-- QUOTE 02: THE PERSONAL MANIFESTO -->
      <article class="manifesto-stage" id="manifestoStage">
        <div class="manifesto-header">
          <span class="manifesto-label">02 // THE PERSONAL MANIFESTO — EXECUTION CYCLE</span>
          <button type="button" class="manifesto-cycle-btn" id="runCycleBtn">↻ Run Cycle</button>
        </div>

        <div class="manifesto-flow" id="manifestoFlow">
          <button type="button" class="manifesto-node" data-stage="0">
            <span class="node-index">STAGE 01</span>
            <span class="node-word">LEARN</span>
            <span class="node-desc">Absorb core CS, Java &amp; system design.</span>
          </button>

          <span class="manifesto-arrow" data-arrow="0" aria-hidden="true">→</span>

          <button type="button" class="manifesto-node" data-stage="1">
            <span class="node-index">STAGE 02</span>
            <span class="node-word">BUILD</span>
            <span class="node-desc">Turn concepts into real APIs &amp; apps.</span>
          </button>

          <span class="manifesto-arrow" data-arrow="1" aria-hidden="true">→</span>

          <button type="button" class="manifesto-node" data-stage="2">
            <span class="node-index">STAGE 03</span>
            <span class="node-word">DEBUG</span>
            <span class="node-desc">Break, trace bottlenecks &amp; refine.</span>
          </button>

          <span class="manifesto-arrow" data-arrow="2" aria-hidden="true">→</span>

          <button type="button" class="manifesto-node" data-stage="3">
            <span class="node-index">STAGE 04</span>
            <span class="node-word">REPEAT</span>
            <span class="node-desc">Ship cleaner code every iteration.</span>
          </button>
        </div>

        <div class="manifesto-footer">
          <span>— Nidhish Vaishnav (@Nidhex)</span>
        </div>
      </article>
    </section>

    <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Neon Divider" />

    <br />

    <!-- ==================== CONNECT & COLLABORATE ==================== -->
    <div align="center">
      <h2>🚀 Let's Connect &amp; Collaborate</h2>
      <p><sub>Always open to interesting conversations, backend projects, and developer communities.</sub></p>
      <br />

      <a href="https://www.linkedin.com/in/nidhish-vaishnav-0aa288386/" target="_blank" rel="noopener noreferrer">
        <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
      </a>
      <a href="https://x.com/nidhex" target="_blank" rel="noopener noreferrer">
        <img src="https://img.shields.io/badge/X_(@nidhex)-000000?style=for-the-badge&logo=x&logoColor=white" alt="X / Twitter" />
      </a>
      <a href="https://www.instagram.com/nidhish_vshn07?igsi=MWptdnlybmxjZXdpaQ==" target="_blank" rel="noopener noreferrer">
        <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" />
      </a>
      <a href="https://t.me/Nidsss1003" target="_blank" rel="noopener noreferrer">
        <img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
      </a>
      <a href="mailto:nidsvaishnav10@gmail.com">
        <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
      </a>
    </div>

    <br />

    <!-- ==================== FOOTER ==================== -->
    <div align="center">
      <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Neon Divider" />
      <br /><br />
      <sub>⚡ Crafted with ☕ &amp; 💻 by <b>Nidhish Vaishnav</b> (<a href="https://github.com/Nidhex">@Nidhex</a>) • <a href="#top">Back to Top ↑</a></sub>
    </div>
  </div>

  <script>
    (function () {
      const engine = document.getElementById('mindsetEngine');
      if (!engine) return;

      const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

      // 1. Split heading into masked characters
      engine.querySelectorAll('[data-split="chars"]').forEach((el, groupIdx) => {
        const text = el.textContent.trim();
        el.textContent = '';
        const base = groupIdx === 0 ? 120 : 320;
        Array.from(text).forEach((ch, idx) => {
          const mask = document.createElement('span');
          mask.className = 'me-mask';
          const span = document.createElement('span');
          span.className = 'me-char';
          span.textContent = ch;
          span.style.setProperty('--d', `${base + idx * 32}ms`);
          mask.appendChild(span);
          el.appendChild(mask);
        });
      });

      // 2. Split Philosophy quote into masked words
      engine.querySelectorAll('[data-split="words"]').forEach((el, lineIdx) => {
        const words = el.textContent.trim().split(/\s+/);
        el.textContent = '';
        const base = lineIdx === 0 ? 220 : 420;
        words.forEach((word, idx) => {
          const mask = document.createElement('span');
          mask.className = 'pw-mask';
          const span = document.createElement('span');
          span.className = 'pw-word';
          span.textContent = word;
          span.style.setProperty('--wd', `${base + idx * 75}ms`);
          mask.appendChild(span);
          el.appendChild(mask);
        });
      });

      // 3. Staggered delays for Manifesto nodes
      const nodes = Array.from(engine.querySelectorAll('.manifesto-node'));
      const arrows = Array.from(engine.querySelectorAll('.manifesto-arrow'));
      nodes.forEach((node, idx) => {
        node.style.setProperty('--nd', `${520 + idx * 90}ms`);
      });

      // 4. Scroll-triggered entrance
      if (reducedMotion || !('IntersectionObserver' in window)) {
        engine.classList.add('is-inview');
      } else {
        const observer = new IntersectionObserver(
          (entries) => {
            entries.forEach((entry) => {
              if (entry.isIntersecting) {
                engine.classList.add('is-inview');
                observer.disconnect();
              }
            });
          },
          { threshold: 0.16 }
        );
        observer.observe(engine);
      }

      // 5. Cursor-reactive spotlight on Philosophy stage
      const philosophy = document.getElementById('philosophyStage');
      if (philosophy && !reducedMotion) {
        philosophy.addEventListener('pointermove', (e) => {
          const rect = philosophy.getBoundingClientRect();
          const x = ((e.clientX - rect.left) / rect.width) * 100;
          const y = ((e.clientY - rect.top) / rect.height) * 100;
          philosophy.style.setProperty('--mx', `${x.toFixed(2)}%`);
          philosophy.style.setProperty('--my', `${y.toFixed(2)}%`);
        });
      }

      // 6. Sequential stage illumination on hover or "Run Cycle"
      let cycleTimer = null;

      function clearSequence() {
        nodes.forEach((n) => n.classList.remove('is-active'));
        arrows.forEach((a) => a.classList.remove('is-lit'));
      }

      function highlightUpTo(targetIdx) {
        nodes.forEach((n, idx) => n.classList.toggle('is-active', idx <= targetIdx));
        arrows.forEach((a, idx) => a.classList.toggle('is-lit', idx < targetIdx));
      }

      nodes.forEach((node, idx) => {
        node.addEventListener('mouseenter', () => {
          window.clearInterval(cycleTimer);
          highlightUpTo(idx);
        });
        node.addEventListener('focus', () => {
          window.clearInterval(cycleTimer);
          highlightUpTo(idx);
        });
        node.addEventListener('mouseleave', clearSequence);
        node.addEventListener('blur', clearSequence);
      });

      const runBtn = document.getElementById('runCycleBtn');
      if (runBtn) {
        runBtn.addEventListener('click', () => {
          window.clearInterval(cycleTimer);
          clearSequence();
          let step = 0;
          highlightUpTo(step);
          cycleTimer = window.setInterval(() => {
            step++;
            if (step < nodes.length) {
              highlightUpTo(step);
            } else {
              window.clearInterval(cycleTimer);
              window.setTimeout(clearSequence, 650);
            }
          }, 340);
        });
      }
    })();
  </script>
</body>
</html>
