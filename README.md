<div align="center">

<svg width="600" height="300" viewBox="0 0 600 300" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <style>
      @keyframes snakeMove {
        0% { transform: translateX(0); }
        100% { transform: translateX(500px); }
      }
      @keyframes foodBlink {
        0%, 100% { opacity: 1; transform: scale(1); }
        50% { opacity: 0.5; transform: scale(0.8); }
      }
      @keyframes gridScroll {
        0% { transform: translateX(0); }
        100% { transform: translateX(-30px); }
      }
      .snake-body {
        fill: #00f3ff;
        filter: drop-shadow(0 0 8px #00f3ff);
        animation: snakeMove 4s linear infinite;
      }
      .snake-head {
        fill: #ff003c;
        filter: drop-shadow(0 0 10px #ff003c);
        animation: snakeMove 4s linear infinite;
      }
      .food {
        fill: #00ff9d;
        filter: drop-shadow(0 0 10px #00ff9d);
        animation: foodBlink 1s ease-in-out infinite;
      }
      .grid-line {
        stroke: #00f3ff;
        stroke-width: 0.5;
        opacity: 0.2;
        animation: gridScroll 2s linear infinite;
      }
    </style>
    
    <!-- 赛博网格 -->
    <pattern id="cyberGrid" width="30" height="30" patternUnits="userSpaceOnUse">
      <path d="M 30 0 L 0 0 0 30" fill="none" class="grid-line"/>
    </pattern>
  </defs>

  <!-- 背景 -->
  <rect width="600" height="300" fill="#05050a" />
  <rect width="600" height="300" fill="url(#cyberGrid)" />

  <!-- 贪吃蛇食物 -->
  <circle cx="450" cy="150" r="10" class="food" />
  <circle cx="200" cy="80" r="8" class="food" style="animation-delay: 0.5s;" />
  <circle cx="500" cy="220" r="8" class="food" style="animation-delay: 0.2s;" />

  <!-- 贪吃蛇 (由多个矩形组成，模拟身体) -->
  <g class="snake-head">
    <rect x="50" y="140" width="25" height="25" rx="4" />
    <!-- 眼睛 -->
    <circle cx="68" cy="148" r="3" fill="#05050a" />
    <circle cx="68" cy="158" r="3" fill="#05050a" />
  </g>
  
  <g class="snake-body">
    <rect x="20" y="140" width="25" height="25" rx="4" opacity="0.9" />
    <rect x="-10" y="140" width="25" height="25" rx="4" opacity="0.8" />
    <rect x="-40" y="140" width="25" height="25" rx="4" opacity="0.7" />
    <rect x="-70" y="140" width="25" height="25" rx="4" opacity="0.6" />
    <rect x="-100" y="140" width="25" height="25" rx="4" opacity="0.5" />
  </g>

  <!-- 终端文字 -->
  <text x="20" y="40" fill="#00f3ff" font-family="monospace" font-size="14" font-weight="bold">
    > SNAKE.EXE RUNNING...
  </text>
  <text x="20" y="60" fill="#ff003c" font-family="monospace" font-size="12">
    > SCORE: 999999 | SPEED: MAX
  </text>
</svg>

</div>



