<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no" />
  <title>Đăng Ký Áo Đấu | Football Team</title>
  
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700&display=swap" rel="stylesheet">

  <style>
    /* --- CSS GIAO DIỆN --- */
    :root {
      --primary: #10b981; --primary-hover: #059669;
      --bg-dark: #0f172a; --card-bg: rgba(30, 41, 59, 0.9);
      --text-main: #f1f5f9; --text-muted: #94a3b8;
      --border: rgba(255, 255, 255, 0.1); --input-bg: rgba(0, 0, 0, 0.3);
      --radius: 16px; --danger: #ef4444; --warning: #f59e0b;
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body {
      margin: 0; font-family: 'Be Vietnam Pro', sans-serif;
      background-color: var(--bg-dark);
      background-image: radial-gradient(at 0% 0%, rgba(16, 185, 129, 0.15) 0px, transparent 50%), radial-gradient(at 100% 100%, rgba(59, 130, 246, 0.15) 0px, transparent 50%);
      background-attachment: fixed; color: var(--text-main);
      min-height: 100vh; display: flex; justify-content: center; padding: 20px 16px;
    }
    .container { width: 100%; max-width: 600px; animation: fadeIn 0.6s ease-out; }
    .card {
      background: var(--card-bg); backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px);
      border: 1px solid var(--border); border-radius: var(--radius); padding: 24px;
      box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5); margin-bottom: 24px;
    }
    h1 { margin: 0 0 8px; font-size: 24px; font-weight: 700; background: linear-gradient(to right, #fff, #a7f3d0); -webkit-background-clip: text; -webkit-text-fill-color: transparent; text-align: center; }
    .subtitle { text-align: center; color: var(--text-muted); font-size: 13px; margin-bottom: 24px; line-height: 1.5; }
    
    /* Form Style */
    .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 16px; }
    .form-group { display: flex; flex-direction: column; }
    label { font-size: 13px; font-weight: 600; color: var(--text-muted); margin-bottom: 6px; }
    input, select, textarea { width: 100%; padding: 12px; font-size: 15px; font-family: inherit; color: #fff; background: var(--input-bg); border: 1px solid var(--border); border-radius: 12px; outline: none; transition: all 0.2s ease; }
    input:focus, select:focus, textarea:focus { border-color: var(--primary); box-shadow: 0 0 0 4px rgba(16, 185, 129, 0.15); background: rgba(0, 0, 0, 0.5); }
    
    .btn { width: 100%; padding: 14px; border-radius: 12px; font-weight: 600; font-size: 15px; cursor: pointer; border: none; display: flex; align-items: center; justify-content: center; gap: 8px; margin-top: 20px;}
    .btn-primary { background: linear-gradient(135deg, var(--primary), var(--primary-hover)); color: #022c22; }
    .btn-cancel { background: rgba(255,255,255,0.1); color: #fff; margin-top: 10px; display: none; } /* Nút hủy sửa */

    .btn-copy { background: rgba(255,255,255,0.1); color: #fff; padding: 4px 8px; font-size: 11px; border-radius: 6px; margin-left: 8px; cursor: pointer; }

    /* Success View */
    #success-view { display: none; text-align: center; }
    .bank-card { margin-top: 24px; background: #fff; color: #1e293b; padding: 20px; border-radius: 16px; text-align: center; position: relative; overflow: hidden; }
    .bank-card::before { content:""; position: absolute; top:0; left:0; width:100%; height:6px; background: linear-gradient(90deg, var(--primary), #3b82f6); }
    .qr-code { width: 180px; height: 180px; margin: 10px auto; display: block; border-radius: 8px; border: 1px solid #e2e8f0; }
    .bank-info-row { display: flex; justify-content: space-between; font-size: 13px; border-bottom: 1px dashed #cbd5e1; padding: 8px 0; }
    .bank-info-row:last-child { border: none; }
    .bank-val { font-weight: 700; color: #0f172a; }

    /* List & Actions */
    .list-header { margin-top: 30px; font-size: 18px; font-weight: 700; color: #fff; display: flex; justify-content: space-between; align-items: center; }
    .player-list { list-style: none; padding: 0; margin: 15px 0 0; }
    .player-item { background: rgba(255,255,255,0.03); border: 1px solid var(--border); border-radius: 12px; padding: 12px; margin-bottom: 10px; display: flex; justify-content: space-between; align-items: center; }
    .p-left { display: flex; gap: 12px; align-items: center; flex: 1; }
    .p-number { background: var(--primary); color: #022c22; font-weight: 800; width: 36px; height: 36px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 14px; flex-shrink: 0; }
    .p-info { display: flex; flex-direction: column; }
    .p-name { font-weight: 600; color: #fff; font-size: 14px; }
    .p-meta { font-size: 12px; color: var(--text-muted); margin-top: 2px; }
    
    /* Nút hành động nhỏ */
    .p-actions { display: flex; gap: 6px; margin-left: 10px; }
    .action-btn { width: 32px; height: 32px; border-radius: 8px; border: 1px solid var(--border); background: rgba(0,0,0,0.3); color: #fff; cursor: pointer; display: flex; align-items: center; justify-content: center; font-size: 14px; transition: 0.2s; }
    .action-btn.edit:hover { background: var(--primary); color: #022c22; }
    .action-btn.del:hover { background: var(--danger); border-color: var(--danger); }

    @media (max-width: 600px) { .form-grid { grid-template-columns: 1fr; } }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
  </style>
</head>
<body>

<div class="container">
  
  <div class="card" id="form-card">
    <h1 id="form-title">Đăng Ký Áo Đấu</h1>
    <p class="subtitle" id="form-sub">Nhập thông tin để đăng ký và nhận mã QR.</p>

    <form id="jerseyForm">
      <input type="hidden" id="edit-key" value=""> <div class="form-grid">
        <div class="form-group">
          <label>Họ và tên</label>
          <input id="name" type="text" placeholder="Nguyễn Văn A" required>
        </div>
        <div class="form-group">
          <label>SĐT</label>
          <input id="phone" type="tel" placeholder="09xx..." required>
        </div>
      </div>

      <div class="form-grid">
        <div class="form-group">
          <label>Số áo (0-99)</label>
          <input id="number" type="number" min="0" max="99" placeholder="Số..." required>
        </div>
        <div class="form-group">
          <label>Size áo</label>
          <select id="size" required>
            <option value="" disabled selected>Chọn size</option>
            <option>S</option><option>M</option><option>L</option>
            <option>XL</option><option>XXL</option><option>3XL</option>
          </select>
        </div>
      </div>

      <div class="form-group">
        <label>Ghi chú</label>
        <textarea id="comment" rows="2" placeholder="VD: Tên in sau lưng..."></textarea>
      </div>

      <button type="submit" class="btn btn-primary" id="submitBtn">Đăng ký & Thanh toán</button>
      <button type="button" class="btn btn-cancel" id="cancelBtn">Hủy chỉnh sửa</button>
    </form>
  </div>

  <div id="success-view">
    <div class="card">
      <div style="font-size: 40px; margin-bottom: 10px;">🎉</div>
      <h2 style="margin:0 0 5px 0; color:#fff;">Thành công!</h2>
      <p style="color:var(--text-muted); font-size:13px; margin:0;">Thông tin đã được lưu lại.</p>
      
      <div class="bank-card">
        <h3 style="margin:0 0 10px; color:#10b981;">Quét mã QR để thanh toán</h3>
        <img id="qr-img" class="qr-code" src="" alt="QR Code" />
        <div style="margin-top:15px; text-align:left;">
          <div class="bank-info-row">
            <span>Ngân hàng:</span><span class="bank-val" id="b-bank">MB</span>
          </div>
          <div class="bank-info-row">
            <span>Số tài khoản:</span>
            <span><span class="bank-val" id="b-num">...</span><button class="btn-copy" onclick="copyToClipboard()">Copy</button></span>
          </div>
          <div class="bank-info-row">
            <span>Chủ tài khoản:</span><span class="bank-val" id="b-owner">...</span>
          </div>
          <div class="bank-info-row">
            <span>Số tiền:</span><span class="bank-val" style="color:var(--danger)" id="b-amount">...</span>
          </div>
          <div class="bank-info-row">
            <span>Nội dung:</span><span class="bank-val" style="font-size:12px" id="b-content">...</span>
          </div>
        </div>
      </div>
      <button class="btn btn-primary" onclick="resetView()" style="margin-top:15px">Quay lại form</button>
    </div>
  </div>

  <div class="list-header">
    Danh sách (<span id="count">0</span>)
  </div>
  <div id="loading" style="text-align:center; color:#94a3b8; font-style:italic;">Đang tải...</div>
  <ul id="playerList" class="player-list"></ul>
</div>

<script type="module">
  // ================= CẤU HÌNH =================
  const BANK_ID = "SHB";         
  const ACCOUNT_NO = "0896046194"; 
  const ACCOUNT_NAME = "NGUYEN VAN TOAN"; 
  const JERSEY_PRICE = 200000;  
  // ============================================

  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
  import { getDatabase, ref, push, update, remove, onValue } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-database.js";

  const firebaseConfig = {
    apiKey: "AIzaSyATSm-bKSIwD06Jx1au3NE4M6sFgI4JGfY",
    authDomain: "love-memories-4c8e7.firebaseapp.com",
    databaseURL: "https://love-memories-4c8e7-default-rtdb.firebaseio.com",
    projectId: "love-memories-4c8e7",
    storageBucket: "love-memories-4c8e7.firebasestorage.app",
    messagingSenderId: "945710208369",
    appId: "1:945710208369:web:223492f7b81e6492b3d2d0"
  };

  const app = initializeApp(firebaseConfig);
  const db = getDatabase(app);
  const playersRef = ref(db, 'dangky_ao');

  // --- 1. HIỂN THỊ DANH SÁCH ---
  onValue(playersRef, (snapshot) => {
    const listEl = document.getElementById('playerList');
    const countEl = document.getElementById('count');
    document.getElementById('loading').style.display = 'none';
    listEl.innerHTML = "";
    
    if (snapshot.exists()) {
      const dataArr = [];
      snapshot.forEach(childSnapshot => {
        dataArr.push({
          key: childSnapshot.key, // Lấy ID để sửa/xóa
          ...childSnapshot.val()
        });
      });

      countEl.innerText = dataArr.length;
      dataArr.sort((a, b) => a.number - b.number);
      
      dataArr.forEach(p => {
        const li = document.createElement('li');
        li.className = 'player-item';
        // HTML hiển thị nút Sửa (edit) và Xóa (del)
        li.innerHTML = `
          <div class="p-left">
            <div class="p-number">${p.number}</div>
            <div class="p-info">
              <span class="p-name">${escapeHtml(p.name)}</span>
              <span class="p-meta">Size: ${p.size} | ${p.style || 'Cầu thủ'}</span>
            </div>
          </div>
          <div class="p-actions">
            <button class="action-btn edit" onclick="window.startEdit('${p.key}', '${escapeHtml(p.name)}', '${p.phone}', ${p.number}, '${p.size}', '${escapeHtml(p.comment || '')}')">✏️</button>
            <button class="action-btn del" onclick="window.deleteItem('${p.key}', '${escapeHtml(p.name)}')">🗑️</button>
          </div>
        `;
        listEl.appendChild(li);
      });
    } else {
      countEl.innerText = "0";
      listEl.innerHTML = `<li style="text-align:center; color:#94a3b8">Chưa có ai đăng ký.</li>`;
    }
  });

  // --- 2. XỬ LÝ SUBMIT (THÊM MỚI HOẶC CẬP NHẬT) ---
  const form = document.getElementById('jerseyForm');
  const editKeyInput = document.getElementById('edit-key');
  const submitBtn = document.getElementById('submitBtn');
  const cancelBtn = document.getElementById('cancelBtn');
  const titleEl = document.getElementById('form-title');

  form.addEventListener('submit', (e) => {
    e.preventDefault();
    submitBtn.disabled = true; 
    
    const key = editKeyInput.value; // Nếu có key -> Đang sửa
    const name = document.getElementById('name').value.trim();
    
    const data = {
      name: name,
      phone: document.getElementById('phone').value.trim(),
      number: Number(document.getElementById('number').value),
      size: document.getElementById('size').value,
      comment: document.getElementById('comment').value.trim(),
      timestamp: Date.now()
    };

    if (key) {
      // --> CHẾ ĐỘ SỬA
      update(ref(db, 'dangky_ao/' + key), data)
        .then(() => {
          alert("✅ Đã cập nhật thông tin!");
          resetFormMode();
        })
        .catch(err => alert("Lỗi: " + err.message))
        .finally(() => submitBtn.disabled = false);
    } else {
      // --> CHẾ ĐỘ THÊM MỚI
      push(playersRef, data)
        .then(() => {
          showPayment(name, data.number);
        })
        .catch(err => alert("Lỗi: " + err.message))
        .finally(() => submitBtn.disabled = false);
    }
  });

  // --- 3. CÁC HÀM XỬ LÝ ---
  
  // Hàm bắt đầu sửa (Gán vào window để gọi từ HTML)
  window.startEdit = function(key, name, phone, number, size, comment) {
    // Cuộn lên form
    document.getElementById('form-card').scrollIntoView({ behavior: 'smooth' });
    
    // Điền dữ liệu vào form
    document.getElementById('name').value = name;
    document.getElementById('phone').value = phone;
    document.getElementById('number').value = number;
    document.getElementById('size').value = size;
    document.getElementById('comment').value = comment;
    editKeyInput.value = key; // Lưu key lại

    // Đổi giao diện sang chế độ sửa
    titleEl.innerText = "Chỉnh sửa thông tin";
    titleEl.style.color = "#f59e0b"; // Màu cam cảnh báo
    submitBtn.innerText = "💾 Lưu thay đổi";
    submitBtn.classList.remove('btn-primary');
    submitBtn.style.background = "#f59e0b"; // Nút màu cam
    cancelBtn.style.display = "block"; // Hiện nút hủy
  };

  // Hàm xóa
  window.deleteItem = function(key, name) {
    if (confirm(`Bạn có chắc muốn xóa '${name}' khỏi danh sách không?`)) {
      remove(ref(db, 'dangky_ao/' + key))
        .then(() => alert("Đã xóa thành công."))
        .catch(err => alert("Lỗi: " + err.message));
    }
  };

  // Hủy sửa -> Reset về form đăng ký mới
  cancelBtn.addEventListener('click', resetFormMode);

  function resetFormMode() {
    form.reset();
    editKeyInput.value = "";
    titleEl.innerText = "Đăng Ký Áo Đấu";
    titleEl.style.color = ""; 
    submitBtn.innerText = "Đăng ký & Thanh toán";
    submitBtn.classList.add('btn-primary');
    submitBtn.style.background = "";
    cancelBtn.style.display = "none";
  }

  function showPayment(name, number) {
    document.getElementById('form-card').style.display = 'none';
    document.getElementById('success-view').style.display = 'block';
    
    const content = removeVietnameseTones(name).replace(/[^a-zA-Z0-9 ]/g, "").toUpperCase() + " CK AO";
    document.getElementById('b-bank').innerText = BANK_ID;
    document.getElementById('b-num').innerText = ACCOUNT_NO;
    document.getElementById('b-owner').innerText = ACCOUNT_NAME;
    document.getElementById('b-amount').innerText = new Intl.NumberFormat('vi-VN', { style: 'currency', currency: 'VND' }).format(JERSEY_PRICE);
    document.getElementById('b-content').innerText = content;
    
    const qrUrl = `https://img.vietqr.io/image/${BANK_ID}-${ACCOUNT_NO}-compact.png?amount=${JERSEY_PRICE}&addInfo=${encodeURIComponent(content)}`;
    document.getElementById('qr-img').src = qrUrl;
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  window.resetView = function() {
    document.getElementById('success-view').style.display = 'none';
    document.getElementById('form-card').style.display = 'block';
    resetFormMode();
  }

  window.copyToClipboard = function() {
    navigator.clipboard.writeText(ACCOUNT_NO);
    alert("Đã copy số tài khoản!");
  }

  function escapeHtml(text) {
    if(!text) return "";
    return String(text).replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
  }

  function removeVietnameseTones(str) {
    str = str.replace(/à|á|ạ|ả|ã|â|ầ|ấ|ậ|ẩ|ẫ|ă|ằ|ắ|ặ|ẳ|ẵ/g,"a"); 
    str = str.replace(/è|é|ẹ|ẻ|ẽ|ê|ề|ế|ệ|ể|ễ/g,"e"); 
    str = str.replace(/ì|í|ị|ỉ|ĩ/g,"i"); 
    str = str.replace(/ò|ó|ọ|ỏ|õ|ô|ồ|ố|ộ|ổ|ỗ|ơ|ờ|ớ|ợ|ở|ỡ/g,"o"); 
    str = str.replace(/ù|ú|ụ|ủ|ũ|ư|ừ|ứ|ự|ử|ữ/g,"u"); 
    str = str.replace(/ỳ|ý|ỵ|ỷ|ỹ/g,"y"); 
    str = str.replace(/đ/g,"d");
    return str;
  }
</script>

</body>
</html>
