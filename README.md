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

    /* Full-screen Canvas for Big Heart + Infinite Dashing Words */
    #heartCanvas {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100dvh;
      display: block;
      z-index: 1;
      pointer-events: none;
    }

    /* Top Prompt: "date ??" */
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
      animation: fadeInDown 1s ease forwards;
    }

    /* Couple Shadow in the Middle of the Heart (Slow Reveal) */
    .couple-wrapper {
      position: fixed;
      left: 50%;
      top: 50%;
      transform: translate(-50%, -44%) scale(0.84);
      opacity: 0;
      filter: blur(8px);
      pointer-events: none;
      z-index: 5;
      display: flex;
      align-items: center;
      justify-content: center;
      transition:
        opacity 3.8s ease-in-out,
        transform 4.2s cubic-bezier(0.16, 1, 0.3, 1),
        filter 3.6s ease-in-out;
    }

    .couple-wrapper.visible {
      opacity: 1;
      transform: translate(-50%, -50%) scale(1);
      filter: blur(0px);
    }

    /* Warm crimson halo behind the couple silhouette */
    .couple-backlight {
      position: absolute;
      inset: -14%;
      border-radius: 50%;
      background: radial-gradient(
        circle,
        rgba(255, 42, 85, 0.58) 0%,
        rgba(220, 20, 60, 0.25) 48%,
        rgba(0, 0, 0, 0) 74%
      );
      filter: blur(10px);
      animation: auraPulse 3s ease-in-out infinite;
    }

    .couple-svg {
      position: relative;
      width: 100%;
      height: 100%;
      filter: drop-shadow(0 0 10px rgba(255, 77, 109, 0.9));
    }

    /* Bottom Buttons: "yes" and "no" */
    .controls {
      position: relative;
      z-index: 10;
      display: flex;
      gap: 24px;
      animation: fadeInUp 1s ease forwards;
    }

    .btn {
      min-width: 118px;
      padding: 12px 30px;
      font-size: clamp(1.
