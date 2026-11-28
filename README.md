## Hi there 👋
<div align="center">

<svg width="500" height="400" viewBox="0 0 500 400" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <style>
      /* 赛博朋克核心动画 */
      @keyframes cyberLift {
        0%, 100% { transform: rotate(0deg); }
        20%, 80% { transform: rotate(-55deg); }
      }
      @keyframes cyberDrink {
        0%, 100% { transform: translate(0, 0) rotate(0deg); }
        20% { transform: translate(-45px, -60px) rotate(-25deg); }
        40%, 60% { transform: translate(-45px, -60px) rotate(-25deg); }
        80% { transform: translate(0, 0) rotate(0deg); }
      }
      @keyframes cyberTilt {
        0%, 100% { transform: rotate(0deg); }
        40%, 60% { transform: rotate(-8deg); }
      }
      @keyframes neonPulse {
        0%, 100% { opacity: 0.4; }
        50% { opacity: 1; }
      }
      @keyframes glitchFlicker {
        0%, 100% { opacity: 1; }
        92% { opacity: 1; }
        93% { opacity: 0.2; }
        94% { opacity: 1; }
        96% { opacity: 0.5; }
        97% { opacity: 1; }
      }
      @keyframes scanline {
        0% { transform: translateY(-100%); }
        100% { transform: translateY(400px); }
      }
      @keyframes dataFlow {
        0% { stroke-dashoffset: 100; }
        100% { stroke-dashoffset: 0; }
      }

      /* 样式绑定 */
      .cyber-arm {
        transform-origin: 320px 240px;
        animation: cyberLift 5s cubic-bezier(0.4, 0, 0.2, 1) infinite;
      }
      .cyber-cup {
        animation: cyberDrink 5s cubic-bezier(0.4, 0, 0.2, 1) infinite;
      }
      .cyber-head {
        transform-origin: 250px 160px;
        animation: cyberTilt 5s cubic-bezier(0.4, 0, 0.2, 1) infinite;
      }
      .neon-cyan { stroke: #00f3ff; filter: drop-shadow(0 0 6px #00f3ff); }
      .neon-pink { stroke: #ff003c; filter: drop-shadow(0 0 6px #ff003c); }
      .neon-fill-cyan { fill: #00f3ff; filter: drop-shadow(0 0 8px #00f3ff); }
      .neon-fill-pink { fill: #ff003c; filter: drop-shadow(0 0 8px #ff003c); }
      
      .pulse-glow { animation: neonPulse 2s ease-in-out infinite; }
      .glitch { animation: glitchFlicker 4s linear infinite; }
      
      .scanner {
        animation: scanline 3s linear infinite;
      }
      
      .data-line {
        stroke-dasharray: 10 5;
        animation: dataFlow 2s linear infinite;
      }
    </style>

    <!-- 赛博网格背景 -->
    <pattern id="cyberGrid" width="30" height="30" patternUnits="userSpaceOnUse">
      <path d="M 30 0 L 0 0 0 30" fill="none" stroke="#00f3ff" stroke-width="0.5" opacity="0.15"/>
    </pattern>

    <!-- 扫描线渐变 -->
    <linearGradient id="scanGrad" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" style="stop-color:#00f3ff;stop-opacity:0" />
      <stop offset="50%" style="stop-color:#00f3ff;stop-opacity:0.4" />
      <stop offset="100%" style="stop-color:#00f3ff;stop-opacity:0" />
    </linearGradient>
  </defs>

  <!-- 背景与网格 -->
  <rect width="500" height="400" fill="#05050a" />
  <rect width="500" height="400" fill="url(#cyberGrid)" />

  <!-- 动态扫描线 -->
  <rect class="scanner" width="500" height="60" fill="url(#scanGrad)" />

  <!-- 桌面（霓虹发光线） -->
  <line x1="50" y1="340" x2="450" y2="340" class="neon-cyan" stroke-width="3" opacity="0.6"/>
  <line x1="50" y1="345" x2="450" y2="345" class="neon-pink" stroke-width="1" opacity="0.4"/>

  <!-- 机械人主体 -->
  <g class="cyber-body">
    
    <!-- 躯干（线框多边形） -->
    <path d="M 210 220 L 290 220 L 310 340 L 190 340 Z" fill="#0a0a14" stroke="#00f3ff" stroke-width="2" class="glitch"/>
    <!-- 躯干内部能量核 -->
    <circle cx="250" cy="270" r="15" fill="none" class="neon-pink" stroke-width="2" class="pulse-glow"/>
    <circle cx="250" cy="270" r="5" class="neon-fill-pink pulse-glow"/>
    <path d="M 220 240 L 280 240 M 215 260 L 230 260 M 270 260 L 285 260" stroke="#00f3ff" stroke-width="1" opacity="0.5"/>

    <!-- 左臂（机械结构） -->
    <path d="M 210 230 L 160 270 L 170 320" fill="none" stroke="#00f3ff" stroke-width="6" stroke-linejoin="round"/>
    <circle cx="210" cy="230" r="8" fill="#05050a" class="neon-cyan" stroke-width="2"/>
    <circle cx="160" cy="270" r="6" fill="#05050a" class="neon-cyan" stroke-width="2"/>

    <!-- 右臂（拿咖啡的机械臂） -->
    <g class="cyber-arm">
      <!-- 大臂 -->
      <line x1="290" y1="230" x2="340" y2="270" stroke="#00f3ff" stroke-width="8" stroke-linecap="round"/>
      <!-- 液压杆细节 -->
      <line x1="295" y1="240" x2="330" y2="270" stroke="#ff003c" stroke-width="3" stroke-linecap="round" class="data-line"/>
      <!-- 关节 -->
      <circle cx="290" cy="230" r="10" fill="#05050a" class="neon-cyan" stroke-width="3"/>
      <circle cx="340" cy="270" r="8" fill="#05050a" class="neon-cyan" stroke-width="2"/>
      
      <!-- 小臂与机械爪 -->
      <line x1="340" y1="270" x2="330" y2="310" stroke="#00f3ff" stroke-width="6" stroke-linecap="round"/>
      <path d="M 320 310 L 340 310 L 335 325 L 325 325 Z" fill="#05050a" class="neon-cyan" stroke-width="2"/>

      <!-- 赛博咖啡杯（跟随机械爪） -->
      <g class="cyber-cup">
        <!-- 杯身（全息投影质感） -->
        <path d="M 315 280 L 310 320 L 345 320 L 340 280 Z" fill="rgba(0, 243, 255, 0.1)" class="neon-cyan" stroke-width="2"/>
        <!-- 杯柄 -->
        <path d="M 342 290 Q 360 290 360 305 Q 360 315 343 315" fill="none" class="neon-pink" stroke-width="3"/>
        <!-- 赛博液体（荧光粉） -->
        <path d="M 313 300 L 342 300 L 345 320 L 310 320 Z" fill="#ff003c" opacity="0.8" class="pulse-glow"/>
        
        <!-- 数据蒸汽（用代码符号代替真实蒸汽） -->
        <text x="320" y="270" font-family="monospace" font-size="12" class="neon-fill-cyan pulse-glow">01</text>
        <text x="330" y="260" font-family="monospace" font-size="10" class="neon-fill-pink pulse-glow" style="animation-delay: 0.5s;">10</text>
        <text x="325" y="250" font-family="monospace" font-size="14" class="neon-fill-cyan pulse-glow" style="animation-delay: 1s;">&lt;/&gt;</text>
      </g>
    </g>

    <!-- 头部（赛博机甲头盔） -->
    <g class="cyber-head">
      <!-- 头盔主体 -->
      <path d="M 215 160 Q 250 110 285 160 L 275 210 L 225 210 Z" fill="#0a0a14" class="neon-cyan" stroke-width="2"/>
      <!-- 呼吸阀/散热孔 -->
      <line x1="235" y1="195" x2="265" y2="195" stroke="#00f3ff" stroke-width="2" opacity="0.6"/>
      <line x1="240" y1="202" x2="260" y2="202" stroke="#00f3ff" stroke-width="2" opacity="0.6"/>
      
      <!-- 赛博目镜（发光条） -->
      <path d="M 220 165 L 280 165 L 275 180 L 225 180 Z" fill="#ff003c" class="neon-fill-pink glitch"/>
      <!-- 目镜扫描光 -->
      <rect x="225" y="165" width="10" height="15" fill="#ffffff" opacity="0.8" class="pulse-glow"/>
      
      <!-- 头部天线与数据线 -->
      <line x1="250" y1="135" x2="250" y2="110" class="neon-cyan" stroke-width="2"/>
      <circle cx="250" cy="110" r="4" class="neon-fill-pink pulse-glow"/>
      <path d="M 215 170 Q 190 170 190 200" fill="none" class="neon-pink" stroke-width="2" class="data-line"/>
    </g>
  </g>

  <!-- 环境UI元素 -->
  <text x="30" y="40" font-family="monospace" font-size="14" class="neon-fill-cyan glitch">SYS.COFFEE_INTAKE()</text>
  <text x="30" y="60" font-family="monospace" font-size="12" fill="#ff003c" opacity="0.8">> STATUS: RECHARGING...</text>
  <text x="30" y="80" font-family="monospace" font-size="12" fill="#00f3ff" opacity="0.6">> CAFFEINE_LEVEL: 98%</text>
  
  <!-- 边框装饰 -->
  <path d="M 20 20 L 50 20 M 20 20 L 20 50" fill="none" class="neon-cyan" stroke-width="2"/>
  <path d="M 480 380 L 450 380 M 480 380 L 480 350" fill="none" class="neon-pink" stroke-width="2"/>

</svg>

</div>



