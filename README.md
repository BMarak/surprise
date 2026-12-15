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

    html, body {
      width: 100%;
      height: 100%;
      background-color: #050008;
      color: #ffffff;
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
      overflow: hidden;
      user-select: none;
    }

    body {
      height: 100vh;
      height: 100dvh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      padding: 20px 16px 28px;
    }

    #sceneCanvas {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      display: block;
      z-index: 3;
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

    /* Radiant Couple Cutout Stage Inside the Heart */
    .couple-stage {
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -46%) scale(0.88);
      width: clamp(235px, 56vw, 370px);
      height: clamp(285px, 66vw, 440px);
      z-index: 2;
      pointer-events: none;
      opacity: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      transition:
        opacity 3.4s ease-in-out,
        transform 3.8s cubic-bezier(0.16, 1, 0.3, 1);
    }

    .couple-stage.visible {
      opacity: 0.96;
      transform: translate(-50%, -49%) scale(1);
    }

    /* Warm Golden & Rose-Pink Light Aura Representing You Both */
    .us-light-aura {
      position: absolute;
      inset: -18%;
      border-radius: 50%;
      background: radial-gradient(
        circle,
        rgba(255, 243, 176, 0.52) 0%,
        rgba(255, 143, 163, 0.44) 34%,
        rgba(255, 42, 85, 0.24) 60%,
        rgba(5, 0, 8, 0) 76%
      );
      filter: blur(20px);
      animation: usLightPulse 4.2s ease-in-out infinite;
    }

    /* Rotating Sunburst Light Rays Behind the Couple */
    .us-light-rays {
      position: absolute;
      inset: -24%;
      border-radius: 50%;
      background: conic-gradient(
        from 0deg,
        rgba(255, 243, 176, 0.0) 0deg,
        rgba(255, 243, 176, 0.16) 20deg,
        rgba(255, 117, 143, 0.0) 45deg,
        rgba(255, 179, 193, 0.18) 75deg,
        rgba(255, 243, 176, 0.0) 110deg,
        rgba(255, 243, 176, 0.15) 145deg,
        rgba(255, 117, 143, 0.0) 180deg,
        rgba(255, 179, 193, 0.18) 220deg,
        rgba(255, 243, 176, 0.0) 260deg,
        rgba(255, 243, 176, 0.16) 305deg,
        rgba(255, 243, 176, 0.0) 360deg
      );
      -webkit-mask-image: radial-gradient(circle, rgba(0, 0, 0, 1) 25%, rgba(0, 0, 0, 0) 72%);
      mask-image: radial-gradient(circle, rgba(0, 0, 0, 1) 25%, rgba(0, 0, 0, 0) 72%);
      filter: blur(8px);
      animation: slowRaySpin 28s linear infinite;
    }

    /* Soft bottom fade so the cutout blends seamlessly into the stars */
    .couple-frame {
      position: relative;
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      -webkit-mask-image: linear-gradient(
        to bottom,
        rgba(0, 0, 0, 1) 0%,
        rgba(0, 0, 0, 1) 76%,
        rgba(0, 0, 0, 0) 98%
      );
      mask-image: linear-gradient(
        to bottom,
        rgba(0, 0, 0, 1) 0%,
        rgba(0, 0, 0, 1) 76%,
        rgba(0, 0, 0, 0) 98%
      );
      animation: gentleFloat 5s ease-in-out infinite;
    }

    .couple-img {
      width: 100%;
      height: 100%;
      object-fit: contain;
      filter:
        brightness(1.08)
        contrast(1.04)
        saturate(1.06)
        drop-shadow(0 0 14px rgba(255, 243, 176, 0.68))
        drop-shadow(0 0 28px rgba(255, 117, 143, 0.55));
    }

    @keyframes usLightPulse {
      0%, 100% { transform: scale(0.95); opacity: 0.85; }
      50% { transform: scale(1.08); opacity: 1; }
    }

    @keyframes slowRaySpin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    @keyframes gentleFloat {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-7px); }
    }

    /* Subtle Music Toggle Button */
    .music-toggle {
      position: fixed;
      top: 16px;
      right: 16px;
      z-index: 20;
      background: rgba(35, 6, 18, 0.72);
      color: #ffd6e0;
      border: 1px solid rgba(255, 143, 163, 0.48);
      border-radius: 999px;
      padding: 8px 14px;
      font-size: 0.82rem;
      letter-spacing: 0.04em;
      cursor: pointer;
      backdrop-filter: blur(6px);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.6s ease, background-color 0.25s ease;
    }

    .music-toggle.active {
      opacity: 1;
      pointer-events: auto;
    }

    .music-toggle:hover {
      background: rgba(255, 77, 109, 0.28);
    }
  </style>
