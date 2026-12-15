<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Love & Balkamchi</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: #000000;
      color: #ffffff;
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
      height: 100dvh;
      width: 100vw;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      padding: 24px 16px 32px;
      user-select: none;
    }

    /* Top Prompt: "date ??" */
    .top-prompt {
      font-size: clamp(1.6rem, 4.5vw, 2.5rem);
      font-weight: 600;
      letter-spacing: 0.08em;
      color: #ff4d6d;
      text-shadow:
        0 0 10px rgba(255, 77, 109, 0.85),
        0 0 24px rgba(255, 30, 66, 0.55);
      z-index: 10;
      text-align: center;
      animation: fadeInDown 1s ease forwards;
    }

    /* Center Stage: Heart Canvas + Couple Silhouette */
    .stage {
      position: relative;
      flex: 1;
      width: 100%;
      max-width: 720px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
    }

    /* Couple Shadow in the Middle of the Heart */
    .couple-wrapper {
      position: absolute;
      top: 52%;
      left: 50%;
      transform: translate(-50%, -50%) scale(0.85);
      width: clamp(130px, 28vw, 210px);
      height: clamp(145px, 31vw, 230px);
      display: flex;
      align-items: center;
      justify-content: center;
      opacity: 0;
      pointer-events: none;
      transition: opacity 1.1s ease, transform 1.1s cubic-bezier(0.22, 1, 0.36, 1);
      z-index: 5;
    }

    .couple-wrapper.visible {
      opacity: 1;
      transform: translate(-50%, -50%) scale(1);
    }

    /* Warm crimson backlight so the dark couple shadow stands out on black */
    .couple-backlight {
      position: absolute;
      inset: -12%;
      border-radius: 50%;
      background: radial-gradient(
        circle,
        rgba(255, 42, 85, 0.52) 0%,
        rgba(220, 20, 60, 0.22) 48%,
        rgba(0, 0, 0, 0) 74%
      );
      filter: blur(8px);
      animation: auraPulse 2.6s ease-in-out infinite;
    }

    .couple-svg {
      position: relative;
      width: 100%;
      height: 100%;
      filter: drop-shadow(0 0 8px rgba(255, 77, 109, 0.85));
    }

    /* Bottom Buttons: "yes" and "no" */
    .controls {
      display: flex;
      gap: 24px;
      z-index: 10;
      animation: fadeInUp 1s ease forwards;
    }

    .btn {
      min-width: 112px;
      padding: 12px 28px;
      font-size: clamp(1rem, 3vw, 1.2rem);
      font-weight: 600;
      letter-spacing: 0.06em;
      text-transform: lowercase;
      border-radius: 999px;
      cursor: pointer;
      transition:
        transform 0.2s ease,
        background-color 0.3s ease,
        box-shadow 0.3s ease,
        color 0.3s ease,
        border-color 0.3s ease;
    }

    .btn-yes,
    .btn-no.turned-sure {
      background: linear-gradient(135deg, #ff1e42, #ff4d6d);
      color: #ffffff;
      border: 1px solid #ff758f;
      box-shadow: 0 0 16px rgba(255, 30, 66, 0.55);
    }

    .btn-yes:hover,
    .btn-no.turned-sure:hover {
      transform: translateY(-2px) scale(1.04);
      box-shadow: 0 0 24px rgba(255, 77, 109, 0.85);
    }

    .btn-no {
      background: rgba(255, 255, 255, 0.06);
      color: #ffccd5;
      border: 1px solid rgba(255, 117, 143, 0.45);
    }

    .btn-no:hover {
      background: rgba(255, 77, 109, 0.16);
      transform: translateY(-2px);
    }

    .btn:active {
      transform: scale(0.96);
    }

    @keyframes auraPulse {
      0%, 100% { transform: scale(0.96); opacity: 0.85; }
      50% { transform: scale(1.06); opacity: 1; }
    }

    @keyframes fadeInDown {
      from { opacity: 0; transform: translateY(-14px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(14px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>
  <div class="top-prompt">date ??</div>

  <div class="stage" id="stage">
    <canvas id="heartCanvas"></canvas>

    <!-- Couple Shadow (Appears when 'yes' or 'sure' is pressed) -->
    <div class="couple-wrapper" id="coupleShadow" aria-hidden="true">
      <div class="couple-backlight"></div>
      <svg class="couple-svg" viewBox="0 0 200 220" xmlns="http://www.w3.org/2000/svg">
        <!-- Left person silhouette -->
        <path
          fill="#090104"
          d="M 81 46
             C 91 46, 98 54, 98 64
             C 98 73, 92 80, 84 81
             L 86 88
             C 96 91, 103 99, 105 112
             L 109 132
             L 101 136
             L 97 122
             L 95 206
             L 82 206
             L 80 152
             L 76 206
             L 64 206
             L 66 116
             C 66 100, 72 91, 79 88
             L 79 81
             C 71 79, 65 72, 65 63
             C 65 53, 72 46, 81 46 Z"
        />
        <!-- Right person silhouette -->
        <path
          fill="#090104"
          d="M 119 54
             C 129 54, 137 62, 138 74
             C 141 86, 142 102, 138 116
             C 136 112, 134 106, 133 101
             L 136 164
             L 124 164
             L 123 206
             L 113 206
             L 111 164
             L 109 206
             L 99 206
             L 98 164
             L 101 124
             L 95 133
             L 89 128
             L 98 106
             C 101 97, 107 92, 114 90
             L 114 84
             C 107 82, 103 76, 103 69
             C 103 60, 110 54, 119 54 Z"
        />
        <!-- Joined hands -->
        <circle cx="100" cy="131" r="4.5" fill="#090104" />
      </svg>
    </div>
  </div>

  <div class="controls">
    <button class="btn btn-yes" id="yesBtn">yes</button>
    <button class="btn btn-no" id="noBtn">no</button>
  </div>

  <script>
    const canvas = document.getElementById("heartCanvas");
    const ctx = canvas.getContext("2d");
    const stage = document.getElementById("stage");
    const yesBtn = document.getElementById("yesBtn");
    const noBtn = document.getElementById("noBtn");
    const coupleShadow = document.getElementById("coupleShadow");

    const WORDS = ["love", "balkamchi"];
    const COLORS = [
      "#ff1e38",
      "#ff4d6d",
      "#e60026",
      "#ff758f",
      "#c9184a",
      "#ff2a2a",
      "#ff8fa3"
    ];

    let particles = [];
    let startTime = performance.now();
    let accepted = false;
    let isSure = false;

    // Parametric heart equation matching the video
    function heartPoint(t) {
      const x = 16 * Math.pow(Math.sin(t), 3);
      const y = -(
        13 * Math.cos(t) -
        5 * Math.cos(2 * t) -
        2 * Math.cos(3 * t) -
        Math.cos(4 * t)
      );
      return { x, y };
    }

    function buildHeartParticles() {
      particles = [];
      // Concentric layers create a thick word band with a clean hollow center
      const layers = [0.64, 0.70, 0.76, 0.82, 0.88, 0.94, 1.0];
      let wordIndex = 0;

      layers.forEach((layerScale, layerIdx) => {
        const steps = Math.floor(38 + layerScale * 34);
        const angleOffset = (layerIdx % 2) * (Math.PI / steps);

        for (let i = 0; i < steps; i++) {
          const t = (i / steps) * Math.PI * 2 + angleOffset;
          const pt = heartPoint(t);

          // Order reveal from top cleft down both sides to bottom tip
          const normalizedT = t <= Math.PI ? t / Math.PI : (2 * Math.PI - t) / Math.PI;
          const revealDelay = normalizedT * 3.2 + layerIdx * 0.14;

          particles.push({
            bx: pt.x * layerScale,
            by: pt.y * layerScale,
            word: WORDS[wordIndex % WORDS.length],
            color: COLORS[(wordIndex + layerIdx) % COLORS.length],
            fontSize: 9 + ((wordIndex * 3 + layerIdx) % 5), // 9px to 13px
            revealDelay
          });

          wordIndex++;
        }
      });
    }

    function resizeCanvas() {
      const rect = stage.getBoundingClientRect();
      const dpr = window.devicePixelRatio || 1;
      canvas.width = rect.width * dpr;
      canvas.height = rect.height * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    function render(now) {
      const elapsed = (now - startTime) / 1000;
      const width = stage.clientWidth;
      const height = stage.clientHeight;

      ctx.clearRect(0, 0, width, height);

      // Fit heart inside the stage while keeping top/bottom clear
      const baseScale = Math.min(width, height) / 37;
      const beatSpeed = accepted ? 4.4 : 2.8;
      const beatAmp = accepted ? 0.045 : 0.028;
      const pulse = 1 + beatAmp * Math.sin(elapsed * beatSpeed);
      const scale = baseScale * pulse;

      const centerX = width / 2;
      const centerY = height / 2 + baseScale * 1.4;

      ctx.textAlign = "center";
      ctx.textBaseline = "middle";

      for (const p of particles) {
        const age = elapsed - p.revealDelay;
        if (age <= 0) continue;

        const alpha = Math.min(1, age / 0.45);
        const px = centerX + p.bx * scale;
        const py = centerY + p.by * scale;

        ctx.save();
        ctx.globalAlpha = alpha;
        ctx.font = `600 ${Math.round(p.fontSize * (baseScale / 13.5))}px "Segoe UI", sans-serif`;
        ctx.fillStyle = p.color;
        ctx.shadowColor = p.color;
        ctx.shadowBlur = accepted ? 10 : 6;
        ctx.fillText(p.word, px, py);
        ctx.restore();
      }

      requestAnimationFrame(render);
    }

    function showCoupleShadow() {
      accepted = true;
      coupleShadow.classList.add("visible");
    }

    // Pressing "yes" reveals the couple shadow
    yesBtn.addEventListener("click", showCoupleShadow);

    // First press on "no" turns it into "sure"; pressing "sure" reveals the couple shadow
    noBtn.addEventListener("click", () => {
      if (!isSure) {
        isSure = true;
        noBtn.textContent = "sure";
        noBtn.classList.add("turned-sure");
      } else {
        showCoupleShadow();
      }
    });

    window.addEventListener("resize", resizeCanvas);
    buildHeartParticles();
    resizeCanvas();
    requestAnimationFrame(render);
  </script>
</body>
</html>
