<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Cây Thông Noel Từ Tên Của Bạn</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      background: radial-gradient(circle at top, #132a4a 0%, #07111f 75%);
      color: #f8fafc;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 32px 16px 60px;
      overflow-x: hidden;
      position: relative;
    }

    h1 {
      font-size: 28px;
      color: #fde047;
      text-shadow: 0 0 14px rgba(250, 204, 21, 0.45);
      margin-bottom: 8px;
      text-align: center;
    }

    .subtitle {
      color: #cbd5e1;
      font-size: 15px;
      margin-bottom: 24px;
      text-align: center;
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
      margin-bottom: 28px;
      z-index: 2;
    }

    input[type="text"] {
      padding: 12px 16px;
      font-size: 16px;
      border-radius: 10px;
      border: 2px solid #38bdf8;
      background-color: rgba(15, 23, 42, 0.9);
      color: #ffffff;
      outline: none;
      min-width: 240px;
    }

    input[type="text"]:focus {
      border-color: #fde047;
    }

    button {
      padding: 12px 20px;
      font-size: 16px;
      font-weight: bold;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      background: linear-gradient(135deg, #16a34a, #15803d);
      color: #ffffff;
      transition: transform 0.15s ease, filter 0.15s ease;
    }

    button:hover {
      transform: translateY(-1px);
      filter: brightness(1.08);
    }

    .tree-stage {
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 20px;
      padding: 28px 20px 36px;
      width: 100%;
      max-width: 760px;
      display: flex;
      flex-direction: column;
      align-items: center;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.45);
      z-index: 2;
    }

    .star {
      font-size: 40px;
      color: #facc15;
      text-shadow: 0 0 20px #facc15, 0 0 36px #f59e0b;
      line-height: 1;
      margin-bottom: 10px;
      animation: lung-linh 1.8s ease-in-out infinite alternate;
    }

    @keyframes lung-linh {
      from { transform: scale(0.95) rotate(-4deg); }
      to { transform: scale(1.08) rotate(4deg); }
    }

    .tree {
      font-family: 'Courier New', Courier, monospace;
      font-weight: bold;
      font-size: clamp(13px, 2.2vw, 18px);
      line-height: 1.35;
      letter-spacing: 3px;
      white-space: pre;
      text-align: center;
      user-select: all;
    }

    .leaf {
      color: #4ade80;
      text-shadow: 0 0 8px rgba(74, 222, 128, 0.35);
    }

    .ornament-red {
      color: #f87171;
      text-shadow: 0 0 8px rgba(248, 113, 113, 0.8);
    }

    .ornament-gold {
      color: #fde047;
      text-shadow: 0 0 8px rgba(253, 224, 71, 0.85);
    }

    .ornament-blue {
      color: #38bdf8;
      text-shadow: 0 0 8px rgba(56, 189, 248, 0.85);
    }

    .trunk {
      color: #d97706;
      letter-spacing: 3px;
      margin-top: 2px;
    }

    .greeting {
      margin-top: 20px;
      font-size: 18px;
      color: #fca5a5;
      text-align: center;
    }

    /* Tuyết rơi trang trí */
    .snowflake {
      position: fixed;
      top: -12px;
      color: rgba(255, 255, 255, 0.75);
      pointer-events: none;
      z-index: 1;
      animation: tuyet-roi linear forwards;
    }

    @keyframes tuyet-roi {
      to {
        transform: translateY(105vh) rotate(360deg);
      }
    }
  </style>
</head>
<body>
  <h1>Cây Thông Noel Của Bạn</h1>
  <p class="subtitle">Nhập tên bất kỳ để ghép thành cây thông Giáng sinh lung linh</p>
