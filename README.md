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
    <div class="lyric-
