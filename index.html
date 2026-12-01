<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dev Profile & Hardware Stress Benchmark</title>
  <style>
    :root {
      --bg: #0b0e14;
      --card: rgba(18, 24, 36, 0.78);
      --border: rgba(255, 255, 255, 0.12);
      --primary: #00f0ff;
      --danger: #ff2a55;
      --warning: #ffb800;
      --success: #00e676;
      --text: #e2e8f0;
      --muted: #94a3b8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      min-height: 100vh;
      overflow-x: hidden;
      position: relative;
    }

    /* Canvas nền chạy WebGL Shader */
    #glCanvas {
      position: fixed;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      z-index: 0;
      pointer-events: none;
    }

    /* Bộ đếm FPS cố định góc trên */
    .fps-hud {
      position: fixed;
      top: 16px;
      right: 16px;
      z-index: 100;
      background: rgba(10, 14, 23, 0.88);
      backdrop-filter: blur(12px);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 18px;
      display: flex;
      gap: 20px;
      align-items: center;
      box-shadow: 0 8px 32px rgba(0, 0, 0, 0.6);
    }

    .metric {
      text-align: right;
    }

    .metric-label {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--muted);
    }

    .metric-value {
      font-size: 24px;
      font-weight: 800;
      font-variant-numeric: tabular-nums;
      color: var(--success);
    }

    /* Container chính */
    .container {
      position: relative;
      z-index: 10;
      max-width: 920px;
      margin: 0 auto;
      padding: 80px 20px 60px;
      display: grid;
      gap: 24px;
    }

    .card {
      background: var(--card);
      backdrop-filter: blur(16px);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 32px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
    }

    /* Phần Profile */
    .profile-header {
      display: flex;
      align-items: center;
      gap: 24px;
      flex-wrap: wrap;
    }

    .avatar {
      width: 96px;
      height: 96px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--primary), #7000ff);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 36px;
      font-weight: bold;
      color: #fff;
      box-shadow: 0 0 25px rgba(0, 240, 255, 0.4);
      flex-shrink: 0;
    }

    .profile-info h1 {
      font-size: 28px;
      margin-bottom: 6px;
    }

    .profile-info p {
      color: var(--muted);
      line-height: 1.5;
      max-width: 600px;
    }

    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 14px;
    }

    .tag {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid var(--border);
      padding: 5px 12px;
      border-radius: 999px;
      font-size: 13px;
      color: var(--primary);
    }

    /* Khu vực Benchmark */
    .benchmark-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 16px;
      margin-bottom: 20px;
    }

    .benchmark-title h2 {
      font-size: 22px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .status-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: var(--success);
      box-shadow: 0 0 10px var(--success);
    }

    .status-dot.stress {
      background: var(--danger);
      box-shadow: 0 0 14px var(--danger);
      animation: pulse 0.8s infinite;
    }

    @keyframes pulse {
      0%, 100% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.4); opacity: 0.6; }
    }

    .controls {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
    }

    button {
      cursor: pointer;
      border: none;
      border-radius: 10px;
      padding: 12px 22px;
      font-size: 15px;
      font-weight: 700;
      transition: all 0.2s ease;
    }

    #btnStart {
      background: linear-gradient(135deg, #ff2a55, #ff6b00);
      color: white;
      box-shadow: 0 4px 20px rgba(255, 42, 85, 0.4);
    }

    #btnStart:hover:not(:disabled) {
      transform: translateY(-2px);
      box-shadow: 0 6px 28px rgba(255, 42, 85, 0.6);
    }

    #btnStop {
      background: rgba(255, 255, 255, 0.1);
      color: white;
      border: 1px solid var(--border);
    }

    #btnStop:hover:not(:disabled) {
      background: rgba(255, 255, 255, 0.2);
    }

    button:disabled {
      opacity: 0.4;
      cursor: not-allowed;
      transform: none;
    }

    /* Thanh điều chỉnh mức độ quá tải */
    .slider-group {
      margin: 20px 0;
      padding: 16px;
      background: rgba(0, 0, 0, 0.3);
      border-radius: 12px;
      border: 1px solid var(--border);
    }

    .slider-label {
      display: flex;
      justify-content: space-between;
      margin-bottom: 10px;
      font-size: 14px;
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--danger);
      cursor: pointer;
    }

    /* Bảng thông số phần cứng & điểm */
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 14px;
      margin-top: 20px;
    }

    .stat-box {
      background: rgba(0, 0, 0, 0.35);
      border: 1px solid var(--border);
      padding: 14px;
      border-radius: 12px;
    }

    .stat-box span {
      display: block;
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 4px;
    }

    .stat-box strong {
      font-size: 16px;
      color: #fff;
      word-break: break-word;
    }

    /* Biểu đồ FPS mini */
    #fpsGraph {
      width: 100%;
      height: 90px;
      background: rgba(0, 0, 0, 0.45);
      border: 1px solid var(--border);
      border-radius: 12px;
      margin-top: 16px;
      display: block;
    }

    .warning-text {
      font-size: 12px;
      color: var(--warning);
      margin-top: 12px;
    }
  </style>
