<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>LinkTask MVP - Nhiệm Vụ Rút Gọn Link</title>
  <style>
    :root {
      --bg-dark: #09090e;
      --card-bg: #12121b;
      --card-border: #242436;
      --purple-main: #8b5cf6;
      --purple-bright: #a855f7;
      --purple-glow: rgba(139, 92, 246, 0.45);
      --text-main: #f3f4f6;
      --text-muted: #9ca3af;
      --success: #10b981;
      --warning: #f59e0b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background-color: var(--bg-dark);
      color: var(--text-main);
      display: flex;
      justify-content: center;
      min-height: 100vh;
      padding: 16px;
    }

    .app-container {
      width: 100%;
      max-width: 480px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    /* 1. Header */
    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px 4px;
    }

    .logo {
      font-size: 1.45rem;
      font-weight: 800;
      letter-spacing: -0.5px;
      background: linear-gradient(135deg, #c084fc, #7c3aed, #ec4899);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .btn-guide {
      background: rgba(139, 92, 246, 0.15);
      color: #d8b4fe;
      border: 1px solid rgba(139, 92, 246, 0.4);
      padding: 8px 14px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      transition: 0.2s;
    }

    .btn-guide:active {
      transform: scale(0.96);
    }

    /* Card Base */
    .card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 16px;
      padding: 18px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
    }

    .card-title {
      font-size: 1rem;
      font-weight: 700;
      margin-bottom: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    /* 2. Progress Card */
    .counter-badge {
      font-size: 0.95rem;
      font-weight: 800;
      color: #e9d5ff;
      background: rgba(139, 92, 246, 0.2);
      padding: 4px 10px;
      border-radius: 8px;
      border: 1px solid rgba(168, 85, 247, 0.4);
    }

    .progress-track {
      width: 100%;
      height: 14px;
      background: #1e1e2d;
      border-radius: 999px;
      overflow: hidden;
      margin: 12px 0;
      border: 1px solid #2d2d44;
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #7c3aed, #a855f7, #d946ef);
      box-shadow: 0 0 14px var(--purple-glow);
      border-radius: 999px;
      transition: width 0.35s ease;
    }

    .sim-controls {
      display: flex;
      gap: 8px;
      margin-top: 10px;
    }

    .btn-sim {
      flex: 1;
      background: #1a1a27;
      color: var(--text-muted);
      border: 1px solid #2e2e42;
      padding: 8px;
      border-radius: 10px;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
    }

    .btn-sim:active {
      background: #252538;
      color: #fff;
    }

    /* 3. Task Area */
    .label {
      display: block;
      font-size: 0.82rem;
      color: var(--text-muted);
      margin-bottom: 6px;
    }

    .input-group {
      display: flex;
      gap: 8px;
      margin-bottom: 14px;
    }

    input[type="text"] {
      flex: 1;
      background: #0b0b12;
      border: 1px solid #2a2a3f;
      color: var(--text-main);
      padding: 12px;
      border-radius: 12px;
      font-size: 0.9rem;
      outline: none;
    }

    input[type="text"]:focus {
      border-color: var(--purple-bright);
    }

    .btn-copy {
      background: #232336;
      color: #e9d5ff;
      border: 1px solid #383854;
      padding: 0 14px;
      border-radius: 12px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
    }

    .steps-box {
      background: rgba(139, 92, 246, 0.08);
      border: 1px dashed rgba(139, 92, 246, 0.35);
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 14px;
    }

    .steps-box p {
      font-size: 0.82rem;
      color: #d1d5db;
      line-height: 1.5;
      margin-bottom: 4px;
    }

    .steps-box p:last-child {
      margin-bottom: 0;
    }

    .btn-submit {
      width: 100%;
      background: linear-gradient(135deg, #7c3aed, #a855f7);
      color: #ffffff;
      border: none;
      padding: 14px;
      border-radius: 12px;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 4px 18px var(--purple-glow);
      transition: 0.2s;
    }

    .btn-submit:active {
      transform: scale(0.98);
    }

    /* 4. History List */
    .history-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .history-item {
      background: #0d0d15;
      border: 1px solid #202030;
      border-radius: 12px;
      padding: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .history-info {
      overflow: hidden;
    }

    .history-link {
      font-size: 0.85rem;
      font-weight: 600;
      color: #e5e7eb;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .history-time {
      font-size: 0.75rem;
      color: var(--text-muted);
      margin-top: 2px;
    }

    .badge {
      font-size: 0.75rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .badge-pending {
      background: rgba(245, 158, 11, 0.15);
      color: var(--warning);
      border: 1px solid rgba(245, 158, 11, 0.35);
    }

    .badge-valid {
      background: rgba(16, 185, 129, 0.15);
      color: var(--success);
      border: 1px solid rgba(16, 185, 129, 0.35);
    }

    /* 5. Footer */
    footer {
      text-align: center;
      padding: 12px 8px 24px;
      font-size: 0.8rem;
      color: var(--text-muted);
      line-height: 1.5;
    }

    /* Modal Guide */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.75);
      display: none;
      justify-content: center;
      align-items: center;
      padding: 16px;
      z-index: 50;
    }

    .modal-backdrop.active {
      display: flex;
    }

    .modal-box {
      background: #151521;
      border: 1px solid #32324a;
      border-radius: 16px;
      padding: 20px;
      max-width: 400px;
      width: 100%;
    }

    .modal-box h3 {
      color: #d8b4fe;
      margin-bottom: 10px;
    }

    .modal-box ul {
      padding-left: 18px;
      font-size: 0.85rem;
      color: #d1d5db;
      line-height: 1.6;
      margin-bottom: 16px;
    }
  </style>
</head>
<body>
  <div class="app-container">
    <!-- 1. Header -->
    <header>
      <div class="logo">⚔️ LINK-QUEST</div>
      <button class="btn-guide" onclick="toggleGuide(true)">Hướng dẫn</button>
    </header>

    <!-- 2. Thẻ tiến trình nhiệm vụ -->
    <section class="card">
      <div class="card-title">
        <span>Tiến trình nhiệm vụ</span>
        <span class="counter-badge" id="counterText">0/100</span>
      </div>
      <div class="progress-track">
        <div class="progress-fill" id="progressBar"></div>
      </div>
      <div class="sim-controls">
        <button class="btn-sim" onclick="updateProgress(-1)">-1 Lượt (Test)</button>
        <button class="btn-sim" onclick="updateProgress(1)">+1 Lượt (Test)</button>
        <button class="btn-sim" onclick="updateProgress(10)">+10 Lượt (Test)</button>
      </div>
    </section>

    <!-- 3. Khu vực nhiệm vụ rút gọn link -->
    <section class="card">
      <div class="card-title">Nhiệm vụ rút gọn link</div>

      <label class="label">Link gốc cần rút gọn:</label>
      <div class="input-group">
        <input type="text" id="sourceLink" value="https://example.com/bai-viet-huong-dan-lap-trinh" />
        <button class="btn-copy" onclick="copySourceLink()">Sao chép</button>
      </div>

      <div class="steps-box">
        <p><strong>Bước 1:</strong> Sao chép link gốc ở trên và dán vào web rút gọn link đối tác.</p>
        <p><strong>Bước 2:</strong> Mở link đã rút gọn bằng trình duyệt thường (tuyệt đối <strong>không dùng VPN/Proxy/Bot</strong>).</p>
        <p><strong>Bước 3:</strong> Dán link đã rút gọn hoặc mã xác nhận vào ô bên dưới và bấm gửi.</p>
      </div>

      <label class="label">Link đã rút gọn / Mã xác nhận:</label>
      <div class="input-group" style="margin-bottom: 12px;">
        <input type="text" id="resultInput" placeholder="Ví dụ: https://rutgon.link/abc123 hoặc Mã #889" />
      </div>

      <button class="btn-submit" onclick="submitTask()">Gửi kết quả</button>
    </section>

    <!-- 4. Danh sách lịch sử nộp gần đây -->
    <section class="card">
      <div class="card-title">Lịch sử nộp gần đây</div>
      <div class="history-list" id="historyList">
        <div class="history-item">
          <div class="history-info">
            <div class="history-link">https://rutgon.link/demo-01</div>
            <div class="history-time">Vừa xong</div>
          </div>
          <span class="badge badge-valid">Hợp lệ</span>
        </div>
      </div>
    </section>

    <!-- 5. Chân trang -->
    <footer>
      Hệ thống đang trong giai đoạn thử nghiệm, tính năng rút tiền và đổi thẻ Garena sẽ cập nhật ở phiên bản tới.
    </footer>
  </div>

  <!-- Popup Hướng dẫn ngắn -->
  <div class="modal-backdrop" id="guideModal" onclick="toggleGuide(false)">
    <div class="modal-box" onclick="event.stopPropagation()">
      <h3>Quy tắc tham gia nhanh</h3>
      <ul>
        <li>Mỗi lượt vượt link hợp lệ được cộng <strong>+1 lượt</strong> vào thanh tiến trình.</li>
        <li>Không tự click lặp lại trên cùng 1 thiết bị/IP trong thời gian ngắn.</li>
        <li>Lượt gửi sẽ ở trạng thái <em>Chờ duyệt</em> trước khi xác nhận <em>Hợp lệ</em>.</li>
      </ul>
      <button class="btn-submit" onclick="toggleGuide(false)">Đã hiểu</button>
    </div>
  </div>

  <script>
    let currentCount = 0;
    const maxCount = 100;

    function renderProgress() {
      const percent = Math.min(100, Math.max(0, (currentCount / maxCount) * 100));
      document.getElementById("counterText").textContent = `${currentCount}/${maxCount}`;
      document.getElementById("progressBar").style.width = `${percent}%`;
    }

    function updateProgress(delta) {
      currentCount = Math.min(maxCount, Math.max(0, currentCount + delta));
      renderProgress();
    }

    function copySourceLink() {
      const input = document.getElementById("sourceLink");
      input.select();
      input.setSelectionRange(0, 99999);
      navigator.clipboard.writeText(input.value).then(() => {
        alert("Đã sao chép link gốc!");
      }).catch(() => {
        document.execCommand("copy");
        alert("Đã sao chép link gốc!");
      });
    }

    function submitTask() {
      const resultInput = document.getElementById("resultInput");
      const value = resultInput.value.trim();
      if (!value) {
        alert("Vui lòng nhập link đã rút gọn hoặc mã xác nhận!");
        return;
      }

      const historyList = document.getElementById("historyList");
      const now = new Date();
      const timeStr = now.getHours().toString().padStart(2, "0") + ":" + now.getMinutes().toString().padStart(2, "0");

      const item = document.createElement("div");
      item.className = "history-item";
      item.innerHTML = `
        <div class="history-info">
          <div class="history-link">${escapeHtml(value)}</div>
          <div class="history-time">Hôm nay, ${timeStr}</div>
        </div>
        <span class="badge badge-pending">Chờ duyệt</span>
      `;

      historyList.prepend(item);
      resultInput.value = "";
      updateProgress(1);
    }

    function toggleGuide(show) {
      const modal = document.getElementById("guideModal");
      modal.classList.toggle("active", show);
    }

    function escapeHtml(str) {
      return str.replace(/[&<>"']/g, (m) => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
      }[m]));
    }
  </script>
</body>
</html>
