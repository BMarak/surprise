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
      background-color: #030005;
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

    /* Romantic Finale Overlay Message */
    .romantic-message {
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -46%) scale(0.94);
      z-index: 8;
      text-align: center;
      pointer-events: none;
      opacity: 0;
      transition: opacity 2.6s ease, transform 2.8s cubic-bezier(0.16, 1, 0.3, 1);
      width: 90vw;
      max-width: 620px;
    }

    .romantic-message.visible {
      opacity: 1;
      transform: translate(-50%, -50%) scale(1);
    }

    .lyric-line {
      font-family: Georgia, "Times New Roman", serif;
      font-style: italic;
      font-size: clamp(1rem, 2.8vw, 1.35rem);
      color: #ffd6e0;
      letter-spacing: 0.05em;
      margin-bottom: 10px;
      text-shadow: 0 0 14px rgba(255, 117, 143, 0.8);
    }

    .love-title {
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(1.85rem, 5.5vw, 3.2rem);
      font-weight: 700;
      letter-spacing: 0.04em;
      background: linear-gradient(135deg, #fff0f3 0%, #ff8fa3 45%, #ffccd5 75%, #ffe5ec 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      filter: drop-shadow(0 0 18px rgba(255, 42, 85, 0.85));
    }

    .sub-note {
      margin-top: 10px;
      font-size: clamp(0.9rem, 2.4vw, 1.1rem);
      letter-spacing: 0.14em;
      text-transform: lowercase;
      color: #ff8fa3;
      text-shadow: 0 0 10px rgba(255, 77, 109, 0.7);
    }

    /* Subtle Music Toggle Button */
    .music-toggle {
      position: fixed;
      top: 16px;
      right: 16px;
      z-index: 20;
      background: rgba(25, 4, 12, 0.68);
      color: #ffccd5;
      border: 1px solid rgba(255, 143, 163, 0.45);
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
      background: rgba(255, 77, 109, 0.25);
    }
  </style>
</head>
<body>
  <div class="top-prompt" id="topPrompt">date ??</div>

  <canvas id="sceneCanvas"></canvas>

  <div class="romantic-message" id="romanticMessage">
    <div class="lyric-line" id="lyricLine">“i found a love for me...”</div>
    <div class="love-title">i love you, balkamchi</div>
    <div class="sub-note">forever &amp; always</div>
  </div>

  <button class="music-toggle" id="musicToggle">♪ perfect — playing</button>

  <div class="controls" id="controls">
    <button class="btn btn-yes" id="yesBtn">yes</button>
    <button class="btn btn-no" id="noBtn">no</button>
  </div>

  <!-- Optional: If you upload 'perfect.mp3' to your repo, it plays automatically; otherwise the built-in melody plays -->
  <audio id="mp3Audio" src="perfect.mp3" loop preload="auto"></audio>

  <script>
    const canvas = document.getElementById("sceneCanvas");
    const ctx = canvas.getContext("2d");
    const topPrompt = document.getElementById("topPrompt");
    const controls = document.getElementById("controls");
    const yesBtn = document.getElementById("yesBtn");
    const noBtn = document.getElementById("noBtn");
    const romanticMessage = document.getElementById("romanticMessage");
    const lyricLine = document.getElementById("lyricLine");
    const musicToggle = document.getElementById("musicToggle");
    const mp3Audio = document.getElementById("mp3Audio");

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
      "#ffccd5"
    ];

    const LYRICS = [
      "“i found a love for me...”",
      "“darling, just dive right in...”",
      "“dancing in the dark, with you between my arms...”",
      "“darling, you look perfect tonight...”"
    ];

    // States: "heart" -> "dispersing" -> "romantic"
    let phase = "heart";
    let noClickCount = 0;

    let heartParticles = [];
    let romanticWords = [];
    let romanticSpawnQueue = [];
    let stars = [];
    let shootingStars = [];
    let floatingEmbers = [];

    let startTime = performance.now();
    let lastFrameTime = startTime;
    let disperseStartTime = 0;
    let romanticStartTime = 0;
    let lastShootingStarTime = 0;

    // =========================================================
    // ED SHEERAN - "PERFECT" (Web Audio Piano & Warm Pad Engine)
    // =========================================================
    let audioCtx = null;
    let masterGain = null;
    let isMuted = false;
    let usingMp3 = false;
    let songTimer = null;

    const NOTE = {
      C3: 130.81, D3: 146.83, E3: 164.81, G3: 196.00, A3: 220.00, B3: 246.94,
      C4: 261.63, D4: 293.66, E4: 329.63, Fs4: 369.99, G4: 392.00, A4: 440.00, B4: 493.88,
      C5: 523.25, D5: 587.33, E5: 659.25, Fs5: 739.99, G5: 783.99
    };

    // 6/8 waltz bars of "Perfect" in G Major (6 eighth-note beats per bar)
    const PERFECT_SCORE = [
      // Pickup: "I found a"
      { chord: [NOTE.G3, NOTE.D4, NOTE.G4], mel: [[0, NOTE.D4, 1], [1, NOTE.G4, 1]], dur: 2 },
      // Bar 1: "love... for me" (G)
      { chord: [NOTE.G3, NOTE.D4, NOTE.G4, NOTE.B4], mel: [[0, NOTE.B4, 4], [4, NOTE.A4, 1], [5, NOTE.G4, 1]], dur: 6 },
      // Bar 2: "(me)..." (Em)
      { chord: [NOTE.E3, NOTE.B3, NOTE.E4, NOTE.G4], mel: [[0, NOTE.G4, 3], [3, NOTE.E4, 2], [5, NOTE.D4, 1]], dur: 6 },
      // Bar 3: "..." (C)
      { chord: [NOTE.C3, NOTE.G3, NOTE.C4, NOTE.E4], mel: [[0, NOTE.E4, 3], [3, NOTE.D4, 2], [5, NOTE.C4, 1]], dur: 6 },
      // Bar 4: "Darling, just" (D)
      { chord: [NOTE.D3, NOTE.A3, NOTE.D4, NOTE.Fs4], mel: [[0, NOTE.D4, 4], [4, NOTE.D4, 1], [5, NOTE.G4, 1]], dur: 6 },

      // Bar 5: "dive right in, and" (G)
      { chord: [NOTE.G3, NOTE.D4, NOTE.G4, NOTE.B4], mel: [[0, NOTE.B4, 2], [2, NOTE.B4, 1], [3, NOTE.B4, 2], [5, NOTE.A4, 1]], dur: 6 },
      // Bar 6: "follow my lead" (Em)
      { chord: [NOTE.E3, NOTE.B3, NOTE.E4, NOTE.G4], mel: [[0, NOTE.G4, 2], [2, NOTE.E4, 1], [3, NOTE.G4, 2], [5, NOTE.A4, 1]], dur: 6 },
      // Bar 7: "(lead)..." (C)
      { chord: [NOTE.C3, NOTE.G3, NOTE.C4, NOTE.E4], mel: [[0, NOTE.G4, 3], [3, NOTE.E4, 2], [5, NOTE.D4, 1]], dur: 6 },
      // Bar 8: "Baby, I'm" (D)
      { chord: [NOTE.D3, NOTE.A3, NOTE.D4, NOTE.Fs4], mel: [[0, NOTE.D4, 4], [4, NOTE.B4, 1], [5, NOTE.D5, 1]], dur: 6 },

      // CHORUS: "dancing in the dark, with" (Em)
      { chord: [NOTE.E3, NOTE.B3, NOTE.E4, NOTE.G4], mel: [[0, NOTE.E5, 2], [2, NOTE.D5, 1], [3, NOTE.B4, 2], [5, NOTE.G4, 1]], dur: 6 },
      // "you between my arms" (C)
      { chord: [NOTE.C3, NOTE.G3, NOTE.C4, NOTE.E4], mel: [[0, NOTE.E5, 2], [2, NOTE.D5, 1], [3, NOTE.C5, 2], [5, NOTE.G4, 1]], dur: 6 },
      // "(arms)..." (G)
      { chord: [NOTE.G3, NOTE.D4, NOTE.G4, NOTE.B4], mel: [[0, NOTE.D5, 2], [2, NOTE.B4, 1], [3, NOTE.G4, 2], [5, NOTE.A4, 1]], dur: 6 },
      // "Barefoot on the" (D)
      { chord: [NOTE.D3, NOTE.A3, NOTE.D4, NOTE.Fs4], mel: [[0, NOTE.A4, 4], [4, NOTE.B4, 1], [5, NOTE.D5, 1]], dur: 6 },

      // "grass, listening to our" (Em)
      { chord: [NOTE.E3, NOTE.B3, NOTE.E4, NOTE.G4], mel: [[0, NOTE.E5, 2], [2, NOTE.D5, 1], [3, NOTE.B4, 2], [5, NOTE.G4, 1]], dur: 6 },
      // "favorite song" (C)
      { chord: [NOTE.C3, NOTE.G3, NOTE.C4, NOTE.E4], mel: [[0, NOTE.E5, 2], [2, NOTE.D5, 1], [3, NOTE.C5, 2], [5, NOTE.B4, 1]], dur: 6 },
      // "(song)..." (G)
      { chord: [NOTE.G3, NOTE.D4, NOTE.G4, NOTE.B4], mel: [[0, NOTE.D5, 2], [2, NOTE.B4, 1], [3, NOTE.B4, 2], [5, NOTE.A4, 1]], dur: 6 },
      // "But you" (D)
      { chord: [NOTE.D3, NOTE.A3, NOTE.D4, NOTE.Fs4], mel: [[0, NOTE.A4, 4], [4, NOTE.B4, 1], [5, NOTE.C5, 1]], dur: 6 },

      // "heard it, darling" (G)
      { chord: [NOTE.G3, NOTE.D4, NOTE.G4, NOTE.B4], mel: [[0, NOTE.D5, 3], [3, NOTE.B4, 2], [5, NOTE.G4, 1]], dur: 6 },
      // "you look" (Em)
      { chord: [NOTE.E3, NOTE.B3, NOTE.E4, NOTE.G4], mel: [[0, NOTE.E5, 3], [3, NOTE.D5, 2], [5, NOTE.B4, 1]], dur: 6 },
      // "perfect to-" (C)
      { chord: [NOTE.C3, NOTE.G3, NOTE.C4, NOTE.E4], mel: [[0, NOTE.C5, 2], [2, NOTE.B4, 1], [3, NOTE.A4, 2], [5, NOTE.G4, 1]], dur: 6 },
      // "-night" (D -> G)
      { chord: [NOTE.D3, NOTE.A3, NOTE.D4, NOTE.Fs4], mel: [[0, NOTE.A4, 3], [3, NOTE.G4, 3]], dur: 6 },
      { chord: [NOTE.G3, NOTE.D4, NOTE.G4, NOTE.B4], mel: [[0, NOTE.G4, 6]], dur: 6 }
    ];

    function playWarmNote(freq, startTimeSec, durationSec, volume, isMelody) {
      if (!audioCtx || !masterGain) return;
      const osc1 = audioCtx.createOscillator();
      const osc2 = audioCtx.createOscillator();
      const noteGain = audioCtx.createGain();

      osc1.type = isMelody ? "triangle" : "sine";
      osc2.type = "sine";
      osc1.frequency.setValueAtTime(freq, startTimeSec);
      osc2.frequency.setValueAtTime(freq * (isMelody ? 2 : 1.002), startTimeSec);

      const subGain = audioCtx.createGain();
      subGain.gain.setValueAtTime(isMelody ? 0.22 : 0.35, startTimeSec);

      noteGain.gain.setValueAtTime(0.0001, startTimeSec);
      noteGain.gain.linearRampToValueAtTime(volume, startTimeSec + 0.045);
      noteGain.gain.exponentialRampToValueAtTime(0.0001, startTimeSec + durationSec + 0.35);

      osc1.connect(noteGain);
      osc2.connect(subGain);
      subGain.connect(noteGain);
      noteGain.connect(masterGain);

      osc1.start(startTimeSec);
      osc2.start(startTimeSec);
      osc1.stop(startTimeSec + durationSec + 0.4);
      osc2.stop(startTimeSec + durationSec + 0.4);
    }

    function schedulePerfectLoop() {
      if (!audioCtx || isMuted) return;
      const eighth = 0.315; // 6/8 romantic ballad tempo
      let cursor = audioCtx.currentTime + 0.06;

      for (const bar of PERFECT_SCORE) {
        // Gentle 6/8 piano arpeggio accompaniment
        if (bar.dur === 6) {
          const pattern = [0, 1, 2, 3, 2, 1];
          pattern.forEach((chordIdx, step) => {
            const freq = bar.chord[chordIdx % bar.chord.length];
            playWarmNote(freq, cursor + step * eighth, eighth * 1.9, 0.055, false);
          });
        }
        // Expressive melody line
        for (const [offset, freq, len] of bar.mel) {
          playWarmNote(freq, cursor + offset * eighth, len * eighth * 1.15, 0.14, true);
        }
        cursor += bar.dur * eighth;
      }

      const totalMs = (cursor - audioCtx.currentTime) * 1000;
      songTimer = setTimeout(schedulePerfectLoop, Math.max(500, totalMs - 120));
    }

    function startRomanticMusic() {
      musicToggle.classList.add("active");

      // Try custom perfect.mp3 first if uploaded in the repository
      mp3Audio.volume = 0.85;
      const playAttempt = mp3Audio.play();
      if (playAttempt !== undefined) {
        playAttempt
          .then(() => {
            usingMp3 = true;
          })
          .catch(() => {
            // Fallback to built-in Web Audio arrangement of Ed Sheeran's "Perfect"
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
      masterGain.gain.setValueAtTime(0.85, audioCtx.currentTime);
      masterGain.connect(audioCtx.destination);
      schedulePerfectLoop();
    }

    musicToggle.addEventListener("click", () => {
      isMuted = !isMuted;
      if (usingMp3) {
        mp3Audio.muted = isMuted;
      } else if (audioCtx && masterGain) {
        masterGain.gain.setTargetAtTime(isMuted ? 0 : 0.85, audioCtx.currentTime, 0.08);
      }
      musicToggle.textContent = isMuted ? "♪ perfect — muted" : "♪ perfect — playing";
    });

    // =========================================================
    // VISUAL SCENE: HEART -> DISPERSE -> STARLIT ROMANTIC FINALE
    // =========================================================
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

    // Build Starlit Sky + Intertwined Glowing Hearts & Infinity Ring of "love you"
    function buildRomanticFinale() {
      const { width, height } = getViewportSize();
      const cx = width / 2;
      const cy = height / 2;

      // 1. Twinkling Stars
      stars = [];
      for (let i = 0; i < 140; i++) {
        stars.push({
          x: Math.random() * width,
          y: Math.random() * height,
          radius: 0.6 + Math.random() * 1.8,
          twinkleSpeed: 1.5 + Math.random() * 3.5,
          phase: Math.random() * Math.PI * 2
        });
      }

      // 2. Floating Rose-Gold & Crimson Bokeh Embers
      floatingEmbers = [];
      for (let i = 0; i < 42; i++) {
        floatingEmbers.push({
          x: Math.random() * width,
          y: Math.random() * height,
          vy: -(18 + Math.random() * 32),
          vx: (Math.random() - 0.5) * 16,
          size: 2 + Math.random() * 4.5,
          color: ROMANTIC_COLORS[i % ROMANTIC_COLORS.length],
          alpha: 0.25 + Math.random() * 0.5
        });
      }

      // 3. Intertwined Twin Hearts + Infinity Halo made of "love you"
      const targets = [];
      const minDim = Math.min(width, height);
      const heartScale = minDim / 34;

      // Twin overlapping hearts (left & right tilted gently together)
      const twinSpecs = [
        { offsetX: -heartScale * 2.2, offsetY: heartScale * 0.8, tilt: -0.14, scale: 0.92 },
        { offsetX: heartScale * 2.2, offsetY: heartScale * 0.8, tilt: 0.14, scale: 0.92 }
      ];

      twinSpecs.forEach((spec, sIdx) => {
        const count = 64;
        const cosT = Math.cos(spec.tilt);
        const sinT = Math.sin(spec.tilt);
        for (let i = 0; i < count; i++) {
          const t = (i / count) * Math.PI * 2;
          const pt = heartPoint(t);
          const rx = pt.x * heartScale * spec.scale;
          const ry = pt.y * heartScale * spec.scale;
          const tx = cx + spec.offsetX + (rx * cosT - ry * sinT);
          const ty = cy + spec.offsetY + (rx * sinT + ry * cosT);

          targets.push({
            tx,
            ty,
            color: ROMANTIC_COLORS[(i + sIdx * 2) % ROMANTIC_COLORS.length],
            fontSize: Math.max(9, Math.min(13, Math.round(minDim / 56))),
            orbitAngle: t,
            isHalo: false
          });
        }
      });

      // Outer luminous "love you" halo ring framing the message
      const haloCount = 54;
      const haloRx = Math.min(width * 0.44, 340);
      const haloRy = Math.min(height * 0.36, 260);
      for (let i = 0; i < haloCount; i++) {
        const ang = (i / haloCount) * Math.PI * 2;
        targets.push({
          tx: cx + Math.cos(ang) * haloRx,
          ty: cy + Math.sin(ang) * haloRy,
          color: ROMANTIC_COLORS[(i + 1) % ROMANTIC_COLORS.length],
          fontSize: Math.max(9, Math.min(12, Math.round(minDim / 62))),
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
          orbitAngle: t.orbitAngle,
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

      // Start Ed Sheeran's "Perfect" immediately on user click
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

    function render(now) {
      const dt = Math.min(0.05, (now - lastFrameTime) / 1000);
      lastFrameTime = now;
      const elapsed = (now - startTime) / 1000;

      const { width, height, baseScale, centerX, centerY } = getHeartMetrics();
      ctx.clearRect(0, 0, width, height);

      ctx.textAlign = "center";
      ctx.textBaseline = "middle";

      // PHASE 1A: Initial beating heart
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

      // PHASE 1B: Words stream out until every word exits the screen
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
            romanticMessage.classList.add("visible");
          }, 900);
        }
      }

      // PHASE 2: Starlit Night, Shooting Stars, & Glowing "love you" Twin Hearts + Message
      else if (phase === "romantic") {
        const romElapsed = (now - romanticStartTime) / 1000;
        const fadeIn = Math.min(1, romElapsed / 2.2);

        // Soft midnight-crimson nebula glow in the center
        const bgGrad = ctx.createRadialGradient(
          width / 2, height / 2, 10,
          width / 2, height / 2, Math.max(width, height) * 0.65
        );
        bgGrad.addColorStop(0, `rgba(95, 10, 35, ${0.34 * fadeIn})`);
        bgGrad.addColorStop(0.55, `rgba(35, 3, 18, ${0.22 * fadeIn})`);
        bgGrad.addColorStop(1, "rgba(3, 0, 5, 0)");
        ctx.fillStyle = bgGrad;
        ctx.fillRect(0, 0, width, height);

        // Cycle romantic lyrics smoothly every 5.5 seconds
        const lyricIdx = Math.floor(romElapsed / 5.5) % LYRICS.length;
        if (lyricLine.textContent !== LYRICS[lyricIdx]) {
          lyricLine.textContent = LYRICS[lyricIdx];
        }

        // Twinkling stars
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

        // Periodic shooting stars
        if (now - lastShootingStarTime > 2600) {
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
          grad.addColorStop(0, `rgba(255, 240, 245, ${alpha})`);
          grad.addColorStop(1, "rgba(255, 77, 109, 0)");
          ctx.strokeStyle = grad;
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.moveTo(ss.x, ss.y);
          ctx.lineTo(tailX, tailY);
          ctx.stroke();
          ctx.restore();
        }

        // Floating rose-gold embers
        for (const e of floatingEmbers) {
          e.x += e.vx * dt;
          e.y += e.vy * dt;
          if (e.y < -15) {
            e.y = height + 15;
            e.x = Math.random() * width;
          }
          ctx.save();
          ctx.globalAlpha = e.alpha * fadeIn;
          ctx.fillStyle = e.color;
          ctx.shadowColor = e.color;
          ctx.shadowBlur = 10;
          ctx.beginPath();
          ctx.arc(e.x, e.y, e.size, 0, Math.PI * 2);
          ctx.fill();
          ctx.restore();
        }

        // Stream "love you" words into the twin intertwined hearts & outer halo
        for (let b = 0; b < 3; b++) {
          if (romanticSpawnQueue.length > 0) {
            romanticWords.push(romanticSpawnQueue.shift());
          }
        }

        const waltzPulse = 1 + 0.03 * Math.sin(romElapsed * 2.1);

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
            // Outer halo slowly orbits around the centerpiece message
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