</head>
<body>

  <!-- Canvas WebGL2 chạy Shader -->
  <canvas id="glCanvas"></canvas>

  <!-- HUD hiển thị FPS thời gian thực -->
  <div class="fps-hud">
    <div class="metric">
      <div class="metric-label">Frame Time</div>
      <div class="metric-value" id="msValue" style="font-size: 18px; color: var(--primary);">16.6 ms</div>
    </div>
    <div class="metric">
      <div class="metric-label">FPS Thực Tế</div>
      <div class="metric-value" id="fpsValue">60</div>
    </div>
  </div>

  <div class="container">
    <!-- Thẻ Profile Cá Nhân -->
    <section class="card">
      <div class="profile-header">
        <div class="avatar">DEV</div>
        <div class="profile-info">
          <h1>Nguyễn Văn A — Creative Developer</h1>
          <p>
            Lập trình viên Full-Stack & Đồ họa WebGL / Shader. Trang web này tích hợp bộ công cụ kiểm tra sức chịu đựng phần cứng (CPU & GPU Stress Test) trực tiếp trên trình duyệt.
          </p>
          <div class="tags">
            <span class="tag">WebGL2 / GLSL</span>
            <span class="tag">JavaScript / TypeScript</span>
            <span class="tag">Hardware Benchmark</span>
            <span class="tag">UI/UX Engineering</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Thẻ Stress Test CPU & GPU -->
    <section class="card">
      <div class="benchmark-header">
        <div class="benchmark-title">
          <div class="status-dot" id="statusDot"></div>
          <h2 id="modeTitle">Chế độ chờ (Nhẹ nhàng)</h2>
        </div>
        <div class="controls">
          <button id="btnStart">🔥 BẮT ĐẦU STRESS TEST</button>
          <button id="btnStop" disabled>⏹ DỪNG LẠI</button>
        </div>
      </div>

      <p style="color: var(--muted); font-size: 14px; line-height: 1.5;">
        Khi ấn <strong>Bắt đầu</strong>, hệ thống sẽ khởi chạy vòng lặp <strong>Raymarching Fractal 3D</strong> đa tầng trên GPU kết hợp <strong>Spam Draw Calls</strong> và ép xung tính toán ma trận số thực trên CPU để đo giới hạn khung hình (FPS).
      </p>

      <div class="slider-group">
        <div class="slider-label">
          <span>Cường độ Spam Shader & CPU Load:</span>
          <strong id="loadLabel" style="color: var(--danger);">Cấp 5 (Cực nặng)</strong>
        </div>
        <input type="range" id="intensitySlider" min="1" max="10" value="5" />
      </div>

      <!-- Biểu đồ lịch sử FPS -->
      <canvas id="fpsGraph"></canvas>

      <!-- Thông tin phần cứng nhận diện được -->
      <div class="stats-grid">
        <div class="stat-box">
          <span>GPU Renderer</span>
          <strong id="gpuInfo">Đang nhận diện...</strong>
        </div>
        <div class="stat-box">
          <span>Số luồng CPU (Logical Cores)</span>
          <strong id="cpuCores">-</strong>
        </div>
        <div class="stat-box">
          <span>FPS Thấp nhất / Cao nhất</span>
          <strong id="minMaxFps">- / -</strong>
        </div>
        <div class="stat-box">
          <span>Đánh giá hiệu năng</span>
          <strong id="perfRating">Chưa test</strong>
        </div>
      </div>

      <p class="warning-text">
        ⚠️ Lưu ý: Chế độ Stress Test có thể làm quạt tản nhiệt quay nhanh, nóng máy hoặc giật lag trình duyệt tạm thời trên các thiết bị yếu.
      </p>
    </section>
  </div>

  <script>
    // ==========================================
    // 1. NHẬN DIỆN THÔNG TIN PHẦN CỨNG
    // ==========================================
    const canvas = document.getElementById('glCanvas');
    const gl = canvas.getContext('webgl2', { antialias: false, powerPreference: 'high-performance' });

    const gpuInfoEl = document.getElementById('gpuInfo');
    const cpuCoresEl = document.getElementById('cpuCores');

    cpuCoresEl.textContent = (navigator.hardwareConcurrency || 'Không rõ') + ' Luồng';

    if (gl) {
      const debugInfo = gl.getExtension('WEBGL_debug_renderer_info');
      if (debugInfo) {
        gpuInfoEl.textContent = gl.getParameter(debugInfo.UNMASKED_RENDERER_WEBGL);
      } else {
        gpuInfoEl.textContent = gl.getParameter(gl.RENDERER);
      }
    } else {
      gpuInfoEl.textContent = 'Trình duyệt không hỗ trợ WebGL2';
    }

    // ==========================================
    // 2. KHỞI TẠO SHADER SIÊU NẶNG (GPU STRESS)
    // ==========================================
    const vertexShaderSource = `#version 300 es
      in vec2 a_position;
      void main() {
        gl_Position = vec4(a_position, 0.0, 1.0);
      }
    `;

    // Fragment Shader: Kết hợp Mandelbulb 3D Raymarching + Nhiễu lượng tử lặp nhiều vòng
    const fragmentShaderSource = `#version 300 es
      precision highp float;
      out vec4 outColor;

      uniform vec2 u_resolution;
      uniform float u_time;
      uniform int u_stressMode;
      uniform int u_intensity;
      uniform float u_layerOffset;

      // Hàm xoay 2D
      mat2 rot(float a) {
        float s = sin(a), c = cos(a);
        return mat2(c, -s, s, c);
      }

      // Hàm khoảng cách Fractal Mandelbulb (rất tốn tài nguyên ALU của GPU)
      float mandelbulb(vec3 p) {
        vec3 z = p;
        float dr = 1.0;
        float r = 0.0;
        int iterations = u_stressMode == 1 ? (6 + u_intensity * 2) : 3;

        for (int i = 0; i < 28; i++) {
          if (i >= iterations) break;
          r = length(z);
          if (r > 2.0) break;

          float theta = acos(z.z / r);
          float phi = atan(z.y, z.x);
          dr = pow(r, 7.0) * 8.0 * dr + 1.0;

          float zr = pow(r, 8.0);
          theta = theta * 8.0;
          phi = phi * 8.0;

          z = zr * vec3(sin(theta) * cos(phi), sin(phi) * sin(theta), cos(theta));
          z += p;
        }
        return 0.5 * log(r) * r / dr;
      }

      void main() {
        vec2 uv = (gl_FragCoord.xy - 0.5 * u_resolution.xy) / u_resolution.y;
        
        // Chế độ chờ nhẹ nhàng
        if (u_stressMode == 0) {
          float wave = sin(uv.x * 6.0 + u_time) * cos(uv.y * 6.0 - u_time);
          vec3 col = mix(vec3(0.04, 0.06, 0.1), vec3(0.0, 0.35, 0.45), wave * 0.5 + 0.5);
          outColor = vec4(col, 1.0);
          return;
        }

        // CHẾ ĐỘ STRESS TEST: Raymarching nhiều bước
        vec3 ro = vec3(0.0, 0.0, -2.6);
        vec3 rd = normalize(vec3(uv + vec2(u_layerOffset * 0.002), 1.2));

        rd.xz *= rot(u_time * 0.4 + u_layerOffset);
        ro.xz *= rot(u_time * 0.4 + u_layerOffset);

        float t = 0.0;
        int maxSteps = 24 + u_intensity * 10; // Lên tới 124 bước raymarch mỗi pixel!
        float glow = 0.0;

        for (int i = 0; i < 130; i++) {
          if (i >= maxSteps) break;
          vec3 p = ro + rd * t;
          float d = mandelbulb(p);
          glow += 0.015 / (0.02 + abs(d));
          if (d < 0.001 || t > 5.0) break;
          t += d * 0.85;
        }

        // Tính toán màu sắc phức tạp bổ sung áp lực Shader
        vec3 color = vec3(
          sin(glow * 0.2 + u_time) * 0.5 + 0.5,
          cos(glow * 0.15 - u_layerOffset) * 0.5 + 0.5,
          sin(glow * 0.3 + 2.0) * 0.5 + 0.5
        ) * glow * 0.18;

        outColor = vec4(color, 0.35);
      }
    `;

    function createShader(gl, type, source) {
      const shader = gl.createShader(type);
      gl.shaderSource(shader, source);
      gl.compileShader(shader);
      if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
        console.error(gl.getShaderInfoLog(shader));
        gl.deleteShader(shader);
        return null;
      }
      return shader;
    }

    const program = gl.createProgram();
    gl.attachShader(program, createShader(gl, gl.VERTEX_SHADER, vertexShaderSource));
    gl.attachShader(program, createShader(gl, gl.FRAGMENT_SHADER, fragmentShaderSource));
    gl.linkProgram(program);
    gl.useProgram(program);

    // Tạo hình chữ nhật phủ toàn màn hình
    const positionBuffer = gl.createBuffer();
    gl.bindBuffer(gl.ARRAY_BUFFER, positionBuffer);
    gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([
      -1, -1,  1, -1, -1,  1,
      -1,  1,  1, -1,  1,  1
    ]), gl.STATIC_DRAW);

    const posLoc = gl.getAttribLocation(program, 'a_position');
    gl.enableVertexAttribArray(posLoc);
    gl.vertexAttribPointer(posLoc, 2, gl.FLOAT, false, 0, 0);

    // Bật chế độ hòa trộn để chồng nhiều lớp Shader (Overdraw cực nặng)
    gl.enable(gl.BLEND);
    gl.blendFunc(gl.SRC_ALPHA, gl.ONE);

    const uResolution = gl.getUniformLocation(program, 'u_resolution');
    const uTime = gl.getUniformLocation(program, 'u_time');
    const uStressMode = gl.getUniformLocation(program, 'u_stressMode');
    const uIntensity = gl.getUniformLocation(program, 'u_intensity');
    const uLayerOffset = gl.getUniformLocation(program, 'u_layerOffset');

    // ==========================================
    // 3. ĐIỀU KHIỂN STRESS TEST & CPU BURNER
    // ==========================================
    let isStressing = false;
    let intensity = 5;
    let minFps = Infinity;
    let maxFps = 0;
    const fpsHistory = new Array(80).fill(60);

    const btnStart = document.getElementById('btnStart');
    const btnStop = document.getElementById('btnStop');
    const slider = document.getElementById('intensitySlider');
    const loadLabel = document.getElementById('loadLabel');
    const statusDot = document.getElementById('statusDot');
    const modeTitle = document.getElementById('modeTitle');
    const minMaxFpsEl = document.getElementById('minMaxFps');
    const perfRatingEl = document.getElementById('perfRating');

    slider.addEventListener('input', (e) => {
      intensity = parseInt(e.target.value, 10);
      const levels = [
        'Cấp 1 (Nhẹ)', 'Cấp 2 (Trung bình)', 'Cấp 3 (Khá nặng)',
        'Cấp 4 (Nặng)', 'Cấp 5 (Cực nặng)', 'Cấp 6 (Quá tải)',
        'Cấp 7 (Hủy diệt GPU)', 'Cấp 8 (Siêu bão Shader)',
        'Cấp 9 (Cực hạn)', 'Cấp 10 (Tận thế phần cứng)'
      ];
      loadLabel.textContent = levels[intensity - 1];
    });

    btnStart.addEventListener('click', () => {
      isStressing = true;
      minFps = Infinity;
      maxFps = 0;
      btnStart.disabled = true;
      btnStop.disabled = false;
      statusDot.classList.add('stress');
      modeTitle.textContent = 'ĐANG SPAM SHADER & ÉP XUNG CPU/GPU...';
      modeTitle.style.color = 'var(--danger)';
    });

    btnStop.addEventListener('click', () => {
      isStressing = false;
      btnStart.disabled = false;
      btnStop.disabled = true;
      statusDot.classList.remove('stress');
      modeTitle.textContent = 'Chế độ chờ (Đã dừng test)';
      modeTitle.style.color = '#fff';
    });

    // Hàm gây áp lực tính toán nặng lên luồng CPU chính
    function burnCPU(level) {
      const loops = level * 45000;
      let dummy = 0;
      for (let i = 1; i < loops; i++) {
        dummy += Math.sqrt(i) * Math.sin(i) * Math.cos(i * 0.5);
      }
      return dummy;
    }

    // Resize canvas khớp độ phân giải thực (Retina / 4K càng nặng)
    function resizeCanvas() {
      const dpr = isStressing ? Math.min(window.devicePixelRatio || 1, 2) : 1;
      canvas.width = Math.floor(window.innerWidth * dpr);
      canvas.height = Math.floor(window.innerHeight * dpr);
      gl.viewport(0, 0, canvas.width, canvas.height);
    }
    window.addEventListener('resize', resizeCanvas);
    resizeCanvas();

    // ==========================================
    // 4. VÒNG LẶP RENDER & ĐO FPS THỜI GIAN THỰC
    // ==========================================
    const fpsValueEl = document.getElementById('fpsValue');
    const msValueEl = document.getElementById('msValue');
    const graphCanvas = document.getElementById('fpsGraph');
    const gCtx = graphCanvas.getContext('2d');

    let lastFrameTime = performance.now();
    let frameCount = 0;
    let lastFpsUpdate = lastFrameTime;

    function drawFpsGraph() {
      const w = graphCanvas.width = graphCanvas.clientWidth;
      const h = graphCanvas.height = graphCanvas.clientHeight;
      gCtx.clearRect(0, 0, w, h);

      // Vẽ đường tham chiếu 60 FPS & 30 FPS
      gCtx.strokeStyle = 'rgba(255,255,255,0.08)';
      gCtx.beginPath();
      gCtx.moveTo(0, h * 0.5);
      gCtx.lineTo(w, h * 0.5);
      gCtx.stroke();

      // Vẽ đường biểu đồ FPS
      gCtx.beginPath();
      const step = w / (fpsHistory.length - 1);
      fpsHistory.forEach((val, idx) => {
        const clamped = Math.min(val, 120);
        const y = h - (clamped / 120) * (h - 10) - 5;
        if (idx === 0) gCtx.moveTo(0, y);
        else gCtx.lineTo(idx * step, y);
      });

      const currentFps = fpsHistory[fpsHistory.length - 1];
      gCtx.strokeStyle = currentFps >= 45 ? '#00e676' : (currentFps >= 20 ? '#ffb800' : '#ff2a55');
      gCtx.lineWidth = 2.5;
      gCtx.stroke();
    }

    function updateRating(fps) {
      if (!isStressing) return;
      if (fps >= 55) {
        perfRatingEl.textContent = '🚀 Quái vật (Rất mạnh)';
        perfRatingEl.style.color = 'var(--success)';
      } else if (fps >= 30) {
        perfRatingEl.textContent = '⚡ Khá tốt (Ổn định)';
        perfRatingEl.style.color = 'var(--primary)';
      } else if (fps >= 15) {
        perfRatingEl.textContent = '🔥 Đang quá tải (Trung bình)';
        perfRatingEl.style.color = 'var(--warning)';
      } else {
        perfRatingEl.textContent = '💀 Đuối sức (Rất lag)';
        perfRatingEl.style.color = 'var(--danger)';
      }
    }

    function render(now) {
      const delta = now - lastFrameTime;
      lastFrameTime = now;
      frameCount++;

      // Cập nhật FPS mỗi 250ms để số nhảy mượt mà theo thời gian thực
      if (now - lastFpsUpdate >= 250) {
        const currentFps = Math.round((frameCount * 1000) / (now - lastFpsUpdate));
        const frameMs = (1000 / Math.max(currentFps, 1)).toFixed(1);

        fpsValueEl.textContent = currentFps;
        msValueEl.te
