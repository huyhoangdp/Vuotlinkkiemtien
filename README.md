# Vuotlinkkiemtien
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VuotLinkKiemTien</title>
    <style>
        :root {
            --bg: #0a0a0a;
            --card: #141414;
            --text: #e0e0e0;
            --accent: #00e676;
            --gold: #ffd740;
            --red: #ff5252;
            --blue: #448aff;
            --border: #2a2a2a;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
        }

        body {
            background: var(--bg);
            color: var(--text);
            min-height: 100vh;
            max-width: 480px;
            margin: 0 auto;
            position: relative;
            overflow-x: hidden;
            -webkit-tap-highlight-color: transparent;
            user-select: none;
        }

        /* ========== HEADER ========== */
        .header {
            background: #111;
            padding: 14px 16px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid var(--accent);
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 20px rgba(0, 230, 118, 0.1);
        }
        .logo {
            font-size: 19px;
            font-weight: 700;
            color: var(--accent);
            letter-spacing: -0.5px;
        }
        .menu-btn {
            background: none;
            border: none;
            color: #fff;
            font-size: 26px;
            cursor: pointer;
            padding: 4px 8px;
            transition: 0.2s;
            line-height: 1;
        }
        .menu-btn:active {
            color: var(--accent);
            transform: scale(0.9);
        }

        /* ========== SIDEBAR ========== */
        .sidebar {
            position: fixed;
            top: 0;
            left: -300px;
            width: 280px;
            height: 100vh;
            background: #0d0d0d;
            z-index: 200;
            transition: left 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            border-right: 2px solid var(--accent);
            overflow-y: auto;
            box-shadow: 8px 0 40px rgba(0, 0, 0, 0.9);
        }
        .sidebar.open {
            left: 0;
        }
        .sidebar-header {
            padding: 18px 16px;
            background: #0a0a0a;
            border-bottom: 1px solid #222;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .sidebar-header span {
            color: var(--accent);
            font-weight: 700;
            font-size: 16px;
        }
        .sidebar-close {
            background: none;
            border: none;
            color: #fff;
            font-size: 22px;
            cursor: pointer;
            padding: 4px 8px;
        }
        .sidebar-menu {
            list-style: none;
            padding: 8px 0;
        }
        .sidebar-menu li a {
            display: block;
            padding: 15px 20px;
            color: #bbb;
            text-decoration: none;
            font-size: 14px;
            border-bottom: 1px solid #1a1a1a;
            transition: 0.2s;
        }
        .sidebar-menu li a:active {
            background: #1a1a1a;
            color: var(--accent);
            padding-left: 26px;
        }

        /* ========== OVERLAY ========== */
        .overlay {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.75);
            z-index: 150;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.3s;
        }
        .overlay.show {
            opacity: 1;
            pointer-events: auto;
        }

        /* ========== AUTH SCREENS ========== */
        .auth-container {
            display: flex;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            padding: 20px;
        }
        .auth-card {
            background: var(--card);
            border-radius: 18px;
            padding: 30px 22px;
            width: 100%;
            max-width: 380px;
            border: 1px solid #2a2a2a;
            box-shadow: 0 12px 50px rgba(0, 0, 0, 0.6);
        }
        .auth-title {
            font-size: 22px;
            color: var(--accent);
            font-weight: 700;
            text-align: center;
            margin-bottom: 6px;
        }
        .auth-subtitle {
            font-size: 12px;
            color: #777;
            text-align: center;
            margin-bottom: 24px;
        }
        .auth-input {
            width: 100%;
            padding: 13px 14px;
            margin: 8px 0;
            background: #0a0a0a;
            border: 1px solid #2a2a2a;
            border-radius: 10px;
            color: #fff;
            font-size: 14px;
            transition: 0.2s;
        }
        .auth-input:focus {
            outline: none;
            border-color: var(--accent);
            box-shadow: 0 0 0 3px rgba(0, 230, 118, 0.08);
        }
        .auth-btn {
            width: 100%;
            padding: 14px;
            margin-top: 14px;
            background: var(--accent);
            color: #000;
            border: none;
            border-radius: 10px;
            font-weight: 700;
            font-size: 15px;
            cursor: pointer;
            transition: 0.2s;
        }
        .auth-btn:active {
            transform: scale(0.97);
            opacity: 0.85;
        }
        .auth-link {
            text-align: center;
            margin-top: 16px;
            font-size: 13px;
            color: #888;
        }
        .auth-link span {
            color: var(--accent);
            cursor: pointer;
            text-decoration: underline;
        }
        .auth-error {
            color: var(--red);
            font-size: 12px;
            text-align: center;
            margin-top: 6px;
            min-height: 18px;
        }

        /* ========== MAIN CONTENT ========== */
        .main-content {
            padding: 16px;
        }

        /* Stats */
        .stats-row {
            display: flex;
            gap: 10px;
            margin-bottom: 14px;
        }
        .stat-card {
            flex: 1;
            background: var(--card);
            border-radius: 14px;
            padding: 16px 12px;
            text-align: center;
            border: 1px solid var(--border);
        }
        .stat-value {
            font-size: 24px;
            font-weight: 700;
            color: var(--gold);
        }
        .stat-label {
            font-size: 11px;
            color: #777;
            margin-top: 4px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }
        .balance-card {
            background: var(--card);
            border-radius: 14px;
            padding: 16px;
            text-align: center;
            border: 1px solid var(--accent);
            margin-bottom: 14px;
        }
        .balance-value {
            font-size: 28px;
            font-weight: 700;
            color: var(--accent);
        }

        /* Panels */
        .panel {
            background: var(--card);
            border-radius: 14px;
            padding: 18px;
            margin-bottom: 14px;
            border: 1px solid var(--border);
            display: none;
        }
        .panel.active {
            display: block;
        }
        .panel h3 {
            color: var(--accent);
            font-size: 16px;
            margin-bottom: 14px;
            padding-bottom: 10px;
            border-bottom: 1px solid #222;
        }

        /* Buttons */
        .btn {
            display: block;
            width: 100%;
            padding: 14px;
            background: var(--accent);
            color: #000;
            border: none;
            border-radius: 10px;
            font-weight: 700;
            font-size: 14px;
            cursor: pointer;
            transition: 0.2s;
            text-align: center;
            margin-top: 10px;
        }
        .btn:active {
            transform: scale(0.97);
            opacity: 0.85;
        }
        .btn-outline {
            background: transparent;
            color: var(--accent);
            border: 1.5px solid var(--accent);
        }

        /* Inputs */
        input[type="text"],
        input[type="number"],
        input[type="password"],
        input[type="file"] {
            width: 100%;
            padding: 13px 14px;
            margin: 8px 0;
            background: #0a0a0a;
            border: 1px solid #2a2a2a;
            border-radius: 10px;
            color: #fff;
            font-size: 14px;
        }
        input:focus {
            outline: none;
            border-color: var(--accent);
        }

        /* Link items */
        .link-item {
            background: #0a0a0a;
            border-radius: 10px;
            padding: 14px;
            margin: 10px 0;
            border: 1px solid #222;
        }
        .link-item a {
            color: var(--blue);
            word-break: break-all;
            font-size: 13px;
            text-decoration: none;
        }
        .link-item .upload-btn {
            display: block;
            width: 100%;
            padding: 10px;
            margin-top: 10px;
            background: #1a1a1a;
            color: #fff;
            border: 1px dashed #444;
            border-radius: 8px;
            text-align: center;
            font-size: 13px;
            cursor: pointer;
        }

        /* Rules box */
        .rules-box {
            background: #0a0a0a;
            border-radius: 12px;
            padding: 16px;
            border: 1px solid #222;
            margin-top: 12px;
        }
        .rules-box ul {
            padding-left: 18px;
            font-size: 13px;
            color: #aaa;
            line-height: 2;
        }
        .rules-box b {
            color: var(--gold);
        }

        /* Referral */
        .ref-link-box {
            background: #0a0a0a;
            padding: 14px;
            border-radius: 10px;
            word-break: break-all;
            font-size: 13px;
            color: var(--blue);
            margin: 10px 0;
            border: 1px solid #222;
        }
        .ref-code {
            color: var(--gold);
            font-weight: 700;
            font-size: 18px;
            text-align: center;
            margin: 8px 0;
        }

        /* Admin */
        .admin-hidden {
            display: none;
        }
        .admin-visible {
            display: block;
        }

        /* Footer */
        .footer {
            text-align: center;
            padding: 20px;
            font-size: 12px;
            color: #555;
            margin-top: 20px;
        }
        .footer .blue-check {
            color: #1d9bf0;
            font-size: 14px;
        }

        /* Toast */
        .toast {
            position: fixed;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%) translateY(100px);
            background: #222;
            color: #fff;
            padding: 14px 24px;
            border-radius: 30px;
            z-index: 999;
            font-size: 14px;
            transition: transform 0.35s cubic-bezier(0.4, 0, 0.2, 1);
            pointer-events: none;
            white-space: nowrap;
            border: 1px solid #333;
        }
        .toast.show {
            transform: translateX(-50%) translateY(0);
        }

        /* Responsive */
        @media (max-width: 360px) {
            .stats-row {
                flex-direction: column;
                gap: 8px;
            }
            .stat-value {
                font-size: 20px;
            }
            .auth-card {
                padding: 22px 16px;
            }
        }
    </style>
