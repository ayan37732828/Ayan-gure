<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Happy Birthday!</title>

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

  <style>
    :root{
      --bg1: #ff9a9e;
      --bg2: #fad0c4;
      --card-bg: rgba(255,255,255,0.15);
      --accent: #ff6f91;
      --white: #ffffff;
      --card-radius: 20px;
    }

    html,body{height:100%;}
    body {
      margin: 0;
      font-family: 'Poppins', system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: linear-gradient(135deg, var(--bg1), var(--bg2));
      color: var(--white);
      display: flex;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      text-align: center;
      overflow: hidden;
    }

    main.card {
      background: var(--card-bg);
      backdrop-filter: blur(10px);
      border-radius: var(--card-radius);
      padding: 36px 24px;
      max-width: 480px;
      width: calc(100% - 48px);
      box-shadow: 0 20px 40px rgba(0,0,0,0.2);
      z-index: 1;
    }

    h1 { font-size: clamp(1.6rem, 3.2vw, 2.4rem); margin: 0 0 6px; }
    h2 { font-weight: 400; margin: 0; font-size: 1.1rem; opacity: .95; }
    p { font-size: 1rem; line-height: 1.5; margin: 18px 0 26px; color: rgba(255,255,255,0.95); }

    .actions { display:flex; gap:12px; justify-content:center; align-items:center; flex-wrap:wrap; }
    button {
      background: var(--white);
      color: var(--accent);
      border: none;
      padding: 10px 20px;
      font-size: 1rem;
      border-radius: 999px;
      cursor: pointer;
      transition: transform 160ms ease, box-shadow 160ms ease;
      box-shadow: 0 6px 14px rgba(0,0,0,0.12);
    }
    button:focus { outline: 3px solid rgba(255,255,255,0.18); outline-offset: 4px; }
    button:hover { transform: translateY(-3px); box-shadow: 0 14px 28px rgba(0,0,0,0.18); }
    button[aria-pressed="true"] { transform: scale(.98); }

    .balloons {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 0;
    }

    .balloon {
      position: absolute;
      bottom: -160px;
      width: 60px;
      height: 80px;
      border-radius: 50%;
      opacity: 0.95;
      transform-origin: center;
      filter: drop-shadow(0 8px 12px rgba(0,0,0,0.18));
      will-change: transform, opacity;
      animation: floatUp linear infinite, sway ease-in-out infinite;
    }

    @keyframes floatUp {
      from { transform: translateY(0) rotate(-4deg); opacity: 1; }
      to   { transform: translateY(-120vh) rotate(8deg); opacity: 0.85; }
    }

    @keyframes sway {
      0% { transform: translateY(0) translateX(0) rotate(-2deg); }
      50% { transform: translateY(0) translateX(8px) rotate(2deg); }
      100% { transform: translateY(0) translateX(0) rotate(-2deg); }
    }

    /* Respect reduced motion preferences */
    @media (prefers-reduced-motion: reduce) {
      .balloon,
      button { animation: none !important; transition: none !important; transform: none !important; }
    }

    /* Small screen tweaks */
    @media (max-width:420px){
      .balloon { width:48px; height:64px; }
      main.card { padding: 28px 18px; }
    }
  </style>
</head>
<body>
  <div class="balloons" id="balloons" aria-hidden="true"></div>

  <main class="card" role="main" aria-labelledby="title">
    <h1 id="title">🎉 Happy Birthday! 🎂</h1>
    <h2>Dear <span id="darling" aria-label="Name of recipient">your moon</span></h2>
    <p id="message">
      Wishing you a day filled with love, laughter, and everything that makes you smile.
    </p>

    <div class="actions">
      <button id="celebrateBtn" type="button" aria-pressed="false" aria-label="Celebrate — click to release balloons">Click to Celebrate 🎈</button>
      <button id="resetBtn" type="button" aria-label="Clear balloons">Clear</button>
    </div>
  </main>

  <script>
    // Customizable values
    const personName = "🤗🌻🫶";
    const birthdayMessage = "May all your dreams come true and your smile shine brighter than ever!";
    const balloonCount = 25;

    // Apply text
    document.getElementById("darling").textContent = personName;
    document.getElementById("message").textContent = birthdayMessage;

    const balloonsContainer = document.getElementById("balloons");
    const celebrateBtn = document.getElementById("celebrateBtn");
    const resetBtn = document.getElementById("resetBtn");

    // Detect prefers-reduced-motion
    const prefersReduced = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

    function makeBalloon() {
      const el = document.createElement("span");
      el.className = "balloon";
      // place offscreen horizontally
      el.style.left = Math.random() * 100 + "vw";
      el.style.background = `hsl(${Math.round(Math.random() * 360)}, 75%, ${55 + Math.random()*8}%)`;
      el.style.animationDuration = (6 + Math.random() * 6) + "s";
      el.style.opacity = 0.95;
      // mark as decorative for assistive tech
      el.setAttribute('aria-hidden', 'true');
      return el;
    }

    function celebrate() {
      if (prefersReduced) {
        // Gentle fallback for reduced-motion users:
        // briefly flash the button to give feedback
        celebrateBtn.animate([{ transform: 'scale(1)' }, { transform: 'scale(1.04)' }, { transform: 'scale(1)' }], { duration: 350 });
        return;
      }

      for (let i = 0; i < balloonCount; i++) {
        const b = makeBalloon();
        // stagger start times slightly
        b.style.animationDelay = (Math.random() * 0.8) + "s";
        b.style.left = Math.random() * 90 + 5 + "vw";
        b.style.transform = `translateY(0) rotate(${(Math.random()-0.5)*20}deg)`;
        balloonsContainer.appendChild(b);

        // cleanup after animation finishes
        const removeAfter = parseFloat(b.style.animationDuration || "8") * 1000 + 1200;
        setTimeout(() => {
          if (b && b.parentNode) b.parentNode.removeChild(b);
        }, removeAfter);
      }

      celebrateBtn.setAttribute('aria-pressed', 'true');
      setTimeout(() => celebrateBtn.setAttribute('aria-pressed', 'false'), 1200);
    }

    function clearBalloons() {
      // Remove all balloon children
      while (balloonsContainer.firstChild) balloonsContainer.removeChild(balloonsContainer.firstChild);
    }

    // Event listeners (keyboard accessible)
    celebrateBtn.addEventListener('click', celebrate);
    celebrateBtn.addEventListener('keyup', (e) => { if (e.key === 'Enter' || e.key === ' ') celebrate(); });
    resetBtn.addEventListener('click', clearBalloons);

    // Make sure balloons are hidden from AT and do not receive focus
    balloonsContainer.setAttribute('aria-hidden', 'true');
  </script>
</body>
</html>
