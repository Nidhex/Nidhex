<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nidhish Vaishnav — @Nidhex</title>

  <!-- Editorial & Display Typography -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;1,400;1,500&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&family=Syne:wght@700;800&display=swap"
    rel="stylesheet"
  />

  <style>
    :root {
      --bg: #0d1117;
      --surface: #161b22;
      --border: #30363d;
      --text-primary: #f0f6fc;
      --text-secondary: #8b949e;
      --text-muted: #6e7681;
      --accent: #e2e8f0;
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

    /* ==================== SIGNATURE HERO TYPOGRAPHY ==================== */
    .hero-stage {
      position: relative;
      padding: clamp(56px, 9vw, 108px) 16px clamp(40px, 6vw, 68px);
      text-align: center;
      overflow: hidden;
    }

    .hero-meta {
      display: inline-flex;
      align-items: center;
      gap: 12px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      color: var(--text-muted);
      margin-bottom: clamp(20px, 3vw, 32px);
      opacity: 0;
      transform: translateY(8px);
      transition: opacity 0.7s var(--ease-expo) 0.85s, transform 0.7s var(--ease-expo) 0.85s;
    }

    .hero-stage.is-revealed .hero-meta {
      opacity: 1;
      transform: translateY(0);
    }

    .hero-meta-trigger {
      background: transparent;
      border: 1px solid var(--border);
      color: var(--text-secondary);
      font-family: inherit;
      font-size: inherit;
      letter-spacing: inherit;
      text-transform: inherit;
      padding: 4px 10px;
      border-radius: 999px;
      cursor: pointer;
      transition: border-color 0.25s ease, color 0.25s ease, background-color 0.25s ease;
    }

    .hero-meta-trigger:hover {
      border-color: var(--text-secondary);
      color: var(--text-primary);
      background-color: rgba(255, 255, 255, 0.04);
    }

    .hero-hairline {
      width: min(560px, 86%);
      height: 1px;
      margin: 0 auto clamp(24px, 3.5vw, 36px);
      background: linear-gradient(90deg, transparent, var(--border) 20%, rgba(240, 246, 252, 0.45) 50%, var(--border) 80%, transparent);
      transform: scaleX(0);
      transform-origin: center;
      transition: transform 0.9s var(--ease-expo);
    }

    .hero-stage.is-revealed .hero-hairline {
      transform: scaleX(1);
    }

    .hero-lockup {
      margin: 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: clamp(8px, 1.4vw, 14px);
      perspective: 1000px;
    }

    /* "Hey, I'm" — Editorial Italic Serif */
    .hero-eyebrow-mask {
      overflow: hidden;
      display: inline-block;
      padding: 4px 10px;
    }

    .hero-eyebrow {
      display: inline-block;
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-style: italic;
      font-weight: 500;
      font-size: clamp(1.35rem, 2.8vw, 2.15rem);
      letter-spacing: 0.04em;
      color: var(--text-secondary);
      transform: translateY(115%);
      filter: blur(5px);
      opacity: 0;
      transition:
        transform 0.85s var(--ease-expo) 0.14s,
        filter 0.85s var(--ease-expo) 0.14s,
        opacity 0.65s ease 0.14s;
    }

    .hero-stage.is-revealed .hero-eyebrow {
      transform: translateY(0);
      filter: blur(0);
      opacity: 1;
    }

    /* "Nidhish Vaishnav" — Sculptural Swiss Display */
    .hero-name {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      align-items: baseline;
      column-gap: clamp(14px, 2.4vw, 28px);
      row-gap: 4px;
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: clamp(2.5rem, 7.6vw, 5.85rem);
      line-height: 0.96;
      color: var(--text-primary);
      margin: 0;
      user-select: none;
    }

    .hero-word {
      display: inline-flex;
      letter-spacing: 0.08em;
      transition: letter-spacing 1.15s var(--ease-expo) 0.25s;
      will-change: transform;
    }

    .hero-stage.is-revealed .hero-word {
      letter-spacing: -0.035em;
    }

    .char-mask {
      display: inline-block;
      overflow: hidden;
      padding: 0.06em 0.02em 0.1em;
      margin: -0.06em -0.02em -0.1em;
    }

    .char {
      display: inline-block;
      transform-origin: 50% 85%;
      transform: translateY(112%) rotateX(32deg);
      filter: blur(7px);
      opacity: 0;
      transition:
        transform 0.95s var(--ease-expo) var(--d, 0ms),
        filter 0.85s var(--ease-expo) var(--d, 0ms),
        opacity 0.6s ease var(--d, 0ms),
        color 0.25s ease;
    }

    .hero-stage.is-revealed .char {
      transform: translateY(0) rotateX(0deg);
      filter: blur(0);
      opacity: 1;
    }

    /* Subtle tactile hover lift on individual letters after reveal */
    .hero-stage.is-settled .char:hover {
      transform: translateY(-4px);
      color: #ffffff;
      transition: transform 0.25s var(--ease-quart), color 0.2s ease;
    }

    .hero-subline {
      margin: clamp(18px, 2.8vw, 28px) auto 0;
      max-width: 560px;
      font-family: 'Inter', sans-serif;
      font-size: clamp(0.92rem, 1.3vw, 1.05rem);
      font-weight: 400;
      letter-spacing: 0.01em;
      color: var(--text-secondary);
      opacity: 0;
      transform: translateY(12px);
      transition: opacity 0.8s var(--ease-expo) 0.95s, transform 0.8s var(--ease-expo) 0.95s;
    }

    .hero-stage.is-revealed .hero-subline {
      opacity: 1;
      transform: translateY(0);
    }

    .hero-badges {
      margin-top: 26px;
      opacity: 0;
      transform: translateY(10px);
      transition: opacity 0.8s var(--ease-expo) 1.08s, transform 0.8s var(--ease-expo) 1.08s;
    }

    .hero-stage.is-revealed .hero-badges {
      opacity: 1;
      transform: translateY(0);
    }

    .hero-badges img {
      margin: 3px 2px;
      vertical-align: middle;
    }

    /* ==================== EXISTING CONTENT STYLING ==================== */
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
      background-color: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 18px 20px;
      overflow-x: auto;
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.9rem;
      line-height: 1.55;
      color: #e6edf3;
    }

    blockquote.thought-quote {
      margin: 16px 0;
      padding: 10px 18px;
      border-left: 3px solid var(--border);
      color: var(--text-secondary);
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

    /* ==================== REDUCED MOTION ==================== */
    @media (prefers-reduced-motion: reduce) {
      .hero-hairline,
      .hero-meta,
      .hero-eyebrow,
      .hero-word,
      .char,
      .hero-subline,
      .hero-badges {
        transition: none !important;
        transform: none !important;
        filter: none !important;
        opacity: 1 !important;
      }
      .hero-word {
        letter-spacing: -0.035em !important;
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
    }
  </style>
</head>
<body>
  <div class="page-shell">
    <a id="top"></a>

    <!-- ==================== HERO SECTION ==================== -->
    <header class="hero-stage" id="heroStage">
      <div class="hero-meta">
        <span>01 / Portfolio</span>
        <span>•</span>
        <button type="button" class="hero-meta-trigger" id="replayHero" title="Replay entrance">@Nidhex</button>
        <span>•</span>
        <span>CSE '29</span>
      </div>

      <div class="hero-hairline" aria-hidden="true"></div>

      <h1 class="hero-lockup" aria-label="Hey, I'm Nidhish Vaishnav">
        <span class="hero-eyebrow-mask">
          <span class="hero-eyebrow">Hey, I'm</span>
        </span>
        <span class="hero-name" id="heroName">
          <span class="hero-word" data-word="0">Nidhish</span>
          <span class="hero-word" data-word="1">Vaishnav</span>
        </span>
      </h1>

      <p class="hero-subline">
        Your friendly neighborhood developer — crafting backends &amp; systems with Java, DSA &amp; Node.js.
      </p>

      <div class="hero-badges">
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
    </header>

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
      <!-- GitHub Stats & Top Languages (Auto-updated via GitHub Actions) -->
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

      <!-- Streak Stats -->
      <img
        src="https://streak-stats.demolab.com?user=Nidhex&theme=dracula&hide_border=false&border=44475a"
        alt="Nidhex GitHub Streak"
      />

      <br /><br />

      <!-- Pac-Man Contribution Graph (Theme-aware) -->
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

    <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Neon Divider" />

    <br />

    <!-- ==================== DEVELOPER THOUGHTS ==================== -->
    <h2 align="left">💭 Developer Thoughts</h2>

    <blockquote class="thought-quote">
      <p><i>"Talk is cheap. Show me the code."</i> — <b>Linus Torvalds</b></p>
      <p><i>"Learn → Build → Debug → Repeat."</i> — <b>Nidhish Vaishnav (<code>@Nidhex</code>)</b></p>
    </blockquote>

    <br />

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
      const stage = document.getElementById('heroStage');
      const nameEl = document.getElementById('heroName');
      const replayBtn = document.getElementById('replayHero');
      if (!stage || !nameEl) return;

      const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

      // Split each word into individually masked characters with staggered delays
      const words = Array.from(nameEl.querySelectorAll('.hero-word'));
      let globalIndex = 0;

      words.forEach((wordEl, wordIdx) => {
        const text = wordEl.textContent.trim();
        wordEl.textContent = '';

        // Slight pause between "Nidhish" and "Vaishnav" for choreographed cadence
        const wordBaseDelay = wordIdx === 0 ? 240 : 500;

        Array.from(text).forEach((ch, charIdx) => {
          const mask = document.createElement('span');
          mask.className = 'char-mask';

          const span = document.createElement('span');
          span.className = 'char';
          span.textContent = ch;
          span.style.setProperty('--d', `${wordBaseDelay + charIdx * 36}ms`);

          mask.appendChild(span);
          wordEl.appendChild(mask);
          globalIndex++;
        });
      });

      function playEntrance() {
        stage.classList.remove('is-revealed', 'is-settled');
        if (reducedMotion) {
          stage.classList.add('is-revealed', 'is-settled');
          return;
        }
        requestAnimationFrame(() => {
          requestAnimationFrame(() => {
            stage.classList.add('is-revealed');
          });
        });
        window.clearTimeout(playEntrance._timer);
        playEntrance._timer = window.setTimeout(() => {
          stage.classList.add('is-settled');
        }, 1450);
      }

      playEntrance();

      if (replayBtn) {
        replayBtn.addEventListener('click', playEntrance);
      }

      // Subtle opposing cursor-responsive parallax on desktop fine pointers
      if (!reducedMotion && window.matchMedia('(pointer: fine)').matches) {
        let targetX = 0;
        let targetY = 0;
        let currentX = 0;
        let currentY = 0;
        let rafId = null;

        function tick() {
          currentX += (targetX - currentX) * 0.08;
          currentY += (targetY - currentY) * 0.08;

          if (words[0]) {
            words[0].style.transform = `translate3d(${currentX * -7}px, ${currentY * -3}px, 0)`;
          }
          if (words[1]) {
            words[1].style.transform = `translate3d(${currentX * 7}px, ${currentY * 3}px, 0)`;
          }

          if (Math.abs(targetX - currentX) > 0.002 || Math.abs(targetY - currentY) > 0.002) {
            rafId = requestAnimationFrame(tick);
          } else {
            rafId = null;
          }
        }

        stage.addEventListener('mousemove', (e) => {
          const rect = stage.getBoundingClientRect();
          targetX = ((e.clientX - rect.left) / rect.width - 0.5) * 2;
          targetY = ((e.clientY - rect.top) / rect.height - 0.5) * 2;
          if (!rafId) rafId = requestAnimationFrame(tick);
        });

        stage.addEventListener('mouseleave', () => {
          targetX = 0;
          targetY = 0;
          if (!rafId) rafId = requestAnimationFrame(tick);
        });
      }
    })();
  </script>
</body>
</html>