</head>
<body>
  <div class="top-prompt" id="topPrompt">date ??</div>

  <!-- Background-Free Couple Cutout Surrounded by Radiant Light -->
  <div class="couple-stage" id="coupleStage" aria-hidden="true">
    <div class="us-light-aura"></div>
    <div class="us-light-rays"></div>
    <div class="couple-frame">
      <img class="couple-img" id="coupleImg" alt="" />
    </div>
  </div>

  <canvas id="sceneCanvas"></canvas>

  <button class="music-toggle" id="musicToggle">♪ till i met you — playing</button>

  <div class="controls" id="controls">
    <button class="btn btn-yes" id="yesBtn">yes</button>
    <button class="btn btn-no" id="noBtn">no</button>
  </div>

  <!-- Optional: Upload 'till-i-met-you.mp3' in your repository to play the full vocal audio -->
  <audio id="mp3Audio" src="till-i-met-you.mp3" loop preload="auto"></audio>

  <script>
    const canvas = document.getElementById("sceneCanvas");
    const ctx = canvas.getContext("2d");
    const topPrompt = document.getElementById("topPrompt");
    const controls = document.getElementById("controls");
    const yesBtn = document.getElementById("yesBtn");
    const noBtn = document.getElementById("noBtn");
    const coupleStage = document.getElementById("coupleStage");
    const coupleImg = document.getElementById("coupleImg");
    const musicToggle = document.getElementById("musicToggle");
    const mp3Audio = document.getElementById("mp3Audio");

    // =========================================================
    // AUTOMATIC COUPLE CUTOUT LOADER & BACKGROUND REMOVER
    // =========================================================
    const IMAGE_CANDIDATES = [
      "couple.png",
      "couple.PNG",
      "couple.jpg",
      "couple.JPG",
      "us.png",
      "us.jpg",
      "cutout.png",
      "photo.png",
      "photo.jpg",
      "balkamchi.png",
      "image_3dc563.jpg"
    ];

    let processedOnce = false;

    function removeOuterWhiteBg(imgEl) {
      if (processedOnce) return;
      processedOnce = true;

      try {
        const maxDim = 960;
        const scale = Math.min(1, maxDim / Math.max(imgEl.naturalWidth, imgEl.naturalHeight));
        const w = Math.max(1, Math.round(imgEl.naturalWidth * scale));
        const h = Math.max(1, Math.round(imgEl.naturalHeight * scale));

        const offCanvas = document.createElement("canvas");
        offCanvas.width = w;
        offCanvas.height = h;
        const octx = offCanvas.getContext("2d");
        octx.drawImage(imgEl, 0, 0, w, h);

        const imgData = octx.getImageData(0, 0, w, h);
        const data = imgData.data;

        const cornerOffsets = [0, (w - 1) * 4, (h - 1) * w * 4, ((h - 1) * w + (w - 1)) * 4];
        if (cornerOffsets.some((idx) => data[idx + 3] < 200)) return;

        const visited = new Uint8Array(w * h);
        const queue = new Int32Array(w * h);
        let head = 0;
        let tail = 0;

        function isOuterWhite(pIdx) {
          const i = pIdx * 4;
          const r = data[i];
          const g = data[i + 1];
          const b = data[i + 2];
          return r > 224 && g > 224 && b > 224 && (Math.max(r, g, b) - Math.min(r, g, b)) < 30;
        }

        function push(x, y) {
          if (x < 0 || x >= w || y < 0 || y >= h) return;
          const pIdx = y * w + x;
          if (visited[pIdx]) return;
          visited[pIdx] = 1;
          if (isOuterWhite(pIdx)) queue[tail++] = pIdx;
        }

        for (let x = 0; x < w; x++) {
          push(x, 0);
          push(x, h - 1);
        }
        for (let y = 0; y < h; y++) {
          push(0, y);
          push(w - 1, y);
        }

        while (head < tail) {
          const pIdx = queue[head++];
          data[pIdx * 4 + 3] = 0;
          const x = pIdx % w;
          const y = (pIdx - x) / w;
          push(x + 1, y);
          push(x - 1, y);
          push(x, y + 1);
          push(x, y - 1);
        }

        for (let y = 1; y < h - 1; y++) {
          for (let x = 1; x < w - 1; x++) {
            const pIdx = y * w + x;
            const i = pIdx * 4;
            if (data[i + 3] === 0) continue;
            const edge =
              data[(pIdx - 1) * 4 + 3] === 0 ||
              data[(pIdx + 1) * 4 + 3] === 0 ||
              data[(pIdx - w) * 4 + 3] === 0 ||
              data[(pIdx + w) * 4 + 3] === 0;
            if (edge && (data[i] + data[i + 1] + data[i + 2]) / 3 > 190) {
              data[i + 3] = Math.round(data[i + 3] * 0.3);
            }
          }
        }

        octx.putImageData(imgData, 0, 0);
        imgEl.src = offCanvas.toDataURL("image/png");
      } catch (e) {
        // Keep loaded image untouched if canvas pixel access is restricted
      }
    }

    function loadCandidateList(list) {
      let idx = 0;
      function next() {
        if (idx >= list.length) return;
        const candidate = list[idx++];
        coupleImg.onerror = next;
        coupleImg.onload = () => removeOuterWhiteBg(coupleImg);
        coupleImg.src = candidate;
      }
      next();
    }

    loadCandidateList(IMAGE_CANDIDATES);

    fetch("https://api.github.com/repos/BMarak/surprise/contents/")
      .then((res) => (res.ok ? res.json() : []))
      .then((files) => {
        if (!Array.isArray(files)) return;
        const repoImgs = files
          .filter((f) => /\.(png|jpe?g|webp)$/i.test(f.name))
          .map((f) => f.name);
        if (repoImgs.length > 0 && (!coupleImg.complete || coupleImg.naturalWidth === 0)) {
          loadCandidateList(repoImgs);
        }
      })
      .catch(() => {});

    // =========================================================
    // ANGELINE QUINTO - "TILL I MET YOU" (High-Key Climax)
    // =========================================================
    let audioCtx = null;
    let masterGain = null;
    let isMuted = false;
    let usingMp3 = false;

    const NOTE = {
      Bb2: 116.54, C3: 130.81, D3: 146.83, F3: 174.61, G3: 196.00, A3: 220.00, Bb3: 233.08,
      C4: 261.63, D4: 293.66, E4: 329.63, F4: 349.23, G4: 392.00, A4: 440.00, Bb4: 466.16,
      C5: 523.25, D5: 587.33, E5: 659.25, F5: 698.46, G5: 783.99, A5: 880.00, Bb5: 932.33
    };

    const TILL_I_MET_YOU_HIGH_SCORE = [
      {
        chord: [NOTE.F3, NOTE.C4, NOTE.F4, NOTE.A4],
        mel: [[0, NOTE.C5, 1], [1, NOTE.D5, 1]],
        dur: 2
      },
      {
        chord: [NOTE.F3, NOTE.C4, NOTE.F4, NOTE.A4],
        mel: [[0, NOTE.F5, 4], [4, NOTE.E5, 1], [5, NOTE.F5, 1], [6, NOTE.G5, 1], [7, NOTE.A5, 1]],
        dur: 8
      },
      {
        chord: [NOTE.A3, NOTE.E4, NOTE.A4, NOTE.C5],
        mel: [[0, NOTE.E5, 4], [4, NOTE.D5, 1], [5, NOTE.C5, 1], [6, NOTE.D5, 1], [7, NOTE.E5, 1]],
        dur: 8
      },
      {
        chord: [NOTE.Bb2, NOTE.F3, NOTE.Bb3, NOTE.D4],
        mel: [[0, NOTE.D5, 4], [4, NOTE.C5, 1], [5, NOTE.D5, 1], [6, NOTE.E5, 1], [7, NOTE.F5, 1]],
        dur: 8
      },
      {
        chord: [NOTE.C3, NOTE.G3, NOTE.C4, NOTE.E4],
        mel: [[0, NOTE.C5, 3], [3, NOTE.Bb4, 1], [4, NOTE.A4, 1], [5, NOTE.G4, 1], [6, NOTE.A4, 1], [7, NOTE.Bb4, 1]],
        dur: 8
      },
      {
        chord: [NOTE.F3, NOTE.C4, NOTE.F4, NOTE.A4],
        mel: [[0, NOTE.C5, 4], [4, NOTE.A4, 1], [5, NOTE.C5, 1], [6, NOTE.F5, 2]],
        dur: 8
      },
      {
        chord: [NOTE.D3, NOTE.A3, NOTE.D4, NOTE.F4],
        mel: [[0, NOTE.E5, 3], [3, NOTE.D5, 1], [4, NOTE.C5, 4]],
        dur: 8
      },
      {
        chord: [NOTE.G3, NOTE.D4, NOTE.G4, NOTE.Bb4],
        mel: [[0, NOTE.Bb4, 1], [1, NOTE.C5, 1], [2, NOTE.D5, 2], [4, NOTE.D5, 1], [5, NOTE.C5, 1], [6, NOTE.Bb4, 1], [7, NOTE.A4, 1]],
        dur: 8
      },
      {
        chord: [NOTE.C3, NOTE.G3, NOTE.C4, NOTE.E4],
        mel: [[0, NOTE.G4, 6], [6, NOTE.C5, 1], [7, NOTE.D5, 1]],
        dur: 8
      },
      {
        chord: [NOTE.F3, NOTE.C4, NOTE.F4, NOTE.A4],
        mel: [[0, NOTE.C5, 4], [4, NOTE.A4, 1], [5, NOTE.C5, 1], [6, NOTE.A5, 2]],
        dur: 8
      },
      {
        chord: [NOTE.D3, NOTE.A3, NOTE.D4, NOTE.F4],
        mel: [[0, NOTE.G5, 3], [3, NOTE.F5, 1], [4, NOTE.D5, 4]],
        dur: 8
      },
      {
        chord: [NOTE.G3, NOTE.D4, NOTE.Bb4, NOTE.D5],
        mel: [[0, NOTE.Bb4, 1], [1, NOTE.C5, 1], [2, NOTE.D5, 2], [4, NOTE.F5, 2], [6, NOTE.E5, 2]],
        dur: 8
      },
      {
        chord: [NOTE.F3, NOTE.C4, NOTE.F4, NOTE.A4],
        mel: [[0, NOTE.F5, 8]],
        dur: 8
      },
      {
        chord: [NOTE.Bb2, NOTE.F3, NOTE.D4, NOTE.F4],
        mel: [[0, NOTE.D5, 4], [4, NOTE.C5, 4]],
        dur: 8
      }
    ];

    function playHighBalladNote(freq, startTimeSec, durationSec, volume, isMelody, addVibrato) {
      if (!audioCtx || !masterGain) return;

      const oscMain = audioCtx.createOscillator();
      const oscShimmer = audioCtx.createOscillator();
      const filter = audioCtx.createBiquadFilter();
      const noteGain = audioCtx.createGain();
      const shimmerGain = audioCtx.createGain();

      oscMain.type = isMelody ? "triangle" : "sine";
      oscShimmer.type = "sine";
      oscMain.frequency.setValueAtTime(freq, startTimeSec);
      oscShimmer.frequency.setValueAtTime(freq * (isMelody ? 2 : 1.002), startTimeSec);

      filter.type = "lowpass";
      filter.frequency.setValueAtTime(isMelody ? 3400 : 1200, startTimeSec);

      shimmerGain.gain.setValueAtTime(isMelody ? 0.24 : 0.32, startTimeSec);

      if (isMelody && addVibrato) {
        const vibOsc = audioCtx.createOscillator();
        const vibGain = audioCtx.createGain();
        vibOsc.frequency.setValueAtTime(5.2, startTimeSec);
        vibGain.gain.setValueAtTime(0, startTimeSec);
        vibGain.gain.linearRampToValueAtTime(freq * 0.006, startTimeSec + 0.35);
        vibOsc.connect(vibGain);
        vibGain.connect(oscMain.frequency);
        vibGain.connect(oscShimmer.frequency);
        vibOsc.start(startTimeSec);
        vibOsc.stop(startTimeSec + durationSec + 0.5);
      }

      noteGain.gain.setValueAtTime(0.0001, startTimeSec);
      noteGain.gain.linearRampToValueAtTime(volume, startTimeSec + 0.05);
      noteGain.gain.exponentialRampToValueAtTime(0.0001, startTimeSec + durationSec + 0.48);

      oscMain.connect(filter);
      oscShimmer.connect(shimmerGain);
      shimmerGain.connect(filter);
      filter.connect(noteGain);
      noteGain.connect(masterGain);

      oscMain.start(startTimeSec);
      oscShimmer.start(startTimeSec);
      oscMain.stop(startTimeSec + durationSec + 0.55);
      oscShimmer.stop(startTimeSec + durationSec + 0.55);
    }

    function scheduleTillIMetYouLoop() {
      if (!audioCtx || isMuted) return;
      const eighth = 0.405;
      let cursor = audioCtx.currentTime + 0.06;

      for (const bar of TILL_I_MET_YOU_HIGH_SCORE) {
        if (bar.dur === 8) {
          const pattern = [0, 1, 2, 3, 2, 1, 2, 3];
          pattern.forEach((chordIdx, step) => {
            const freq = bar.chord[chordIdx % bar.chord.length];
            playHighBalladNote(freq, cursor + step * eighth, eighth * 2.15, 0.052, false, false);
          });
        }
        for (const [offset, freq, len] of bar.mel) {
          playHighBalladNote(
            freq,
            cursor + offset * eighth,
            len * eighth * 1.2,
            0.145,
            true,
            len >= 3
          );
        }
        cursor += bar.dur * eighth;
      }

      const totalMs = (cursor - audioCtx.currentTime) * 1000;
      setTimeout(scheduleTillIMetYouLoop, Math.max(500, totalMs - 140));
    }

    function startRomanticMusic() {
      musicToggle.classList.add("active");

      mp3Audio.volume = 0.85;
      const playAttempt = mp3Audio.play();
      if (playAttempt !== undefined) {
        playAttempt
          .then(() => {
            usingMp3 = true;
          })
          .catch(() => {
            usingMp3 = false;
            initWebAudioSong();
          });
      } else {
        initWebAudioSong();
      }
    }

    function initWebAudioSong() {
      if (audioCtx) return;
      const AudioContextClass = window.AudioContext || window.webkitAudioContext;
      if (!AudioContextClass) return;
      audioCtx = new AudioContextClass();
      masterGain = audioCtx.createGain();
      masterGain.gain.setValueAtTime(0.86, audioCtx.currentTime);
      masterGain.connect(audioCtx.destination);
      scheduleTillIMetYouLoop();
    }

    musicToggle.addEventListener("click", () => {
      isMuted = !isMuted;
      if (usingMp3) {
        mp3Audio.muted = isMuted;
      } else if (audioCtx && masterGain) {
        masterGain.gain.setTargetAtTime(isMuted ? 0 : 0.86, audioCtx.currentTime, 0.08);
      }
      musicToggle.textContent = isMuted ? "♪ till i met you — muted" : "♪ till i met you — playing";
    });

    // =========================================================
    // VISUAL SCENE: HEART -> DISPERSE -> TWIN LIGHTS & COUPLE
    // =========================================================
    const HEART_WORDS = ["love", "balkamchi"];
    const HEART_COLORS = [
      "#ff1e38",
      "#ff4d6d",
      "#e60026",
      "#ff758f",
      "#ff2a55",
      "#ff8fa3"
    ];

    const ROMANTIC_COLORS = [
      "#ff4d6d",
      "#ff758f",
      "#ff8fa3",
      "#ffb3c1",
      "#ffd6e0",
      "#f72585",
      "#ffd166"
    ];

    let phase = "heart";
    let noClickCount = 0;

    let heartParticles = [];
    let romanticWords = [];
    let romanticSpawnQueue = [];
    let stars = [];
    let shootingStars = [];
    let rosePetals = [];

    let startTime = performance.now();
    let lastFrameTime = startTime;
    let disperseStartTime = 0;
    let romanticStartTime = 0;
    let lastShootingStarTime = 0;

    function getViewportSize() {
      return {
        width: window.innerWidth || document.documentElement.clientWidth || 800,
        height: window.innerHeight || document.documentElement.clientHeight || 600
      };
    }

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
      const { width, height } = getViewportSize();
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

    function buildRomanticFinale() {
      const { width, height } = getViewportSize();
      const cx = width / 2;
      const cy = height / 2;

      stars = [];
      for (let i = 0; i < 150; i++) {
        stars.push({
          x: Math.random() * width,
          y: Math.random() * height,
          radius: 0.6 + Math.random() * 1.8,
          twinkleSpeed: 1.5 + Math.random() * 3.5,
          phase: Math.random() * Math.PI * 2
        });
      }

      const petalColors = [
        "rgba(255, 77, 109, 0.42)",
        "rgba(255, 143, 163, 0.38)",
        "rgba(247, 37, 133, 0.34)",
        "rgba(255, 179, 193, 0.45)",
        "rgba(255, 30, 66, 0.36)"
      ];
      rosePetals = [];
      for (let i = 0; i < 38; i++) {
        rosePetals.push({
          x: Math.random() * width,
          y: Math.random() * height,
          vy: 22 + Math.random() * 28,
          swayAmp: 18 + Math.random() * 28,
          swaySpeed: 1.1 + Math.random() * 1.4,
          phase: Math.random() * Math.PI * 2,
          rot: Math.random() * Math.PI * 2,
          rotSpeed: (Math.random() - 0.5) * 1.6,
          size: 7 + Math.random() * 8,
          color: petalColors[i % petalColors.length]
        });
      }

      // Outer framing "love you" heart so the couple & lights shine clearly inside
      const targets = [];
      const minDim = Math.min(width, height);
      const frameScale = Math.min((width * 0.94) / 32, (height * 0.86) / 30);
      const heartCenterY = cy + frameScale * 1.9;

      const heartLayers = [0.85, 0.925, 1.0];
      heartLayers.forEach((layerScale, lIdx) => {
        const count = Math.floor(48 + layerScale * 30);
        const offset = (lIdx % 2) * (Math.PI / count);
        for (let i = 0; i < count; i++) {
          const t = (i / count) * Math.PI * 2 + offset;
          const pt = heartPoint(t);
          targets.push({
            tx: cx + pt.x * frameScale * layerScale,
            ty: heartCenterY + pt.y * frameScale * layerScale,
            color: ROMANTIC_COLORS[(i + lIdx * 2) % ROMANTIC_COLORS.length],
            fontSize: Math.max(9, Math.min(13, Math.round(minDim / 52))),
            isHalo: false
          });
        }
      });

      const haloCount = 42;
      const haloRx = Math.min(width * 0.46, 370);
      const haloRy = Math.min(height * 0.43, 340);
      for (let i = 0; i < haloCount; i++) {
        const ang = (i / haloCount) * Math.PI * 2;
        targets.push({
          tx: cx + Math.cos(ang) * haloRx,
          ty: cy + Math.sin(ang) * haloRy,
          color: ROMANTIC_COLORS[(i + 1) % ROMANTIC_COLORS.length],
          fontSize: Math.max(9, Math.min(12, Math.round(minDim / 60))),
          orbitAngle: ang,
          isHalo: true,
          haloRx,
          haloRy
        });
      }

      romanticSpawnQueue = targets.map((t) => {
        const entryAng = Math.random() * Math.PI * 2;
        const spawnDist = Math.hypot(width, height) * 0.65 + 70;
        return {
          x: cx + Math.cos(entryAng) * spawnDist,
          y: cy + Math.sin(entryAng) * spawnDist,
          tx: t.tx,
          ty: t.ty,
          color: t.color,
          fontSize: t.fontSize,
          arrived: false,
          speed: 520 + Math.random() * 240,
          isHalo: t.isHalo,
          orbitAngle: t.orbitAngle || 0,
          haloRx: t.haloRx || 0,
          haloRy: t.haloRy || 0
        };
      });

      romanticWords = [];
      shootingStars = [];
    }

    function spawnShootingStar(width, height) {
      shootingStars.push({
        x: Math.random() * width * 0.85,
        y: Math.random() * height * 0.4,
        vx: 480 + Math.random() * 320,
        vy: 220 + Math.random() * 180,
        life: 0,
        maxLife: 0.75 + Math.random() * 0.35
      });
    }

    function resizeCanvas() {
      const { width, height } = getViewportSize();
      const dpr = window.devicePixelRatio || 1;
      canvas.width = width * dpr;
      canvas.height = height * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    noBtn.addEventListener("click", () => {
      noClickCount++;
      const newFontRem = 1.15 + noClickCount * 0.52;
      const padV = 12 + noClickCount * 7;
      const padH = 32 + noClickCount * 16;

      yesBtn.style.fontSize = `${newFontRem.toFixed(2)}rem`;
      yesBtn.style.padding = `${padV}px ${padH}px`;
    });

    yesBtn.addEventListener("click", () => {
      if (phase !== "heart") return;

      startRomanticMusic();

      topPrompt.classList.add("hidden-ui");
      controls.classList.add("hidden-ui");

      const elapsed = (performance.now() - startTime) / 1000;
      const { baseScale, centerX, centerY } = getHeartMetrics();
      const pulse = 1 + 0.025 * Math.sin(elapsed * 2.7);
      const scale = baseScale * pulse;

      for (const p of heartParticles) {
        p.x = centerX + p.bx * scale;
        p.y = centerY + p.by * scale;
        p.gone = false;
      }

      phase = "dispersing";
      disperseStartTime = performance.now();
    });

    // Draw two converging lights representing "us" uniting inside the heart
    function drawUsLights(cx, cy, romElapsed, fadeIn) {
      const mergeProgress = Math.min(1, romElapsed / 3.2);
      const ease = 1 - Math.pow(1 - mergeProgress, 3);
      const spread = (1 - ease) * 140;
      const orbit = Math.sin(romElapsed * 1.6) * 12;

      const leftX = cx - spread - 18 + orbit;
      const leftY = cy - 12 + Math.cos(romElapsed * 1.4) * 8;
      const rightX = cx + spread + 18 - orbit;
      const rightY = cy + 12 - Math.cos(romElapsed * 1.4) * 8;

      ctx.save();
      ctx.globalCompositeOperation = "screen";

      // Light 1 (Warm Champagne-Gold Light)
      const g1 = ctx.createRadialGradient(leftX, leftY, 2, leftX, leftY, 95);
      g1.addColorStop(0, `rgba(255, 248, 214, ${0.75 * fadeIn})`);
      g1.addColorStop(0.35, `rgba(255, 209, 102, ${0.38 * fadeIn})`);
      g1.addColorStop(1, "rgba(255, 209, 102, 0)");
      ctx.fillStyle = g1;
      ctx.beginPath();
      ctx.arc(leftX, leftY, 95, 0, Math.PI * 2);
      ctx.fill();

      // Light 2 (Luminous Rose-Pink Light)
      const g2 = ctx.createRadialGradient(rightX, rightY, 2, rightX, rightY, 95);
      g2.addColorStop(0, `rgba(255, 230, 238, ${0.75 * fadeIn})`);
      g2.addColorStop(0.35, `rgba(255, 117, 143, ${0.42 * fadeIn})`);
      g2.addColorStop(1, "rgba(255, 77, 109, 0)");
      ctx.fillStyle = g2;
      ctx.beginPath();
      ctx.arc(rightX, rightY, 95, 0, Math.PI * 2);
      ctx.fill();

      // United Heart-Center Flare once the two lights meet
      if (mergeProgress > 0.35) {
        const unionAlpha = ((mergeProgress - 0.35) / 0.65) * (0.42 + 0.14 * Math.sin(romElapsed * 3));
        const gUnion = ctx.createRadialGradient(cx, cy, 4, cx, cy, 130);
        gUnion.addColorStop(0, `rgba(255, 250, 230, ${unionAlpha})`);
        gUnion.addColorStop(0.45, `rgba(255, 179, 193, ${unionAlpha * 0.55})`);
        gUnion.addColorStop(1, "rgba(255, 77, 109, 0)");
        ctx.fillStyle = gUnion;
        ctx.beginPath();
        ctx.arc(cx, cy, 130, 0, Math.PI * 2);
        ctx.fill();
      }

      ctx.restore();
    }

    function render(now) {
      const dt = Math.min(0.05, (now - lastFrameTime) / 1000);
      lastFrameTime = now;
      const elapsed = (now - startTime) / 1000;

      const { width, height, baseScale, centerX, centerY } = getHeartMetrics();
      ctx.clearRect(0, 0, width, height);

      ctx.textAlign = "center";
      ctx.textBaseline = "middle";

      // PHASE 1A: Beating Heart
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

      // PHASE 1B: Words Disperse Outward Off-Screen
      else if (phase === "dispersing") {
        const disperseElapsed = (now - disperseStartTime) / 1000;
        let remainingCount = 0;

        for (const p of heartParticles) {
          if (p.gone) continue;

          if (disperseElapsed >= p.outDelay) {
            p.vx *= 1 + 1.35 * dt;
            p.vy *= 1 + 1.35 * dt;
            p.x += p.vx * dt;
            p.y += p.vy * dt;
          }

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

        if (remainingCount === 0) {
          buildRomanticFinale();
          phase = "romantic";
          romanticStartTime = now;
          lastShootingStarTime = now;
          setTimeout(() => {
            coupleStage.classList.add("visible");
          }, 900);
        }
      }

      // PHASE 2: Converging Lights Representing Us, Couple Cutout & "love you" Heart
      else if (phase === "romantic") {
        const romElapsed = (now - romanticStartTime) / 1000;
        const fadeIn = Math.min(1, romElapsed / 2.2);

        const bgGrad = ctx.createRadialGradient(
          width / 2, height / 2, 10,
          width / 2, height / 2, Math.max(width, height) * 0.72
        );
        bgGrad.addColorStop(0, `rgba(190, 30, 82, ${0.42 * fadeIn})`);
        bgGrad.addColorStop(0.45, `rgba(114, 9, 85, ${0.28 * fadeIn})`);
        bgGrad.addColorStop(0.8, `rgba(38, 3, 24, ${0.18 * fadeIn})`);
        bgGrad.addColorStop(1, "rgba(5, 0, 8, 0)");
        ctx.fillStyle = bgGrad;
        ctx.fillRect(0, 0, width, height);

        // Two glowing lights representing you both uniting at the heart's center
        drawUsLights(width / 2, height / 2, romElapsed, fadeIn);

        for (const s of stars) {
          const twinkle = 0.35 + 0.65 * (0.5 + 0.5 * Math.sin(romElapsed * s.twinkleSpeed + s.phase));
          ctx.save();
          ctx.globalAlpha = twinkle * fadeIn;
          ctx.fillStyle = "#fff0f5";
          ctx.shadowColor = "#ffb3c1";
          ctx.shadowBlur = 6;
          ctx.beginPath();
          ctx.arc(s.x, s.y, s.radius, 0, Math.PI * 2);
          ctx.fill();
          ctx.restore();
        }

        if (now - lastShootingStarTime > 2500) {
          spawnShootingStar(width, height);
          lastShootingStarTime = now;
        }
        for (let i = shootingStars.length - 1; i >= 0; i--) {
          const ss = shootingStars[i];
          ss.life += dt;
          ss.x += ss.vx * dt;
          ss.y += ss.vy * dt;
          if (ss.life >= ss.maxLife) {
            shootingStars.splice(i, 1);
            continue;
          }
          const alpha = Math.sin((ss.life / ss.maxLife) * Math.PI);
          ctx.save();
          const tailX = ss.x - ss.vx * 0.16;
          const tailY = ss.y - ss.vy * 0.16;
          const grad = ctx.createLinearGradient(ss.x, ss.y, tailX, tailY);
          grad.addColorStop(0, `rgba(255, 243, 176, ${alpha})`);
          grad.addColorStop(0.5, `rgba(255, 117, 143, ${alpha * 0.7})`);
          grad.addColorStop(1, "rgba(247, 37, 133, 0)");
          ctx.strokeStyle = grad;
          ctx.lineWidth = 2.2;
          ctx.beginPath();
          ctx.moveTo(ss.x, ss.y);
          ctx.lineTo(tailX, tailY);
          ctx.stroke();
          ctx.restore();
        }

        for (const p of rosePetals) {
          p.y += p.vy * dt;
          p.rot += p.rotSpeed * dt;
          if (p.y > height + 25) {
            p.y = -25;
            p.x = Math.random() * width;
          }
          const drawX = p.x + Math.sin(romElapsed * p.swaySpeed + p.phase) * p.swayAmp;

          ctx.save();
          ctx.translate(drawX, p.y);
          ctx.rotate(p.rot);
          ctx.globalAlpha = fadeIn;
          ctx.fillStyle = p.color;
          ctx.shadowColor = "#ff758f";
          ctx.shadowBlur = 8;
          ctx.beginPath();
          ctx.moveTo(0, -p.size);
          ctx.bezierCurveTo(p.size, -p.size * 0.5, p.size * 0.8, p.size * 0.8, 0, p.size);
          ctx.bezierCurveTo(-p.size * 0.8, p.size * 0.8, -p.size, -p.size * 0.5, 0, -p.size);
          ctx.fill();
          ctx.restore();
        }

        for (let b = 0; b < 3; b++) {
          if (romanticSpawnQueue.length > 0) {
            romanticWords.push(romanticSpawnQueue.shift());
          }
        }

        const waltzPulse = 1 + 0.028 * Math.sin(romElapsed * 2.1);

        for (const rw of romanticWords) {
          if (!rw.arrived) {
            const dx = rw.tx - rw.x;
            const dy = rw.ty - rw.y;
            const dist = Math.hypot(dx, dy);
            if (dist < 10) {
              rw.x = rw.tx;
              rw.y = rw.ty;
              rw.arrived = true;
            } else {
              const step = Math.min(dist, rw.speed * dt + dist * 4.2 * dt);
              rw.x += (dx / dist) * step;
              rw.y += (dy / dist) * step;
            }
          } else if (rw.isHalo) {
            rw.orbitAngle += 0.14 * dt;
            rw.x = width / 2 + Math.cos(rw.orbitAngle) * rw.haloRx;
            rw.y = height / 2 + Math.sin(rw.orbitAngle) * rw.haloRy;
          }

          const drawX = rw.arrived && !rw.isHalo
            ? width / 2 + (rw.x - width / 2) * waltzPulse
            : rw.x;
          const drawY = rw.arrived && !rw.isHalo
            ? height / 2 + (rw.y - height / 2) * waltzPulse
            : rw.y;

          ctx.save();
          ctx.font = `600 ${rw.fontSize}px "Segoe UI", sans-serif`;
          ctx.fillStyle = rw.color;
          ctx.shadowColor = rw.color;
          ctx.shadowBlur = rw.arrived ? 9 : 12;
          ctx.fillText("love you", drawX, drawY);
          ctx.restore();
        }
      }

      requestAnimationFrame(render);
    }

    window.addEventListener("resize", () => {
      resizeCanvas();
      if (phase === "romantic") {
        buildRomanticFinale();
        while (romanticSpawnQueue.length > 0) {
          const item = romanticSpawnQueue.shift();
          item.x = item.tx;
          item.y = item.ty;
          item.arrived = true;
          romanticWords.push(item);
        }
      }
    });

    buildHeartParticles();
    resizeCanvas();
    requestAnimationFrame(render);
  </script>
</body>
</html>
