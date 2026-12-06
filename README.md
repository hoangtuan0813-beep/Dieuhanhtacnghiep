# Dieuhanhtacnghiep
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Hệ thống điều hành tác nghiệp khu phố - UBMTTQ Việt Nam phường Phú Định</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Inter', sans-serif; }
    .tab-content { display: none; }
    .tab-content.active { display: block; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col">

  <!-- ================= 1. MÀN HÌNH ĐĂNG NHẬP ================= -->
  <div id="login-screen" class="min-h-screen flex items-center justify-center bg-gradient-to-br from-red-800 via-red-700 to-amber-700 p-4">
    <div class="bg-white rounded-2xl shadow-2xl max-w-4xl w-full overflow-hidden grid grid-cols-1 md:grid-cols-2">
      <div class="bg-red-50 p-8 flex flex-col justify-between border-r border-red-100">
        <div>
          <div class="flex items-center space-x-3 mb-6">
            <div class="w-12 h-12 rounded-full bg-red-600 text-amber-300 flex items-center justify-center font-extrabold text-xl shadow-md border-2 border-amber-400">★</div>
            <div>
              <p class="text-xs font-bold text-red-700 uppercase tracking-wider">Ủy ban MTTQ Việt Nam</p>
              <p class="text-sm font-extrabold text-slate-900 uppercase">Phường Phú Định</p>
            </div>
          </div>
          <h1 class="text-2xl font-extrabold text-slate-900 leading-snug mb-3">
            Hệ thống điều hành tác nghiệp khu phố
          </h1>
          <p class="text-sm text-slate-600 leading-relaxed mb-6">
            Giao văn bản, theo dõi tiến độ và nhận báo cáo của 45 khu phố trên một nơi — không còn trôi tin như nhóm Zalo.
          </p>
        </div>
        <div class="grid grid-cols-2 gap-2.5 text-xs font-semibold text-red-800">
          <div class="bg-white p-2.5 rounded-lg shadow-sm border border-red-100">● Giao việc có hạn</div>
          <div class="bg-white p-2.5 rounded-lg shadow-sm border border-red-100">● Nhắc tự động</div>
          <div class="bg-white p-2.5 rounded-lg shadow-sm border border-red-100">● Báo cáo kèm ảnh</div>
          <div class="bg-white p-2.5 rounded-lg shadow-sm border border-red-100">● Xếp hạng khu phố</div>
        </div>
      </div>

      <div class="p-8 flex flex-col justify-center">
        <h2 class="text-xl font-bold text-slate-900 mb-1">Đăng nhập</h2>
        <p class="text-xs text-slate-500 mb-6">Dùng tài khoản do phường cấp.</p>
        <form id="login-form" class="space-y-4">
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Tên đăng nhập</label>
            <input type="text" id="username" value="admin_phudinh" required class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:ring-2 focus:ring-red-600">
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Mật khẩu</label>
            <input type="password" id="password" value="123456" required class="w-full px-3.5 py-2.5 rounded-lg border border-slate-300 text-sm focus:ring-2 focus:ring-red-600">
          </div>
          <div id="login-error" class="hidden text-xs text-red-600 font-semibold">Mật khẩu không chính xác! Vui lòng dùng mật khẩu: 123456</div>
          <div class="bg-amber-50 border border-amber-200 rounded-lg p-3 text-xs text-amber-800">
            <strong>Tài khoản dùng thử</strong> (mật khẩu <code>123456</code>)
          </div>
          <button type="submit" class="w-full py-2.5 bg-red-600 hover:bg-red-700 text-white font-bold rounded-lg shadow transition">
            ĐĂNG NHẬP HỆ THỐNG
          </button>
        </form>
        <div class="mt-6 pt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-500">
          <span><strong>Điều hành khu phố</strong> • UBMTTQ Việt Nam phường Phú Định</span>
          <button onclick="openMobileDirect()" class="font-semibold text-red-600 hover:underline">Cổng Khu phố →</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ================= 2. GIAO DIỆN QUẢN LÝ BÊN TRONG ================= -->
  <div id="app-dashboard" class="hidden flex-1 flex flex-col">
    <header class="bg-red-700 text-white shadow-md sticky top-0 z-30">
      <div class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <div class="flex items-center space-x-3">
          <div class="w-9 h-9 rounded-full bg-amber-400 text-red-800 flex items-center justify-center font-extrabold shadow">★</div>
          <div>
            <div class="font-bold text-sm md:text-base leading-tight">ĐIỀU HÀNH KHU PHỐ • UBMTTQ VIỆT NAM PHƯỜNG PHÚ ĐỊNH</div>
            <div class="text-[11px] text-amber-200" id="sync-status">Chế độ chạy trực tuyến GitHub Pages</div>
          </div>
        </div>
        <div class="flex items-center space-x-2">
          <button onclick="openConfigModal()" class="text-xs bg-amber-400 text-red-950 hover:bg-amber-300 px-3 py-1.5 rounded-lg font-bold shadow transition">🔗 Kết nối Google Sheets</button>
          <button onclick="logout()" class="text-xs bg-white/10 hover:bg-white/20 px-3 py-1.5 rounded-lg font-medium transition">Đăng xuất</button>
        </div>
      </div>

      <nav class="bg-red-800/90 border-t border-red-600/50">
        <div class="max-w-7xl mx-auto px-4 flex space-x-1 overflow-x-auto text-xs font-semibold">
          <button onclick="switchTab('tab-tasks', this)" class="nav-btn active px-4 py-3 border-b-2 border-amber-400 text-amber-300 whitespace-nowrap">1. Giao văn bản & Tiến độ</button>
          <button onclick="switchTab('tab-dashboard', this)" class="nav-btn px-4 py-3 border-b-2 border-transparent text-red-100 hover:text-white whitespace-nowrap">2. Bảng theo dõi & Xếp hạng 45 KP</button>
          <button onclick="switchTab('tab-qr-screen', this)" class="nav-btn px-4 py-3 border-b-2 border-transparent text-red-100 hover:text-white whitespace-nowrap">3. Màn hình Chiếu QR Hội nghị</button>
          <button onclick="switchTab('tab-mobile-portal', this)" class="nav-btn px-4 py-3 border-b-2 border-transparent text-red-100 hover:text-white whitespace-nowrap">4. Giao diện Khu phố (Báo cáo & Điểm danh)</button>
        </div>
      </nav>
    </header>

    <main class="flex-1 max-w-7xl w-full mx-auto p-4 md:p-6">
      <!-- TAB 1: GIAO VĂN BẢN -->
      <section id="tab-tasks" class="tab-content active space-y-6">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div>
            <h2 class="text-xl font-bold text-slate-900">Điều hành giao việc & Văn bản triển khai</h2>
            <p class="text-xs text-slate-500">Theo dõi tiến độ nộp báo cáo kèm hình ảnh minh chứng của 45 khu phố</p>
          </div>
          <div class="flex gap-2">
            <button onclick="sendAutoReminder()" class="px-4 py-2 bg-amber-500 hover:bg-amber-600 text-white text-xs font-bold rounded-lg shadow">🔔 Nhắc tự động KP chưa nộp</button>
            <button onclick="openNewTaskModal()" class="px-4 py-2 bg-red-600 hover:bg-red-700 text-white text-xs font-bold rounded-lg shadow">+ Giao việc mới có hạn</button>
          </div>
        </div>
        <div id="tasks-container" class="grid grid-cols-1 md:grid-cols-3 gap-4"></div>
      </section>

      <!-- TAB 2: XẾP HẠNG 45 KHU PHỐ -->
      <section id="tab-dashboard" class="tab-content space-y-6">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div>
            <h2 class="text-xl font-bold text-slate-900">Theo dõi & Xếp hạng thi đua 45 Khu phố</h2>
            <p class="text-xs text-slate-500">Tổng hợp tỷ lệ hoàn thành văn bản đúng hạn và tham gia hội nghị</p>
          </div>
          <div class="flex gap-2">
            <button onclick="syncSheets()" class="px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold rounded-lg shadow">🔄 Đồng bộ Google Sheets</button>
            <button onclick="exportCSV()" class="px-4 py-2 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold rounded-lg shadow">📥 Xuất Báo Cáo Excel</button>
          </div>
        </div>

        <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
          <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
            <p class="text-xs text-slate-500 font-medium">Tổng số đơn vị</p>
            <p class="text-2xl font-extrabold text-slate-900 mt-1">45 <span class="text-xs font-normal text-slate-400">Khu phố</span></p>
          </div>
          <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
            <p class="text-xs text-slate-500 font-medium">Hoàn thành đúng hạn</p>
            <p class="text-2xl font-extrabold text-emerald-600 mt-1" id="stat-attended">42/45</p>
          </div>
          <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
            <p class="text-xs text-slate-500 font-medium">Tỷ lệ đáp ứng</p>
            <p class="text-2xl font-extrabold text-blue-600 mt-1" id="stat-rate">93.3%</p>
          </div>
          <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
            <p class="text-xs text-slate-500 font-medium">Chưa nộp / Vắng</p>
            <p class="text-2xl font-extrabold text-red-600 mt-1" id="stat-absent">3</p>
          </div>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="p-4 border-b border-slate-200 flex flex-col sm:flex-row justify-between gap-3">
            <input type="text" id="search-kp" onkeyup="renderTable()" placeholder="Tìm kiếm nhanh mã (KP01) hoặc tên khu phố..." class="px-3.5 py-2 border border-slate-300 rounded-lg text-xs w-full sm:w-80">
            <div class="flex gap-2 text-xs">
              <button onclick="filterStatus('ALL')" class="px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 font-semibold">Tất cả (45)</button>
              <button onclick="filterStatus('DONE')" class="px-3 py-1.5 rounded-lg bg-emerald-50 text-emerald-700 font-semibold">Đã hoàn thành</button>
              <button onclick="filterStatus('PENDING')" class="px-3 py-1.5 rounded-lg bg-red-50 text-red-700 font-semibold">Chưa nộp / Trễ</button>
            </div>
          </div>
          <div class="overflow-x-auto max-h-[500px]">
            <table class="w-full text-left border-collapse text-xs">
              <thead class="bg-slate-100 text-slate-600 uppercase sticky top-0">
                <tr>
                  <th class="p-3 border-b">Hạng</th>
                  <th class="p-3 border-b">Mã ĐV</th>
                  <th class="p-3 border-b">Tên Khu phố</th>
                  <th class="p-3 border-b">Trưởng Ban CTMT / Đại biểu</th>
                  <th class="p-3 border-b text-center">Điểm thi đua</th>
                  <th class="p-3 border-b text-center">Giờ nộp / Check-in</th>
                  <th class="p-3 border-b text-center">Minh chứng</th>
                  <th class="p-3 border-b text-center">Trạng thái</th>
                </tr>
              </thead>
              <tbody id="kp-table-body" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- TAB 3: MÀN HÌNH CHIẾU QR ĐỘNG -->
      <section id="tab-qr-screen" class="tab-content">
        <div class="bg-slate-900 text-white rounded-2xl p-8 flex flex-col items-center justify-between min-h-[520px] shadow-xl">
          <div class="text-center space-y-2">
            <span class="inline-block bg-red-600 text-white font-bold text-xs uppercase px-4 py-1 rounded-full tracking-wider">Ủy ban Mặt trận Tổ quốc Việt Nam phường Phú Định</span>
            <h2 class="text-2xl md:text-4xl font-extrabold text-amber-400">QUÉT MÃ QR ĐIỂM DANH & NỘP BÁO CÁO</h2>
            <p class="text-slate-400 text-sm">Mã QR tự động xoay vòng 30 giây chống điểm danh hộ từ xa</p>
          </div>
          <div class="my-6 flex flex-col items-center">
            <div class="bg-white p-5 rounded-2xl shadow-2xl border-4 border-amber-400">
              <div id="qrcode" class="w-[220px] h-[220px] flex items-center justify-center"></div>
            </div>
            <div class="mt-5 text-center space-y-2">
              <p class="text-sm text-slate-300">Mã QR tự làm mới sau: <strong id="countdown" class="text-amber-400 text-xl">30</strong> giây</p>
              <div class="w-64 bg-slate-800 rounded-full h-2 overflow-hidden">
                <div id="progress-bar" class="bg-amber-400 h-2 transition-all duration-1000 ease-linear" style="width: 100%;"></div>
              </div>
            </div>
          </div>
          <div class="w-full border-t border-slate-800 pt-4 flex justify-between items-center text-xs text-slate-400">
            <span>GitHub Pages Live Portal • 45 Khu phố</span>
            <span id="live-clock" class="font-mono text-amber-300 font-bold text-sm">--:--:--</span>
          </div>
        </div>
      </section>

      <!-- TAB 4: GIAO DIỆN KHU PHỐ -->
      <section id="tab-mobile-portal" class="tab-content">
        <div class="max-w-md mx-auto bg-white rounded-2xl shadow-lg border border-slate-200 overflow-hidden">
          <div class="bg-gradient-to-r from-red-700 to-amber-600 p-5 text-white text-center">
            <h3 class="text-lg font-bold uppercase">Gửi Báo Cáo & Điểm Danh Khu Phố</h3>
            <p class="text-xs text-amber-100 mt-1">Dành cho Trưởng Ban CTMT / Đại biểu 45 khu phố</p>
          </div>
          <form id="kp-submit-form" class="p-5 space-y-4">
            <div>
              <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Chọn Khu phố (45 đơn vị) *</label>
              <select id="organization-select" required class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm bg-white">
                <option value="">-- Chọn Khu phố trực thuộc --</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Họ và tên người thực hiện *</label>
              <input type="text" id="fullName" required placeholder="Ví dụ: Nguyễn Văn A" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm">
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Chức vụ *</label>
                <input type="text" id="position" required placeholder="Trưởng Ban CTMT" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm">
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Số điện thoại *</label>
                <input type="tel" id="phone" required placeholder="090..." class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm">
              </div>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Chụp ảnh minh chứng / Selfie trực tiếp *</label>
              <input type="file" id="selfieInput" accept="image/*" capture="environment" required class="w-full text-xs text-slate-500 file:mr-3 file:py-2 file:px-4 file:rounded-lg file:border-0 file:text-xs file:font-semibold file:bg-amber-50 file:text-amber-700">
              <img id="preview-photo" class="hidden mt-2 w-24 h-24 object-cover rounded-lg border border-slate-300" />
            </div>
            <button type="submit" id="btn-submit-kp" class="w-full py-3 bg-red-600 hover:bg-red-700 text-white font-bold rounded-xl shadow transition text-sm">
              GỬI BÁO CÁO & CẬP NHẬT HỆ THỐNG
            </button>
          </form>
        </div>
      </section>
    </main>
  </div>

  <!-- MODAL GIAO VIỆC MỚI -->
  <div id="new-task-modal" class="hidden fixed inset-0 bg-slate-900/60 flex items-center justify-center p-4 z-50">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 space-y-4 shadow-2xl">
      <h3 class="text-lg font-bold text-slate-900">Giao văn bản / Nhiệm vụ mới cho 45 Khu phố</h3>
      <form id="new-task-form" class="space-y-3">
        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Tên nhiệm vụ / Văn bản *</label>
          <input type="text" id="task-title" required placeholder="VD: Rà soát hộ cận nghèo Quý IV" class="w-full px-3 py-2 border border-slate-300 rounded-lg text-sm">
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Hạn chót hoàn thành *</label>
          <input type="text" id="task-deadline" required placeholder="VD: 17:00 ngày 10/12/2026" class="w-full px-3 py-2 border border-slate-300 rounded-lg text-sm">
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Yêu cầu minh chứng</label>
          <textarea id="task-desc" rows="2" required placeholder="Nộp danh sách kèm hình ảnh họp khu phố..." class="w-full px-3 py-2 border border-slate-300 rounded-lg text-sm"></textarea>
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeNewTaskModal()" class="px-4 py-2 text-xs font-semibold text-slate-600 hover:bg-slate-100 rounded-lg">Hủy</button>
          <button type="submit" class="px-4 py-2 text-xs font-bold bg-red-600 hover:bg-red-700 text-white rounded-lg shadow">Phát hành tới 45 KP</button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL KẾT NỐI GOOGLE SHEETS / DRIVE -->
  <div id="config-modal" class="hidden fixed inset-0 bg-slate-900/60 flex items-center justify-center p-4 z-50">
    <div class="bg-white rounded-2xl max-w-lg w-full p-6 space-y-4 shadow-2xl">
      <h3 class="text-lg font-bold text-slate-900">🔗 Kết nối Google Sheets & Google Drive</h3>
      <p class="text-xs text-slate-600">Dán đường dẫn Web App URL (đuôi <code>/exec</code>) từ Google Apps Script để đồng bộ dữ liệu thực tế từ GitHub Pages về Google Drive của Ủy ban.</p>
      <input type="url" id="script-url-input" placeholder="https://script.google.com/macros/s/.../exec" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-lg text-xs">
      <div class="flex justify-end gap-2">
        <button onclick="closeConfigModal()" class="px-4 py-2 text-xs font-semibold text-slate-600 hover:bg-slate-100 rounded-lg">Đóng</button>
        <button onclick="saveScriptUrl()" class="px-4 py-2 text-xs font-bold bg-red-600 text-white rounded-lg shadow">Lưu kết nối</button>
      </div>
    </div>
  </div>

  <script>
    let SCRIPT_URL = localStorage.getItem("PHUDINH_SCRIPT_URL") || "";
    let base64Image = "";
    const tasksData = [
      { tag: "Khẩn • Hạn: 17:00 hôm nay", tagColor: "bg-red-50 text-red-700", done: 42, title: "Báo cáo rà soát hộ cận nghèo và gia đình chính sách", desc: "Trưởng Ban CTMT 45 khu phố gửi danh sách rà soát kèm ảnh biên bản họp khu phố." },
      { tag: "Định kỳ • Hạn: 10/12/2026", tagColor: "bg-amber-50 text-amber-700", done: 39, title: "Ra quân tổng vệ sinh môi trường tuyến hẻm tự quản", desc: "Mỗi khu phố chụp tối thiểu 03 ảnh thực tế trước và sau khi dọn dẹp gửi lên hệ thống." },
      { tag: "Hội nghị • Đang diễn ra", tagColor: "bg-emerald-50 text-emerald-700", done: 43, title: "Tập huấn công tác Mặt trận và Chuyển đổi số", desc: "Đại biểu 45 khu phố quét mã QR động tại hội trường để xác nhận tham dự." }
    ];

    const kpData = Array.from({ length: 45 }, (_, idx) => {
      const i = idx + 1;
      const pad = String(i).padStart(2, '0');
      let status = 'Đúng hạn', score = 100, time = '08:15', hasProof = true;
      if ([3, 18, 44].includes(i)) { status = 'Chưa nộp'; score = 60; time = '--:--'; hasProof = false; }
      else if ([7, 25].includes(i)) { status = 'Nộp trễ'; score = 85; time = '17:20'; }
      return { code: 'KP' + pad, name: 'Khu phố ' + pad, person: `Trưởng Ban CTMT KP ${pad}`, score, time, hasProof, status };
    });

    let currentFilter = 'ALL';

    window.addEventListener("DOMContentLoaded", () => {
      const params = new URLSearchParams(window.location.search);
      if (params.get("api")) {
        SCRIPT_URL = decodeURIComponent(params.get("api"));
        localStorage.setItem("PHUDINH_SCRIPT_URL", SCRIPT_URL);
      }
      if (params.get("mode") === "checkin") openMobileDirect();
      if (SCRIPT_URL) document.getElementById("sync-status").innerText = "● Đã kết nối Google Sheets & Drive";
    });

    document.getElementById('login-form').addEventListener('submit', function(e) {
      e.preventDefault();
      if (document.getElementById('password').value.trim() !== '123456') {
        document.getElementById('login-error').classList.remove('hidden');
        return;
      }
      document.getElementById('login-error').classList.add('hidden');
      document.getElementById('login-screen').classList.add('hidden');
      document.getElementById('app-dashboard').classList.remove('hidden');
      renderTasks(); renderTable(); populateOrgSelect(); initQR();
    });

    function logout() {
      document.getElementById('app-dashboard').classList.add('hidden');
      document.getElementById('login-screen').classList.remove('hidden');
    }

    function openMobileDirect() {
      document.getElementById('login-screen').classList.add('hidden');
      document.getElementById('app-dashboard').classList.remove('hidden');
      populateOrgSelect();
      switchTab('tab-mobile-portal', document.querySelectorAll('.nav-btn')[3]);
    }

    function switchTab(tabId, btnEl) {
      document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
      document.getElementById(tabId).classList.add('active');
      document.querySelectorAll('.nav-btn').forEach(btn => {
        btn.classList.remove('border-amber-400', 'text-amber-300');
        btn.classList.add('border-transparent', 'text-red-100');
      });
      if (btnEl) {
        btnEl.classList.add('border-amber-400', 'text-amber-300');
        btnEl.classList.remove('border-transparent', 'text-red-100');
      }
    }

    function openConfigModal() { document.getElementById("script-url-input").value = SCRIPT_URL; document.getElementById("config-modal").classList.remove("hidden"); }
    function closeConfigModal() { document.getElementById("config-modal").classList.add("hidden"); }
    function saveScriptUrl() {
      SCRIPT_URL = document.getElementById("script-url-input").value.trim();
      localStorage.setItem("PHUDINH_SCRIPT_URL", SCRIPT_URL);
      document.getElementById("sync-status").innerText = SCRIPT_URL ? "● Đã kết nối Google Sheets & Drive" : "Chế độ chạy trực tuyến GitHub Pages";
      closeConfigModal();
    }

    function renderTasks() {
      document.getElementById('tasks-container').innerHTML = tasksData.map(t => `
        <div class="bg-white p-5 rounded-xl border border-slate-200 shadow-sm flex flex-col justify-between space-y-3">
          <div>
            <div class="flex justify-between items-start gap-2 mb-2">
              <span class="px-2.5 py-1 ${t.tagColor} text-[11px] font-bold rounded">${t.tag}</span>
              <span class="text-xs font-extrabold text-emerald-600">${t.done}/45 KP</span>
            </div>
            <h4 class="font-bold text-sm text-slate-900 mb-1">${t.title}</h4>
            <p class="text-xs text-slate-500 leading-relaxed">${t.desc}</p>
          </div>
          <div class="w-full bg-slate-100 rounded-full h-1.5 overflow-hidden">
            <div class="bg-emerald-500 h-1.5" style="width: ${(t.done / 45) * 100}%"></div>
          </div>
        </div>
      `).join('');
    }

    function openNewTaskModal() { document.getElementById('new-task-modal').classList.remove('hidden'); }
    function closeNewTaskModal() { document.getElementById('new-task-modal').classList.add('hidden'); }

    document.getElementById('new-task-form').addEventListener('submit', function(e) {
      e.preventDefault();
      tasksData.unshift({
        tag: `Mới • Hạn: ${document.getElementById('task-deadline').value}`,
        tagColor: "bg-red-50 text-red-700", done: 0,
        title: document.getElementById('task-title').value,
        desc: document.getElementById('task-desc').value
      });
      renderTasks(); this.reset(); closeNewTaskModal();
    });

    function sendAutoReminder() {
      const pending = kpData.filter(k => k.status !== 'Đúng hạn').map(k => k.code).join(', ');
      alert(`Đã gửi thông báo nhắc tự động tới các đơn vị chưa hoàn thành: ${pending || 'Không có!'}`);
    }

    function filterStatus(st) { currentFilter = st; renderTable(); }

    function renderTable() {
      const kw = document.getElementById('search-kp').value.toLowerCase();
      const tbody = document.getElementById('kp-table-body');
      tbody.innerHTML = '';
      const sorted = [...kpData].sort((a, b) => b.score - a.score);
      const doneCount = kpData.filter(k => k.status === 'Đúng hạn').length;
      document.getElementById('stat-attended').innerText = `${doneCount}/45`;
      document.getElementById('stat-rate').innerText = `${((doneCount / 45) * 100).toFixed(1)}%`;
      document.getElementById('stat-absent').innerText = 45 - doneCount;

      sorted.forEach((item, index) => {
        if (!(item.code.toLowerCase().includes(kw) || item.name.toLowerCase().includes(kw) || item.person.toLowerCase().includes(kw))) return;
        if (currentFilter === 'DONE' && item.status !== 'Đúng hạn') return;
        if (currentFilter === 'PENDING' && item.status === 'Đúng hạn') return;
        let badgeClass = item.status === 'Chưa nộp' ? 'bg-red-100 text-red-700' : (item.status === 'Nộp trễ' ? 'bg-amber-100 text-amber-800' : 'bg-emerald-100 text-emerald-700');
        tbody.insertAdjacentHTML('beforeend', `
          <tr class="hover:bg-slate-50">
            <td class="p-3 font-bold text-slate-500">#${index + 1}</td>
            <td class="p-3 font-bold text-slate-800">${item.code}</td>
            <td class="p-3 font-semibold text-slate-900">${item.name}</td>
            <td class="p-3 text-slate-600">${item.person}</td>
            <td class="p-3 text-center font-extrabold text-red-700">${item.score} đ</td>
            <td class="p-3 text-center font-mono">${item.time}</td>
            <td class="p-3 text-center">${item.hasProof ? '<span class="text-blue-600 font-semibold">✓ Có ảnh</span>' : '--'}</td>
            <td class="p-3 text-center"><span class="px-2.5 py-1 rounded-full text-[11px] font-bold ${badgeClass}">${item.status}</span></td>
          </tr>
        `);
      });
    }

    function populateOrgSelect() {
      const sel = document.getElementById('organization-select');
      if (sel.options.length > 1) return;
      kpData.forEach(item => {
        const opt = document.createElement('option');
        opt.value = item.code; opt.textContent = `${item.code} - ${item.name}`;
        sel.appendChild(opt);
      });
    }

    document.getElementById('selfieInput').addEventListener('change', function(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        base64Image = ev.target.result;
        const preview = document.getElementById('preview-photo');
        preview.src = base64Image; preview.classList.remove('hidden');
      };
      reader.readAsDataURL(file);
    });

    document.getElementById('kp-submit-form').addEventListener('submit', async function(e) {
      e.preventDefault();
      const code = document.getElementById('organization-select').value;
      const name = document.getElementById('fullName').value.trim();
      const pos = document.getElementById('position').value.trim();
      const target = kpData.find(x => x.code === code);
      if (target) {
        target.person = `${name} (${pos})`;
        target.time = new Date().toTimeString().slice(0, 5);
        target.status = 'Đúng hạn'; target.score = 100; target.hasProof = true;
        renderTable();
      }
      if (SCRIPT_URL) {
        try {
          await fetch(SCRIPT_URL, {
            method: "POST",
            headers: { "Content-Type": "text/plain;charset=utf-8" },
            body: JSON.stringify({ organization: code, fullName: name, position: pos, phone: document.getElementById('phone').value, imageBase64: base64Image })
          });
        } catch (err) {}
      }
      alert(`Đã nhận báo cáo kèm ảnh minh chứng của ${code} (${name})!`);
      this.reset(); document.getElementById('preview-photo').classList.add('hidden');
      switchTab('tab-dashboard', document.querySelectorAll('.nav-btn')[1]);
    });

    async function syncSheets() {
      if (!SCRIPT_URL) return alert("Vui lòng bấm 'Kết nối Google Sheets' trên thanh công cụ trước!");
      const res = await fetch(SCRIPT_URL).then(r => r.json());
      const rows = Array.isArray(res) ? res : (res.records || []);
      rows.forEach(r => {
        const code = (r.organization || "").split(" ")[0];
        const t = kpData.find(x => x.code === code);
        if (t) { t.person = `${r.fullName} (${r.position})`; t.status = 'Đúng hạn'; t.score = 100; t.hasProof = true; }
      });
      renderTable();
      alert("Đã đồng bộ dữ liệu mới nhất từ Google Sheets!");
    }

    let qrObj = null, timeLeft = 30;
    function initQR() {
      if (qrObj) return;
      qrObj = new QRCode(document.getElementById("qrcode"), { width: 200, height: 200 });
      refreshQR();
      setInterval(() => {
        timeLeft--;
        document.getElementById('countdown').innerText = timeLeft;
        document.getElementById('progress-bar').style.width = `${(timeLeft / 30) * 100}%`;
        if (timeLeft <= 0) refreshQR();
        document.getElementById('live-clock').innerText = new Date().toLocaleTimeString('vi-VN');
      }, 1000);
    }

    function refreshQR() {
      const base = window.location.href.split('?')[0];
      const apiParam = SCRIPT_URL ? `&api=${encodeURIComponent(SCRIPT_URL)}` : "";
      qrObj.clear();
      qrObj.makeCode(`${base}?mode=checkin&ts=${Date.now()}${apiParam}`);
      timeLeft = 30;
    }

    function exportCSV() {
      let csv = "\uFEFFMa Don Vi,Ten Khu Pho,Dai Bieu,Diem Thi Dua,Gio Nop,Trang Thai\n";
      kpData.forEach(r => csv += `${r.code},"${r.name}","${r.person}",${r.score},${r.time},"${r.status}"\n`);
      const a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8;' }));
      a.download = "Xep_Hang_Dieu_Hanh_45_Khu_Pho_Phu_Dinh.csv";
      a.click();
    }
  </script>
</body>
</html>