</head>
<body>

    <!-- ==================== OVERLAY ==================== -->
    <div class="overlay" id="overlay" onclick="closeSidebar()"></div>

    <!-- ==================== SIDEBAR ==================== -->
    <nav class="sidebar" id="sidebar">
        <div class="sidebar-header">
            <span>⚡ VUOTLINK</span>
            <button class="sidebar-close" onclick="closeSidebar()">✕</button>
        </div>
        <ul class="sidebar-menu">
            <li><a href="#" onclick="switchPanel('home');closeSidebar();">🏠 Trang Chủ</a></li>
            <li><a href="#" onclick="switchPanel('bank');closeSidebar();">🏦 Liên Kết Ngân Hàng</a></li>
            <li><a href="#" onclick="switchPanel('vuotlink');closeSidebar();">🔗 Vượt Link</a></li>
            <li><a href="#" onclick="switchPanel('withdraw');closeSidebar();">💸 Rút Tiền</a></li>
            <li><a href="#" onclick="switchPanel('referral');closeSidebar();">👥 Giới Thiệu Bạn Bè</a></li>
            <li><a href="#" onclick="openAdmin();closeSidebar();" style="color:#ffd740;">⚙️ Admin</a></li>
            <li><a href="https://t.me/xacnhanvuotlink" target="_blank">📢 Nhóm XN Vượt Link</a></li>
            <li><a href="https://t.me/xacnhanrutien" target="_blank">💰 Nhóm XN Rút Tiền</a></li>
            <li><a href="#" onclick="logoutAccount();closeSidebar();">🚪 Đăng Xuất</a></li>
        </ul>
    </nav>

    <!-- ==================== HEADER ==================== -->
    <header class="header" id="header" style="display:none;">
        <div class="logo">⚡ VUOTLINK</div>
        <button class="menu-btn" onclick="openSidebar()">☰</button>
    </header>

    <!-- ==================== LOGIN SCREEN ==================== -->
    <div class="auth-container" id="loginScreen">
        <div class="auth-card">
            <div class="auth-title">💰 VUOTLINKKIEMTIEN</div>
            <div class="auth-subtitle">Đăng nhập để bắt đầu kiếm tiền</div>
            <input type="text" class="auth-input" id="loginUser" placeholder="Tên đăng nhập (không dấu, không cách)">
            <input type="password" class="auth-input" id="loginPass" placeholder="Mật khẩu">
            <div class="auth-error" id="loginError"></div>
            <button class="auth-btn" onclick="handleLogin()">ĐĂNG NHẬP</button>
            <div class="auth-link">Chưa có tài khoản? <span onclick="showRegister()">Đăng ký ngay</span></div>
        </div>
    </div>

    <!-- ==================== REGISTER SCREEN ==================== -->
    <div class="auth-container" id="registerScreen" style="display:none;">
        <div class="auth-card">
            <div class="auth-title">📝 ĐĂNG KÝ</div>
            <div class="auth-subtitle">Tạo tài khoản để kiếm tiền</div>
            <input type="text" class="auth-input" id="regUser" placeholder="Tên đăng nhập (không dấu, không cách)">
            <input type="password" class="auth-input" id="regPass" placeholder="Mật khẩu">
            <input type="password" class="auth-input" id="regPassConfirm" placeholder="Nhập lại mật khẩu">
            <input type="text" class="auth-input" id="regPhone" placeholder="Số điện thoại">
            <div class="auth-error" id="regError"></div>
            <button class="auth-btn" onclick="handleRegister()">ĐĂNG KÝ</button>
            <div class="auth-link">Đã có tài khoản? <span onclick="showLogin()">Đăng nhập</span></div>
        </div>
    </div>

    <!-- ==================== MAIN CONTENT ==================== -->
    <div class="main-content" id="mainContent" style="display:none;">

        <!-- HOME PANEL -->
        <div class="panel active" id="panel-home">
            <div class="stats-row">
                <div class="stat-card">
                    <div class="stat-value" id="todayLinkCount">0</div>
                    <div class="stat-label">Link đã vượt</div>
                </div>
                <div class="stat-card">
                    <div class="stat-value" id="todayRevenue">0đ</div>
                    <div class="stat-label">Doanh thu hôm nay</div>
                </div>
            </div>
            <div class="balance-card">
                <div class="stat-label">TỔNG SỐ DƯ</div>
                <div class="balance-value" id="totalBalance">0đ</div>
            </div>
            <div class="rules-box">
                <p style="color:var(--accent);font-weight:700;margin-bottom:8px;">📋 QUY ĐỊNH</p>
                <ul>
                    <li>Vượt <b>1 link</b> = <b>500đ</b></li>
                    <li>Giới hạn <b>5 link/ngày</b></li>
                    <li>Rút tối thiểu: <b>50.000đ</b></li>
                    <li>Giới thiệu bạn: <b>+2.000đ</b></li>
                    <li>Nhận <b>10%</b> từ thu nhập bạn bè</li>
                </ul>
            </div>
        </div>

        <!-- BANK PANEL -->
        <div class="panel" id="panel-bank">
            <h3>🏦 LIÊN KẾT NGÂN HÀNG</h3>
            <input type="text" id="bankNameInput" placeholder="Tên ngân hàng (VD: Vietcombank)">
            <input type="text" id="bankNumberInput" placeholder="Số tài khoản">
            <input type="text" id="bankHolderInput" placeholder="Tên chủ tài khoản">
            <button class="btn" onclick="saveBank()">💾 LƯU THÔNG TIN</button>
            <div id="bankInfoDisplay" style="margin-top:12px;font-size:13px;color:#aaa;text-align:center;"></div>
        </div>

        <!-- VUOT LINK PANEL -->
        <div class="panel" id="panel-vuotlink">
            <h3>🔗 VƯỢT LINK</h3>
            <p style="font-size:13px;color:#aaa;">Còn lại: <b id="remainingLinks" style="color:var(--gold);">5</b> link hôm nay</p>
            <div id="linkListContainer"></div>
            <p style="font-size:11px;color:#ff9800;margin-top:10px;">⚠️ Vượt link xong phải tải ảnh xác minh!</p>
        </div>

        <!-- WITHDRAW PANEL -->
        <div class="panel" id="panel-withdraw">
            <h3>💸 RÚT TIỀN</h3>
            <p style="font-size:13px;color:#aaa;">Số dư: <b id="withdrawBal" style="color:var(--accent);">0đ</b></p>
            <p style="font-size:12px;color:#ff9800;">Tối thiểu: 50.000đ</p>
            <input type="number" id="withdrawAmountInput" placeholder="Nhập số tiền muốn rút">
            <p style="font-size:12px;color:#888;">Tiền về tài khoản đã liên kết</p>
            <button class="btn" onclick="requestWithdraw()">📤 GỬI YÊU CẦU RÚT</button>
        </div>

        <!-- REFERRAL PANEL -->
        <div class="panel" id="panel-referral">
            <h3>👥 GIỚI THIỆU BẠN BÈ</h3>
            <p style="font-size:13px;color:#aaa;">Link giới thiệu của bạn:</p>
            <div class="ref-link-box" id="refLinkBox"></div>
            <p style="text-align:center;">Mã mời: <span class="ref-code" id="refCodeDisplay"></span></p>
            <p style="font-size:12px;color:#888;text-align:center;">+2.000đ khi bạn đăng ký | +10% thu nhập từ bạn</p>
            <button class="btn" onclick="copyRefLink()">📋 SAO CHÉP LINK</button>
        </div>

        <!-- ADMIN PANEL -->
        <div class="panel" id="panel-admin" style="display:none;">
            <h3>⚙️ ADMIN PANEL</h3>
            <input type="password" id="adminPassInput" placeholder="Nhập mật khẩu admin">
            <button class="btn" onclick="verifyAdminPass()">🔓 XÁC NHẬN</button>
            <div id="adminContent" style="display:none;margin-top:16px;">
                <h4 style="color:var(--gold);margin-bottom:10px;">Quản lý link vượt</h4>
                <div id="adminLinkListContainer"></div>
                <input type="text" id="newLinkInput" placeholder="Dán link mới vào đây">
                <button class="btn" onclick="addNewLink()">➕ THÊM LINK</button>
                <p style="font-size:11px;color:#888;margin-top:8px;">Bấm vào link bên trên để xóa</p>
            </div>
        </div>

        <!-- FOOTER -->
        <div class="footer">
            Admin by Huy Hoang <span class="blue-check">✅</span>
        </div>
    </div>

    <!-- ==================== TOAST ==================== -->
    <div class="toast" id="toast"></div>

    <script>
        // ==================== STORAGE KEY ====================
        const DB_KEY = 'vuotlink_db_v2';

        // ==================== DEFAULT DATABASE ====================
        function getDefaultDB() {
            return {
                users: {},
                links: [
                    'https://example.com/vuot-link-1',
                    'https://example.com/vuot-link-2',
                    'https://example.com/vuot-link-3',
                    'https://example.com/vuot-link-4',
                    'https://example.com/vuot-link-5'
                ],
                currentUser: null,
                adminPassEncoded: btoa('huyhoang2024')
            };
        }

        function loadDB() {
            let raw = localStorage.getItem(DB_KEY);
            if (!raw) {
                let def = getDefaultDB();
                saveDB(def);
                return def;
            }
            try {
                return JSON.parse(raw);
            } catch (e) {
                let def = getDefaultDB();
                saveDB(def);
                return def;
            }
        }

        function saveDB(db) {
            localStorage.setItem(DB_KEY, JSON.stringify(db));
        }

        // ==================== UTILS ====================
        function generateRefCode() {
            let chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
            let code = 'REF';
            for (let i = 0; i < 6; i++) {
                code += chars.charAt(Math.floor(Math.random() * chars.length));
            }
            return code;
        }

        function formatMoney(amount) {
            return amount.toLocaleString('vi-VN') + 'đ';
        }

        function getToday() {
            return new Date().toDateString();
        }

        function resetDaily(user) {
            let today = getToday();
            if (user.lastResetDate !== today) {
                user.todayLinks = 0;
                user.todayEarnings = 0;
                user.lastResetDate = today;
            }
            return user;
        }

        function getCurrentUser() {
            let db = loadDB();
            if (!db.currentUser) return null;
            let user = db.users[db.currentUser];
            if (!user) return null;
            user = resetDaily(user);
            db.users[db.currentUser] = user;
            saveDB(db);
            return user;
        }

        // ==================== TOAST ====================
        let toastTimer;

        function showToast(msg) {
            let t = document.getElementById('toast');
            t.textContent = msg;
            t.classList.add('show');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                t.classList.remove('show');
            }, 2200);
        }

        // ==================== SIDEBAR ====================
        function openSidebar() {
            document.getElementById('sidebar').classList.add('open');
            document.getElementById('overlay').classList.add('show');
        }

        function closeSidebar() {
            document.getElementById('sidebar').classList.remove('open');
            document.getElementById('overlay').classList.remove('show');
        }

        // ==================== SCREEN SWITCHING ====================
        function showLogin() {
            document.getElementById('loginScreen').style.display = 'flex';
            document.getElementById('registerScreen').style.display = 'none';
            document.getElementById('header').style.display = 'none';
            document.getElementById('mainContent').style.display = 'none';
        }

        function showRegister() {
            document.getElementById('loginScreen').style.display = 'none';
            document.getElementById('registerScreen').style.display = 'flex';
            document.getElementById('header').style.display = 'none';
            document.getElementById('mainContent').style.display = 'none';
        }

        function showMainApp() {
            document.getElementById('loginScreen').style.display = 'none';
            document.getElementById('registerScreen').style.display = 'none';
            document.getElementById('header').style.display = 'flex';
            document.getElementById('mainContent').style.display = 'block';
            refreshAllUI();
        }

        // ==================== VALIDATION ====================
        function validateUsername(u) {
            if (!u || u.length < 3) return 'Tên đăng nhập ít nhất 3 ký tự';
            if (u.length > 20) return 'Tên đăng nhập tối đa 20 ký tự';
            if (!/^[a-z0-9_]+$/.test(u)) return 'Tên đăng nhập chỉ gồm chữ thường, số, dấu gạch dưới, không dấu, không cách';
            return null;
        }

        function validatePassword(p) {
            if (!p || p.length < 4) return 'Mật khẩu ít nhất 4 ký tự';
            return null;
        }

        function validatePhone(phone) {
            if (!phone || phone.length < 9) return 'Số điện thoại không hợp lệ';
            if (!/^[0-9]{9,11}$/.test(phone)) return 'Số điện thoại chỉ gồm chữ số, 9-11 số';
            return null;
        }

        // ==================== REGISTER ====================
        function handleRegister() {
            let username = document.getElementById('regUser').value.trim().toLowerCase();
            let password = document.getElementById('regPass').value;
            let passConfirm = document.getElementById('regPassConfirm').value;
            let phone = document.getElementById('regPhone').value.trim();
            let errEl = document.getElementById('regError');

            errEl.textContent = '';

            let err = validateUsername(username);
            if (err) { errEl.textContent = err; return; }

            err = validatePassword(password);
            if (err) { errEl.textContent = err; return; }

            if (password !== passConfirm) {
                errEl.textContent = 'Mật khẩu nhập lại không khớp';
                return;
            }

            err = validatePhone(phone);
            if (err) { errEl.textContent = err; return; }

            let db = loadDB();
            if (db.users[username]) {
                errEl.textContent = 'Tên đăng nhập đã tồn tại!';
                return;
            }

            // Tạo user mới
            let newUser = {
                username: username,
                password: password,
                phone: phone,
                balance: 0,
                todayLinks: 0,
                todayEarnings: 0,
                lastResetDate: getToday(),
                bankName: '',
                bankNumber: '',
                bankHolder: '',
                refCode: generateRefCode(),
                referredBy: null,
                refEarnings: 0
            };

            db.users[username] = newUser;
            saveDB(db);

            // Xử lý mã giới thiệu nếu có
            let pendingRef = sessionStorage.getItem('pendingRef');
            if (pendingRef) {
                for (let key in db.users) {
                    if (db.users[key].refCode === pendingRef && key !== username) {
                        newUser.referredBy = key;
                        db.users[key].balance += 2000;
                        db.users[key].refEarnings += 2000;
                        db.users[username] = newUser;
                        saveDB(db);
                        break;
                    }
                }
                sessionStorage.removeItem('pendingRef');
            }

            showToast('✅ Đăng ký thành công! Hãy đăng nhập.');
            document.getElementById('regUser').value = '';
            document.getElementById('regPass').value = '';
            document.getElementById('regPassConfirm').value = '';
            document.getElementById('regPhone').value = '';
            showLogin();
        }

        // ==================== LOGIN ====================
        function handleLogin() {
            let username = document.getElementById('loginUser').value.trim().toLowerCase();
            let password = document.getElementById('loginPass').value;
            let errEl = document.getElementById('loginError');

            errEl.textContent = '';

            if (!username || !password) {
                errEl.textContent = 'Vui lòng nhập đầy đủ thông tin';
                return;
            }

            let db = loadDB();
            let user = db.users[username];

            if (!user) {
                errEl.textContent = 'Tài khoản không tồn tại!';
                return;
            }

            if (user.password !== password) {
                errEl.textContent = 'Sai mật khẩu!';
                return;
            }

            db.currentUser = username;
            user = resetDaily(user);
            db.users[username] = user;
            saveDB(db);

            document.getElementById('loginUser').value = '';
            document.getElementById('loginPass').value = '';
            showToast('✅ Đăng nhập thành công!');
            showMainApp();
        }

        // ==================== LOGOUT ====================
        function logoutAccount() {
            if (confirm('Bạn muốn đăng xuất?')) {
                let db = loadDB();
                db.currentUser = null;
                saveDB(db);
                showLogin();
                showToast('👋 Đã đăng xuất!');
            }
        }

        // ==================== PANEL SWITCHING ====================
        function switchPanel(name) {
            let panels = document.querySelectorAll('#mainContent .panel');
            panels.forEach(p => p.classList.remove('active'));
            let target = document.getElementById('panel-' + name);
            if (target) target.classList.add('active');
            document.getElementById('panel-admin').style.display = 'none';
            refreshAllUI();
        }

        function openAdmin() {
            let panels = document.querySelectorAll('#mainContent .panel');
            panels.forEach(p => p.classList.remove('active'));
            document.getElementById('panel-admin').style.display = 'block';
            document.getElementById('panel-admin').classList.add('active');
        }

        // ==================== BANK ====================
        function saveBank() {
            let user = getCurrentUser();
            if (!user) return;
            let db = loadDB();
            user.bankName = document.getElementById('bankNameInput').value.trim();
            user.bankNumber = document.getElementById('bankNumberInput').value.trim();
            user.bankHolder = document.getElementById('bankHolderInput').value.trim();
            db.users[user.username] = user;
            saveDB(db);
            refreshBankDisplay();
            showToast('✅ Đã lưu thông tin ngân hàng!');
        }

        function refreshBankDisplay() {
            let user = getCurrentUser();
            if (!user) return;
            let display = document.getElementById('bankInfoDisplay');
            document.getElementById('bankNameInput').value = user.bankName || '';
            document.getElementById('bankNumberInput').value = user.bankNumber || '';
            document.getElementById('bankHolderInput').value = user.bankHolder || '';
            if (user.bankName && user.bankNumber) {
                display.innerHTML = `🏦 ${user.bankName}<br>📋 ${user.bankNumber}<br>👤 ${user.bankHolder}`;
            } else {
                display.innerHTML = '<span style="color:#ff9800;">⚠️ Chưa liên kết ngân hàng</span>';
            }
        }

        // ==================== VUOT LINK ====================
        function refreshLinkList() {
            let user = getCurrentUser();
            let db = loadDB();
            if (!user) return;

            let remaining = Math.max(0, 5 - user.todayLinks);
            document.getElementById('remainingLinks').textContent = remaining;

            let container = document.getElementById('linkListContainer');
            if (remaining <= 0) {
                container.innerHTML = '<p style="text-align:center;color:#ff9800;">⚠️ Hết lượt vượt link hôm nay!</p>';
                return;
            }

            let html = '';
            db.links.forEach((link, i) => {
                html += `
                <div class="link-item">
                    <a href="${link}" target="_blank" rel="noopener">🔗 ${link}</a>
                    <p style="font-size:12px;color:var(--gold);margin-top:4px;">+500đ</p>
                    <label class="upload-btn">
                        📷 Tải ảnh xác minh
                        <input type="file" accept="image/*" style="display:none;" onchange="submitVuotLink(${i}, this)">
                    </label>
                </div>`;
            });
            container.innerHTML = html;
        }

        function submitVuotLink(linkIndex, fileInput) {
            if (!fileInput.files || fileInput.files.length === 0) return;
            let user = getCurrentUser();
            if (!user) return;
            if (user.todayLinks >= 5) {
                showToast('⚠️ Hết lượt vượt link hôm nay!');
                fileInput.value = '';
                return;
            }
            let db = loadDB();
            user.todayLinks += 1;
            user.todayEarnings += 500;
            user.balance += 500;
            db.users[user.username] = user;

            // Hoa hồng cho người giới thiệu
            if (user.referredBy && db.users[user.referredBy]) {
                let refUser = db.users[user.referredBy];
                let commission = Math.floor(500 * 0.1);
                refUser.balance += commission;
                refUser.refEarnings += commission;
                db.users[user.referredBy] = refUser;
            }

            saveDB(db);
            fileInput.value = '';

            // Mô phỏng gửi Telegram
            console.log('[TELEGRAM - vuotlink]', {
                user: user.username,
                linkIndex: linkIndex,
                amount: 500,
                totalToday: user.todayLinks
            });

            refreshAllUI();
            showToast('✅ Xác minh thành công! +500đ');
        }

        // ==================== WITHDRAW ====================
        function requestWithdraw() {
            let user = getCurrentUser();
            if (!user) return;
            let amountStr = document.getElementById('withdrawAmountInput').value.trim();
            let amount = parseInt(amountStr);

            if (!user.bankName || !user.bankNumber) {
                showToast('⚠️ Vui lòng liên kết ngân hàng trước!');
                return;
            }
            if (isNaN(amount) || amount < 50000) {
                showToast('⚠️ Số tiền rút tối thiểu là 50.000đ!');
                return;
            }
            if (amount > user.balance) {
                showToast('⚠️ Số dư không đủ!');
                return;
            }

            if (!confirm(`Xác nhận rút ${formatMoney(amount)} về ${user.bankName}?`)) return;

            let db = loadDB();
            user.balance -= amount;
            db.users[user.username] = user;
            saveDB(db);

            // Mô phỏng gửi Telegram
            console.log('[TELEGRAM - rutien]', {
                user: user.username,
                amount: amount,
                bank: user.bankName,
                stk: user.bankNumber,
                holder: user.bankHolder,
                remaining: user.balance
            });

            document.getElementById('withdrawAmountInput').value = '';
            refreshAllUI();
            showToast('✅ Đã gửi yêu cầu rút tiền!');
        }

        // ==================== REFERRAL ====================
        function refreshRefInfo() {
            let user = getCurrentUser();
            if (!user) return;
            let baseUrl = window.location.origin + window.location.pathname;
            let fullRefLink = baseUrl + '?ref=' + user.refCode;
            document.getElementById('refLinkBox').textContent = fullRefLink;
            document.getElementById('refCodeDisplay').textContent = user.refCode;
        }

        function copyRefLink() {
            let link = document.getElementById('refLinkBox').textContent;
            navigator.clipboard.writeText(link).then(() => {
                showToast('📋 Đã sao chép link!');
            }).catch(() => {
                prompt('Sao chép link này:', link);
                showToast('📋 Hãy copy link trong hộp thoại');
            });
        }

        // ==================== ADMIN ====================
        function verifyAdminPass() {
            let passInput = document.getElementById('adminPassInput').value;
            let db = loadDB();
            let realPass = atob(db.adminPassEncoded);
            if (passInput === realPass) {
                document.getElementById('adminContent').style.display = 'block';
                refreshAdminLinks();
                showToast('✅ Admin đăng nhập thành công!');
            } else {
                showToast('❌ Sai mật khẩu admin!');
            }
        }

        function refreshAdminLinks() {
            let db = loadDB();
            let container = document.getElementById('adminLinkListContainer');
            let html = '';
            db.links.forEach((link, i) => {
                html += `
                <div class="link-item" style="cursor:pointer;" onclick="deleteLink(${i})">
                    🗑️ ${link}
                </div>`;
            });
            container.innerHTML = html || '<p style="color:#888;">Chưa có link nào</p>';
        }

        function addNewLink() {
            let newLink = document.getElementById('newLinkInput').value.trim();
            if (!newLink) { showToast('⚠️ Vui lòng nhập link!'); return; }
            let db = loadDB();
            db.links.push(newLink);
            saveDB(db);
            document.getElementById('newLinkInput').value = '';
            refreshAdminLinks();
            refreshLinkList();
            showToast('✅ Đã thêm link!');
        }

        function deleteLink(index) {
            if (!confirm('Xóa link này?')) return;
            let db = loadDB();
            db.links.splice(index, 1);
            saveDB(db);
            refreshAdminLinks();
            refreshLinkList();
            showToast('🗑️ Đã xóa link!');
        }

        // ==================== REFRESH ALL UI ====================
        function refreshAllUI() {
            let user = getCurrentUser();
            if (!user) return;

            document.getElementById('todayLinkCount').textContent = user.todayLinks;
            document.getElementById('todayRevenue').textContent = formatMoney(user.todayEarnings);
            document.getElementById('totalBalance').textContent = formatMoney(user.balance);
            document.getElementById('withdrawBal').textContent = formatMoney(user.balance);

            refreshBankDisplay();
            refreshLinkList();
            refreshRefInfo();
        }

        // ==================== INIT ====================
        function init() {
            // Xử lý ref từ URL
            let params = new URLSearchParams(window.location.search);
            let refParam = params.get('ref');
            if (refParam) {
                sessionStorage.setItem('pendingRef', refParam);
            }

            let db = loadDB();
            if (db.currentUser && db.users[db.currentUser]) {
                showMainApp();
            } else {
                showLogin();
            }
        }

        // Chạy init
        init();

        console.log('%c💀 VUOTLINKKIEMTIEN %cReady',
            'color:#00e676;font-size:16px;', 'color:#fff;');
        console.log('%c👑 Admin by Huy Hoang ✅', 'color:#ffd740;');
    </script>
</body>
</html>

