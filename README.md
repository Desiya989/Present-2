<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Wuhan Leishenshan Hospital — 3D BIM Presentation (60 FPS Optimized)</title>

  <!-- Google Fonts: Noto Sans Thai & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600;700&family=Noto+Sans+Thai:wght@300;400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Three.js r128 ONLY (No external OrbitControls or ES modules) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans Thai"', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'monospace'],
          },
          colors: {
            bp: {
              bg: '#071529',
              card: '#0d213d',
              panel: '#132d54',
              border: '#1e4278',
              blue: '#1d6fe8',
              cyan: '#38bdf8',
              text: '#f0f9ff',
              muted: '#94a3b8',
            }
          }
        }
      }
    };
  </script>

  <style>
    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      height: 100%;
      background-color: #071529;
      color: #f0f9ff;
      font-family: 'Noto Sans Thai', sans-serif;
    }

    .bp-grid {
      background-image:
        linear-gradient(to right, rgba(30, 66, 120, 0.18) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(30, 66, 120, 0.18) 1px, transparent 1px);
      background-size: 26px 26px;
    }

    .slide-scroll::-webkit-scrollbar { width: 5px; }
    .slide-scroll::-webkit-scrollbar-track { background: #071529; }
    .slide-scroll::-webkit-scrollbar-thumb { background: #1e4278; border-radius: 9999px; }
    .slide-scroll::-webkit-scrollbar-thumb:hover { background: #38bdf8; }

    #viewport-wrap {
      flex: 1;
      min-width: 0;
      height: 100%;
      min-height: 400px;
      position: relative;
      overflow: hidden;
      background-color: #93c5fd;
      touch-action: none;
    }
    #canvas-container {
      width: 100%;
      height: 100%;
      position: absolute;
      inset: 0;
      cursor: grab;
    }
    #canvas-container:active { cursor: grabbing; }

    input[type="range"].bp-slider {
      -webkit-appearance: none;
      appearance: none;
      background: #132d54;
      height: 6px;
      border-radius: 9999px;
      outline: none;
      border: 1px solid #1e4278;
    }
    input[type="range"].bp-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 16px;
      height: 16px;
      border-radius: 50%;
      background: #38bdf8;
      cursor: pointer;
      border: 2px solid #f0f9ff;
    }

    .callout-pin {
      position: absolute;
      transform: translate(-50%, -100%);
      pointer-events: none;
      background: rgba(7, 21, 41, 0.88);
      border: 1px solid rgba(56, 189, 248, 0.7);
      color: #f0f9ff;
      padding: 3px 8px;
      border-radius: 6px;
      font-size: 11px;
      font-weight: 500;
      white-space: nowrap;
      display: flex;
      align-items: center;
      gap: 5px;
    }
    .callout-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      flex-shrink: 0;
    }

    /* Dynamic Explode Layer Callout Cards */
    .layer-callout {
      position: absolute;
      pointer-events: auto;
      background: rgba(7, 21, 41, 0.9);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      border: 1px solid rgba(56, 189, 248, 0.45);
      border-radius: 9px;
      padding: 6px 9px;
      width: 215px;
      max-width: 34vw;
      color: #f0f9ff;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.38);
      transition: border-color 0.15s ease, background-color 0.15s ease, transform 0.15s ease;
      cursor: pointer;
    }
    .layer-callout:hover {
      background: rgba(13, 33, 61, 0.98);
      border-color: #38bdf8;
      box-shadow: 0 0 0 1px rgba(56, 189, 248, 0.5), 0 8px 22px rgba(0, 0, 0, 0.5);
    }
    @keyframes hintPulse {
      0%, 100% { opacity: 0.78; transform: translateY(0); }
      50% { opacity: 1; transform: translateY(-2px); }
    }
    .hint-pulse {
      animation: hintPulse 1.9s ease-in-out infinite;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .slide-anim { animation: fadeIn 0.2s ease-out forwards; }
  </style>
</head>
<body class="h-screen flex flex-col overflow-hidden">

  <!-- TOP HEADER -->
  <header class="shrink-0 bg-bp-card border-b border-bp-border px-4 py-2 flex items-center justify-between gap-3 z-20">
    <div class="flex items-center gap-2.5 min-w-0">
      <div class="w-8 h-8 rounded-lg bg-bp-blue/20 border border-bp-cyan/40 flex items-center justify-center shrink-0">
        <svg class="w-4 h-4 text-bp-cyan" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M3 21h18M5 21V7l7-4 7 4v14M9 21v-6h6v6" />
        </svg>
      </div>
      <div class="truncate">
        <div class="flex items-center gap-2">
          <span class="text-[10px] font-mono font-bold uppercase px-2 py-0.5 rounded bg-bp-cyan/15 text-bp-cyan border border-bp-cyan/30">3D BIM</span>
          <h1 class="text-xs sm:text-sm font-semibold text-bp-text truncate">Wuhan Leishenshan Hospital — Chen et al. (2021)</h1>
        </div>
      </div>
    </div>

    <!-- Quick Slide Dots -->
    <nav id="slide-dots" class="hidden md:flex items-center gap-1.5" aria-label="Slide navigation"></nav>

    <!-- Slide Counter -->
    <div class="font-mono text-xs sm:text-sm font-semibold text-bp-cyan bg-bp-panel px-3 py-1 rounded-lg border border-bp-border shrink-0">
      <span id="slide-counter">01 / 09</span>
    </div>
  </header>

  <!-- Progress Bar -->
  <div class="w-full h-1 bg-bp-bg shrink-0">
    <div id="progress-bar" class="h-full bg-gradient-to-r from-bp-blue to-bp-cyan transition-all duration-300" style="width: 11.11%"></div>
  </div>

  <!-- MAIN SPLIT LAYOUT -->
  <main class="flex-1 flex flex-col lg:flex-row min-h-0 overflow-y-auto lg:overflow-hidden">

    <!-- LEFT PANEL (~42%): SLIDE DECK -->
    <section class="w-full lg:w-[42%] bg-bp-bg bp-grid border-b lg:border-b-0 lg:border-r border-bp-border flex flex-col min-h-0 shrink-0">
      <div id="slide-content" class="flex-1 overflow-y-auto slide-scroll p-5 sm:p-6 flex flex-col justify-center"></div>

      <!-- Bottom Slide Navigation -->
      <footer class="shrink-0 bg-bp-card/95 border-t border-bp-border px-4 py-2.5 flex items-center justify-between gap-2">
        <button id="btn-prev" class="px-3.5 py-1.5 rounded-lg bg-bp-panel hover:bg-bp-border disabled:opacity-40 disabled:cursor-not-allowed border border-bp-border text-xs sm:text-sm font-medium text-bp-text flex items-center gap-1.5 transition cursor-pointer">
          <span>←</span><span>ก่อนหน้า</span>
        </button>

        <span class="hidden sm:inline text-[11px] text-bp-muted font-mono">ใช้ปุ่ม ← / → เปลี่ยนสไลด์</span>

        <button id="btn-next" class="px-3.5 py-1.5 rounded-lg bg-bp-blue hover:bg-bp-cyan hover:text-bp-bg disabled:opacity-40 disabled:cursor-not-allowed text-xs sm:text-sm font-semibold text-white flex items-center gap-1.5 transition cursor-pointer">
          <span>ถัดไป</span><span>→</span>
        </button>
      </footer>
    </section>

    <!-- RIGHT PANEL (~58%): HIGH-FPS 3D VIEWPORT -->
    <section id="viewport-wrap" class="w-full lg:w-[58%]">
      <div id="canvas-container"></div>
      <svg id="leader-svg" class="absolute inset-0 w-full h-full pointer-events-none z-[5]"></svg>
      <div id="labels-layer" class="absolute inset-0 pointer-events-none overflow-hidden z-[6]"></div>
      <div id="layer-labels-layer" class="absolute inset-0 pointer-events-none overflow-hidden z-[7]"></div>

      <!-- WebGL Error Fallback -->
      <div id="webgl-error" class="hidden absolute inset-0 bg-bp-bg/95 flex items-center justify-center p-6 z-30 text-center">
        <div class="max-w-md bg-bp-card border border-rose-500/50 rounded-xl p-5">
          <h3 class="text-base font-bold text-rose-400 mb-2">ไม่สามารถเปิดใช้งาน WebGL 3D ได้</h3>
          <p id="webgl-error-msg" class="text-xs text-bp-muted"></p>
        </div>
      </div>

      <!-- Top-Left HUD: Scene Title & Live FPS -->
      <div class="absolute top-3 left-3 pointer-events-none max-w-[48%] z-10 flex flex-col gap-1.5">
        <div class="bg-bp-bg/85 border border-bp-border rounded-xl px-3 py-2 shadow-lg">
          <div class="flex items-center gap-2">
            <span class="w-2 h-2 rounded-full bg-bp-cyan"></span>
            <span id="hud-scene-title" class="text-xs font-semibold text-bp-text">3D Masterplan</span>
          </div>
          <p class="text-[10px] text-bp-muted mt-0.5 font-mono">ลากซ้ายหมุน • คลิกขวา/Shift แพน • ซูม</p>
        </div>
        <div class="flex items-center gap-1.5">
          <span id="hud-fps" class="font-mono text-[10px] font-bold px-2 py-0.5 rounded-md bg-bp-bg/85 border border-emerald-500/50 text-emerald-400 shadow">60 FPS</span>
          <span id="hud-calls" class="font-mono text-[10px] px-2 py-0.5 rounded-md bg-bp-bg/85 border border-bp-border text-bp-muted shadow">Draw: --</span>
        </div>
      </div>

      <!-- Top-Right HUD: Floating Controls -->
      <div class="absolute top-3 right-3 flex flex-col items-end gap-1.5 z-10">
        <!-- Lighting Mode -->
        <div class="bg-bp-bg/85 border border-bp-border rounded-xl p-1 flex items-center gap-1 shadow-lg">
          <button data-light="day" onclick="setLightingMode('day')" class="light-btn px-2.5 py-1 rounded-lg text-[11px] font-medium transition cursor-pointer">กลางวัน</button>
          <button data-light="sunset" onclick="setLightingMode('sunset')" class="light-btn px-2.5 py-1 rounded-lg text-[11px] font-medium transition cursor-pointer">เย็น</button>
          <button data-light="night" onclick="setLightingMode('night')" class="light-btn px-2.5 py-1 rounded-lg text-[11px] font-medium transition cursor-pointer">กลางคืน</button>
        </div>

        <!-- View Mode -->
        <div class="bg-bp-bg/85 border border-bp-border rounded-xl p-1 flex items-center gap-1 shadow-lg">
          <button data-view="pbr" onclick="setViewMode('pbr')" class="view-btn px-2.5 py-1 rounded-lg text-[11px] font-medium transition cursor-pointer">สมจริง</button>
          <button data-view="xray" onclick="setViewMode('xray')" class="view-btn px-2.5 py-1 rounded-lg text-[11px] font-medium transition cursor-pointer">X-Ray</button>
          <button data-view="bim" onclick="setViewMode('bim')" class="view-btn px-2.5 py-1 rounded-lg text-[11px] font-medium transition cursor-pointer">BIM Blueprint</button>
        </div>

        <!-- Shadow Toggle (Ultra-Smooth Mode) & Camera Controls -->
        <div class="flex flex-wrap justify-end items-center gap-1.5">
          <button id="btn-layer-labels" class="px-2.5 py-1 rounded-lg bg-bp-bg/85 hover:bg-bp-panel border border-bp-cyan/50 text-[11px] text-bp-cyan transition cursor-pointer shadow">
            ป้ายชั้น: เปิด
          </button>
          <button id="btn-shadow" class="px-2.5 py-1 rounded-lg bg-bp-bg/85 hover:bg-bp-panel border border-bp-cyan/50 text-[11px] text-bp-cyan transition cursor-pointer shadow">
            เงา: เปิด
          </button>
          <button id="btn-reset-cam" class="px-2.5 py-1 rounded-lg bg-bp-bg/85 hover:bg-bp-panel border border-bp-border text-[11px] text-bp-text transition cursor-pointer shadow">
            รีเซ็ตกล้อง
          </button>
        </div>
      </div>

      <!-- Bottom-Left HUD: Legend -->
      <div id="hud-legend" class="absolute bottom-4 left-4 bg-bp-bg/85 border border-bp-border rounded-xl px-3 py-2 text-[11px] shadow-lg max-w-[240px] z-10"></div>

      <!-- Bottom-Right HUD: Contextual Slider / Timeline -->
      <div id="hud-contextual" class="absolute bottom-4 right-4 flex flex-col items-end gap-2 max-w-[290px] z-10"></div>
    </section>
  </main>

  <script>
    // =========================================================================
    // 1. SLIDE CONTENT (9 CONCISE THAI ENGINEERING SLIDES)
    // =========================================================================
    const SLIDES = [
      {
        id: 1,
        group: 'site',
        cam: { pos: [44, 24, 40], target: [0, 1.5, 0] },
        defaultLight: 'day',
        hudTitle: '3D Masterplan: โรงพยาบาลเหลยเสินซาน อู่ฮั่น',
        legend: [
          { color: '#e2e8f0', label: 'หอผู้ป่วยก้างปลา 30 หอ (15 เหนือ/15 ใต้)' },
          { color: '#38bdf8', label: 'อาคารเทคนิคการแพทย์ & ICU (สูง 4.3 ม.)' },
          { color: '#2dd4bf', label: 'ที่พักบุคลากร 2 ชั้น' },
          { color: '#f59e0b', label: 'สถานีออกซิเจน & โรงบำบัดน้ำเสีย' },
        ],
        pins: [
          { text: 'หอผู้ป่วยก้างปลา 30 หอ', color: '#38bdf8', pos: [-4, 2.6, 0] },
          { text: 'ICU & เทคนิคการแพทย์ (4.3 ม.)', color: '#818cf8', pos: [17.5, 3.8, -2] },
          { text: 'ที่พักบุคลากร 2 ชั้น', color: '#2dd4bf', pos: [-5, 3.6, 13.5] },
        ],
        render: () => `
          <div class="space-y-4 slide-anim">
            <div>
              <span class="inline-block font-mono text-[11px] text-bp-cyan bg-bp-cyan/10 border border-bp-cyan/30 px-2.5 py-0.5 rounded-full mb-2">01 / หน้าปก &amp; ภาพรวมโครงการ</span>
              <h2 class="text-xl sm:text-2xl font-bold text-bp-text leading-snug">อาคารคอมโพสิตแบบโมดูลาร์ในโครงการวิศวกรรมฉุกเฉินเร่งด่วน</h2>
              <p class="text-xs text-bp-muted mt-1">กรณีศึกษาโรงพยาบาลเหลยเสินซาน อู่ฮั่น • Chen et al. (2021), <em>Automation in Construction 124</em></p>
            </div>
            <div class="grid grid-cols-2 gap-2.5">
              <div class="bg-bp-card border border-bp-border rounded-xl p-3">
                <div class="font-mono text-2xl font-bold text-bp-cyan">12 วัน</div>
                <div class="text-[11px] text-bp-muted">ย่อเวลาจาก <span class="text-rose-300 font-semibold">3–5 ปี</span> (26 ม.ค.–6 ก.พ. 2020)</div>
              </div>
              <div class="bg-bp-card border border-bp-border rounded-xl p-3">
                <div class="font-mono text-2xl font-bold text-bp-cyan">1,600 เตียง</div>
                <div class="text-[11px] text-bp-muted">รองรับบุคลากร <span class="text-bp-text">2,300 คน</span></div>
              </div>
              <div class="bg-bp-card border border-bp-border rounded-xl p-3">
                <div class="font-mono text-2xl font-bold text-bp-cyan">79,900 ม.²</div>
                <div class="text-[11px] text-bp-muted">พื้นที่อาคารรวม (21.87 เฮกตาร์)</div>
              </div>
              <div class="bg-bp-card border border-bp-border rounded-xl p-3">
                <div class="font-mono text-2xl font-bold text-bp-cyan">Modular+BIM</div>
                <div class="text-[11px] text-bp-muted">ผสานโดรน UAV และระบบโครงสร้างเหล็ก</div>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 2,
        group: 'site',
        cam: { pos: [0, 52, 36], target: [0, 0.5, 0] },
        defaultLight: 'day',
        hudTitle: '3D Strategy: การก่อสร้างคู่ขนาน (Parallel)',
        legend: [
          { color: '#e2e8f0', label: 'ผลิตโมดูลในโรงงาน (Off-site)' },
          { color: '#eab308', label: 'ทำฐานราก & ยกติดตั้งหน้างานพร้อมกัน' },
        ],
        pins: [
          { text: 'ฐานราก + ยกตั้งตู้คู่ขนาน', color: '#eab308', pos: [-10, 2.8, -5] },
          { text: 'ส่งชิ้นส่วนจากโรงงานตรงเวลา', color: '#38bdf8', pos: [10, 2.2, 20] },
        ],
        render: () => `
          <div class="space-y-3.5 slide-anim">
            <div>
              <span class="inline-block font-mono text-[11px] text-bp-cyan bg-bp-cyan/10 border border-bp-cyan/30 px-2.5 py-0.5 rounded-full mb-1.5">02 / ปัญหา &amp; กลยุทธ์ (Serial vs Parallel)</span>
              <h2 class="text-xl font-bold text-bp-text">เปลี่ยนงานเรียงลำดับ เป็นงานคู่ขนานนอกสถานที่</h2>
            </div>
            <div class="grid grid-cols-1 gap-2.5 text-xs sm:text-sm">
              <div class="bg-bp-card border-l-4 border-rose-500 border-y border-r border-bp-border rounded-r-xl p-3">
                <strong class="text-rose-300">ก่อสร้างคอนกรีตเดิม (Serial Process):</strong>
                <p class="text-bp-muted mt-1">ทำทีละชั้นตามลำดับ ต้องปิดหลังคาก่อนเดินท่อและตกแต่ง พึ่งพาสภาพอากาศ ใช้เวลา <span class="font-mono text-bp-text">3–5 ปี</span></p>
              </div>
              <div class="bg-bp-card border-l-4 border-bp-cyan border-y border-r border-bp-border rounded-r-xl p-3">
                <strong class="text-bp-cyan">โมดูลาร์สำเร็จรูป (Parallel Process):</strong>
                <p class="text-bp-muted mt-1">ใช้ "ห้อง" เป็นหน่วยอิสระ หน้างานทำฐานรากควบคู่กับโรงงานผลิตโมดูลและเดินท่อย่อย ลดเวลาลงมหาศาล</p>
              </div>
            </div>
            <div class="grid grid-cols-5 gap-1.5 text-center text-xs">
              <div class="bg-bp-panel border border-bp-border rounded-lg py-2 font-semibold">เบา</div>
              <div class="bg-bp-panel border border-bp-border rounded-lg py-2 font-semibold">ดี</div>
              <div class="bg-bp-panel border border-bp-cyan rounded-lg py-2 font-semibold text-bp-cyan">เร็ว</div>
              <div class="bg-bp-panel border border-bp-border rounded-lg py-2 font-semibold">ประหยัดพลังงาน</div>
              <div class="bg-bp-panel border border-bp-border rounded-lg py-2 font-semibold">รักษ์โลก</div>
            </div>
          </div>
        `
      },
      {
        id: 3,
        group: 'site',
        cam: { pos: [-38, 28, 36], target: [0, 1, 0] },
        defaultLight: 'day',
        hudTitle: '3D Site Scale: หมู่บ้านนักกีฬาทหารโลก (MWGs)',
        legend: [
          { color: '#aeb9c7', label: 'พื้นคอนกรีตเดิมหนา 300 มม.' },
          { color: '#e2e8f0', label: 'โซนแยกกักตัว 51,000 ตร.ม.' },
          { color: '#2dd4bf', label: 'ที่พักบุคลากร 9,000 ตร.ม.' },
        ],
        pins: [
          { text: 'พื้นที่แยกกักตัว 51,000 ม.²', color: '#38bdf8', pos: [-4, 2.6, 0] },
          { text: 'ที่พักบุคลากร 9,000 ม.²', color: '#2dd4bf', pos: [-5, 3.6, 13.5] },
          { text: 'พื้นคอนกรีตเดิม 300 มม.', color: '#cbd5e1', pos: [14, 0.8, 12] },
        ],
        render: () => `
          <div class="space-y-3.5 slide-anim">
            <div>
              <span class="inline-block font-mono text-[11px] text-bp-cyan bg-bp-cyan/10 border border-bp-cyan/30 px-2.5 py-0.5 rounded-full mb-1.5">03 / ขนาดโครงการ &amp; ทำเลที่ตั้ง</span>
              <h2 class="text-xl font-bold text-bp-text">หมู่บ้านนักกีฬาทหารโลก 2019 (เขตเจียงเซี่ย)</h2>
            </div>
            <ul class="space-y-2 text-xs sm:text-sm">
              <li class="bg-bp-card border border-bp-border rounded-xl p-2.5">
                <strong class="text-bp-cyan">ความพร้อมพื้นที่เดิม:</strong> <span class="text-bp-muted">มีพื้นคอนกรีตแข็งเดิมหนา <span class="font-mono text-bp-text">300 มม.</span> ลดงานปรับระดับดิน ห่างใจกลางเมือง เหมาะแก่การควบคุมโรค</span>
              </li>
              <li class="bg-bp-card border border-bp-border rounded-xl p-2.5">
                <strong class="text-bp-cyan">ขนาดพื้นที่:</strong> <span class="text-bp-muted">ที่ดิน <span class="font-mono text-bp-text">21.87 เฮกตาร์</span> • อาคารรวม <span class="font-mono text-bp-text">79,900 ม.²</span> (โซนแยกกักตัว <span class="font-mono text-bp-text">51,000 ม.²</span> / ที่พักบุคลากร <span class="font-mono text-bp-text">9,000 ม.²</span>)</span>
              </li>
              <li class="bg-bp-card border border-bp-border rounded-xl p-2.5">
                <strong class="text-bp-cyan">ความจุ &amp; กำลังคนช่วงพีค:</strong> <span class="text-bp-muted"><span class="font-mono text-bp-text">1,600 เตียง</span> • บุคลากร <span class="font-mono text-bp-text">2,300 คน</span> • แรงงาน <span class="font-mono text-bp-text">&gt;10,000 คน</span> • เครื่องจักร <span class="font-mono text-bp-text">&gt;1,500 ชุด</span></span>
              </li>
            </ul>
          </div>
        `
      },
      {
        id: 4,
        group: 'site',
        cam: { pos: [0, 38, 28], target: [-4, 1, 0] },
        defaultLight: 'day',
        hudTitle: '3D Infection Control: สามโซน สองช่องทาง + HDPE',
        legend: [
          { color: '#22c55e', label: 'โซนสะอาด (ช่องทางบุคลากรแกนกลาง)' },
          { color: '#f59e0b', label: 'โซนกึ่งปนเปื้อน (ห้องฆ่าเชื้อ / Buffer)' },
          { color: '#ef4444', label: 'โซนปนเปื้อน (หอผู้ป่วย / ทางผู้ป่วยนอก)' },
        ],
        pins: [
          { text: 'โซนสะอาด (แกนกลางแพทย์)', color: '#22c55e', pos: [-4, 2.5, 0] },
          { text: 'โซนกึ่งปนเปื้อน (Buffer)', color: '#f59e0b', pos: [-4, 2.2, -3.2] },
          { text: 'โซนปนเปื้อน (ผู้ป่วยด้านนอก)', color: '#ef4444', pos: [-4, 2.2, 8.8] },
        ],
        render: () => `
          <div class="space-y-3.5 slide-anim">
            <div>
              <span class="inline-block font-mono text-[11px] text-bp-cyan bg-bp-cyan/10 border border-bp-cyan/30 px-2.5 py-0.5 rounded-full mb-1.5">04 / ผังสถาปัตยกรรมและการควบคุมเชื้อ</span>
              <h2 class="text-xl font-bold text-bp-text">ระบบ "สามโซน สองช่องทาง" &amp; ผังก้างปลา</h2>
            </div>
            <div class="grid grid-cols-3 gap-2 text-center text-xs">
              <div class="bg-emerald-500/15 border border-emerald-400/60 rounded-xl p-2">
                <div class="font-bold text-emerald-300">โซนสะอาด</div>
                <div class="text-[10px] text-bp-muted">แกนกลางแพทย์</div>
              </div>
              <div class="bg-amber-500/15 border border-amber-400/60 rounded-xl p-2">
                <div class="font-bold text-amber-300">กึ่งปนเปื้อน</div>
                <div class="text-[10px] text-bp-muted">ห้องฆ่าเชื้อ/Buffer</div>
              </div>
              <div class="bg-rose-500/15 border border-rose-400/60 rounded-xl p-2">
                <div class="font-bold text-rose-300">โซนปนเปื้อน</div>
                <div class="text-[10px] text-bp-muted">หอผู้ป่วยความดันลบ</div>
              </div>
            </div>
            <ul class="space-y-2 text-xs sm:text-sm">
              <li class="bg-bp-card border border-bp-border rounded-xl p-2.5">
                <strong class="text-bp-cyan">ผังก้างปลา (Fishbone):</strong> <span class="text-bp-muted">หอผู้ป่วยความดันลบ <span class="font-mono text-bp-text">30 หอ</span> (เหนือ 15 / ใต้ 15 ห่างกัน <span class="font-mono text-bp-text">12 ม.</span>) + <span class="font-mono text-bp-text">2 ICU</span></span>
              </li>
              <li class="bg-bp-card border border-bp-border rounded-xl p-2.5">
                <strong class="text-bp-cyan">2 ช่องทางแยกขาด:</strong> <span class="text-bp-muted">ผู้ป่วยเข้า-ออกด้านนอก บุคลากรเข้าจากแกนกลางผ่านห้องฆ่าเชื้อและเปลี่ยนชุด</span>
              </li>
              <li class="bg-bp-card border border-bp-border rounded-xl p-2.5">
                <strong class="text-bp-cyan">ป้องกันสิ่งแวดล้อม:</strong> <span class="text-bp-muted">ปูแผ่นกันซึม <span class="font-mono text-bp-text">HDPE</span> มาตรฐานหลุมฝังกลบทั่วโครงการ ฆ่าเชื้อน้ำเสีย น้ำฝน และลมแอร์ก่อนปล่อย</span>
              </li>
            </ul>
          </div>
        `
      },
      {
        id: 5,
        group: 'module',
        cam: { pos: [11, 8.5, 12], target: [0, 1.6, 0] },
        defaultLight: 'day',
        hudTitle: '3D Nursing Ward Module (Cutaway & Explode)',
        legend: [
          { color: '#1d6fe8', label: 'โครงเหล็กขึ้นรูปเย็นเชื่อม' },
          { color: '#22c55e', label: 'Buffer Room ตรงกลาง' },
          { color: '#cbd5e1', label: 'ห้องน้ำในตัว & เตียงผู้ป่วย 2 ฝั่ง' },
          { color: '#e2e8f0', label: 'ผนังแซนด์วิชฉนวนใยแก้ว & หลังคา' },
        ],
        pins: [
          { text: 'Buffer Room (สีเขียว)', color: '#22c55e', pos: [0, 2.2, -1.5] },
          { text: 'ห้องผู้ป่วยคู่ (2 เตียง/ฝั่ง)', color: '#38bdf8', pos: [-2.7, 1.8, 0] },
          { text: 'ห้องน้ำในตัว', color: '#94a3b8', pos: [0, 1.8, 2.0] },
        ],
        render: () => `
          <div class="space-y-3 slide-anim">
            <div>
              <span class="inline-block font-mono text-[11px] text-bp-cyan bg-bp-cyan/10 border border-bp-cyan/30 px-2.5 py-0.5 rounded-full mb-1">05 / โครงสร้างส่วนบน 3 ระบบ</span>
              <h2 class="text-xl font-bold text-bp-text">ระบบโครงสร้างเหล็กสำเร็จรูปตามฟังก์ชัน</h2>
              <p class="text-xs text-bp-muted">เลื่อนแถบ <strong>แยกชิ้นส่วน (Exploded View)</strong> มุมขวาล่างเพื่อดูภายในโมดูลหอผู้ป่วย</p>
            </div>
            <div class="space-y-2 text-xs">
              <div class="bg-bp-card border-l-4 border-bp-cyan border-y border-r border-bp-border rounded-r-xl p-2.5">
                <div class="flex justify-between gap-2"><strong class="text-bp-text">1. หอผู้ป่วย (Box Modular)</strong><span class="font-mono text-[10px] text-bp-cyan">3×6×2.9 / 2×6×2.9 ม.</span></div>
                <p class="text-bp-muted mt-1">โครงเหล็กขึ้นรูปเย็นเชื่อม + ผนังแซนด์วิชฉนวนใยแก้ว ฝังท่อย่อยจากโรงงาน ซ้อนได้ ≤3 ชั้น</p>
              </div>
              <div class="bg-bp-card border-l-4 border-bp-blue border-y border-r border-bp-border rounded-r-xl p-2.5">
                <div class="flex justify-between gap-2"><strong class="text-bp-text">2. ICU / เทคนิคการแพทย์ (Steel Frame)</strong><span class="font-mono text-[10px] text-blue-300">สูง 4.3 ม. พาด 18 ม.</span></div>
                <p class="text-bp-muted mt-1">โครงข้อแข็งเหล็กรองรับช่วงพาดกว้างและกริดเสาไม่สม่ำเสมอ</p>
              </div>
              <div class="bg-bp-card border-l-4 border-teal-400 border-y border-r border-bp-border rounded-r-xl p-2.5">
                <div class="flex justify-between gap-2"><strong class="text-bp-text">3. ที่พักบุคลากร 2 ชั้น (Light Steel)</strong><span class="font-mono text-[10px] text-teal-300">3.64 × 5.46 ม.</span></div>
                <p class="text-bp-muted mt-1">บ้านโครงเหล็กเบาเสริมเคเบิลไขว้ พื้นโครงถักปูไม้ ติดตั้งและรื้อถอนได้เร็ว</p>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 6,
        group: 'foundation',
        cam: { pos: [12, 7.5, 13], target: [0, 1.8, 0] },
        defaultLight: 'day',
        hudTitle: '3D Foundation Cutaway: C30 + HDPE + C40 + H-Beam',
        legend: [
          { color: '#1d6fe8', label: 'คาน H500×200×10×16 รองรับหอผู้ป่วย' },
          { color: '#60a5fa', label: 'ฐานรากแพ C40 (300 มม.) + เหล็ก 2 ชั้น' },
          { color: '#111827', label: 'แผ่นกันซึม HDPE (2 ผ้า 1 ฟิล์ม)' },
          { color: '#94a3b8', label: 'พื้น C30 (200 มม.) + เหล็ก Ø12@200' },
          { color: '#78350f', label: 'ชั้นดินบดอัดเดิม (≥60 kPa)' },
        ],
        pins: [
          { text: 'ฐานรากแพ C40 (300 มม.)', color: '#60a5fa', pos: [-2.5, 3.0, 0] },
          { text: 'คาน H500×200×10×16', color: '#38bdf8', pos: [2.6, 3.4, 0] },
          { text: 'HDPE (2 ผ้า 1 ฟิล์ม)', color: '#2dd4bf', pos: [0, 2.0, 3.6] },
        ],
        render: () => `
          <div class="space-y-3 slide-anim">
            <div>
              <span class="inline-block font-mono text-[11px] text-bp-cyan bg-bp-cyan/10 border border-bp-cyan/30 px-2.5 py-0.5 rounded-full mb-1">06 / การออกแบบฐานราก</span>
              <h2 class="text-xl font-bold text-bp-text">หน้าตัดฐานรากและระบบกันซึม 3 ชั้น</h2>
              <p class="text-xs text-bp-muted">เลื่อนแถบ <strong>แยกชั้นฐานราก</strong> มุมขวาล่างเพื่อดูตะแกรงเหล็กและชั้น HDPE</p>
            </div>
            <ul class="space-y-2 text-xs sm:text-sm">
              <li class="bg-bp-card border border-bp-border rounded-xl p-2.5">
                <strong class="text-bp-cyan">พื้นแข็งทั้งผืน:</strong> <span class="text-bp-muted">ใช้ลานจอดรถเดิม พื้นที่สีเขียวตรวจดิน <span class="font-mono text-bp-text">≥60 kPa</span> → เทพื้น <span class="font-mono text-bp-text">C30 หนา 200 มม.</span> เสริมเหล็ก <span class="font-mono text-bp-text">Ø12@200</span></span>
              </li>
              <li class="bg-bp-card border border-bp-border rounded-xl p-2.5">
                <strong class="text-bp-cyan">แผ่นกันซึม HDPE:</strong> <span class="text-bp-muted">ปูระบบ <span class="text-bp-text font-semibold">"2 ผ้า 1 ฟิล์ม"</span> แยกโครงสร้างเหนือดินจากน้ำใต้ดิน 100%</span>
              </li>
              <li class="bg-bp-card border border-bp-border rounded-xl p-2.5">
                <strong class="text-bp-cyan">โซนหอผู้ป่วย (เบา):</strong> <span class="text-bp-muted">วางบนคานเหล็ก <span class="font-mono text-bp-text">H500×200×10×16</span> บนพื้นแข็งได้เลย</span>
              </li>
              <li class="bg-bp-card border border-bp-border rounded-xl p-2.5">
                <strong class="text-bp-cyan">โซนเทคนิคการแพทย์ (แรงเสาสูง):</strong> <span class="text-bp-muted">เทฐานรากแพ <span class="font-mono text-bp-text">C40 หนา 300 มม.</span> เสริมเหล็กสองชั้นสองทิศทาง</span>
              </li>
            </ul>
          </div>
        `
      },
      {
        id: 7,
        group: 'site',
        cam: { pos: [44, 26, 40], target: [0, 1.2, 0] },
        defaultLight: 'day',
        hudTitle: '3D 12-Day Construction Timeline (Table 1)',
        legend: [
          { color: '#eab308', label: 'รถขุด & เครนยกประกอบ (Day 1–10)' },
          { color: '#111827', label: 'ปูแผ่นกันซึม HDPE (Day 3–4)' },
          { color: '#e2e8f0', label: 'ยกติดตั้งโมดูล 30 หอ (Day 5–12)' },
        ],
        pins: [],
        render: () => `
          <div class="space-y-2.5 slide-anim">
            <div>
              <span class="inline-block font-mono text-[11px] text-bp-cyan bg-bp-cyan/10 border border-bp-cyan/30 px-2.5 py-0.5 rounded-full mb-1">07 / ไทม์ไลน์ก่อสร้าง 12 วัน vs วิธีปกติ</span>
              <h2 class="text-xl font-bold text-bp-text">ลำดับงานก่อสร้างเร่งด่วน (Table 1)</h2>
              <p class="text-xs text-bp-muted">คลิกแต่ละวัน หรือกด <strong>▶ เล่น</strong> เพื่อดูลำดับก่อสร้างถึงคืนส่งมอบวันที่ 12</p>
            </div>
            <div class="space-y-1.5 text-xs">
              <button onclick="setTimelineDay(1)" class="w-full text-left bg-bp-card hover:bg-bp-panel border border-bp-border hover:border-bp-cyan rounded-xl p-2 transition cursor-pointer flex justify-between gap-2">
                <div><strong class="font-mono text-bp-cyan">26 ม.ค. (Day 1):</strong> ออกแบบ BIM / Tekla เสร็จพร้อมส่งหน้างาน</div>
              </button>
              <button onclick="setTimelineDay(2)" class="w-full text-left bg-bp-card hover:bg-bp-panel border border-bp-border hover:border-bp-cyan rounded-xl p-2 transition cursor-pointer flex justify-between gap-2">
                <div><strong class="font-mono text-bp-cyan">27 ม.ค. (Day 2):</strong> ปรับดิน ขุดร่อง ฝังท่อน้ำและไฟฟ้า</div>
                <span class="font-mono text-[10px] text-rose-300 shrink-0">ปกติ ~20 วัน</span>
              </button>
              <button onclick="setTimelineDay(4)" class="w-full text-left bg-bp-card hover:bg-bp-panel border border-bp-border hover:border-bp-cyan rounded-xl p-2 transition cursor-pointer flex justify-between gap-2">
                <div><strong class="font-mono text-bp-cyan">28 ม.ค. (Day 3–4):</strong> คานเบลีย์ + ปู HDPE 3 ชั้น + ที่พักบุคลากร</div>
                <span class="font-mono text-[10px] text-rose-300 shrink-0">ปกติ ~15 วัน</span>
              </button>
              <button onclick="setTimelineDay(8)" class="w-full text-left bg-bp-card hover:bg-bp-panel border border-bp-border hover:border-bp-cyan rounded-xl p-2 transition cursor-pointer flex justify-between gap-2">
                <div><strong class="font-mono text-bp-cyan">29 ม.ค.–1 ก.พ. (Day 5–8):</strong> ฐานรากแถบเสร็จ ยกตั้งตู้ 60% (รวม 65%)</div>
                <span class="font-mono text-[10px] text-rose-300 shrink-0">ปกติ 3–5 ปี</span>
              </button>
              <button onclick="setTimelineDay(12)" class="w-full text-left bg-bp-card hover:bg-bp-panel border border-bp-border hover:border-bp-cyan rounded-xl p-2 transition cursor-pointer flex justify-between gap-2">
                <div><strong class="font-mono text-bp-cyan">2–6 ก.พ. (Day 9–12):</strong> ติดตั้งครบ เปิดไฟตรวจรับและส่งมอบ</div>
                <span class="font-mono text-[10px] text-emerald-300 shrink-0">100%</span>
              </button>
            </div>
          </div>
        `
      },
      {
        id: 8,
        group: 'site',
        cam: { pos: [38, 22, 34], target: [0, 3, 0] },
        defaultLight: 'day',
        hudTitle: '3D Digital Twin: BIM + โดรน UAV สแกนพื้นที่',
        legend: [
          { color: '#f59e0b', label: 'โดรน UAV บินลาดตระเวนมุมสูง' },
          { color: '#38bdf8', label: 'เส้นสแกนวัดปริมาณงานดินบน Cloud' },
        ],
        pins: [
          { text: 'UAV สแกนวัดดินอัตโนมัติ', color: '#38bdf8', pos: [-8, 9.2, -5] },
          { text: 'BIM 3D Coordination', color: '#22d3ee', pos: [17.5, 4.2, -2] },
        ],
        render: () => `
          <div class="space-y-3.5 slide-anim">
            <div>
              <span class="inline-block font-mono text-[11px] text-bp-cyan bg-bp-cyan/10 border border-bp-cyan/30 px-2.5 py-0.5 rounded-full mb-1.5">08 / เทคโนโลยีดิจิทัล (BIM &amp; UAVs)</span>
              <h2 class="text-xl font-bold text-bp-text">BIM ประสานงานทั้งประเทศ + โดรนบน Cloud</h2>
            </div>
            <div class="bg-bp-card border border-bp-border rounded-xl p-3 space-y-1 text-xs sm:text-sm">
              <div class="font-mono text-xs font-bold text-bp-cyan">BIM Platform (Tekla + FEM)</div>
              <ul class="list-disc pl-4 text-bp-muted space-y-1">
                <li>นักออกแบบหลายร้อยคนทำงานร่วมกันบนแพลตฟอร์มเดียว</li>
                <li>จำลองผังและระบบท่อล่วงหน้า ลดปัญหาแบบชนกัน (Clash)</li>
                <li>ถอดแบบสั่งผลิตโรงงานอัตโนมัติ รันเลขยกประกอบเหมือนต่อบล็อกไม้</li>
              </ul>
            </div>
            <div class="bg-bp-card border border-bp-border rounded-xl p-3 space-y-1 text-xs sm:text-sm">
              <div class="font-mono text-xs font-bold text-amber-300">โดรน UAV + Cloud Computing</div>
              <ul class="list-disc pl-4 text-bp-muted space-y-1">
                <li>ถ่ายภาพไทม์แลปส์มุมสูง และวัดปริมาณงานดินอัตโนมัติบนคลาวด์</li>
                <li>ตรวจสอบความคืบหน้าและจัดการความปลอดภัยแบบเรียลไทม์</li>
              </ul>
            </div>
          </div>
        `
      },
      {
        id: 9,
        group: 'site',
        cam: { pos: [40, 19, 36], target: [0, 1.5, 0] },
        defaultLight: 'sunset',
        hudTitle: '3D Summary: ต้นแบบโรงพยาบาลฉุกเฉินยุคใหม่',
        legend: [
          { color: '#38bdf8', label: 'Off-site Modular เร็วขึ้น >50%' },
          { color: '#22c55e', label: 'ต่อยอดจาก รพ.เสี่ยวทังซาน (2003)' },
        ],
        pins: [
          { text: 'Off-site Modular เร็วขึ้น >50%', color: '#38bdf8', pos: [-4, 3.2, 0] },
          { text: 'มาตรฐานอาคารภัยพิบัติยุคใหม่', color: '#22c55e', pos: [17.5, 4.0, -2] },
        ],
        render: () => `
          <div class="space-y-3 slide-anim">
            <div>
              <span class="inline-block font-mono text-[11px] text-bp-cyan bg-bp-cyan/10 border border-bp-cyan/30 px-2.5 py-0.5 rounded-full mb-1">09 / แนวโน้มอุตสาหกรรม &amp; บทสรุป 5 ข้อ</span>
              <h2 class="text-xl font-bold text-bp-text">ทิศทางอุตสาหกรรมและบทเรียนสู่อนาคต</h2>
            </div>
            <div class="grid grid-cols-3 gap-2 text-xs">
              <div class="bg-bp-card border border-bp-border rounded-xl p-2.5">
                <div class="font-bold text-bp-cyan">1. Digitalization</div>
                <div class="text-[11px] text-bp-muted mt-0.5">Big Data, AI, 5G &amp; UAV "Air Brain"</div>
              </div>
              <div class="bg-bp-card border border-bp-border rounded-xl p-2.5">
                <div class="font-bold text-bp-cyan">2. Tech + Build</div>
                <div class="text-[11px] text-bp-muted mt-0.5">ผู้รับเหมาผสานบริษัทเทคโนโลยี</div>
              </div>
              <div class="bg-bp-card border border-bp-border rounded-xl p-2.5">
                <div class="font-bold text-bp-cyan">3. Off-site โตเร็ว</div>
                <div class="text-[11px] text-bp-muted mt-0.5">เร็วขึ้น &gt;50% ลดต้นทุน</div>
              </div>
            </div>
            <div class="bg-bp-card border border-bp-border rounded-xl p-3 text-xs">
              <div class="font-mono text-[11px] text-bp-cyan mb-1.5">บทสรุป 5 ประการ</div>
              <ol class="list-decimal pl-4 text-bp-muted space-y-1">
                <li><strong class="text-bp-text">BIM เป็นศูนย์กลาง:</strong> เชื่อมโยงข้อมูลและทีมออกแบบทุกฝ่าย</li>
                <li><strong class="text-bp-text">แบบ 3 มิติตั้งแต่เริ่มต้น:</strong> วางผังไซต์และระดับดินอย่างแม่นยำ</li>
                <li><strong class="text-bp-text">มาตรฐานการออกแบบ:</strong> เผื่อระบบท่อและการขนส่งล่วงหน้า</li>
                <li><strong class="text-bp-text">Off-site Game-changer:</strong> เพิ่มผลิตภาพด้วยการทำงานคู่ขนาน</li>
                <li><strong class="text-bp-text">ต่อยอดจาก รพ.เสี่ยวทังซาน (2003):</strong> สู่มาตรฐานโรงพยาบาลภัยพิบัติยุคใหม่</li>
              </ol>
            </div>
          </div>
        `
      }
    ];

    // =========================================================================
    // 2. CUSTOM VANILLA JS ORBIT CONTROLLER (ZERO EXTERNAL DEPENDENCIES)
    // =========================================================================
    class CustomOrbitController {
      constructor(camera, domElement) {
        this.camera = camera;
        this.domElement = domElement;
        this.target = new THREE.Vector3(0, 1, 0);
        this.spherical = new THREE.Spherical(54, Math.PI / 3, Math.PI / 4);
        this.goalSpherical = this.spherical.clone();
        this.goalTarget = this.target.clone();
        this.damping = 0.1;
        this.minDist = 6;
        this.maxDist = 120;
        this.minPhi = 0.08;
        this.maxPhi = Math.PI / 2 - 0.04;
        this.dragging = false;
        this.mode = 'orbit';
        this.lastX = 0;
        this.lastY = 0;
        this.pinchDist = 0;
        this._bind();
        this.update();
      }
      setPreset(pos, target) {
        this.goalTarget.set(target[0], target[1], target[2]);
        const off = new THREE.Vector3(pos[0], pos[1], pos[2]).sub(this.goalTarget);
        this.goalSpherical.setFromVector3(off);
        this.goalSpherical.phi = Math.max(this.minPhi, Math.min(this.maxPhi, this.goalSpherical.phi));
        this.goalSpherical.radius = Math.max(this.minDist, Math.min(this.maxDist, this.goalSpherical.radius));
      }
      _pan(dx, dy) {
        const f = this.spherical.radius * 0.0014;
        const fwd = new THREE.Vector3();
        this.camera.getWorldDirection(fwd);
        fwd.y = 0; fwd.normalize();
        const right = new THREE.Vector3().crossVectors(fwd, new THREE.Vector3(0, 1, 0)).normalize();
        this.goalTarget.addScaledVector(right, -dx * f);
        this.goalTarget.addScaledVector(fwd, dy * f);
      }
      _bind() {
        const el = this.domElement;
        el.addEventListener('contextmenu', e => e.preventDefault());
        el.addEventListener('mousedown', e => {
          this.dragging = true;
          this.mode = (e.button === 2 || e.shiftKey) ? 'pan' : 'orbit';
          this.lastX = e.clientX; this.lastY = e.clientY;
        });
        window.addEventListener('mousemove', e => {
          if (!this.dragging) return;
          const dx = e.clientX - this.lastX, dy = e.clientY - this.lastY;
          this.lastX = e.clientX; this.lastY = e.clientY;
          if (this.mode === 'orbit') {
            this.goalSpherical.theta -= dx * 0.0065;
            this.goalSpherical.phi = Math.max(this.minPhi, Math.min(this.maxPhi, this.goalSpherical.phi - dy * 0.0065));
          } else this._pan(dx, dy);
        });
        window.addEventListener('mouseup', () => { this.dragging = false; });
        el.addEventListener('wheel', e => {
          e.preventDefault();
          const s = e.deltaY > 0 ? 1.09 : 0.91;
          this.goalSpherical.radius = Math.max(this.minDist, Math.min(this.maxDist, this.goalSpherical.radius * s));
        }, { passive: false });
        el.addEventListener('touchstart', e => {
          if (e.touches.length === 1) {
            this.dragging = true; this.mode = 'orbit';
            this.lastX = e.touches[0].clientX; this.lastY = e.touches[0].clientY;
          } else if (e.touches.length === 2) {
            this.dragging = false;
            this.pinchDist = Math.hypot(e.touches[0].clientX - e.touches[1].clientX, e.touches[0].clientY - e.touches[1].clientY);
          }
        }, { passive: true });
        el.addEventListener('touchmove', e => {
          if (e.touches.length === 1 && this.dragging) {
            const dx = e.touches[0].clientX - this.lastX, dy = e.touches[0].clientY - this.lastY;
            this.lastX = e.touches[0].clientX; this.lastY = e.touches[0].clientY;
            this.goalSpherical.theta -= dx * 0.007;
            this.goalSpherical.phi = Math.max(this.minPhi, Math.min(this.maxPhi, this.goalSpherical.phi - dy * 0.007));
          } else if (e.touches.length === 2) {
            const d = Math.hypot(e.touches[0].clientX - e.touches[1].clientX, e.touches[0].clientY - e.touches[1].clientY);
            if (this.pinchDist > 0) {
              this.goalSpherical.radius = Math.max(this.minDist, Math.min(this.maxDist, this.goalSpherical.radius * (this.pinchDist / d)));
            }
            this.pinchDist = d;
          }
        }, { passive: true });
        el.addEventListener('touchend', () => { this.dragging = false; this.pinchDist = 0; });
      }
      update() {
        this.spherical.radius += (this.goalSpherical.radius - this.spherical.radius) * this.damping;
        this.spherical.phi += (this.goalSpherical.phi - this.spherical.phi) * this.damping;
        this.spherical.theta += (this.goalSpherical.theta - this.spherical.theta) * this.damping;
        this.target.lerp(this.goalTarget, this.damping);
        const off = new THREE.Vector3().setFromSpherical(this.spherical);
        this.camera.position.copy(this.target).add(off);
        this.camera.lookAt(this.target);
      }
    }

    // =========================================================================
    // 3. COMPACT SHARED PROCEDURAL TEXTURES (128x128 / 256x256)
    // =========================================================================
    const Tex = {};
    function createCompactTextures() {
      // 1. Sandwich Wall Panel (256x256)
      const c1 = document.createElement('canvas'); c1.width = c1.height = 256;
      const g1 = c1.getContext('2d');
      g1.fillStyle = '#eef2f6'; g1.fillRect(0, 0, 256, 256);
      for (let x = 0; x < 256; x += 12) {
        g1.fillStyle = 'rgba(148,163,184,0.22)'; g1.fillRect(x, 0, 4, 256);
      }
      g1.fillStyle = '#1d6fe8'; g1.fillRect(0, 185, 256, 18);
      g1.fillStyle = '#38bdf8'; g1.fillRect(0, 203, 256, 5);
      Tex.wall = new THREE.CanvasTexture(c1);
      Tex.wall.wrapS = Tex.wall.wrapT = THREE.RepeatWrapping;

      // 2. Concrete Slab (128x128)
      const c2 = document.createElement('canvas'); c2.width = c2.height = 128;
      const g2 = c2.getContext('2d');
      g2.fillStyle = '#b4bfcc'; g2.fillRect(0, 0, 128, 128);
      for (let i = 0; i < 600; i++) {
        g2.fillStyle = i % 2 ? 'rgba(255,255,255,0.22)' : 'rgba(71,85,105,0.18)';
        g2.fillRect(Math.random() * 128, Math.random() * 128, 2, 2);
      }
      g2.strokeStyle = 'rgba(71,85,105,0.35)'; g2.strokeRect(1, 1, 126, 126);
      Tex.concrete = new THREE.CanvasTexture(c2);
      Tex.concrete.wrapS = Tex.concrete.wrapT = THREE.RepeatWrapping;
      Tex.concrete.repeat.set(6, 4);

      // 3. Asphalt Road (128x128)
      const c3 = document.createElement('canvas'); c3.width = c3.height = 128;
      const g3 = c3.getContext('2d');
      g3.fillStyle = '#333c4a'; g3.fillRect(0, 0, 128, 128);
      g3.fillStyle = 'rgba(248,250,252,0.65)';
      g3.fillRect(62, 16, 4, 32); g3.fillRect(62, 80, 4, 32);
      Tex.asphalt = new THREE.CanvasTexture(c3);
      Tex.asphalt.wrapS = Tex.asphalt.wrapT = THREE.RepeatWrapping;
      Tex.asphalt.repeat.set(6, 6);

      // 4. HDPE Geomembrane (128x128)
      const c4 = document.createElement('canvas'); c4.width = c4.height = 128;
      const g4 = c4.getContext('2d');
      g4.fillStyle = '#181e27'; g4.fillRect(0, 0, 128, 128);
      g4.strokeStyle = '#2d3748'; g4.lineWidth = 2;
      g4.strokeRect(0, 0, 64, 64); g4.strokeRect(64, 64, 64, 64);
      Tex.hdpe = new THREE.CanvasTexture(c4);
      Tex.hdpe.wrapS = Tex.hdpe.wrapT = THREE.RepeatWrapping;
      Tex.hdpe.repeat.set(8, 8);

      // 5. Soil Strata (128x128)
      const c5 = document.createElement('canvas'); c5.width = c5.height = 128;
      const g5 = c5.getContext('2d');
      g5.fillStyle = '#6b4423'; g5.fillRect(0, 0, 128, 128);
      for (let y = 0; y < 128; y += 16) {
        g5.fillStyle = y % 32 ? 'rgba(138,90,48,0.45)' : 'rgba(65,38,18,0.45)';
        g5.fillRect(0, y, 128, 10);
      }
      Tex.soil = new THREE.CanvasTexture(c5);
      Tex.soil.wrapS = Tex.soil.wrapT = THREE.RepeatWrapping;
    }

    // =========================================================================
    // 4. THREE.JS HIGH-PERFORMANCE ENGINE (3 SHARED GROUPS + INSTANCEDMESH)
    // =========================================================================
    let scene, camera, renderer, controller, clock;
    let hemiLight, sunLight, fillLight;
    let siteGroup, moduleGroup, foundationGroup;
    let zoningOverlay, uavOverlay, cranesGroup;
    let wardInst, winInst, spineMesh, icuMesh, staffGroup;
    let tlExcavators, tlTrenches, tlHdpe;

    const trackedMats = [];
    const windowMats = [];
    const flowDots = [];
    const uavList = [];
    let moduleParts = [];
    let fndParts = [];

    let currentSlideIdx = 0;
    let shadowsEnabled = true;
    let layerLabelsEnabled = true;
    let currentLight = 'day';
    let currentView = 'pbr';

    let modExplode = 0, modExplodeTarget = 0;
    let fndExplode = 0, fndExplodeTarget = 0;
    let hoveredPart = null;

    const tl = { day: 12, playing: false, timer: 0 };
    let fpsFrames = 0, fpsLast = performance.now();

    function trackMat(mat, isOuter = false) {
      mat.userData.origColor = mat.color ? mat.color.clone() : null;
      mat.userData.origOpacity = mat.opacity;
      mat.userData.origTransparent = mat.transparent;
      mat.userData.isOuter = isOuter;
      trackedMats.push(mat);
      return mat;
    }

    function resizeRenderer() {
      const wrap = document.getElementById('viewport-wrap');
      if (!wrap || !renderer || !camera) return;
      const w = Math.max(wrap.clientWidth, 300);
      const h = Math.max(wrap.clientHeight, 300);
      camera.aspect = w / h;
      camera.updateProjectionMatrix();
      renderer.setSize(w, h, false);
      renderer.domElement.style.width = '100%';
      renderer.domElement.style.height = '100%';
    }

    function initThree() {
      const container = document.getElementById('canvas-container');
      const wrap = document.getElementById('viewport-wrap');
      clock = new THREE.Clock();

      scene = new THREE.Scene();
      scene.background = new THREE.Color(0x93c5fd);
      scene.fog = new THREE.Fog(0xbae6fd, 65, 190);

      const w = Math.max(wrap.clientWidth, 300);
      const h = Math.max(wrap.clientHeight, 300);
      camera = new THREE.PerspectiveCamera(42, w / h, 0.3, 300);

      renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.25));
      renderer.shadowMap.enabled = true;
      renderer.shadowMap.type = THREE.PCFShadowMap;
      container.appendChild(renderer.domElement);

      // 3-Point Architectural Lighting (Lightweight & Bright)
      hemiLight = new THREE.HemisphereLight(0xe0f2fe, 0x64748b, 1.05);
      scene.add(hemiLight);

      sunLight = new THREE.DirectionalLight(0xfffbeb, 1.15);
      sunLight.position.set(38, 52, 32);
      sunLight.castShadow = true;
      sunLight.shadow.mapSize.width = 1024;
      sunLight.shadow.mapSize.height = 1024;
      sunLight.shadow.camera.near = 8;
      sunLight.shadow.camera.far = 140;
      const d = 38;
      sunLight.shadow.camera.left = -d;
      sunLight.shadow.camera.right = d;
      sunLight.shadow.camera.top = d;
      sunLight.shadow.camera.bottom = -d;
      sunLight.shadow.bias = -0.0008;
      scene.add(sunLight);

      fillLight = new THREE.DirectionalLight(0x93c5fd, 0.4);
      fillLight.position.set(-35, 22, -28);
      scene.add(fillLight);

      controller = new CustomOrbitController(camera, renderer.domElement);
      createCompactTextures();

      // Build ONLY 3 Shared Groups (Never recreated on slide switch)
      buildSiteGroup();
      buildModuleGroup();
      buildFoundationGroup();

      resizeRenderer();
      if (typeof ResizeObserver !== 'undefined') {
        new ResizeObserver(() => resizeRenderer()).observe(wrap);
      }
      window.addEventListener('resize', resizeRenderer);
    }

    // -------------------------------------------------------------------------
    // GROUP 1: FULL SITE MASTERPLAN (Slides 1-4, 7-9 — InstancedMesh 60 FPS)
    // -------------------------------------------------------------------------
    function buildSiteGroup() {
      siteGroup = new THREE.Group();
      const dummy = new THREE.Object3D();

      // 1. Surrounding Terrain, Lake & Existing 300mm Hardened Concrete Pad
      const terrain = new THREE.Mesh(
        new THREE.PlaneGeometry(240, 240),
        trackMat(new THREE.MeshLambertMaterial({ color: 0x7c8b6f }))
      );
      terrain.rotation.x = -Math.PI / 2;
      terrain.position.y = -0.18;
      terrain.receiveShadow = true;
      siteGroup.add(terrain);

      // Nearby Wuhan Lake (Northwest backdrop)
      const lake = new THREE.Mesh(
        new THREE.PlaneGeometry(95, 55),
        trackMat(new THREE.MeshPhongMaterial({ color: 0x3b82f6, shininess: 85 }))
      );
      lake.rotation.x = -Math.PI / 2;
      lake.position.set(-56, -0.12, -56);
      siteGroup.add(lake);

      // 300mm Hardened Concrete Site Base (MWGs Parking Lot)
      const sitePad = new THREE.Mesh(
        new THREE.BoxGeometry(56, 0.24, 42),
        trackMat(new THREE.MeshLambertMaterial({ map: Tex.concrete, color: 0xd1d9e4 }))
      );
      sitePad.position.set(1, -0.08, 1.5);
      sitePad.receiveShadow = true;
      siteGroup.add(sitePad);

      // Perimeter Asphalt Roads (Qiangjun Rd & Site Access)
      const roadMat = trackMat(new THREE.MeshLambertMaterial({ map: Tex.asphalt }));
      const roadS = new THREE.Mesh(new THREE.BoxGeometry(115, 0.12, 5.4), roadMat);
      roadS.position.set(0, -0.1, 24.5); roadS.receiveShadow = true;
      const roadE = new THREE.Mesh(new THREE.BoxGeometry(5.4, 0.12, 85), roadMat);
      roadE.position.set(31.5, -0.1, 0); roadE.receiveShadow = true;
      const roadW = new THREE.Mesh(new THREE.BoxGeometry(4.4, 0.12, 85), roadMat);
      roadW.position.set(-29.5, -0.1, 0); roadW.receiveShadow = true;
      siteGroup.add(roadS, roadE, roadW);

      // 2. Surrounding Wuhan Residential High-Rise Skyline (1 InstancedMesh = 1 Draw Call)
      const cityMat = trackMat(new THREE.MeshLambertMaterial({ color: 0x94a3b8 }), true);
      const cityInst = new THREE.InstancedMesh(new THREE.BoxGeometry(1, 1, 1), cityMat, 32);
      for (let i = 0; i < 32; i++) {
        const ang = (i / 32) * Math.PI * 2;
        const rad = 60 + (i % 4) * 9;
        const h = 14 + (i % 5) * 6;
        const bw = 5.5 + (i % 3) * 1.5;
        dummy.position.set(Math.cos(ang) * rad, h / 2 - 0.18, Math.sin(ang) * rad);
        dummy.scale.set(bw, h, bw * 0.75);
        dummy.rotation.set(0, ang, 0);
        dummy.updateMatrix();
        cityInst.setMatrixAt(i, dummy.matrix);
      }
      cityInst.instanceMatrix.needsUpdate = true;
      siteGroup.add(cityInst);

      // 3. HDPE Waterproof Geomembrane Layer (Timeline Day 3+ & Slide 4)
      tlHdpe = new THREE.Mesh(
        new THREE.BoxGeometry(36, 0.06, 21),
        trackMat(new THREE.MeshLambertMaterial({ map: Tex.hdpe }))
      );
      tlHdpe.position.set(-4, 0.07, 0);
      tlHdpe.receiveShadow = true;
      tlHdpe.visible = false;
      siteGroup.add(tlHdpe);

      // 4. Fishbone Isolation Wards: 30 Modular Wings (15 North + 15 South)
      const wallMat = trackMat(new THREE.MeshLambertMaterial({ map: Tex.wall }), true);
      const winMat = trackMat(new THREE.MeshLambertMaterial({
        color: 0x0f2942,
        emissive: new THREE.Color(0x000000)
      }));
      windowMats.push(winMat);

      wardInst = new THREE.InstancedMesh(new THREE.BoxGeometry(1.25, 1.85, 7.6), wallMat, 30);
      wardInst.castShadow = true;
      wardInst.receiveShadow = true;

      winInst = new THREE.InstancedMesh(new THREE.BoxGeometry(1.31, 0.44, 6.8), winMat, 30);

      let wIdx = 0;
      for (let i = 0; i < 15; i++) {
        const wx = -18 + i * 2.0;
        [-5.3, 5.3].forEach(wz => {
          dummy.position.set(wx, 1.04, wz);
          dummy.scale.set(1, 1, 1);
          dummy.rotation.set(0, 0, 0);
          dummy.updateMatrix();
          wardInst.setMatrixAt(wIdx, dummy.matrix);

          dummy.position.set(wx, 1.25, wz);
          dummy.updateMatrix();
          winInst.setMatrixAt(wIdx, dummy.matrix);
          wIdx++;
        });
      }
      wardInst.instanceMatrix.needsUpdate = true;
      winInst.instanceMatrix.needsUpdate = true;
      siteGroup.add(wardInst, winInst);

      // 5. Central Axis Spine (Medical Staff Clean Corridor)
      spineMesh = new THREE.Group();
      const spineBody = new THREE.Mesh(new THREE.BoxGeometry(30.6, 2.0, 2.8), wallMat);
      spineBody.position.set(-4, 1.12, 0);
      spineBody.castShadow = true;
      spineBody.receiveShadow = true;
      const spineTrim = new THREE.Mesh(
        new THREE.BoxGeometry(30.8, 0.16, 3.0),
        trackMat(new THREE.MeshLambertMaterial({ color: 0x1d6fe8 }))
      );
      spineTrim.position.set(-4, 2.16, 0);
      spineMesh.add(spineBody, spineTrim);
      siteGroup.add(spineMesh);

      // 6. Medical Technology & ICU Building (Steel Frame, 4.3m High)
      icuMesh = new THREE.Group();
      const icuBody = new THREE.Mesh(
        new THREE.BoxGeometry(10.5, 3.3, 12.2),
        trackMat(new THREE.MeshLambertMaterial({ map: Tex.wall, color: 0xe0f2fe }), true)
      );
      icuBody.position.set(17.5, 1.77, -2);
      icuBody.castShadow = true;
      icuBody.receiveShadow = true;
      const icuRoof = new THREE.Mesh(
        new THREE.BoxGeometry(10.8, 0.25, 12.5),
        trackMat(new THREE.MeshPhongMaterial({ color: 0x1d6fe8, shininess: 60 }))
      );
      icuRoof.position.set(17.5, 3.52, -2);
      const icuWin = new THREE.Mesh(new THREE.BoxGeometry(10.62, 0.85, 11.4), winMat);
      icuWin.position.set(17.5, 2.25, -2);
      icuMesh.add(icuBody, icuRoof, icuWin);
      siteGroup.add(icuMesh);

      // 7. Medical Staff 2-Story Portable Board Accommodation Area
      staffGroup = new THREE.Group();
      const staffMat = trackMat(new THREE.MeshLambertMaterial({ color: 0x99f6e4 }), true);
      const staffRoofMat = trackMat(new THREE.MeshLambertMaterial({ color: 0x0f766e }));
      [-13.5, -5.0, 3.5].forEach(sx => {
        const blk = new THREE.Mesh(new THREE.BoxGeometry(6.8, 3.2, 4.4), staffMat);
        blk.position.set(sx, 1.72, 13.5);
        blk.castShadow = true;
        blk.receiveShadow = true;
        const rf = new THREE.Mesh(new THREE.BoxGeometry(7.0, 0.18, 4.6), staffRoofMat);
        rf.position.set(sx, 3.4, 13.5);
        const w1 = new THREE.Mesh(new THREE.BoxGeometry(6.2, 0.45, 4.48), winMat);
        w1.position.set(sx, 1.15, 13.5);
        const w2 = new THREE.Mesh(new THREE.BoxGeometry(6.2, 0.45, 4.48), winMat);
        w2.position.set(sx, 2.45, 13.5);
        staffGroup.add(blk, rf, w1, w2);
      });
      siteGroup.add(staffGroup);

      // 8. Supporting Utilities: Liquid Oxygen Tanks & Sewage Treatment Station
      const utilGroup = new THREE.Group();
      const tankMat = trackMat(new THREE.MeshPhongMaterial({ color: 0xf59e0b, shininess: 70 }));
      [-15, -13, -11].forEach(tx => {
        const tank = new THREE.Mesh(new THREE.CylinderGeometry(0.65, 0.65, 3.0, 12), tankMat);
        tank.position.set(tx, 1.62, -13.5);
        tank.castShadow = true;
        utilGroup.add(tank);
      });
      const sewBox = new THREE.Mesh(
        new THREE.BoxGeometry(9.0, 1.9, 4.2),
        trackMat(new THREE.MeshLambertMaterial({ color: 0x334155 }))
      );
      sewBox.position.set(-2.5, 1.07, -14.0);
      sewBox.castShadow = true;
      utilGroup.add(sewBox);
      siteGroup.add(utilGroup);

      // 9. Mobile Construction Cranes (Slides 1, 2 & Timeline Day 5-10)
      cranesGroup = new THREE.Group();
      const craneYel = trackMat(new THREE.MeshLambertMaterial({ color: 0xeab308 }));
      const craneDark = trackMat(new THREE.MeshLambertMaterial({ color: 0x1e293b }));
      [
        [-21, -11, 0.55],
        [4, -12, -0.45],
        [-19, 10, 2.35],
        [14, 10, -2.25]
      ].forEach(([cx, cz, rot]) => {
        const cr = new THREE.Group();
        const base = new THREE.Mesh(new THREE.BoxGeometry(2.4, 0.9, 1.6), craneDark);
        base.position.y = 0.55;
        const cab = new THREE.Mesh(new THREE.BoxGeometry(1.5, 1.1, 1.3), craneYel);
        cab.position.y = 1.5;
        const boom = new THREE.Mesh(new THREE.BoxGeometry(0.45, 13.5, 0.45), craneYel);
        boom.position.set(0, 7.2, 3.8);
        boom.rotation.x = 0.52;
        cr.add(base, cab, boom);
        cr.position.set(cx, 0, cz);
        cr.rotation.y = rot;
        cranesGroup.add(cr);
      });
      siteGroup.add(cranesGroup);

      // 10. Timeline-Only Layers: Excavators (Day 1-2) & Pipeline Trenches (Day 2-3)
      tlExcavators = new THREE.Group();
      [[-14, -4], [-6, 2], [2, -5], [8, 4], [-10, 6]].forEach(([ex, ez], idx) => {
        const exc = new THREE.Group();
        const track = new THREE.Mesh(new THREE.BoxGeometry(2.0, 0.45, 1.4), craneDark);
        track.position.y = 0.34;
        const body = new THREE.Mesh(new THREE.BoxGeometry(1.5, 0.9, 1.1), craneYel);
        body.position.y = 0.95;
        const arm = new THREE.Mesh(new THREE.BoxGeometry(0.28, 2.4, 0.28), craneYel);
        arm.position.set(1.2, 1.5, 0);
        arm.rotation.z = -0.75;
        exc.add(track, body, arm);
        exc.position.set(ex, 0, ez);
        exc.rotation.y = idx * 1.1;
        tlExcavators.add(exc);
      });
      tlExcavators.visible = false;
      siteGroup.add(tlExcavators);

      tlTrenches = new THREE.Group();
      const trenchMat = trackMat(new THREE.MeshLambertMaterial({ color: 0x451a03 }));
      const utilPipeMat = trackMat(new THREE.MeshLambertMaterial({ color: 0x38bdf8 }));
      [-5.3, 0, 5.3].forEach(tz => {
        const tr = new THREE.Mesh(new THREE.BoxGeometry(31, 0.08, 0.85), trenchMat);
        tr.position.set(-4, 0.07, tz);
        const pp = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 30, 8), utilPipeMat);
        pp.rotation.z = Math.PI / 2;
        pp.position.set(-4, 0.18, tz);
        tlTrenches.add(tr, pp);
      });
      tlTrenches.visible = false;
      siteGroup.add(tlTrenches);

      // 11. Slide 4 Overlay: Three Zones & Two Channels + Animated Flow Dots
      zoningOverlay = new THREE.Group();
      flowDots.length = 0;

      const addZoneStrip = (w, d, x, z, color) => {
        const m = new THREE.Mesh(
          new THREE.PlaneGeometry(w, d),
          new THREE.MeshBasicMaterial({ color, transparent: true, opacity: 0.36, side: THREE.DoubleSide })
        );
        m.rotation.x = -Math.PI / 2;
        m.position.set(x, 0.16, z);
        zoningOverlay.add(m);
      };
      // Clean Zone (Central Spine), Semi-Contaminated (Buffer), Contaminated (Outer Patient Path)
      addZoneStrip(32, 3.2, -4, 0, 0x22c55e);
      addZoneStrip(32, 1.8, -4, -2.5, 0xf59e0b);
      addZoneStrip(32, 1.8, -4, 2.5, 0xf59e0b);
      addZoneStrip(32, 2.0, -4, -9.8, 0xef4444);
      addZoneStrip(32, 2.0, -4, 9.8, 0xef4444);

      const dotGeo = new THREE.SphereGeometry(0.32, 8, 8);
      const cleanDotMat = new THREE.MeshBasicMaterial({ color: 0x4ade80 });
      const patDotMat = new THREE.MeshBasicMaterial({ color: 0xf87171 });
      for (let i = 0; i < 6; i++) {
        const x0 = -18 + i * 4.8;
        const dClean = new THREE.Mesh(dotGeo, cleanDotMat);
        dClean.position.set(x0, 2.55, 0);
        zoningOverlay.add(dClean);
        flowDots.push({ mesh: dClean, speed: 4.2 });

        const dPatN = new THREE.Mesh(dotGeo, patDotMat);
        dPatN.position.set(x0, 0.65, -9.8);
        zoningOverlay.add(dPatN);
        flowDots.push({ mesh: dPatN, speed: -3.2 });

        const dPatS = new THREE.Mesh(dotGeo, patDotMat);
        dPatS.position.set(x0, 0.65, 9.8);
        zoningOverlay.add(dPatS);
        flowDots.push({ mesh: dPatS, speed: -3.2 });
      }
      zoningOverlay.visible = false;
      siteGroup.add(zoningOverlay);

      // 12. Slide 8 Overlay: Orbiting UAV Drones + Cloud Scan Cones
      uavOverlay = new THREE.Group();
      uavList.length = 0;
      const droneBodyMat = new THREE.MeshLambertMaterial({ color: 0xf59e0b });
      const scanConeMat = new THREE.MeshBasicMaterial({
        color: 0x38bdf8,
        transparent: true,
        opacity: 0.22,
        side: THREE.DoubleSide,
        depthWrite: false
      });

      [
        { r: 16, h: 10.5, s: 0.45, off: 0 },
        { r: 22, h: 12.2, s: -0.35, off: 2.1 },
        { r: 12, h: 9.0, s: 0.55, off: 4.2 }
      ].forEach(cfg => {
        const g = new THREE.Group();
        const core = new THREE.Mesh(new THREE.BoxGeometry(1.1, 0.28, 1.1), droneBodyMat);
        const arm1 = new THREE.Mesh(new THREE.BoxGeometry(2.4, 0.1, 0.14), craneDark);
        const arm2 = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.1, 2.4), craneDark);
        const cone = new THREE.Mesh(new THREE.ConeGeometry(3.8, cfg.h - 1.2, 16, 1, true), scanConeMat);
        cone.position.y = -(cfg.h - 1.2) / 2;
        g.add(core, arm1, arm2, cone);
        uavOverlay.add(g);
        uavList.push({ group: g, r: cfg.r, h: cfg.h, s: cfg.s, off: cfg.off });
      });
      uavOverlay.visible = false;
      siteGroup.add(uavOverlay);

      scene.add(siteGroup);
    }

    // -------------------------------------------------------------------------
    // GROUP 2: NURSING WARD MODULE CUTAWAY (Slide 5 — 6 Separable Parts)
    // -------------------------------------------------------------------------
    function buildModuleGroup() {
      moduleGroup = new THREE.Group();
      moduleParts = [];
      const addP = (mesh, base, dir, meta) => {
        mesh.position.set(...base);
        moduleGroup.add(mesh);
        moduleParts.push({ mesh, base, dir, ...meta });
      };

      const makeWallMat = () => trackMat(new THREE.MeshLambertMaterial({ map: Tex.wall }), true);
      const steelMat = trackMat(new THREE.MeshPhongMaterial({ color: 0x1d6fe8, shininess: 70 }));
      const floorMat = trackMat(new THREE.MeshLambertMaterial({ map: Tex.concrete, color: 0xe2e8f0 }));

      // 6. Floor Frame + Embedded Pipes
      const floorGrp = new THREE.Group();
      const floor = new THREE.Mesh(new THREE.BoxGeometry(8.4, 0.24, 6.0), floorMat);
      floor.receiveShadow = true;
      floorGrp.add(floor);
      const pipeMat = trackMat(new THREE.MeshLambertMaterial({ color: 0x38bdf8 }));
      [-1.8, 1.8].forEach(pz => {
        const pipe = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.06, 7.6, 8), pipeMat);
        pipe.rotation.z = Math.PI / 2;
        pipe.position.set(0, -0.14, pz);
        floorGrp.add(pipe);
      });
      addP(floorGrp, [0, 0.12, 0], [0, -1.2, 0], {
        id: 'mod-6', num: 6, side: 'right', color: '#94a3b8',
        anchorLocal: [4.2, 0, 0],
        title: 'โครงพื้นเหล็ก + งานท่อย่อยฝังสำเร็จรูป',
        spec: 'Floor Frame ฝังท่อประปา-ไฟฟ้าจากโรงงาน ลดงานหน้าไซต์'
      });

      // 2. Cold-formed Steel Columns & Beams (InstancedMesh)
      const colInst = new THREE.InstancedMesh(new THREE.BoxGeometry(0.18, 2.9, 0.18), steelMat, 8);
      const dummy = new THREE.Object3D();
      [[-4.1, -2.9], [4.1, -2.9], [-4.1, 2.9], [4.1, 2.9], [-1.3, -2.9], [1.3, -2.9], [-1.3, 2.9], [1.3, 2.9]].forEach(([x, z], i) => {
        dummy.position.set(x, 1.55, z); dummy.updateMatrix();
        colInst.setMatrixAt(i, dummy.matrix);
      });
      addP(colInst, [0, 0, 0], [0, 0.85, 0], {
        id: 'mod-2', num: 2, side: 'right', color: '#1d6fe8',
        anchorLocal: [4.1, 2.6, 2.9],
        title: 'โครงเสา-คานเหล็กขึ้นรูปเย็น',
        spec: 'เชื่อมโครงหลัก 6 ด้าน ระยะ 500–1200 มม. ซ้อนได้สูงสุด 3 ชั้น'
      });

      // 4. Center Green Buffer Room & Negative Pressure System
      const center = new THREE.Group();
      const buf = new THREE.Mesh(new THREE.BoxGeometry(2.5, 0.1, 2.8), trackMat(new THREE.MeshLambertMaterial({ color: 0x22c55e })));
      buf.position.set(0, 0.28, -1.5);
      center.add(buf);
      const pMat = trackMat(new THREE.MeshLambertMaterial({ color: 0xdcfce7 }));
      [-1.3, 1.3].forEach(px => {
        const p = new THREE.Mesh(new THREE.BoxGeometry(0.1, 2.5, 5.8), pMat);
        p.position.set(px, 1.54, 0); center.add(p);
      });
      const mid = new THREE.Mesh(new THREE.BoxGeometry(2.6, 2.5, 0.1), pMat);
      mid.position.set(0, 1.54, 0); center.add(mid);
      addP(center, [0, 0, 0], [0, 1.65, -0.4], {
        id: 'mod-4', num: 4, side: 'left', color: '#22c55e',
        anchorLocal: [-1.3, 1.8, -1.5],
        title: 'ห้อง Buffer Room & ระบบความดันลบ',
        spec: 'ห้องปรับความดันพร้อมกระจกสังเกตการณ์และช่องส่งเวชภัณฑ์'
      });

      // 5. Isolation Ward (2 Beds/Side) + Washroom
      const bedInst = new THREE.InstancedMesh(new THREE.BoxGeometry(1.75, 0.45, 0.9), trackMat(new THREE.MeshLambertMaterial({ color: 0x38bdf8 })), 4);
      [[-2.7, -1.4], [-2.7, 1.2], [2.7, -1.4], [2.7, 1.2]].forEach(([bx, bz], i) => {
        dummy.position.set(bx, 0.48, bz); dummy.updateMatrix();
        bedInst.setMatrixAt(i, dummy.matrix);
      });
      addP(bedInst, [0, 0, 0], [0, 0.35, 1.2], {
        id: 'mod-5', num: 5, side: 'left', color: '#38bdf8',
        anchorLocal: [-2.7, 0.7, 1.2],
        title: 'หอผู้ป่วยแยกกัก (2 เตียง) + ห้องน้ำ',
        spec: 'โมดูลมาตรฐาน 3×6×2.9 ม. และ 2×6×2.9 ม. แยกทางเข้าผู้ป่วย'
      });

      // 3. Outer Sandwich Composite Walls (Left, Right, Back)
      const wallGrp = new THREE.Group();
      const wMat = makeWallMat();
      const wL = new THREE.Mesh(new THREE.BoxGeometry(0.14, 2.8, 5.9), wMat); wL.position.set(-4.15, 1.64, 0); wL.castShadow = true;
      const wR = new THREE.Mesh(new THREE.BoxGeometry(0.14, 2.8, 5.9), wMat); wR.position.set(4.15, 1.64, 0); wR.castShadow = true;
      const wB = new THREE.Mesh(new THREE.BoxGeometry(8.3, 2.8, 0.14), wMat); wB.position.set(0, 1.64, -2.95); wB.castShadow = true;
      wallGrp.add(wL, wR, wB);
      addP(wallGrp, [0, 0, 0], [0, 0.25, -2.2], {
        id: 'mod-3', num: 3, side: 'right', color: '#e2e8f0',
        anchorLocal: [4.15, 1.64, -2.2],
        title: 'ผนังแซนด์วิชเหล็กเคลือบสี + ฉนวนใยแก้ว',
        spec: 'Color Steel Composite Panel ถอด-ต่อขยายพื้นที่ได้อิสระ'
      });

      // 1. Waterproof Insulated Roof Panel
      const roof = new THREE.Mesh(new THREE.BoxGeometry(8.5, 0.24, 6.1), makeWallMat());
      roof.castShadow = true;
      addP(roof, [0, 3.12, 0], [0, 3.0, 0], {
        id: 'mod-1', num: 1, side: 'left', color: '#38bdf8',
        anchorLocal: [-4.2, 0, 0],
        title: 'หลังคากันซึม + ฉนวนความร้อน',
        spec: 'Roof Panel ซ่อนท่อระบายน้ำ 4 มุม กันความร้อนและน้ำฝน'
      });

      moduleGroup.visible = false;
      scene.add(moduleGroup);
    }

    // -------------------------------------------------------------------------
    // GROUP 3: FOUNDATION CUTAWAY (Slide 6 — 7 Separable Vertical Layers)
    // -------------------------------------------------------------------------
    function buildFoundationGroup() {
      foundationGroup = new THREE.Group();
      fndParts = [];
      const addL = (mesh, baseY, offset, meta) => {
        mesh.position.y = baseY;
        foundationGroup.add(mesh);
        fndParts.push({ mesh, baseY, offset, ...meta });
      };

      // 7. Compacted Soil / Sand-Gravel Cushion (>= 60 kPa)
      const soil = new THREE.Mesh(new THREE.BoxGeometry(10, 1.1, 7), trackMat(new THREE.MeshLambertMaterial({ map: Tex.soil })));
      soil.receiveShadow = true;
      addL(soil, 0.55, -1.6, {
        id: 'fnd-7', num: 7, side: 'right', color: '#92400e',
        anchorLocal: [5.0, 0, 0],
        title: 'ชั้นดินเดิมอัดแน่น / ทราย-หินคลุก (≥ 60 kPa)',
        spec: 'ตรวจสอบกำลังรับน้ำหนักดินหรือเปลี่ยนชั้นรองพื้น'
      });

      // 6. 200mm C30 Hardened Concrete Layer
      const c30 = new THREE.Mesh(new THREE.BoxGeometry(10, 0.48, 7), trackMat(new THREE.MeshLambertMaterial({ map: Tex.concrete })));
      c30.castShadow = true; c30.receiveShadow = true;
      addL(c30, 1.35, -0.7, {
        id: 'fnd-6', num: 6, side: 'left', color: '#cbd5e1',
        anchorLocal: [-5.0, 0, 0],
        title: 'พื้นคอนกรีตเสริมความแข็งแรง C30 (หนา 200 มม.)',
        spec: 'เทคลุมทั่วไซต์พร้อมเหล็กตะแกรง Ø12@200'
      });

      // 5. HDPE Impermeable Geomembrane (2 Cloth, 1 Film)
      const hdpe = new THREE.Mesh(new THREE.BoxGeometry(10.2, 0.14, 7.2), trackMat(new THREE.MeshLambertMaterial({ map: Tex.hdpe })));
      addL(hdpe, 1.68, 0.25, {
        id: 'fnd-5', num: 5, side: 'right', color: '#2dd4bf',
        anchorLocal: [5.1, 0, 0],
        title: 'แผ่นเมมเบรนกันซึม HDPE (2 ผ้า 1 ฟิล์ม)',
        spec: 'มาตรฐานหลุมฝังกลบ แยกอาคารจากดินและน้ำใต้ดิน 100%'
      });

      // 4. Double Bi-directional Rebar Ø12@200 (Separate Layer!)
      const rebarInst = new THREE.InstancedMesh(new THREE.BoxGeometry(1, 0.05, 0.05), trackMat(new THREE.MeshLambertMaterial({ color: 0xd97706 })), 32);
      const dummy = new THREE.Object3D();
      let rIdx = 0;
      [-0.14, 0.14].forEach(ly => {
        for (let i = 0; i < 9; i++) {
          dummy.position.set(-2.5, ly, -3 + i * 0.75); dummy.scale.set(4.5, 1, 1); dummy.rotation.set(0, 0, 0); dummy.updateMatrix();
          rebarInst.setMatrixAt(rIdx++, dummy.matrix);
        }
        for (let j = 0; j < 7; j++) {
          dummy.position.set(-4.6 + j * 0.7, ly + 0.04, 0); dummy.scale.set(6.4, 1, 1); dummy.rotation.set(0, Math.PI / 2, 0); dummy.updateMatrix();
          rebarInst.setMatrixAt(rIdx++, dummy.matrix);
        }
      });
      addL(rebarInst, 2.08, 1.25, {
        id: 'fnd-4', num: 4, side: 'left', color: '#f59e0b',
        anchorLocal: [-4.8, 0, 0],
        title: 'ตะแกรงเหล็กเสริม Ø12@200 (2 ชั้น สองทิศทาง)',
        spec: 'Double Bi-directional Rebar เสริมกำลังฐานรากแพ'
      });

      // 3. 300mm C40 Laminated Flat Raft Foundation
      const c40 = new THREE.Mesh(
        new THREE.BoxGeometry(4.8, 0.62, 6.8),
        trackMat(new THREE.MeshLambertMaterial({ color: 0x60a5fa, transparent: true, opacity: 0.68 }))
      );
      c40.position.x = -2.5;
      addL(c40, 2.12, 2.35, {
        id: 'fnd-3', num: 3, side: 'left', color: '#60a5fa',
        anchorLocal: [-2.4, 0, 0],
        title: 'ฐานรากแพคอนกรีตเสริมเหล็ก C40 (หนา 300 มม.)',
        spec: 'Laminated Flat Raft โซนเทคนิคการแพทย์ รับแรงเสาสูง'
      });

      // 2. H500x200x10x16 Steel Beams & Bar Support
      const hInst = new THREE.InstancedMesh(new THREE.BoxGeometry(0.36, 0.62, 6.4), trackMat(new THREE.MeshPhongMaterial({ color: 0x1d6fe8, shininess: 70 })), 3);
      [0.8, 2.8, 4.4].forEach((hx, i) => {
        dummy.position.set(hx, 0, 0); dummy.scale.set(1, 1, 1); dummy.rotation.set(0, 0, 0); dummy.updateMatrix();
        hInst.setMatrixAt(i, dummy.matrix);
      });
      hInst.castShadow = true;
      addL(hInst, 2.12, 3.35, {
        id: 'fnd-2', num: 2, side: 'right', color: '#38bdf8',
        anchorLocal: [4.5, 0, 0],
        title: 'คานรองรับ H500×200×10×16 & Bar Support',
        spec: 'คานเหล็กรูปพรรณและค้ำยัน วางบนพื้นแข็งโซนหอผู้ป่วย'
      });

      // 1. Modular Ward Floor Resting on H-Beams
      const wardBase = new THREE.Mesh(new THREE.BoxGeometry(4.6, 0.52, 6.6), trackMat(new THREE.MeshLambertMaterial({ map: Tex.wall }), true));
      wardBase.position.x = 2.6; wardBase.castShadow = true;
      addL(wardBase, 2.75, 4.55, {
        id: 'fnd-1', num: 1, side: 'right', color: '#f0f9ff',
        anchorLocal: [2.3, 0, 0],
        title: 'พื้นหอผู้ป่วยโมดูลาร์ (Ward Floor)',
        spec: 'โครงพื้นหอผู้ป่วยน้ำหนักเบา ถ่ายแรงลงคานรองรับ'
      });

      foundationGroup.visible = false;
      scene.add(foundationGroup);
    }

    // =========================================================================
    // 5. LIGHTING, VIEW MODES, SHADOW TOGGLE & DYNAMIC LAYER CALLOUTS
    // =========================================================================
    // 5. LIGHTING, VIEW MODES, SHADOW TOGGLE & INTERACTIVES
    // =========================================================================
    window.setLightingMode = function(mode) {
      currentLight = mode;
      document.querySelectorAll('.light-btn').forEach(btn => {
        const a = btn.dataset.light === mode;
        btn.className = a
          ? 'light-btn px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-bp-cyan text-bp-bg transition cursor-pointer'
          : 'light-btn px-2.5 py-1 rounded-lg text-[11px] font-medium text-bp-muted hover:text-bp-text transition cursor-pointer';
      });
      if (mode === 'day') {
        scene.background.setHex(0x93c5fd); scene.fog.color.setHex(0xbae6fd);
        hemiLight.intensity = 1.05; sunLight.color.setHex(0xfffbeb); sunLight.intensity = 1.15;
        sunLight.position.set(38, 52, 32);
        windowMats.forEach(m => m.emissive.setHex(0x000000));
      } else if (mode === 'sunset') {
        scene.background.setHex(0xfb923c); scene.fog.color.setHex(0xfdba74);
        hemiLight.intensity = 0.72; sunLight.color.setHex(0xfdba74); sunLight.intensity = 1.45;
        sunLight.position.set(52, 16, 24);
        windowMats.forEach(m => m.emissive.setHex(0x78350f));
      } else {
        scene.background.setHex(0x071529); scene.fog.color.setHex(0x071529);
        hemiLight.intensity = 0.42; sunLight.color.setHex(0x38bdf8); sunLight.intensity = 0.55;
        sunLight.position.set(-28, 38, -22);
        windowMats.forEach(m => m.emissive.setHex(0xfef08a));
      }
    };

    window.setViewMode = function(mode) {
      currentView = mode;
      document.querySelectorAll('.view-btn').forEach(btn => {
        const a = btn.dataset.view === mode;
        btn.className = a
          ? 'view-btn px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-bp-cyan text-bp-bg transition cursor-pointer'
          : 'view-btn px-2.5 py-1 rounded-lg text-[11px] font-medium text-bp-muted hover:text-bp-text transition cursor-pointer';
      });
      trackedMats.forEach(m => {
        if (mode === 'pbr') {
          if (m.userData.origColor) m.color.copy(m.userData.origColor);
          m.opacity = m.userData.origOpacity; m.transparent = m.userData.origTransparent; m.wireframe = false;
        } else if (mode === 'xray') {
          if (m.userData.origColor) m.color.copy(m.userData.origColor);
          m.wireframe = false;
          if (m.userData.isOuter) { m.transparent = true; m.opacity = 0.25; }
          else { m.opacity = m.userData.origOpacity; m.transparent = m.userData.origTransparent; }
        } else {
          m.color.setHex(0x38bdf8); m.wireframe = true; m.transparent = true; m.opacity = 0.7;
        }
        m.needsUpdate = true;
      });
    };

    window.updateModuleExplode = function(v) {
      modExplodeTarget = Number(v);
      modExplode = modExplodeTarget;
      applyModuleExplode(modExplode);
      syncExplodeUI('mod', modExplode);
    };

    window.toggleModuleExplode = function() {
      modExplodeTarget = modExplodeTarget > 50 ? 0 : 100;
      syncExplodeUI('mod', modExplodeTarget);
    };

    function applyModuleExplode(v) {
      const t = v / 100;
      moduleParts.forEach(p => {
        p.mesh.position.set(p.base[0] + p.dir[0] * t, p.base[1] + p.dir[1] * t, p.base[2] + p.dir[2] * t);
      });
    }

    window.updateFndExplode = function(v) {
      fndExplodeTarget = Number(v);
      fndExplode = fndExplodeTarget;
      applyFndExplode(fndExplode);
      syncExplodeUI('fnd', fndExplode);
    };

    window.toggleFndExplode = function() {
      fndExplodeTarget = fndExplodeTarget > 50 ? 0 : 100;
      syncExplodeUI('fnd', fndExplodeTarget);
    };

    function applyFndExplode(v) {
      const t = v / 100;
      fndParts.forEach(p => { p.mesh.position.y = p.baseY + p.offset * t; });
    }

    function syncExplodeUI(kind, val) {
      const rounded = Math.round(val);
      const valEl = document.getElementById(kind === 'mod' ? 'val-mod-ex' : 'val-fnd-ex');
      const slEl = document.getElementById(kind === 'mod' ? 'slider-mod-ex' : 'slider-fnd-ex');
      const btnEl = document.getElementById(kind === 'mod' ? 'btn-mod-toggle' : 'btn-fnd-toggle');
      const hintEl = document.getElementById('explode-hint-badge');
      if (valEl) valEl.textContent = `${rounded}%`;
      if (slEl) slEl.value = rounded;
      if (btnEl) btnEl.textContent = rounded > 50 ? 'รวมกลับ' : 'แยกทุกชั้น';
      if (hintEl) hintEl.style.display = rounded <= 8 ? 'block' : 'none';
    }

    function setPartHighlight(part, active) {
      if (!part || !part.mesh) return;
      part.mesh.traverse(obj => {
        if (obj.material && obj.material.emissive) {
          obj.material.emissive.setHex(active ? 0x0ea5e9 : 0x000000);
          obj.material.emissiveIntensity = active ? 0.55 : 0;
        }
      });
    }

    function buildDynamicLayerCards(parts) {
      const layer = document.getElementById('layer-labels-layer');
      layer.innerHTML = '';
      parts.forEach(p => {
        const card = document.createElement('div');
        card.id = `card-${p.id}`;
        card.className = 'layer-callout';
        card.style.opacity = '0';
        card.style.pointerEvents = 'none';
        card.innerHTML = `
          <div class="flex items-center gap-1.5 mb-0.5">
            <span class="w-4 h-4 rounded-full text-[10px] font-mono font-bold flex items-center justify-center shrink-0 text-bp-bg" style="background:${p.color}">${p.num}</span>
            <span class="text-[11px] font-bold text-bp-text leading-tight truncate">${p.title}</span>
          </div>
          <p class="text-[10px] text-bp-muted leading-snug">${p.spec}</p>
        `;
        card.addEventListener('mouseenter', () => {
          hoveredPart = p;
          setPartHighlight(p, true);
        });
        card.addEventListener('mouseleave', () => {
          setPartHighlight(p, false);
          if (hoveredPart === p) hoveredPart = null;
        });
        layer.appendChild(card);
      });
    }

    function updateDynamicLayerCallouts(parts, explodePct) {
      const svg = document.getElementById('leader-svg');
      const wrap = document.getElementById('viewport-wrap');
      if (!svg || !wrap) return;

      if (!layerLabelsEnabled || explodePct <= 8) {
        svg.innerHTML = '';
        parts.forEach(p => {
          const el = document.getElementById(`card-${p.id}`);
          if (el) { el.style.opacity = '0'; el.style.pointerEvents = 'none'; }
        });
        return;
      }

      const alpha = Math.min(1, Math.max(0, (explodePct - 8) / 17));
      const w = wrap.clientWidth;
      const h = wrap.clientHeight;
      const leftStack = [];
      const rightStack = [];

      parts.forEach(p => {
        const el = document.getElementById(`card-${p.id}`);
        if (!el) return;
        p.mesh.updateMatrixWorld();
        tmpVec.set(p.anchorLocal[0], p.anchorLocal[1], p.anchorLocal[2]).applyMatrix4(p.mesh.matrixWorld);
        tmpVec.project(camera);
        if (tmpVec.z > 1) {
          el.style.opacity = '0';
          el.style.pointerEvents = 'none';
          return;
        }
        const ax = (tmpVec.x * 0.5 + 0.5) * w;
        const ay = (-tmpVec.y * 0.5 + 0.5) * h;
        const item = { p, el, ax, ay, y: ay };
        if (p.side === 'left') leftStack.push(item);
        else rightStack.push(item);
      });

      const resolveStack = (stack, isLeft) => {
        stack.sort((a, b) => a.ay - b.ay);
        const minGap = 54;
        const topBound = 86;
        const botBound = h - 98;
        for (let i = 1; i < stack.length; i++) {
          if (stack[i].y - stack[i - 1].y < minGap) {
            stack[i].y = stack[i - 1].y + minGap;
          }
        }
        if (stack.length && stack[stack.length - 1].y > botBound) {
          const shift = stack[stack.length - 1].y - botBound;
          stack.forEach(it => { it.y -= shift; });
        }
        for (let i = stack.length - 2; i >= 0; i--) {
          if (stack[i + 1].y - stack[i].y < minGap) {
            stack[i].y = stack[i + 1].y - minGap;
          }
        }
        if (stack.length && stack[0].y < topBound) {
          stack[0].y = topBound;
          for (let i = 1; i < stack.length; i++) {
            if (stack[i].y - stack[i - 1].y < minGap) {
              stack[i].y = stack[i - 1].y + minGap;
            }
          }
        }

        const cardW = Math.min(215, w * 0.34);
        const cardX = isLeft ? 14 : Math.max(14, w - cardW - 14);
        let paths = '';

        stack.forEach(it => {
          it.el.style.opacity = String(alpha);
          it.el.style.pointerEvents = alpha > 0.35 ? 'auto' : 'none';
          it.el.style.left = `${cardX}px`;
          it.el.style.top = `${it.y - 22}px`;

          const edgeX = isLeft ? cardX + cardW : cardX;
          const elbowX = isLeft ? edgeX + 14 : edgeX - 14;
          const isHov = hoveredPart === it.p;
          const strokeCol = isHov ? '#38bdf8' : it.p.color;
          const strokeW = isHov ? 2.2 : 1.4;
          paths += `<polyline points="${it.ax.toFixed(1)},${it.ay.toFixed(1)} ${elbowX.toFixed(1)},${it.y.toFixed(1)} ${edgeX.toFixed(1)},${it.y.toFixed(1)}" fill="none" stroke="${strokeCol}" stroke-width="${strokeW}" stroke-opacity="${(alpha * 0.9).toFixed(2)}" />`;
          paths += `<circle cx="${it.ax.toFixed(1)}" cy="${it.ay.toFixed(1)}" r="${isHov ? 4.5 : 3.4}" fill="${strokeCol}" fill-opacity="${alpha.toFixed(2)}" stroke="#071529" stroke-width="1.2" />`;
        });
        return paths;
      };

      svg.innerHTML = resolveStack(leftStack, true) + resolveStack(rightStack, false);
    }

    window.setTimelineDay = function(day) {
      tl.day = day;
      const el = document.getElementById('val-tl-day'); if (el) el.textContent = `Day ${day} / 12`;
      const sl = document.getElementById('slider-tl'); if (sl) sl.value = day;
      applyTimelineDay(day, true);
    };

    window.toggleTimelinePlay = function() {
      tl.playing = !tl.playing;
      const b = document.getElementById('btn-tl-play');
      if (b) b.textContent = tl.playing ? '⏸ หยุด' : '▶ เล่น';
      if (tl.playing && tl.day >= 12) setTimelineDay(1);
    };

    function applyTimelineDay(day, allowLight) {
      tlExcavators.visible = day <= 2;
      tlTrenches.visible = day >= 2 && day <= 3;
      tlHdpe.visible = day >= 3;
      spineMesh.visible = day >= 5;
      icuMesh.visible = day >= 9;
      staffGroup.visible = day >= 4;
      cranesGroup.visible = day >= 5 && day <= 10;

      // Instant GPU InstancedMesh count update (Zero allocation!)
      const count = day < 6 ? 0 : Math.min(30, Math.floor(((day - 5) / 5) * 30));
      wardInst.count = count;
      winInst.count = count;

      if (allowLight) {
        if (day === 12) setLightingMode('night');
        else if (currentLight === 'night') setLightingMode('day');
      }
    }

    // =========================================================================
    // 6. SLIDE SWITCHER & 60 FPS RENDER LOOP
    // =========================================================================
    function renderSlide(idx) {
      currentSlideIdx = Math.max(0, Math.min(SLIDES.length - 1, idx));
      const slide = SLIDES[currentSlideIdx];

      document.getElementById('slide-content').innerHTML = slide.render();
      document.getElementById('hud-scene-title').textContent = slide.hudTitle;
      document.getElementById('hud-legend').innerHTML = slide.legend.map(i => `
        <div class="flex items-center gap-2 py-0.5">
          <span class="w-2.5 h-2.5 rounded-sm shrink-0 border border-white/25" style="background:${i.color}"></span>
          <span class="text-bp-text/95">${i.label}</span>
        </div>
      `).join('');

      document.getElementById('progress-bar').style.width = `${((currentSlideIdx + 1) / SLIDES.length) * 100}%`;
      document.getElementById('slide-counter').textContent = `${String(currentSlideIdx + 1).padStart(2, '0')} / ${String(SLIDES.length).padStart(2, '0')}`;
      document.getElementById('btn-prev').disabled = currentSlideIdx === 0;
      document.getElementById('btn-next').disabled = currentSlideIdx === SLIDES.length - 1;

      document.querySelectorAll('.slide-dot').forEach((d, i) => {
        d.className = i === currentSlideIdx
          ? 'slide-dot w-6 h-2 rounded-full bg-bp-cyan transition-all cursor-pointer'
          : 'slide-dot w-2 h-2 rounded-full bg-bp-border hover:bg-bp-muted transition-all cursor-pointer';
      });

      // Toggle ONLY the 3 Shared Groups
      siteGroup.visible = (slide.group === 'site');
      moduleGroup.visible = (slide.group === 'module');
      foundationGroup.visible = (slide.group === 'foundation');

      // Reset siteGroup sub-states
      if (slide.group === 'site') {
        zoningOverlay.visible = (slide.id === 4);
        uavOverlay.visible = (slide.id === 8);
        if (slide.id === 7) {
          applyTimelineDay(tl.day, false);
        } else {
          tlExcavators.visible = false;
          tlTrenches.visible = false;
          tlHdpe.visible = (slide.id === 4);
          spineMesh.visible = true;
          icuMesh.visible = true;
          staffGroup.visible = true;
          wardInst.count = 30;
          winInst.count = 30;
          cranesGroup.visible = (slide.id === 1 || slide.id === 2);
        }
      }

      // Rebuild 3D Pins
      const layer = document.getElementById('labels-layer');
      layer.innerHTML = '';
      slide.pins.forEach((p, i) => {
        const el = document.createElement('div');
        el.className = 'callout-pin';
        el.id = `pin-${i}`;
        el.innerHTML = `<span class="callout-dot" style="background:${p.color}"></span><span>${p.text}</span>`;
        layer.appendChild(el);
      });

      // Clear & Build Dynamic Layer Callouts for Slide 5 / Slide 6
      document.getElementById('layer-labels-layer').innerHTML = '';
      document.getElementById('leader-svg').innerHTML = '';
      if (slide.id === 5) buildDynamicLayerCards(moduleParts);
      else if (slide.id === 6) buildDynamicLayerCards(fndParts);

      // Contextual Bottom-Right Slider
      const ctxWrap = document.getElementById('hud-contextual');
      ctxWrap.innerHTML = '';
      if (slide.id === 5) {
        ctxWrap.innerHTML = `
          <div id="explode-hint-badge" class="hint-pulse bg-bp-blue/90 border border-bp-cyan text-white text-[11px] px-3 py-1 rounded-full shadow-lg">
            เลื่อนแถบเพื่อแยกดูชื่อและหน้าที่ของแต่ละชั้น
          </div>
          <div class="bg-bp-bg/92 border border-bp-border rounded-xl p-3 shadow-lg w-64">
            <div class="flex justify-between items-center text-xs mb-1.5">
              <span class="text-bp-text font-medium">แยกชิ้นส่วนโมดูล</span>
              <span id="val-mod-ex" class="font-mono text-bp-cyan font-bold">0%</span>
            </div>
            <div class="flex items-center gap-2">
              <button id="btn-mod-toggle" onclick="toggleModuleExplode()" class="px-2.5 py-1 rounded-lg bg-bp-blue hover:bg-bp-cyan hover:text-bp-bg text-white text-[11px] font-semibold cursor-pointer shrink-0 transition">แยกทุกชั้น</button>
              <input id="slider-mod-ex" type="range" min="0" max="100" value="0" class="w-full bp-slider" oninput="updateModuleExplode(this.value)" />
            </div>
          </div>
        `;
        updateModuleExplode(0);
      } else if (slide.id === 6) {
        ctxWrap.innerHTML = `
          <div id="explode-hint-badge" class="hint-pulse bg-bp-blue/90 border border-bp-cyan text-white text-[11px] px-3 py-1 rounded-full shadow-lg">
            เลื่อนแถบเพื่อแยกดูชื่อและหน้าที่ของแต่ละชั้น
          </div>
          <div class="bg-bp-bg/92 border border-bp-border rounded-xl p-3 shadow-lg w-64">
            <div class="flex justify-between items-center text-xs mb-1.5">
              <span class="text-bp-text font-medium">แยกชั้นฐานราก (7 ชั้น)</span>
              <span id="val-fnd-ex" class="font-mono text-bp-cyan font-bold">0%</span>
            </div>
            <div class="flex items-center gap-2">
              <button id="btn-fnd-toggle" onclick="toggleFndExplode()" class="px-2.5 py-1 rounded-lg bg-bp-blue hover:bg-bp-cyan hover:text-bp-bg text-white text-[11px] font-semibold cursor-pointer shrink-0 transition">แยกทุกชั้น</button>
              <input id="slider-fnd-ex" type="range" min="0" max="100" value="0" class="w-full bp-slider" oninput="updateFndExplode(this.value)" />
            </div>
          </div>
        `;
        updateFndExplode(0);
      } else if (slide.id === 7) {
        ctxWrap.innerHTML = `
          <div class="bg-bp-bg/90 border border-bp-border rounded-xl p-3 shadow-lg w-64">
            <div class="flex justify-between items-center text-xs mb-1.5">
              <span class="text-bp-text font-medium">ไทม์ไลน์ก่อสร้าง 12 วัน</span>
              <span id="val-tl-day" class="font-mono text-bp-cyan font-bold">Day ${tl.day} / 12</span>
            </div>
            <div class="flex items-center gap-2">
              <button id="btn-tl-play" onclick="toggleTimelinePlay()" class="px-2.5 py-1 rounded-lg bg-bp-blue text-white text-[11px] font-bold cursor-pointer shrink-0">▶ เล่น</button>
              <input id="slider-tl" type="range" min="1" max="12" value="${tl.day}" class="w-full bp-slider" oninput="setTimelineDay(parseInt(this.value,10))" />
            </div>
          </div>
        `;
      }

      setLightingMode(slide.defaultLight);
      controller.setPreset(slide.cam.pos, slide.cam.target);
    }

    const tmpVec = new THREE.Vector3();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = clock.getElapsedTime();

      controller.update();

      // Slide 4: Lightweight Flow Dots
      if (zoningOverlay.visible) {
        for (let i = 0; i < flowDots.length; i++) {
          const d = flowDots[i];
          d.mesh.position.x += d.speed * dt;
          if (d.mesh.position.x > 11) d.mesh.position.x = -18;
          if (d.mesh.position.x < -18) d.mesh.position.x = 11;
        }
      }

      // Slide 7: Timeline Auto-play
      if (SLIDES[currentSlideIdx].id === 7 && tl.playing) {
        tl.timer += dt;
        if (tl.timer >= 0.8) {
          tl.timer = 0;
          if (tl.day < 12) setTimelineDay(tl.day + 1);
          else toggleTimelinePlay();
        }
      }

      // Slide 8: UAV Drones Orbiting
      if (uavOverlay.visible) {
        for (let i = 0; i < uavList.length; i++) {
          const u = uavList[i];
          const ang = elapsed * u.s + u.off;
          u.group.position.set(Math.cos(ang) * u.r, u.h, Math.sin(ang) * (u.r * 0.65));
          u.group.rotation.y = -ang;
        }
      }

      // Smooth Explode Animation & Dynamic Layer Callouts (Slides 5 & 6)
      const activeSlide = SLIDES[currentSlideIdx];
      let hideOverviewPins = false;
      if (activeSlide.id === 5) {
        if (Math.abs(modExplodeTarget - modExplode) > 0.15) {
          modExplode += (modExplodeTarget - modExplode) * 0.12;
          applyModuleExplode(modExplode);
          syncExplodeUI('mod', modExplode);
        }
        updateDynamicLayerCallouts(moduleParts, modExplode);
        hideOverviewPins = modExplode > 8 && layerLabelsEnabled;
      } else if (activeSlide.id === 6) {
        if (Math.abs(fndExplodeTarget - fndExplode) > 0.15) {
          fndExplode += (fndExplodeTarget - fndExplode) * 0.12;
          applyFndExplode(fndExplode);
          syncExplodeUI('fnd', fndExplode);
        }
        updateDynamicLayerCallouts(fndParts, fndExplode);
        hideOverviewPins = fndExplode > 8 && layerLabelsEnabled;
      }

      // Project 3D Callout Pins
      const pins = activeSlide.pins;
      if (pins.length > 0) {
        const wrap = document.getElementById('viewport-wrap');
        const w = wrap.clientWidth, h = wrap.clientHeight;
        for (let i = 0; i < pins.length; i++) {
          const el = document.getElementById(`pin-${i}`);
          if (!el) continue;
          if (hideOverviewPins) {
            el.style.opacity = '0';
            continue;
          }
          tmpVec.set(pins[i].pos[0], pins[i].pos[1], pins[i].pos[2]).project(camera);
          if (tmpVec.z > 1) el.style.opacity = '0';
          else {
            el.style.opacity = '1';
            el.style.left = `${(tmpVec.x * 0.5 + 0.5) * w}px`;
            el.style.top = `${(-tmpVec.y * 0.5 + 0.5) * h}px`;
          }
        }
      }

      renderer.render(scene, camera);

      // Update FPS & Draw Calls every 0.5s
      fpsFrames++;
      const now = performance.now();
      if (now - fpsLast >= 500) {
        const fps = Math.round((fpsFrames * 1000) / (now - fpsLast));
        const fpsEl = document.getElementById('hud-fps');
        if (fpsEl) {
          fpsEl.textContent = `${fps} FPS`;
          fpsEl.className = fps >= 50
            ? 'font-mono text-[10px] font-bold px-2 py-0.5 rounded-md bg-bp-bg/85 border border-emerald-500/50 text-emerald-400 shadow'
            : 'font-mono text-[10px] font-bold px-2 py-0.5 rounded-md bg-bp-bg/85 border border-amber-500/50 text-amber-400 shadow';
        }
        const callEl = document.getElementById('hud-calls');
        if (callEl) callEl.textContent = `Draw: ${renderer.info.render.calls}`;
        fpsFrames = 0;
        fpsLast = now;
      }
    }

    function initUI() {
      const dotsWrap = document.getElementById('slide-dots');
      SLIDES.forEach((_, i) => {
        const b = document.createElement('button');
        b.className = 'slide-dot w-2 h-2 rounded-full bg-bp-border cursor-pointer';
        b.title = `สไลด์ ${i + 1}`;
        b.onclick = () => renderSlide(i);
        dotsWrap.appendChild(b);
      });

      document.getElementById('btn-prev').onclick = () => renderSlide(currentSlideIdx - 1);
      document.getElementById('btn-next').onclick = () => renderSlide(currentSlideIdx + 1);
      window.addEventListener('keydown', e => {
        if (e.key === 'ArrowRight') renderSlide(currentSlideIdx + 1);
        if (e.key === 'ArrowLeft') renderSlide(currentSlideIdx - 1);
      });

      document.getElementById('btn-reset-cam').onclick = () => {
        const c = SLIDES[currentSlideIdx].cam;
        controller.setPreset(c.pos, c.target);
      };

      document.getElementById('btn-layer-labels').onclick = () => {
        layerLabelsEnabled = !layerLabelsEnabled;
        const btn = document.getElementById('btn-layer-labels');
        btn.textContent = layerLabelsEnabled ? 'ป้ายชั้น: เปิด' : 'ป้ายชั้น: ปิด';
        btn.classList.toggle('text-bp-cyan', layerLabelsEnabled);
        btn.classList.toggle('text-bp-muted', !layerLabelsEnabled);
      };

      document.getElementById('btn-shadow').onclick = () => {
        shadowsEnabled = !shadowsEnabled;
        renderer.shadowMap.enabled = shadowsEnabled;
        sunLight.castShadow = shadowsEnabled;
        const btn = document.getElementById('btn-shadow');
        btn.textContent = shadowsEnabled ? 'เงา: เปิด' : 'เงา: ปิด (ลื่นพิเศษ)';
        btn.classList.toggle('text-bp-cyan', shadowsEnabled);
        btn.classList.toggle('text-emerald-400', !shadowsEnabled);
        scene.traverse(obj => {
          if (obj.material) {
            if (Array.isArray(obj.material)) obj.material.forEach(m => m.needsUpdate = true);
            else obj.material.needsUpdate = true;
          }
        });
      };
    }

    window.onload = function() {
      try {
        initThree();
        initUI();
        setViewMode('pbr');
        renderSlide(0);
        animate();
      } catch (err) {
        console.error(err);
        document.getElementById('webgl-error').classList.remove('hidden');
        document.getElementById('webgl-error-msg').textContent = err.message || 'เบราว์เซอร์ไม่รองรับ WebGL';
      }
    };
  </script>
</body>
</html>
