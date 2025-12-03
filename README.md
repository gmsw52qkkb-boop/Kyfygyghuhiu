<!doctype html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>ระบบติดตามและแก้ไขคะแนนนักเรียน (สำหรับครู)</title>

<!-- Fonts & Libraries -->
<link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;600;700&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<style>
  :root{
    --soft-blue:#DFF6FF;
    --mint:#E9FFF4;
    --soft-pink:#FFF0F6;
    --accent:#2D8BF0;
    --muted:#566270;
    --card:#ffffff;
    --radius:12px;
    --maxw:1100px;
    --shadow: 0 8px 24px rgba(12,30,60,0.08);
    --font: 'Sarabun', sans-serif;
  }
  *{box-sizing:border-box}
  body{
    margin:0;font-family:var(--font);background:linear-gradient(180deg,var(--soft-blue),var(--mint));color:#0b2b4a;
    -webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale;
    padding:24px;
  }
  .app{max-width:var(--maxw);margin:0 auto}
  /* COVER */
  .cover{
    background:linear-gradient(135deg, rgba(255,255,255,0.95), rgba(255,255,255,0.9));
    border-radius:var(--radius);padding:28px;display:flex;gap:18px;align-items:center;box-shadow:var(--shadow)
  }
  .cover .left{flex:1}
  h1.title{margin:0;color:var(--accent);font-size:22px}
  p.lead{margin:6px 0 0;color:var(--muted)}
  .cta{margin-top:14px}
  .btn{padding:10px 14px;border-radius:10px;border:none;cursor:pointer;font-weight:700}
  .btn.primary{background:var(--accent);color:#fff}
  .btn.ghost{background:transparent;border:1px solid rgba(11,37,64,0.06)}
  .cover .right{width:220px;text-align:center}
  .chip{display:inline-block;padding:6px 10px;border-radius:999px;background:var(--card);margin-right:6px;font-size:13px;color:var(--muted)}
  /* DASHBOARD */
  .dashboard{display:none;margin-top:18px}
  .grid{display:grid;grid-template-columns:1fr 360px;gap:18px}
  @media(max-width:980px){.grid{grid-template-columns:1fr}}
  .card{background:var(--card);padding:14px;border-radius:10px;box-shadow:var(--shadow)}
  .controls{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
  input[type="text"], select{padding:8px 10px;border-radius:8px;border:1px solid #e6eef5}
  table{width:100%;border-collapse:collapse;margin-top:10px;font-size:14px}
  th,td{padding:10px;border-bottom:1px solid #eef2f6;text-align:left}
  th{background:#fff;font-weight:700}
  .tag{display:inline-block;padding:6px 8px;border-radius:999px;font-weight:700}
  .eval-excellent{background:#dff6ff;color:#085b8a}
  .eval-good{background:#e6fff2;color:#0b7a4f}
  .eval-fair{background:#fff7e6;color:#8a5d00}
  .eval-improve{background:#fff0f6;color:#8a1f4a}
  .small{font-size:13px;color:var(--muted)}
  .text-center{text-align:center}
  .stat{padding:12px;border-radius:8px;background:linear-gradient(180deg,#fff,#f7fbff);margin-bottom:8px}
  .modal{position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);width:90%;max-width:720px;z-index:999;display:none}
  .modal.open{display:block}
  .footer{margin-top:14px;text-align:right;color:var(--muted);font-size:13px}
</style>
</head>
<body>
  <div class="app">
    <!-- COVER -->
    <section class="cover" id="cover">
      <div class="left">
        <div style="display:flex;gap:12px;align-items:center">
          <div style="font-size:34px">📊</div>
          <div>
            <h1 class="title">ระบบติดตามและแก้ไขคะแนนนักเรียน (สำหรับครู)</h1>
            <p class="lead">ช่วยติดตามนักเรียนที่ยังไม่ผ่าน (0 / ร / มส / มผ) และปรับคะแนนให้ผ่านเกณฑ์ได้อย่างรวดเร็ว</p>
          </div>
        </div>

        <div class="cta">
          <button class="btn primary" id="startBtn">เริ่มใช้งาน / เข้าสู่ Dashboard</button>
          <button class="btn ghost" id="loadSample">โหลดข้อมูลตัวอย่าง</button>
        </div>

        <div style="margin-top:10px">
          <span class="chip">ธีม: ฟ้าอ่อน</span><span class="chip">สีเสริม: เขียวมิ้นต์</span><span class="chip">จุดเด่น: ชมพูอ่อน</span>
        </div>
      </div>

      <div class="right">
        <img src="https://img5.pic.in.th/file/secure-sv1/-2bae623aeace54ecf.png" alt="bg" style="width:100%;border-radius:8px;box-shadow:0 8px 20px rgba(0,0,0,0.06)">
        <div class="small" style="margin-top:8px">โรงเรียนบ้านท่าเมือง • ครูใช้ได้ทันที</div>
      </div>
    </section>

    <!-- DASHBOARD -->
    <section class="dashboard" id="dashboard">
      <div class="grid">
        <div>
          <div class="card">
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div>
                <h3 style="margin:0">📋 ติดตามนักเรียนที่ยังไม่ผ่าน</h3>
                <div class="small">ดูและแก้คะแนนได้ทันที — ครูประหยัดเวลา</div>
              </div>
              <div class="controls">
                <button class="btn primary" id="refreshBtn">🔄 อัปเดตตาราง</button>
                <button class="btn ghost" id="exportCsv">⬇ ดาวน์โหลด CSV</button>
                <button class="btn ghost" id="printBtn">🖨 พิมพ์รายงาน</button>
              </div>
            </div>

            <!-- filters -->
            <div style="display:flex;gap:8px;margin-top:12px;align-items:center;flex-wrap:wrap">
              <input type="text" id="searchInput" placeholder="ค้นหา ชื่อ–นามสกุล หรือ เลขที่" style="flex:1">
              <select id="gradeFilter"><option value="">-- เลือกชั้น --</option></select>
              <select id="roomFilter"><option value="">-- เลือกห้อง --</option></select>
              <select id="subjectFilter"><option value="">-- เลือกวิชา --</option></select>
            </div>

            <div style="margin-top:12px;overflow:auto;max-height:480px">
              <table aria-live="polite" id="dataTable">
                <thead>
                  <tr>
                    <th style="width:70px">เลขที่</th>
                    <th>ชื่อ–สกุล</th>
                    <th style="width:110px">ชั้น/ห้อง</th>
                    <th style="width:120px">วิชา</th>
                    <th style="width:130px">คะแนน (เต็ม)</th>
                    <th style="width:120px">ผลประเมิน</th>
                    <th style="width:120px" class="text-center">จัดการ</th>
                  </tr>
                </thead>
                <tbody id="tbody">
                  <tr><td colspan="7" class="small">ยังไม่มีข้อมูล — กด "โหลดข้อมูลตัวอย่าง" หรือ "อัปเดตตาราง"</td></tr>
                </tbody>
              </table>
            </div>
          </div>

          <!-- Stats & chart -->
          <div class="card" style="margin-top:12px">
            <div style="display:flex;gap:12px;flex-wrap:wrap">
              <div style="flex:1;min-width:160px" class="stat">
                <div class="small">จำนวนนักเรียนทั้งหมด</div>
                <div id="statTotal" style="font-weight:700;font-size:20px">0</div>
              </div>
              <div style="flex:1;min-width:160px" class="stat">
                <div class="small">ยังไม่ผ่าน</div>
                <div id="statFail" style="font-weight:700;font-size:20px;color:#d62828">0</div>
              </div>
              <div style="flex:1;min-width:160px" class="stat">
                <div class="small">ผ่านแล้ว</div>
                <div id="statPass" style="font-weight:700;font-size:20px;color:#1b7a3a">0</div>
              </div>
            </div>

            <canvas id="overviewChart" style="margin-top:12px;max-height:220px"></canvas>
          </div>
        </div>

        <!-- RIGHT column -->
        <div>
          <div class="card">
            <h4 style="margin:0">คำแนะนำการใช้งาน</h4>
            <ul style="margin:8px 0 0 18px">
              <li class="small">กด "โหลดข้อมูลตัวอย่าง" เพื่อใช้ทันที (แก้ไขเป็นข้อมูลจริงเมื่อพร้อม)</li>
              <li class="small">ใช้ช่องค้นหาและฟิลเตอร์เพื่อลดจำนวนที่ต้องตรวจ</li>
              <li class="small">คลิกปุ่ม "แก้ไข" เพื่อใส่คะแนนใหม่ — หาก ≥50 ระบบจะเปลี่ยนสถานะเป็นผ่านอัตโนมัติ</li>
              <li class="small">กด "ดาวน์โหลด CSV" เพื่อส่งรายงานให้ผู้บริหาร</li>
            </ul>
          </div>

          <div class="card" style="margin-top:12px">
            <h4 style="margin:0">การตั้งค่าเกณฑ์</h4>
            <div style="margin-top:8px">
              <label class="small">เกณฑ์ผ่าน (>=)</label>
              <input id="passThreshold" type="number" value="50" min="0" max="100" style="width:100%;margin-top:6px;padding:8px;border-radius:8px;border:1px solid #e6eef5">
            </div>
            <div style="margin-top:10px" class="small">ข้อมูลจะถูกเก็บใน LocalStorage ของเบราว์เซอร์ ครูสามารถนำออกเป็น CSV ได้</div>
          </div>

        </div>
      </div>

      <div class="footer">© โรงเรียนบ้านท่าเมือง • ระบบติดตามและแก้ไขคะแนน (พร้อมตัวอย่าง)</div>
    </section>

    <!-- Modal HTML (hidden, used by JS) -->
    <div id="modal" class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
      <div class="card" style="padding:18px">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <h3 id="modalTitle">แก้ไขคะแนน</h3>
          <div><button class="btn ghost" id="modalClose">ปิด</button></div>
        </div>
        <div id="modalBody" style="margin-top:12px"></div>
      </div>
    </div>

  </div>

<script>
/* ================================
   Data model : sample data embedded
   ครูไม่ต้องพิมพ์อะไร — ใช้ตัวอย่างในระบบก่อน
   ================================ */
const LOCAL_KEY = 'school_score_data_v1';
let data = []; // array of records
let chart = null;

/* sample dataset: (สามารถแก้/ขยายได้) */
const SAMPLE = [
  // id, no, grade, room, fullname, subject, total, score, task, updated
  {id:1,no:10,grade:'ป.6',room:'1',fullname:'ด.ช.นีโอ อินทร์คำ',subject:'คณิตศาสตร์',total:100,score:0,task:'แบบฝึกหัด บทที่1',updated:'2025-11-10'},
  {id:2,no:12,grade:'ป.6',room:'1',fullname:'ด.ญ.พลอย สวยใจ',subject:'วิทยาศาสตร์',total:100,score:45,task:'รายงานห้องทดลอง',updated:'2025-11-11'},
  {id:3,no:3,grade:'ป.6',room:'2',fullname:'ด.ช.ตะวัน แสงทอง',subject:'ภาษาไทย',total:100,score:62,task:'',updated:'2025-11-09'},
  {id:4,no:5,grade:'ป.5',room:'1',fullname:'ด.ญ.ฟ้าใส จันทร์',subject:'คณิตศาสตร์',total:100,score:30,task:'แบบฝึกหัดบทที่2',updated:'2025-11-07'},
  {id:5,no:21,grade:'ป.6',room:'1',fullname:'ด.ช.ท็อป สายฟ้า',subject:'คณิตศาสตร์',total:100,score:85,task:'',updated:'2025-11-08'},
  {id:6,no:7,grade:'ป.6',room:'2',fullname:'ด.ญ.แสนดาว ปิติ',subject:'วิทยาศาสตร์',total:100,score:48,task:'ส่งงานแก้',updated:'2025-11-05'}
];

/* Utility: save/load */
function saveLocal() {
  localStorage.setItem(LOCAL_KEY, JSON.stringify(data));
  localStorage.setItem(LOCAL_KEY + '_time', new Date().toLocaleString());
}
function loadLocal() {
  const raw = localStorage.getItem(LOCAL_KEY);
  if(raw) {
    try { data = JSON.parse(raw); return true; } catch(e){ return false; }
  }
  return false;
}
function clearLocal(){
  localStorage.removeItem(LOCAL_KEY);
  localStorage.removeItem(LOCAL_KEY + '_time');
  data = [];
}

/* initialize app */
document.getElementById('startBtn').addEventListener('click', () => {
  document.getElementById('cover').style.display='none';
  document.getElementById('dashboard').style.display='block';
  if(!loadLocal()){
    // if no saved data, start empty and ask user to load sample
    renderTable([]);
    renderStats([]);
  } else {
    renderTable(data);
    renderStats(data);
  }
});

/* load sample */
document.getElementById('loadSample').addEventListener('click', () => {
  data = SAMPLE.map(r => ({...r, percent: computePercent(r), eval: computeEval(computePercent(r))}));
  saveLocal();
  Swal.fire('โหลดข้อมูลตัวอย่างเรียบร้อย','ข้อมูลตัวอย่างพร้อมใช้งาน คุณสามารถแก้เป็นข้อมูลจริงได้ทีหลัง','success');
  renderTable(data);
  renderStats(data);
});

/* refreshBtn */
document.getElementById('refreshBtn').addEventListener('click', ()=>{
  if(!loadLocal()) {
    Swal.fire('ไม่มีข้อมูล','กรุณากด "โหลดข้อมูลตัวอย่าง" ก่อน','info'); return;
  }
  data = data.map(r => ({...r, percent: computePercent(r), eval: computeEval(computePercent(r))}));
  saveLocal();
  Swal.fire('อัปเดตตารางแล้ว','ข้อมูลอัปเดตจาก local cache','success');
  renderTable(data);
  renderStats(data);
});

/* export CSV */
document.getElementById('exportCsv').addEventListener('click', ()=>{
  if(!loadLocal()) { Swal.fire('ไม่มีข้อมูล','กรุณาดึงข้อมูลหรือโหลดตัวอย่างก่อน','info'); return; }
  const csv = toCSV(data);
  const blob = new Blob([csv], {type:'text/csv;charset=utf-8;'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = 'score_export.csv'; a.click();
  URL.revokeObjectURL(url);
});

/* print */
document.getElementById('printBtn').addEventListener('click', ()=>{
  window.print();
});

/* filters: populate grade/room/subject */
function populateFilters(){
  const grades = new Set(), rooms = new Set(), subjects = new Set();
  data.forEach(r => { grades.add(r.grade); rooms.add(r.room); subjects.add(r.subject); });
  const gf = document.getElementById('gradeFilter'), rf = document.getElementById('roomFilter'), sf = document.getElementById('subjectFilter');
  gf.innerHTML = '<option value="">-- เลือกชั้น --</option>'; rf.innerHTML = '<option value="">-- เลือกห้อง --</option>'; sf.innerHTML = '<option value="">-- เลือกวิชา --</option>';
  Array.from(grades).sort().forEach(g => gf.appendChild(option(g))); Array.from(rooms).sort().forEach(r=>rf.appendChild(option(r))); Array.from(subjects).sort().forEach(s=>sf.appendChild(option(s)));
}
function option(v){ const o = document.createElement('option'); o.value=v; o.textContent=v; return o; }

/* search and filter handlers */
document.getElementById('searchInput').addEventListener('input', applyFilters);
document.getElementById('gradeFilter').addEventListener('change', applyFilters);
document.getElementById('roomFilter').addEventListener('change', applyFilters);
document.getElementById('subjectFilter').addEventListener('change', applyFilters);

/* apply filters and show only not-passed by default (teacher request) */
function applyFilters(){
  const q = document.getElementById('searchInput').value.trim().toLowerCase();
  const g = document.getElementById('gradeFilter').value;
  const r = document.getElementById('roomFilter').value;
  const s = document.getElementById('subjectFilter').value;
  const threshold = Number(document.getElementById('passThreshold').value || 50);

  let filtered = data.filter(row => Number(row.percent) < threshold); // only not passed
  if(q) filtered = filtered.filter(row => (row.fullname||'').toLowerCase().includes(q) || String(row.no||'').includes(q));
  if(g) filtered = filtered.filter(row => row.grade === g);
  if(r) filtered = filtered.filter(row => row.room === r);
  if(s) filtered = filtered.filter(row => row.subject === s);
  renderTable(filtered);
}

/* compute percent & eval */
function computePercent(rec){ return rec.total ? Math.round((Number(rec.score)||0)/Number(rec.total)*100) : 0; }
function computeEval(pct){
  if(pct >= 80) return 'ดีเยี่ยม';
  if(pct >= 60) return 'ดี';
  if(pct >= 50) return 'พอใช้';
  return 'ปรับปรุง';
}

/* render table */
function renderTable(list){
  const tbody = document.getElementById('tbody');
  tbody.innerHTML = '';
  if(!list || list.length === 0){
    tbody.innerHTML = '<tr><td colspan="7" class="small text-center">ไม่มีนักเรียนที่ยังไม่ผ่านตามเงื่อนไขตอนนี้</td></tr>';
    populateFilters();
    return;
  }
  list.forEach(rec => {
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td>${escapeHtml(rec.no)}</td>
      <td>${escapeHtml(rec.fullname)}</td>
      <td>${escapeHtml(rec.grade)}/${escapeHtml(rec.room)}</td>
      <td>${escapeHtml(rec.subject)}</td>
      <td>${rec.score} / ${rec.total} <div class="small">${rec.percent}%</div></td>
      <td><span class="tag ${evalClass(rec.percent)}">${escapeHtml(rec.eval)}</span></td>
      <td class="text-center"><button class="btn" onclick='openEditor(${rec.id})'>✏️ แก้ไข</button></td>
    `;
    tbody.appendChild(tr);
  });
  populateFilters();
}

/* eval class helper */
function evalClass(pct){ if(pct >= 80) return 'eval-excellent'; if(pct >= 60) return 'eval-good'; if(pct >= 50) return 'eval-fair'; return 'eval-improve'; }

/* open editor modal using SweetAlert for nicer UI */
function openEditor(id){
  const rec = data.find(d=>d.id===id);
  if(!rec) return Swal.fire('ไม่พบข้อมูล','ไม่สามารถแก้ไขได้','error');
  Swal.fire({
    title: `แก้ไขคะแนน — ${rec.fullname}`,
    html:
      `<div style="text-align:left">
         <div class="small">ชั้น/ห้อง: ${rec.grade}/${rec.room}</div>
         <div style="margin-top:8px"><label>วิชา: </label><strong>${rec.subject}</strong></div>
         <div style="margin-top:8px"><label>ชื่องาน: </label><div>${rec.task||'-'}</div></div>
         <div style="margin-top:8px"><label>คะแนน (เต็ม ${rec.total}):</label>
           <input id="swScore" type="number" min="0" max="${rec.total}" value="${rec.score}" style="width:120px;padding:6px;border-radius:6px;border:1px solid #ddd">
         </div>
         <div style="margin-top:8px"><label>หมายเหตุ:</label><input id="swNote" value="${escapeHtml(rec.note||'')}" style="width:100%;padding:6px;border-radius:6px;border:1px solid #ddd"></div>
       </div>`,
    showCancelButton:true,
    confirmButtonText:'บันทึกและอัปเดต',
    preConfirm: () => {
      const v = Number(document.getElementById('swScore').value);
      const n = document.getElementById('swNote').value;
      if(isNaN(v)) Swal.showValidationMessage('กรุณากรอกคะแนนเป็นตัวเลข');
      return {score:v,note:n};
    }
  }).then(res => {
    if(res.isConfirmed){
      rec.score = res.value.score;
      rec.note = res.value.note;
      rec.percent = computePercent(rec);
      rec.eval = computeEval(rec.percent);
      // update status: pass if >= threshold
      const threshold = Number(document.getElementById('passThreshold').value || 50);
      rec.passed = rec.percent >= threshold;
      // persist
      saveLocal();
      Swal.fire('สำเร็จ','บันทึกคะแนนเรียบร้อย','success');
      applyFilters(); // refresh shown list (only not passed remain)
      renderStats(data);
    }
  });
}

/* render statistics + chart */
function renderStats(all){
  const total = all.length;
  const threshold = Number(document.getElementById('passThreshold').value || 50);
  const pass = all.filter(r=>r.percent >= threshold).length;
  const fail = total - pass;
  document.getElementById('statTotal').innerText = total;
  document.getElementById('statPass').innerText = pass;
  document.getElementById('statFail').innerText = fail;

  const ctx = document.getElementById('overviewChart').getContext('2d');
  const labels = ['ผ่าน', 'ไม่ผ่าน'];
  const vals = [pass, fail];
  if(chart) chart.destroy();
  chart = new Chart(ctx, {
    type:'doughnut',
    data:{labels, datasets:[{data:vals, backgroundColor:['#1b7a3a','#d62828']}]},
    options:{plugins:{legend:{position:'bottom'}}}
  });
}

/* CSV export helper */
function toCSV(arr){
  if(!arr || !arr.length) return '';
  const keys = ['no','fullname','grade','room','subject','score','total','percent','task','note','updated'];
  const rows = [keys.join(',')];
  arr.forEach(r=>{
    const line = keys.map(k => `"${String(r[k]||'').replace(/"/g,'""')}"`).join(',');
    rows.push(line);
  });
  return rows.join('\\n');
}

/* open modal close */
document.getElementById('modalClose').addEventListener('click', ()=>{ document.getElementById('modal').classList.remove('open'); });

/* helpers */
function escapeHtml(s){ return String(s||'').replace(/[&<>"']/g, c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }

/* load or init on script load */
(function init(){
  if(!loadLocal()){
    // set default data empty to ask teacher to load sample
    data = [];
  } else {
    // recalc derived fields
    data = data.map(r => ({...r, percent: computePercent(r), eval: computeEval(computePercent(r))}));
  }
})();

/* convenience: when page loads show nothing until teacher clicks start */
/* End of script */
</script>
</body>
</html>
