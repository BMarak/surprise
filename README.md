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
      padding: 20px 16px 28px;
      user-select: none;
    }

    #sceneCanvas {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100dvh;
      display: block;
      z-index: 1;
      pointer-events: none;
    }

    .top-prompt {
      position: relative;
      z-index: 10;
      font-size: clamp(1.8rem, 5vw, 2.8rem);
      font-weight: 700;
      letter-spacing: 0.08em;
      color: #ff4d6d;
      text-shadow:
        0 0 12px rgba(255, 77, 109, 0.9),
        0 0 28px rgba(255, 30, 66, 0.65);
      text-align: center;
      transition: opacity 0.6s ease, transform 0.6s ease;
    }

    .controls {
      position: relative;
      z-index: 10;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 20px;
      max-width: 96vw;
      transition: opacity 0.6s ease, transform 0.6s ease;
    }

    .hidden-ui {
      opacity: 0 !important;
      pointer-events: none !important;
      transform: scale(0.92);
    }

    .btn {
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: lowercase;
      border-radius: 999px;
      cursor: pointer;
      line-height: 1.1;
      transition:
        font-size 0.28s cubic-bezier(0.34, 1.56, 0.64, 1),
        padding 0.28s cubic-bezier(0.34, 1.56, 0.64, 1),
        transform 0.2s ease,
        box-shadow 0.3s ease,
        background-color 0.3s ease;
    }

    .btn-yes {
      font-size: 1.15rem;
      padding: 12px 32px;
      background: linear-gradient(135deg, #ff1e42, #ff4d6d);
      color: #ffffff;
      border: 1.5px solid #ff8fa3;
      box-shadow: 0 0 20px rgba(255, 30, 66, 0.7);
      z-index: 12;
    }

    .btn-yes:hover {
      box-shadow: 0 0 30px rgba(255, 77, 109, 0.95);
    }

    .btn-no {
      font-size: 1.15rem;
      padding: 12px 32px;
      background: rgba(18, 0, 6, 0.75);
      color: #ffccd5;
      border: 1px solid rgba(255, 117, 143, 0.55);
      z-index: 11;
    }

    .btn-no:hover {
      background: rgba(255, 77, 109, 0.2);
    }

    .btn:active {
      transform: scale(0.96);
    }
  </style>
</head>
<body>
  <div class="top-prompt" id="topPrompt">date ??</div>

  <canvas id="sceneCanvas"></canvas>

  <div class="controls" id="controls">
    <button class="btn btn-yes" id="yesBtn">yes</button>
    <button class="btn btn-no" id="noBtn">no</button>
  </div>

  <script>
    const canvas = document.getElementById("sceneCanvas");
    const ctx = canvas.getContext("2d");
    const topPrompt = document.getElementById("topPrompt");
    const controls = document.getElementById("controls");
    const yesBtn = document.getElementById("yesBtn");
    const noBtn = document.getElementById("noBtn");

    const HEART_WORDS = ["love", "balkamchi"];
    const HEART_COLORS = [
      "#ff1e38",
      "#ff4d6d",
      "#e60026",
      "#ff758f",
      "#ff2a55",
      "#ff8fa3"
    ];

    // States: "heart" -> "dispersing" -> "rose"
    let phase = "heart";
    let noClickCount = 0;

    let heartParticles = [];
    let roseParticles = [];
    let roseSpawnQueue = [];

    let startTime = performance.now();
    let lastFrameTime = startTime;
    let disperseStartTime = 0;
    let roseStartTime = 0;

    // Parametric heart curve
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

    function getHeartMetrics() {
      const width = window.innerWidth;
      const height = window.innerHeight;
      const baseScale = Math.min((width * 0.94) / 32, (height * 0.78) / 30);
      const centerX = width / 2;
      const centerY = height / 2 + baseScale * 1.5;
      return { width, height, baseScale, centerX, centerY };
    }

    function buildHeartParticles() {
      heartParticles = [];
      const layers = [0.64, 0.70, 0.76, 0.82, 0.88, 0.94, 1.0];
      let idx = 0;

      layers.forEach((layerScale, layerIdx) => {
        const steps = Math.floor(40 + layerScale * 36);
        const angleOffset = (layerIdx % 2) * (Math.PI / steps);

        for (let i = 0; i < steps; i++) {
          const t = (i / steps) * Math.PI * 2 + angleOffset;
          const pt = heartPoint(t);
          const normalizedT = t <= Math.PI ? t / Math.PI : (2 * Math.PI - t) / Math.PI;
          const revealDelay = normalizedT * 2.5 + layerIdx * 0.11;

          // Outward dispersion parameters from center of heart
          const outAngle = Math.atan2(pt.y + 1.5, pt.x) + (Math.random() - 0.5) * 0.25;
          const outSpeed = 240 + (1 - layerScale) * 220 + Math.random() * 210;
          const outDelay = (1 - layerScale) * 0.85 + Math.random() * 0.45;

          heartParticles.push({
            bx: pt.x * layerScale,
            by: pt.y * layerScale,
            x: 0,
            y: 0,
            vx: Math.cos(outAngle) * outSpeed,
            vy: Math.sin(outAngle) * outSpeed,
            outDelay,
            gone: false,
            word: HEART_WORDS[idx % HEART_WORDS.length],
            color: HEART_COLORS[(idx + layerIdx) % HEART_COLORS.length],
            baseFontSize: 10 + ((idx * 3 + layerIdx) % 5),
            revealDelay
          });

          idx++;
        }
      });
    }

    // Build target coordinates for a rose made entirely of "love you"
    function buildRoseTargets() {
      const width = window.innerWidth;
      const height = window.innerHeight;
      const unit = Math.min(width * 0.44, height * 0.28);
      const fx = width / 2;
      const fy = height * 0.35;
      const rMax = unit * 0.78;

      const targets = [];

      // 1. Rose Blossom (Concentric layered petals + tight inner spiral bud)
      // Inner spiral core
      const spiralPoints = 34;
      for (let i = 0; i < spiralPoints; i++) {
        const frac = i / spiralPoints;
        const theta = frac * Math.PI * 4.5;
        const r = frac * rMax * 0.24;
        targets.push({
          tx: fx + Math.cos(theta) * r,
          ty: fy + Math.sin(theta) * r * 0.88,
          color: i % 2 === 0 ? "#9e001c" : "#d90429",
          sizeScale: 0.82,
          order: 10 + i
        });
      }

      // Layered concentric petal rings
      const petalRings = [
        { radius: 0.34, petals: 5, phase: 0.2, count: 44, colors: ["#b3001b", "#e60026", "#ff1e42"], sizeScale: 0.88 },
        { radius: 0.52, petals: 6, phase: 1.1, count: 60, colors: ["#c9184a", "#ff1e38", "#ff4d6d"], sizeScale: 0.94 },
        { radius: 0.70, petals: 7, phase: 2.0, count: 74, colors: ["#e60026", "#ff4d6d", "#ff758f"], sizeScale: 0.98 },
        { radius: 0.88, petals: 7, phase: 2.9, count: 86, colors: ["#ff1e42", "#ff5c7c", "#ff8fa3"], sizeScale: 1.02 },
        { radius: 1.00, petals: 8, phase: 0.6, count: 94, colors: ["#ff4d6d", "#ff758f", "#ffb3c1"], sizeScale: 1.05 }
      ];

      petalRings.forEach((ring, rIdx) => {
        for (let i = 0; i < ring.count; i++) {
          const theta = (i / ring.count) * Math.PI * 2;
          const petalWave = 1 + 0.21 * Math.sin(ring.petals * theta + ring.phase);
          const r = rMax * ring.radius * petalWave;
          targets.push({
            tx: fx + Math.cos(theta) * r,
            ty: fy + Math.sin(theta) * r * 0.88,
            color: ring.colors[(i + rIdx) % ring.colors.length],
            sizeScale: ring.sizeScale,
            order: 45 + rIdx * 40 + (i % 20)
          });
        }
      });

      // Green calyx / sepals right beneath the flower head
      const sepalAngles = [Math.PI * 0.35, Math.PI * 0.5, Math.PI * 0.65];
      sepalAngles.forEach((ang, sIdx) => {
        for (let step = 1; step <= 3; step++) {
          const dist = rMax * (0.76 + step * 0.08);
          targets.push({
            tx: fx + Math.cos(ang) * dist,
            ty: fy + Math.sin(ang) * dist * 0.9,
            color: "#40916c",
            sizeScale: 0.88,
            order: 25 + step * 5 + sIdx
          });
        }
      });

      // 2. Green Stem
      const stemTopY = fy + rMax * 0.76;
      const stemLength = unit * 1.18;
      const stemSteps = 26;
      for (let i = 0; i <= stemSteps; i++) {
        const f = i / stemSteps;
        const curveX = Math.sin(f * Math.PI) * (unit * 0.05) - f * (unit * 0.03);
        const sideOffset = (i % 2 === 0 ? -1 : 1) * 3;
        targets.push({
          tx: fx + curveX + sideOffset,
          ty: stemTopY + f * stemLength,
          color: i % 2 === 0 ? "#2d6a4f" : "#40916c",
          sizeScale: 0.92,
          order: i * 3
        });
      }

      // 3. Left & Right Rose Leaves
      function addLeaf(attachFrac, angle, length, maxWidth, baseOrder) {
        const ax = fx + Math.sin(attachFrac * Math.PI) * (unit * 0.05) - attachFrac * (unit * 0.03);
        const ay = stemTopY + attachFrac * stemLength;
        const cosA = Math.cos(angle);
        const sinA = Math.sin(angle);
        const perpX = -sinA;
        const perpY = cosA;

        const uSteps = 9;
        for (let iu = 1; iu <= uSteps; iu++) {
          const u = iu / (uSteps + 0.5);
          const halfW = maxWidth * Math.sin(u * Math.PI);
          const vSteps = u > 0.2 && u < 0.8 ? [-1, 0, 1] : [-0.7, 0.7];

          vSteps.forEach((vFrac, vIdx) => {
            const along = u * length;
            const across = vFrac * halfW;
            targets.push({
              tx: ax + cosA * along + perpX * across,
              ty: ay + sinA * along + perpY * across,
              color: vFrac === 0 ? "#52b788" : (vIdx % 2 === 0 ? "#2d6a4f" : "#40916c"),
              sizeScale: 0.88,
              order: baseOrder + iu * 4
            });
          });
        }
      }

      // Left leaf & Right leaf
      addLeaf(0.36, -2.42, unit * 0.58, unit * 0.22, 35);
      addLeaf(0.58, -0.68, unit * 0.62, unit * 0.23, 50);

      // Sort by assembly order so the rose builds organically
      targets.sort((a, b) => a.order - b.order);

      const baseFontSize = Math.max(8, Math.min(12, Math.round(unit / 18)));

      roseSpawnQueue = targets.map((t) => {
        const entryAngle = Math.random() * Math.PI * 2;
        const spawnDist = Math.hypot(width, height) * 0.62 + 80;
        const sx = width / 2 + Math.cos(entryAngle) * spawnDist;
        const sy = height / 2 + Math.sin(entryAngle) * spawnDist;

        return {
          x: sx,
          y: sy,
          tx: t.tx,
          ty: t.ty,
          color: t.color,
          fontSize: Math.max(8, Math.round(baseFontSize * t.sizeScale)),
          arrived: false,
          speed: 580 + Math.random() * 260,
          phaseOffset: Math.random() * Math.PI * 2
        };
      });

      roseParticles = [];
    }

    function resizeCanvas() {
      const width = window.innerWidth;
      const height = window.innerHeight;
      const dpr = window.devicePixelRatio || 1;
      canvas.width = width * dpr;
      canvas.height = height * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    // Pressing "no" makes "yes" keep getting bigger
    noBtn.addEventListener("click", () => {
      noClickCount++;
      const newFontRem = 1.15 + noClickCount * 0.52;
      const padV = 12 + noClickCount * 7;
      const padH = 32 + noClickCount * 16;

      yesBtn.style.fontSize = `${newFontRem.toFixed(2)}rem`;
      yesBtn.style.padding = `${padV}px ${padH}px`;
    });

    // Pressing "yes" starts Phase 1 (all heart words go out) -> Phase 2 ("love you" makes a rose)
    yesBtn.addEventListener("click", () => {
      if (phase !== "heart") return;

      topPrompt.classList.add("hidden-ui");
      controls.classList.add("hidden-ui");

      const elapsed = (performance.now() - startTime) / 1000;
      const { baseScale, centerX, centerY } = getHeartMetrics();
      const pulse = 1 + 0.025 * Math.sin(elapsed * 2.7);
      const scale = baseScale * pulse;

      // Snapshot current positions of all heart words before dispersing them outward
      for (const p of heartParticles) {
        p.x = centerX + p.bx * scale;
        p.y = centerY + p.by * scale;
        p.gone = false;
      }

      phase = "dispersing";
      disperseStartTime = performance.now();
    });

    function render(now) {
      const dt = Math.min(0.05, (now - lastFrameTime) / 1000);
      lastFrameTime = now;
      const elapsed = (now - startTime) / 1000;

      const { width, height, baseScale, centerX, centerY } = getHeartMetrics();
      ctx.clearRect(0, 0, width, height);

      ctx.textAlign = "center";
      ctx.textBaseline = "middle";

      // PHASE 1A: Heart shape beating on screen
      if (phase === "heart") {
        const pulse = 1 + 0.025 * Math.sin(elapsed * 2.7);
        const scale = baseScale * pulse;

        for (const p of heartParticles) {
          const age = elapsed - p.revealDelay;
          if (age <= 0) continue;

          const alpha = Math.min(1, age / 0.45);
          const px = centerX + p.bx * scale;
          const py = centerY + p.by * scale;

          ctx.save();
          ctx.globalAlpha = alpha;
          ctx.font = `600 ${Math.max(10, Math.round(p.baseFontSize * (baseScale / 15)))}px "Segoe UI", sans-serif`;
          ctx.fillStyle = p.color;
          ctx.shadowColor = p.color;
          ctx.shadowBlur = 7;
          ctx.fillText(p.word, px, py);
          ctx.restore();
        }
      }

      // PHASE 1B: Words from heart keep coming out until ALL words go out
      else if (phase === "dispersing") {
        const disperseElapsed = (now - disperseStartTime) / 1000;
        let remainingCount = 0;

        for (const p of heartParticles) {
          if (p.gone) continue;

          if (disperseElapsed >= p.outDelay) {
            // Accelerate outward off the screen
            p.vx *= 1 + 1.35 * dt;
            p.vy *= 1 + 1.35 * dt;
            p.x += p.vx * dt;
            p.y += p.vy * dt;
          }

          // Check if word has completely exited the viewport
          if (p.x < -90 || p.x > width + 90 || p.y < -90 || p.y > height + 90) {
            p.gone = true;
            continue;
          }

          remainingCount++;

          ctx.save();
          ctx.font = `600 ${Math.max(10, Math.round(p.baseFontSize * (baseScale / 15)))}px "Segoe UI", sans-serif`;
          ctx.fillStyle = p.color;
          ctx.shadowColor = p.color;
          ctx.shadowBlur = 9;
          ctx.fillText(p.word, p.x, p.y);
          ctx.restore();
        }

        // Once EVERY single word from the heart has gone out, start building the rose
        if (remainingCount === 0) {
          buildRoseTargets();
          phase = "rose";
          roseStartTime = now;
        }
      }

      // PHASE 2: "love you" keeps coming in and forms a rose
      else if (phase === "rose") {
        const roseElapsed = (now - roseStartTime) / 1000;

        // Release a steady stream of "love you" words every frame until the rose is complete
        const batchSize = 3;
        for (let b = 0; b < batchSize; b++) {
          if (roseSpawnQueue.length > 0) {
            roseParticles.push(roseSpawnQueue.shift());
          }
        }

        for (const rp of roseParticles) {
          if (!rp.arrived) {
            const dx = rp.tx - rp.x;
            const dy = rp.ty - rp.y;
            const dist = Math.hypot(dx, dy);

            if (dist < 10) {
              rp.x = rp.tx;
              rp.y = rp.ty;
              rp.arrived = true;
            } else {
              // Smoothly steer and glide into exact rose position
              const moveStep = Math.min(dist, rp.speed * dt + dist * 4.5 * dt);
              rp.x += (dx / dist) * moveStep;
              rp.y += (dy / dist) * moveStep;
            }
          }

          // Subtle living shimmer once settled in the rose
          const breatheX = rp.arrived ? Math.cos(roseElapsed * 2.2 + rp.phaseOffset) * 0.9 : 0;
          const breatheY = rp.arrived ? Math.sin(roseElapsed * 2.2 + rp.phaseOffset) * 0.9 : 0;

          ctx.save();
          ctx.font = `700 ${rp.fontSize}px "Segoe UI", sans-serif`;
          // Thin dark backing keeps overlapping "love you" words crisp and readable
          ctx.lineWidth = 2.4;
          ctx.strokeStyle = "rgba(0, 0, 0, 0.78)";
          ctx.strokeText("love you", rp.x + breatheX, rp.y + breatheY);

          ctx.fillStyle = rp.color;
          ctx.shadowColor = rp.color;
          ctx.shadowBlur = rp.arrived ? 6 : 10;
          ctx.fillText("love you", rp.x + breatheX, rp.y + breatheY);
          ctx.restore();
        }
      }

      requestAnimationFrame(render);
    }

    window.addEventListener("resize", () => {
      resizeCanvas();
      if (phase === "rose") {
        buildRoseTargets();
        while (roseSpawnQueue.length > 0) {
          const item = roseSpawnQueue.shift();
          item.x = item.tx;
          item.y = item.ty;
          item.arrived = true;
          roseParticles.push(item);
        }
      }
    });

    buildHeartParticles();
    resizeCanvas();
    requestAnimationFrame(render);
  </script>
</body>
</html>
