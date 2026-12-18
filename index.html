<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>wait...</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  html, body {
    height: 100%;
    overflow: hidden;
    background: #0b0620;
  }

  /* slowly shifting aurora background */
  body {
    background: linear-gradient(120deg, #0b0620, #231046, #0f2a5c, #3a1458, #0b0620);
    background-size: 400% 400%;
    animation: drift 24s ease-in-out infinite;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: "Georgia", "Times New Roman", serif;
  }

  @keyframes drift {
    0%   { background-position: 0% 50%; }
    50%  { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
  }

  /* soft glowing orbs floating in the background */
  .orb {
    position: absolute;
    border-radius: 50%;
    filter: blur(60px);
    opacity: 0.45;
    animation: float 18s ease-in-out infinite;
  }
  .orb.one   { width: 360px; height: 360px; background: #ff5fd2; top: -80px;  left: -60px; }
  .orb.two   { width: 420px; height: 420px; background: #5f7bff; bottom: -120px; right: -80px; animation-delay: -6s; }
  .orb.three { width: 280px; height: 280px; background: #3ff0d0; top: 55%; left: 55%; animation-delay: -12s; opacity: 0.3; }

  @keyframes float {
    0%, 100% { transform: translate(0, 0) scale(1); }
    33%      { transform: translate(40px, -30px) scale(1.1); }
    66%      { transform: translate(-30px, 40px) scale(0.95); }
  }

  /* twinkling sparkles (created by the script below) */
  .spark {
    position: absolute;
    width: 3px;
    height: 3px;
    border-radius: 50%;
    background: #fff;
    box-shadow: 0 0 8px 2px rgba(255, 255, 255, 0.8);
    opacity: 0;
    animation: twinkle var(--d) ease-in-out infinite;
    animation-delay: var(--delay);
  }

  @keyframes twinkle {
    0%, 100% { opacity: 0; transform: scale(0.4) translateY(0); }
    50%      { opacity: 1; transform: scale(1.2) translateY(-12px); }
  }

  /* the one line of text */
  .text {
    position: relative;
    z-index: 2;
    font-size: 1.1rem;
    font-weight: 400;
    letter-spacing: 0.5em;
    padding-left: 0.5em; /* balances the trailing letter-spacing so it's truly centered */
    text-align: center;
    background: linear-gradient(90deg, #ffd6f5, #b8c6ff, #a8fff0, #ffe9b8, #ffd6f5);
    background-size: 300% 100%;
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    color: transparent;
    animation: shimmer 6s linear infinite, breathe 4s ease-in-out infinite;
    filter: drop-shadow(0 0 12px rgba(200, 180, 255, 0.7));
  }

  @keyframes shimmer {
    to { background-position: 300% 0; }
  }

  @keyframes breathe {
    0%, 100% { opacity: 0.75; }
    50%      { opacity: 1; }
  }

  @media (prefers-reduced-motion: reduce) {
    body, .orb, .spark, .text { animation: none; }
    .spark { opacity: 0.7; }
  }
</style>
</head>
<body>
  <div class="orb one"></div>
  <div class="orb two"></div>
  <div class="orb three"></div>

  <div class="text">wait...</div>

  <script>
    // scatter some sparkles across the screen
    for (let i = 0; i < 60; i++) {
      const s = document.createElement("div");
      s.className = "spark";
      s.style.left = Math.random() * 100 + "vw";
      s.style.top = Math.random() * 100 + "vh";
      s.style.setProperty("--d", (3 + Math.random() * 5) + "s");
      s.style.setProperty("--delay", (-Math.random() * 8) + "s");
      const size = 2 + Math.random() * 3;
      s.style.width = s.style.height = size + "px";
      document.body.appendChild(s);
    }
  </script>
</body>
</html>
