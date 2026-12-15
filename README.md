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

    /* Background-Free Luminous Portrait Inside the Heart */
    .portrait-stage {
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -46%) scale(0.9);
      width: clamp(230px, 54vw, 360px);
      height: clamp(285px, 66vw, 440px);
      z-index: 2;
      pointer-events: none;
      opacity: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      transition:
        opacity 2.8s ease-in-out,
        transform 3.2s cubic-bezier(0.16, 1, 0.3, 1);
    }

    .portrait-stage.visible {
      opacity: 0.95;
      transform: translate(-50%, -50%) scale(1);
    }

    /* Warm rose-gold romantic glow behind her so she looks bright & luminous */
    .portrait-aura {
      position: absolute;
      inset: -14%;
      border-radius: 50%;
      background: radial-gradient(
        circle,
        rgba(255, 160, 180, 0.52) 0%,
        rgba(255, 42, 85, 0.26) 46%,
        rgba(3, 0, 5, 0) 74%
      );
      filter: blur(18px);
      animation: romanticBreath 4.2s ease-in-out infinite;
    }

    /* Soft bottom fade so the cutout blends seamlessly into the stars */
    .portrait-frame {
      position: relative;
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      -webkit-mask-image: linear-gradient(
        to bottom,
        rgba(0, 0, 0, 1) 0%,
        rgba(0, 0, 0, 1) 75%,
        rgba(0, 0, 0, 0) 98%
      );
      mask-image: linear-gradient(
        to bottom,
        rgba(0, 0, 0, 1) 0%,
        rgba(0, 0, 0, 1) 75%,
        rgba(0, 0, 0, 0) 98%
      );
      animation: gentleFloat 5s ease-in-out infinite;
    }

    .portrait-img {
      width: 100%;
      height: 100%;
      object-fit: contain;
      filter:
        brightness(1.1)
        contrast(1.03)
        saturate(1.06)
        drop-shadow(0 0 18px rgba(255, 143, 163, 0.6));
    }

    @keyframes romanticBreath {
      0%, 100% { transform: scale(0.96); opacity: 0.85; }
      50% { transform: scale(1.06); opacity: 1; }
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

  <!-- Background-Free Portrait Stage -->
  <div class="portrait-stage" id="portraitStage" aria-hidden="true">
    <div class="portrait-aura"></div>
    <div class="portrait-frame">
      <img class="portrait-img" id="portraitImg" alt="" />
    </div>
  </div>

  <canvas id="sceneCanvas"></canvas>

  <button class="music-toggle" id="musicToggle">♪ perfect — playing</button>

  <div class="controls" id="controls">
    <button class="btn btn-yes" id="yesBtn">yes</button>
    <button class="btn btn-no" id="noBtn">no</button>
  </div>

  <audio id="mp3Audio" src="perfect.mp3" loop preload="auto"></audio>

  <script>
    const canvas = document.getElementById("sceneCanvas");
    const ctx = canvas.getContext("2d");
    const topPrompt = document.getElementById("topPrompt");
    const controls = document.getElementById("controls");
    const yesBtn = document.getElementById("yesBtn");
    const noBtn = document.getElementById("noBtn");
    const portraitStage = document.getElementById("portraitStage");
    const portraitImg = document.getElementById("portraitImg");
    const musicToggle = document.getElementById("musicToggle");
    const mp3Audio = document.getElementById("mp3Audio");

    // =========================================================
    // IMAGE LOADER & AUTOMATIC BACKGROUND REMOVER
    // =========================================================
    const IMAGE_CANDIDATES = [
      "girl.png",
      "girl.PNG",
      "girl.jpg",
      "girl.JPG",
      "cutout.png",
      "photo.png",
      "photo.jpg",
      "balkamchi.png",
      "balkamchi.jpg",
      "unnamed.png",
      "download.png",
      "watermarked
