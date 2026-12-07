<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Latihan Soal Lengkap 50 Butir PSAS PJOK Fase E (2026/2027)</title>
  <style>
    :root {
      --primary: #0f766e;
      --primary-dark: #115e59;
      --primary-light: #ccfbf1;
      --secondary: #2563eb;
      --bg: #f1f5f9;
      --surface: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --success: #16a34a;
      --danger: #dc2626;
      --warning: #d97706;
      --radius: 12px;
      --shadow: 0 4px 16px rgba(15, 23, 42, 0.06);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.55;
    }

    header {
      background: linear-gradient(135deg, var(--primary-dark), var(--primary));
      color: #fff;
      padding: 20px 24px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    .header-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }
    header h1 { font-size: 1.35rem; font-weight: 700; }
    header p { font-size: 0.88rem; opacity: 0.92; }
    .badge-header {
      background: rgba(255,255,255,0.18);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.84rem;
      font-weight: 600;
    }

    nav.tabs {
      max-width: 1200px;
      margin: 18px auto 0;
      padding: 0 16px;
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }
    .tab-btn {
      background: var(--surface);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 10px 18px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.92rem;
      cursor: pointer;
      transition: all 0.2s;
    }
    .tab-btn:hover { border-color: var(--primary); color: var(--primary); }
    .tab-btn.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    main {
      max-width: 1200px;
      margin: 18px auto 52px;
      padding: 0 16px;
    }
    .panel { display: none; }
    .panel.active { display: block; }

    .card {
      background: var(--surface);
      border-radius: var(--radius);
      padding: 20px;
      box-shadow: var(--shadow);
      border: 1px solid var(--border);
      margin-bottom: 18px;
    }
    .card h2 {
      font-size: 1.15rem;
      margin-bottom: 12px;
      color: var(--primary-dark);
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(215px, 1fr));
      gap: 14px;
      margin-bottom: 18px;
    }
    .stat-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-left: 4px solid var(--primary);
      border-radius: var(--radius);
      padding: 14px 16px;
      box-shadow: var(--shadow);
    }
    .stat-box .label { font-size: 0.8rem; color: var(--muted); font-weight: 600; }
    .stat-box .val { font-size: 1.4rem; font-weight: 700; margin-top: 2px; }
    .stat-box .sub { font-size: 0.78rem; color: var(--muted); margin-top: 2px; }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 14px;
      margin-bottom: 12px;
    }
    label.field-label {
      display: block;
      font-size: 0.84rem;
      font-weight: 600;
      margin-bottom: 5px;
      color: #334155;
    }
    input[type="text"], select {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 0.92rem;
      font-family: inherit;
      background: #fff;
    }
    input:focus, select:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(15, 118, 110, 0.12);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 9px 15px;
      border-radius: 8px;
      border: none;
      font-weight: 600;
      font-size: 0.9rem;
      cursor: pointer;
      transition: 0.15s;
    }
    .btn-primary { background: var(--primary); color: #fff; }
    .btn-primary:hover { background: var(--primary-dark); }
    .btn-secondary { background: var(--secondary); color: #fff; }
    .btn-secondary:hover { background: #1d4ed8; }
    .btn-outline { background: #fff; border: 1px solid #cbd5e1; color: var(--text); }
    .btn-outline:hover { background: #f8fafc; border-color: #94a3b8; }
    .btn-warning { background: var(--warning); color: #fff; }
    .btn-sm { padding: 5px 10px; font-size: 0.8rem; }

    /* Quiz Interaktif */
    .quiz-layout {
      display: grid;
      grid-template-columns: 1fr 290px;
      gap: 18px;
    }
    @media (max-width: 880px) {
      .quiz-layout { grid-template-columns: 1fr; }
    }
    .q-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 12px;
    }
    .pill {
      font-size: 0.78rem;
      font-weight: 600;
      padding: 4px 10px;
      border-radius: 999px;
      background: var(--primary-light);
      color: var(--primary-dark);
    }
    .pill.c-level { background: #dbeafe; color: #1e40af; }
    .pill.ind-pill { background: #f1f5f9; color: #475569; }

    .visual-box {
      border: 1px dashed #94a3b8;
      background: #f8fafc;
      border-radius: 10px;
      padding: 14px;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      gap: 16px;
      flex-wrap: wrap;
    }
    .visual-box svg {
      width: 110px;
      height: 110px;
      flex-shrink: 0;
      border-radius: 8px;
      background: #fff;
      border: 1px solid var(--border);
      padding: 6px;
    }

    .q-text {
      font-size: 1.05rem;
      font-weight: 600;
      margin-bottom: 16px;
      white-space: pre-line;
    }
    .choice-btn {
      width: 100%;
      text-align: left;
      padding: 11px 14px;
      margin-bottom: 9px;
      border: 2px solid var(--border);
      border-radius: 10px;
      background: #fff;
      cursor: pointer;
      display: flex;
      align-items: flex-start;
      gap: 12px;
      font-size: 0.94rem;
      transition: 0.15s;
    }
    .choice-btn:hover { border-color: var(--primary); background: #f0fdfa; }
    .choice-btn.selected { border-color: var(--primary); background: #ccfbf1; font-weight: 600; }
    .choice-btn.correct-ans { border-color: var(--success); background: #dcfce7; }
    .choice-btn.wrong-ans { border-color: var(--danger); background: #fee2e2; }
    .choice-key {
      min-width: 28px;
      height: 28px;
      border-radius: 6px;
      background: #e2e8f0;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      font-size: 0.85rem;
    }
    .selected .choice-key { background: var(--primary); color: #fff; }

    .nav-grid {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 6px;
      margin-top: 10px;
    }
    .nav-num {
      padding: 7px 0;
      border-radius: 7px;
      border: 1px solid #cbd5e1;
      background: #fff;
      font-weight: 600;
      font-size: 0.82rem;
      cursor: pointer;
      text-align: center;
    }
    .nav-num.current { outline: 2px solid var(--primary); }
    .nav-num.answered { background: var(--primary); color: #fff; border-color: var(--primary); }
    .nav-num.flagged { background: #fef3c7; border-color: var(--warning); color: #92400e; }

    .explanation-box {
      margin-top: 14px;
      padding: 12px 14px;
      background: #f8fafc;
      border-left: 4px solid var(--secondary);
      border-radius: 8px;
      font-size: 0.9rem;
    }
    .all-answered-banner {
      margin-bottom: 16px;
      padding: 14px 16px;
      border-radius: 10px;
      background: #ecfdf5;
      border: 1px solid #86efac;
      color: #14532d;
      display: none;
    }
    .all-review-card {
      border: 1px solid #cbd5e1;
      border-radius: 10px;
      padding: 14px 16px;
      margin-bottom: 12px;
      background: #fff;
    }
    .all-review-card.is-correct {
      border-left: 5px solid var(--success);
      background: #f0fdf4;
    }
    .all-review-card.is-wrong {
      border-left: 5px solid var(--danger);
      background: #fef2f2;
    }

    /* Daftar Semua 50 Soal & Kunci */
    .soal-item {
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 16px;
      margin-bottom: 14px;
      background: #fff;
    }
    .soal-item .opsi-list {
      list-style: none;
      margin: 8px 0 10px;
      font-size: 0.92rem;
    }
    .soal-item .opsi-list li {
      padding: 3px 0;
    }
    .kunci-badge {
      display: inline-block;
      background: #dcfce7;
      color: #166534;
      font-weight: 700;
      font-size: 0.82rem;
      padding: 3px 10px;
      border-radius: 6px;
      margin-bottom: 6px;
    }

    /* Tabel Kisi-Kisi */
    .table-wrap { overflow-x: auto; }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.87rem;
    }
    th, td {
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
      text-align: left;
      vertical-align: top;
    }
    th {
      background: #f8fafc;
      font-weight: 700;
      color: #334155;
    }

    @media print {
      header, nav.tabs, .no-print { display: none !important; }
      body { background: #fff; }
      .card { box-shadow: none; border: none; padding: 0; }
      #panel-semua { display: block !important; }
    }
  </style>
</head>
<body>

<header>
  <div class="header-inner">
    <div>
      <h1>Latihan Soal Lengkap (50 Butir) PSAS PJOK</h1>
      <p>SMK Hasyim Asy'ari Bojong &bull; Fase E / Kelas X TJKT 1–8 &bull; Semester Ganjil 2026/2027</p>
    </div>
    <div class="badge-header">50 Soal Pilihan Ganda (A–E) &bull; No. 1–50</div>
  </div>
</header>

<nav class="tabs no-print">
  <button class="tab-btn active" onclick="switchTab('simulasi', this)">🎯 Simulasi Kuis (1–50)</button>
  <button class="tab-btn" onclick="switchTab('semua', this)">📄 Daftar 50 Soal & Pembahasan</button>
  <button class="tab-btn" onclick="switchTab('kisi', this)">📋 Rekap & 50 Kisi-Kisi</button>
</nav>

<main>
  <div class="stats-grid no-print">
    <div class="stat-box">
      <div class="label">1. Pola Hidup Sehat</div>
      <div class="val">12 Soal <span style="font-size:0.9rem;color:var(--muted)">(24%)</span></div>
      <div class="sub">Soal No. 1–12 &bull; NAPZA, Kespro, IMS</div>
    </div>
    <div class="stat-box" style="border-left-color:#2563eb">
      <div class="label">2. Kebugaran Jasmani</div>
      <div class="val">11 Soal <span style="font-size:0.9rem;color:var(--muted)">(22%)</span></div>
      <div class="sub">Soal No. 13–23 &bull; Komponen & Latihan</div>
    </div>
    <div class="stat-box" style="border-left-color:#d97706">
      <div class="label">3. Permainan Bola Basket</div>
      <div class="val">13 Soal <span style="font-size:0.9rem;color:var(--muted)">(26%)</span></div>
      <div class="sub">Soal No. 24–36 &bull; FIBA, PERBASI, Teknik</div>
    </div>
    <div class="stat-box" style="border-left-color:#16a34a">
      <div class="label">4. Permainan Bola Voli</div>
      <div class="val">14 Soal <span style="font-size:0.9rem;color:var(--muted)">(28%)</span></div>
      <div class="sub">Soal No. 37–50 &bull; FIVB, PBVSI, Rotasi</div>
    </div>
  </div>

  <!-- TAB 1: SIMULASI KUIS -->
  <section id="panel-simulasi" class="panel active">
    <div class="card">
      <h2>
        <span>Mode Simulasi Latihan Soal (1–50)</span>
        <span id="timer-display" style="font-size:0.95rem;color:var(--primary)">⏱️ 00:00</span>
      </h2>
      <div class="form-grid" style="margin-bottom:0">
        <div>
          <label class="field-label">Filter Materi Pokok</label>
          <select id="sim-materi" onchange="resetSimulasi()">
            <option value="ALL">Semua Materi (50 Soal)</option>
            <option value="Pola Hidup Sehat">1. Pola Hidup Sehat (No. 1–12)</option>
            <option value="Kebugaran Jasmani">2. Kebugaran Jasmani (No. 13–23)</option>
            <option value="Permainan Bola Basket">3. Permainan Bola Basket (No. 24–36)</option>
            <option value="Permainan Bola Voli">4. Permainan Bola Voli (No. 37–50)</option>
          </select>
        </div>
        <div>
          <label class="field-label">Filter Level Kognitif</label>
          <select id="sim-level" onchange="resetSimulasi()">
            <option value="ALL">Semua Level (C1–C4)</option>
            <option value="C1">C1 (Mengingat)</option>
            <option value="C2">C2 (Memahami)</option>
            <option value="C3">C3 (Menerapkan)</option>
            <option value="C4">C4 (Menganalisis)</option>
          </select>
        </div>
        <div>
          <label class="field-label">Mode Koreksi</label>
          <select id="sim-mode" onchange="resetSimulasi()">
            <option value="instant">Mode Latihan Langsung (Cek Tiap Soal)</option>
            <option value="exam">Mode Ujian (Nilai & Pembahasan di Akhir)</option>
          </select>
        </div>
        <div style="display:flex;align-items:flex-end;gap:8px;flex-wrap:wrap">
          <button class="btn btn-outline" onclick="shuffleSimulasi()">🔀 Acak</button>
          <button class="btn btn-outline" onclick="resetSimulasi()">🔄 Reset</button>
        </div>
      </div>
    </div>

    <div id="sim-result" class="card" style="display:none;border-left:5px solid var(--success)"></div>
    <div id="all-answered-review" class="card" style="display:none;border-left:5px solid var(--primary)">
      <div id="all-answered-banner" class="all-answered-banner"></div>
      <div id="all-answered-list"></div>
    </div>

    <div class="quiz-layout">
      <div class="card">
        <div class="q-meta" id="sim-meta"></div>
        <div id="sim-visual"></div>
        <div class="q-text" id="sim-question"></div>
        <div id="sim-choices"></div>
        <div id="sim-explanation" class="explanation-box" style="display:none"></div>

        <div style="display:flex;flex-wrap:wrap;justify-content:space-between;gap:8px;margin-top:18px">
          <div style="display:flex;gap:8px;flex-wrap:wrap">
            <button class="btn btn-outline" id="btn-prev" onclick="moveSim(-1)">⬅️ Sebelumnya</button>
            <button class="btn btn-warning" onclick="toggleFlagSim()">🚩 Ragu-ragu</button>
            <button class="btn btn-primary" id="btn-next" onclick="moveSim(1)">Selanjutnya ➡️</button>
          </div>
          <button class="btn btn-secondary" onclick="finishSim()">✅ Selesai & Hitung Nilai</button>
        </div>
      </div>

      <div class="card">
        <h2 style="font-size:1rem">Navigasi Soal</h2>
        <p style="font-size:0.78rem;color:var(--muted)">Hijau: Terjawab &bull; Kuning: Ragu-ragu</p>
        <div class="nav-grid" id="sim-nav-grid"></div>
        <div id="sim-progress" style="margin-top:12px;font-size:0.85rem;color:var(--muted)"></div>
      </div>
    </div>
  </section>

  <!-- TAB 2: DAFTAR 50 SOAL & PEMBAHASAN -->
  <section id="panel-semua" class="panel">
    <div class="card">
      <h2>
        <span>Naskah Lengkap 50 Soal Pilihan Ganda (No. 1–50)</span>
        <div class="no-print" style="display:flex;gap:8px;flex-wrap:wrap">
          <button class="btn btn-outline btn-sm" onclick="toggleAllKeys()">👁️ Tampilkan / Sembunyikan Kunci & Pembahasan</button>
          <button class="btn btn-secondary btn-sm" onclick="window.print()">🖨️ Cetak / Simpan PDF</button>
        </div>
      </h2>
      <div class="form-grid no-print">
        <div>
          <label class="field-label">Cari Teks Soal / Nomor</label>
          <input type="text" id="all-search" placeholder="Contoh: NAPZA, 12 menit, FIBA, rotasi..." oninput="renderAllQuestions()" />
        </div>
        <div>
          <label class="field-label">Filter Materi Pokok</label>
          <select id="all-materi" onchange="renderAllQuestions()">
            <option value="ALL">Semua Materi (50 Soal)</option>
            <option value="Pola Hidup Sehat">1. Pola Hidup Sehat (No. 1–12)</option>
            <option value="Kebugaran Jasmani">2. Kebugaran Jasmani (No. 13–23)</option>
            <option value="Permainan Bola Basket">3. Permainan Bola Basket (No. 24–36)</option>
            <option value="Permainan Bola Voli">4. Permainan Bola Voli (No. 37–50)</option>
          </select>
        </div>
      </div>
      <div id="all-questions-container"></div>
    </div>
  </section>

  <!-- TAB 3: REKAP & 50 KISI-KISI -->
  <section id="panel-kisi" class="panel">
    <div class="card">
      <h2>Rekapitulasi Sebaran Soal (PSAS PJOK Ganjil 2026/2027)</h2>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>No</th>
              <th>Materi Pokok</th>
              <th>Ruang Lingkup Materi</th>
              <th>Nomor Soal</th>
              <th>Jumlah</th>
              <th>Persentase</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>1</td>
              <td><strong>Pola Hidup Sehat</strong></td>
              <td>NAPZA; kesehatan reproduksi; pendidikan seks; faktor risiko dan pengaruh lingkungan/media; pemahaman penyakit/infeksi menular seksual</td>
              <td>1–12</td>
              <td>12</td>
              <td>24%</td>
            </tr>
            <tr>
              <td>2</td>
              <td><strong>Kebugaran Jasmani</strong></td>
              <td>Pengertian menurut Sadoso Sumosardjuno; komponen kebugaran; bentuk latihan; manfaat kebugaran; identifikasi aktivitas melalui gambar</td>
              <td>13–23</td>
              <td>11</td>
              <td>22%</td>
            </tr>
            <tr>
              <td>3</td>
              <td><strong>Permainan Bola Basket</strong></td>
              <td>Sejarah; tujuan; jumlah pemain; teknik dasar; ukuran lapangan dan bola; waktu pertandingan; organisasi PERBASI</td>
              <td>24–36</td>
              <td>13</td>
              <td>26%</td>
            </tr>
            <tr>
              <td>4</td>
              <td><strong>Permainan Bola Voli</strong></td>
              <td>Sejarah; organisasi FIVB dan PBVSI; teknik dasar; sistem skor; ukuran lapangan; tinggi net; posisi pemain; rotasi</td>
              <td>37–50</td>
              <td>14</td>
              <td>28%</td>
            </tr>
            <tr style="background:#f8fafc;font-weight:700">
              <td colspan="3">TOTAL</td>
              <td>1–50</td>
              <td>50</td>
              <td>100%</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <div class="card">
      <h2>Pemetaan Rinci 50 Indikator Kisi-Kisi</h2>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th style="width:55px">No</th>
              <th>Materi Pokok</th>
              <th>Submateri</th>
              <th>Indikator Soal</th>
              <th style="width:75px">Level</th>
              <th style="width:95px">Aksi</th>
            </tr>
          </thead>
          <tbody id="kisi-detail-body"></tbody>
        </table>
      </div>
    </div>
  </section>
</main>

<script>
  // Ilustrasi SVG khusus untuk soal No. 12 (HIV/AIDS) dan No. 21 (Aktivitas Kebugaran Jasmani - Plank/Latihan Kekuatan Inti)
  const VISUAL_ASSETS = {
    12: `
      <div class="visual-box">
        <svg viewBox="0 0 100 100" aria-label="Ilustrasi Pita Kesadaran HIV/AIDS">
          <rect x="4" y="4" width="92" height="92" rx="12" fill="#fff1f2" stroke="#fda4af" stroke-width="2"/>
          <path d="M50 18 C38 18 32 30 35 45 L24 80 L36 84 L46 54 L54 54 L64 84 L76 80 L65 45 C68 30 62 18 50 18 Z M50 28 C55 28 57 35 55 44 L45 44 C43 35 45 28 50 28 Z" fill="#e11d48"/>
        </svg>
        <div>
          <div style="font-weight:700;color:#be123c;font-size:0.9rem">Ilustrasi Gambar Soal No. 12</div>
          <div style="font-size:0.86rem;color:#475569">Simbol pita kesadaran global terkait pencegahan dan dukungan ODHA pada penyakit infeksi kronis yang menyerang sistem kekebalan tubuh manusia.</div>
        </div>
      </div>
    `,
    21: `
      <div class="visual-box">
        <svg viewBox="0 0 120 90" aria-label="Ilustrasi Aktivitas Plank / Latihan Kekuatan Inti">
          <rect x="3" y="3" width="114" height="84" rx="10" fill="#eff6ff" stroke="#93c5fd" stroke-width="2"/>
          <line x1="10" y1="72" x2="110" y2="72" stroke="#64748b" stroke-width="3" stroke-linecap="round"/>
          <circle cx="88" cy="34" r="7" fill="#0f766e"/>
          <line x1="83" y1="40" x2="34" y2="54" stroke="#0f766e" stroke-width="6" stroke-linecap="round"/>
          <line x1="74" y1="43" x2="72" y2="70" stroke="#1e40af" stroke-width="5" stroke-linecap="round"/>
          <line x1="34" y1="54" x2="18" y2="70" stroke="#1e40af" stroke-width="5" stroke-linecap="round"/>
        </svg>
        <div>
          <div style="font-weight:700;color:#1d4ed8;font-size:0.9rem">Ilustrasi Gambar Soal No. 21</div>
          <div style="font-size:0.86rem;color:#475569">Posisi tubuh lurus horizontal bertumpu pada lengan bawah/tangan dan ujung kaki yang menahan beban tubuh secara isometrik.</div>
        </div>
      </div>
    `
  };

  // 50 Soal Pilihan Ganda (A-E) Lengkap Sesuai Kisi-Kisi PSAS PJOK Fase E / X Ganjil 2026/2027
  const SOAL_50 = [
    {
      no: 1, materi: "Pola Hidup Sehat", sub: "Kepanjangan NAPZA", level: "C1",
      indikator: "Peserta didik dapat mengidentifikasi kepanjangan istilah NAPZA.",
      question: "Dalam kegiatan penyuluhan kesehatan sekolah mengenai bahaya penyalahgunaan zat, istilah NAPZA sering digunakan. Kepanjangan yang tepat dari singkatan NAPZA adalah...",
      options: {
        A: "Narkotika, Alkohol, Psikotropika, dan Zat Adiktif lainnya",
        B: "Narkotika, Psikotropika, dan Zat Adiktif lainnya",
        C: "Narkoba, Psikotropika, dan Zat Antibiotik lainnya",
        D: "Narkotika, Psikologi, dan Zat Adiktif berbahaya",
        E: "Narkotika, Psikotropika, dan Zat Anestesi alami"
      },
      correct: "B",
      explanation: "NAPZA adalah singkatan dari Narkotika, Psikotropika, dan Zat Adiktif lainnya."
    },
    {
      no: 2, materi: "Pola Hidup Sehat", sub: "Contoh zat psikotropika dan pengecualiannya", level: "C2",
      indikator: "Peserta didik dapat membedakan contoh zat psikotropika dengan zat lain pada pilihan jawaban.",
      question: "Psikotropika merupakan zat atau obat bukan narkotika yang berkhasiat psikoaktif melalui pengaruh selektif pada susunan saraf pusat. Zat berikut yang BUKAN termasuk contoh psikotropika adalah...",
      options: {
        A: "Ekstasi (MDMA)",
        B: "Sabu-sabu (Metamfetamin)",
        C: "Diazepam",
        D: "Kafein dan nikotin",
        E: "Amfetamin"
      },
      correct: "D",
      explanation: "Kafein dan nikotin tergolong zat adiktif lain bukan narkotika dan bukan psikotropika."
    },
    {
      no: 3, materi: "Pola Hidup Sehat", sub: "Dampak penyalahgunaan NAPZA bagi kesehatan fisik", level: "C2",
      indikator: "Peserta didik dapat menentukan dampak negatif penyalahgunaan NAPZA terhadap tubuh.",
      question: "Penyalahgunaan NAPZA secara berulang dalam jangka waktu tertentu dapat menimbulkan kerusakan organ tubuh. Dampak negatif penyalahgunaan NAPZA bagi kesehatan fisik antara lain...",
      options: {
        A: "Meningkatkan kapasitas paru-paru dan daya tahan otot secara alami",
        B: "Merusak fungsi hati, ginjal, jantung, dan menurunkan sistem kekebalan tubuh",
        C: "Menyembuhkan gangguan tidur kronis tanpa efek samping",
        D: "Memperkuat struktur tulang dan kepadatan gigi",
        E: "Menstabilkan tekanan darah dan kadar gula darah secara permanen"
      },
      correct: "B",
      explanation: "Penyalahgunaan NAPZA membebani kerja organ vital seperti hati, ginjal, jantung, dan melemahkan imunitas tubuh."
    },
    {
      no: 4, materi: "Pola Hidup Sehat", sub: "Faktor kerentanan remaja terhadap NAPZA", level: "C2",
      indikator: "Peserta didik dapat mengidentifikasi faktor sosial yang dapat mendorong penyalahgunaan NAPZA.",
      question: "Remaja memiliki fase pencarian identitas sehingga rentan terhadap pengaruh lingkungan sekitar. Faktor sosial yang dapat mendorong remaja menyalahgunakan NAPZA adalah...",
      options: {
        A: "Komunikasi terbuka dan dukungan emosional yang sehat di keluarga",
        B: "Keinginan diterima oleh kelompok pergaulan yang permisif terhadap zat terlarang",
        C: "Mengikuti kegiatan ekstrakurikuler olahraga secara teratur",
        D: "Memiliki pemahaman yang baik tentang risiko hukum dan kesehatan",
        E: "Menetapkan batas tegas terhadap ajakan yang merugikan diri sendiri"
      },
      correct: "B",
      explanation: "Dorongan konformitas atau keinginan diterima dalam pergaulan yang abai aturan merupakan faktor sosial pemicu penyalahgunaan NAPZA."
    },
    {
      no: 5, materi: "Pola Hidup Sehat", sub: "Pengertian seksualitas", level: "C1",
      indikator: "Peserta didik dapat mengenali ruang lingkup pengertian seksualitas.",
      question: "Dalam pembelajaran kesehatan reproduksi dan pola hidup sehat, pengertian seksualitas memiliki cakupan yang luas. Ruang lingkup seksualitas meliputi aspek...",
      options: {
        A: "Hanya aktivitas biologis dan hubungan seksual semata",
        B: "Biologis/fisik, psikologis/emosional, sosial, budaya, dan nilai moral/etika",
        C: "Hanya perubahan fisik yang terjadi saat pubertas",
        D: "Aspek medis pengobatan penyakit kulit saja",
        E: "Peraturan administratif dalam pernikahan"
      },
      correct: "B",
      explanation: "Seksualitas mencakup dimensi biologis, psikologis, sosial-budaya, serta nilai moral dan etika individu."
    },
    {
      no: 6, materi: "Pola Hidup Sehat", sub: "Risiko hubungan seksual sebelum menikah", level: "C4",
      indikator: "Peserta didik dapat menganalisis risiko kesehatan dari perilaku seksual berisiko.",
      question: "Perilaku hubungan seksual sebelum menikah pada usia sekolah membawa konsekuensi serius. Jika dianalisis dari aspek kesehatan fisik dan reproduksi, risiko yang paling mungkin terjadi adalah...",
      options: {
        A: "Penularan Infeksi Menular Seksual (IMS) dan kehamilan yang tidak direncanakan pada usia muda",
        B: "Meningkatnya kematangan emosi dan kesiapan ekonomi keluarga secara otomatis",
        C: "Menurunnya risiko infeksi saluran reproduksi secara menyeluruh",
        D: "Terbentuknya kekebalan tubuh terhadap seluruh jenis virus",
        E: "Peningkatan konsentrasi belajar di sekolah"
      },
      correct: "A",
      explanation: "Hubungan seksual berisiko di usia remaja berpotensi memicu penularan IMS/HIV serta kehamilan remaja dengan risiko komplikasi medis dan psikososial."
    },
    {
      no: 7, materi: "Pola Hidup Sehat", sub: "Tujuan pendidikan seks dan kesehatan reproduksi", level: "C4",
      indikator: "Peserta didik dapat menyimpulkan manfaat pendidikan seks bagi remaja.",
      question: "Pendidikan seks dan kesehatan reproduksi diberikan kepada peserta didik sesuai jenjang usia dan nilai budaya. Kesimpulan yang paling tepat mengenai manfaat pendidikan seks bagi remaja adalah...",
      options: {
        A: "Mendorong remaja mencoba perilaku seksual lebih awal karena rasa ingin tahu",
        B: "Membekali remaja pengetahuan ilmiah, keterampilan menolak ajakan berisiko, dan tanggung jawab menjaga kesehatan reproduksi",
        C: "Menggantikan peran orang tua dan tenaga kesehatan sepenuhnya",
        D: "Membatasi remaja untuk berinteraksi sosial dengan lawan jenis",
        E: "Hanya membahas anatomi tubuh tanpa kaitannya dengan perilaku"
      },
      correct: "B",
      explanation: "Tujuan utama pendidikan kesehatan reproduksi adalah membekali pengetahuan akurat, sikap bertanggung jawab, dan perlindungan diri dari perilaku berisiko."
    },
    {
      no: 8, materi: "Pola Hidup Sehat", sub: "Pengaruh pergaulan dan tekanan teman sebaya", level: "C4",
      indikator: "Peserta didik dapat menganalisis faktor lingkungan yang memengaruhi perubahan perilaku remaja.",
      question: "Seorang siswa yang awalnya disiplin dan tidak merokok mulai sering bolos serta merokok setelah bergabung dengan kelompok nongkrong sepulang sekolah. Berdasarkan analisis faktor lingkungan, perubahan perilaku tersebut menunjukkan adanya...",
      options: {
        A: "Pengaruh tekanan teman sebaya (peer pressure) yang menggeser kebiasaan positif menjadi perilaku berisiko",
        B: "Pengaruh mutlak faktor genetik yang tidak dapat dicegah",
        C: "Dampak langsung dari latihan kebugaran jasmani terstruktur",
        D: "Hasil dari penerapan pola makan bergizi seimbang",
        E: "Ketidaksesuaian jadwal pelajaran di kelas"
      },
      correct: "A",
      explanation: "Tekanan teman sebaya dalam lingkungan pergaulan dapat memengaruhi perubahan sikap dan perilaku remaja."
    },
    {
      no: 9, materi: "Pola Hidup Sehat", sub: "Pengaruh media sosial dan literasi digital", level: "C4",
      indikator: "Peserta didik dapat menganalisis pengaruh paparan konten digital terhadap persepsi perilaku berisiko.",
      question: "Konten media sosial yang mengglorifikasi gaya hidup bebas atau tantangan berbahaya sering muncul di linimasa remaja. Analisis yang tepat mengenai pengaruh paparan konten digital tersebut terhadap persepsi perilaku berisiko adalah...",
      options: {
        A: "Konten yang berulang dapat membuat perilaku berisiko tampak wajar atau tren sehingga perlu disaring dengan literasi digital kritis",
        B: "Konten media sosial tidak memengaruhi persepsi remaja sama sekali",
        C: "Semua informasi di media sosial selalu terverifikasi secara medis",
        D: "Literasi digital hanya diperlukan saat mengedit foto atau video",
        E: "Paparan konten digital selalu meningkatkan kewaspadaan tanpa latihan"
      },
      correct: "A",
      explanation: "Normalisasi konten berisiko di media sosial dapat mengubah persepsi remaja; literasi digital membantu memverifikasi dan menyaring informasi secara kritis."
    },
    {
      no: 10, materi: "Pola Hidup Sehat", sub: "Mengenali gejala gonore dalam ilustrasi", level: "C3",
      indikator: "Peserta didik dapat mengidentifikasi penyakit berdasarkan ilustrasi gejala yang disajikan.",
      question: "Dalam sebuah laporan kasus kesehatan, seseorang mengalami rasa perih atau nyeri saat buang air kecil disertai keluarnya cairan kental berwarna putih kekuningan dari saluran kemih. Berdasarkan ilustrasi gejala tersebut, penyakit yang dimaksud adalah...",
      options: {
        A: "Gonore",
        B: "Sifilis",
        C: "Asma bronkial",
        D: "Gastritis",
        E: "Skoliosis"
      },
      correct: "A",
      explanation: "Nyeri saat berkemih dan keluarnya cairan kental keputihan/kekuningan merupakan gejala umum infeksi gonore."
    },
    {
      no: 11, materi: "Pola Hidup Sehat", sub: "Mengenali gejala sifilis dalam ilustrasi", level: "C3",
      indikator: "Peserta didik dapat mengidentifikasi penyakit berdasarkan ilustrasi gejala yang disajikan.",
      question: "Berdasarkan ilustrasi gejala penyakit, penderita awalnya muncul luka terbuka tunggal yang umumnya tidak terasa nyeri (chancre) di area genital atau mulut, yang jika tidak ditangani dapat berlanjut ke ruam kulit pada telapak tangan dan kaki. Penyakit yang sesuai dengan ilustrasi tersebut adalah...",
      options: {
        A: "Konjungtivitis",
        B: "Sifilis",
        C: "Tifus",
        D: "Demam berdarah",
        E: "Bronkitis"
      },
      correct: "B",
      explanation: "Luka awal yang cenderung tidak nyeri diikuti ruam pada telapak tangan/kaki merupakan ciri khas tahapan sifilis."
    },
    {
      no: 12, materi: "Pola Hidup Sehat", sub: "Identifikasi HIV/AIDS melalui gambar", level: "C2",
      indikator: "Peserta didik dapat mengenali penyakit yang ditunjukkan melalui gambar pada soal.",
      question: "Perhatikan ilustrasi pada soal. Simbol pita kesadaran tersebut identik dengan kampanye pencegahan, edukasi, dan penghapusan stigma terhadap penderita...",
      options: {
        A: "HIV/AIDS",
        B: "Katarak",
        C: "Rabies",
        D: "Cacar air",
        E: "Osteoporosis"
      },
      correct: "A",
      explanation: "Pita merah merupakan simbol internasional untuk kesadaran, pencegahan, dan dukungan terkait HIV/AIDS."
    },
    {
      no: 13, materi: "Kebugaran Jasmani", sub: "Pengertian kebugaran jasmani menurut Sadoso Sumosardjuno", level: "C2",
      indikator: "Peserta didik dapat menentukan inti pengertian kebugaran jasmani.",
      question: "Menurut dr. Sadoso Sumosardjuno, inti dari pengertian kebugaran jasmani adalah kemampuan seseorang melakukan pekerjaan sehari-hari dengan ringan dan mudah...",
      options: {
        A: "Tanpa merasakan kelelahan yang berarti serta masih mempunyai cadangan tenaga untuk menikmati waktu luang dan menghadapi keadaan darurat",
        B: "Dengan mengandalkan minuman berenergi setiap jam",
        C: "Hanya saat mengikuti kompetisi olahraga resmi",
        D: "Tanpa memperhatikan asupan nutrisi harian",
        E: "Dengan menghindari seluruh aktivitas fisik berat"
      },
      correct: "A",
      explanation: "Sadoso Sumosardjuno menekankan tidak mudah lelah berlebihan dan masih memiliki sisa tenaga untuk aktivitas senggang maupun keperluan mendadak."
    },
    {
      no: 14, materi: "Kebugaran Jasmani", sub: "Latihan lari 12 menit dan daya tahan", level: "C3",
      indikator: "Peserta didik dapat menghubungkan bentuk latihan dengan komponen kebugaran yang dominan.",
      question: "Peserta didik kelas X melakukan latihan lari selama 12 menit dengan tempo terjaga untuk melatih kemampuan tubuh bertahan dalam aktivitas aerobik. Komponen kebugaran jasmani yang paling dominan dilatih adalah...",
      options: {
        A: "Kelenturan (flexibility)",
        B: "Daya tahan jantung dan paru-paru (cardiorespiratory endurance)",
        C: "Keseimbangan statis",
        D: "Ketepatan (accuracy)",
        E: "Kecepatan reaksi"
      },
      correct: "B",
      explanation: "Lari berdurasi 12 menit secara berkelanjutan melatih dan mengukur daya tahan kardiorespirasi."
    },
    {
      no: 15, materi: "Kebugaran Jasmani", sub: "Pengertian kekuatan otot (strength)", level: "C1",
      indikator: "Peserta didik dapat mengidentifikasi istilah komponen kebugaran berdasarkan definisinya.",
      question: "Kemampuan sekelompok otot untuk mengerahkan tenaga maksimal terhadap suatu tahanan atau beban dalam satu kali usaha disebut...",
      options: {
        A: "Kelincahan (agility)",
        B: "Kekuatan otot (strength)",
        C: "Daya ledak (explosive power)",
        D: "Koordinasi (coordination)",
        E: "Kelenturan (flexibility)"
      },
      correct: "B",
      explanation: "Kekuatan otot (muscle strength) adalah kemampuan otot mengatasi tahanan/beban maksimal."
    },
    {
      no: 16, materi: "Kebugaran Jasmani", sub: "Manfaat latihan push up", level: "C2",
      indikator: "Peserta didik dapat menentukan kelompok otot yang terutama dilatih melalui push up.",
      question: "Latihan push up dilakukan dengan mendorong tubuh menjauhi lantai menggunakan kedua lengan hingga lurus lalu menurunkan kembali secara terkontrol. Kelompok otot yang terutama dilatih adalah...",
      options: {
        A: "Otot betis dan pergelangan kaki",
        B: "Otot dada, bahu, dan lengan belakang (trisep)",
        C: "Otot paha depan (quadriceps) saja",
        D: "Otot leher dan rahang",
        E: "Otot jari tangan saja"
      },
      correct: "B",
      explanation: "Push up melatih dominan otot tubuh bagian atas, khususnya dada (pektoralis), bahu (deltoid), dan trisep."
    },
    {
      no: 17, materi: "Kebugaran Jasmani", sub: "Manfaat latihan sit up", level: "C2",
      indikator: "Peserta didik dapat menentukan sasaran utama latihan sit up.",
      question: "Dalam program latihan kebugaran jasmani, gerakan sit up yang dilakukan dengan teknik yang benar memiliki sasaran utama untuk melatih otot...",
      options: {
        A: "Perut (abdominis) dan otot inti depan",
        B: "Betis bagian belakang (gastrocnemius)",
        C: "Lengan bawah dan pergelangan tangan",
        D: "Punggung atas bagian belikat saja",
        E: "Telapak kaki"
      },
      correct: "A",
      explanation: "Sit up berfokus pada penguatan dan daya tahan otot perut (abdominis)."
    },
    {
      no: 18, materi: "Kebugaran Jasmani", sub: "Latihan lompat tangga satu kaki bergantian", level: "C3",
      indikator: "Peserta didik dapat menganalisis komponen kebugaran yang dilatih melalui aktivitas tersebut.",
      question: "Seorang atlet melakukan lompatan melewati kotak-kotak agility ladder menggunakan satu kaki secara bergantian dengan cepat dan ritmis. Komponen kebugaran yang dilatih melalui aktivitas tersebut adalah...",
      options: {
        A: "Kelincahan, koordinasi, dan keseimbangan dinamis",
        B: "Kelenturan sendi bahu saja",
        C: "Daya tahan statis punggung bawah",
        D: "Kepadatan tulang secara instan",
        E: "Fleksibilitas pergelangan leher"
      },
      correct: "A",
      explanation: "Lompat tangga satu kaki bergantian menuntut kelincahan, koordinasi gerak, serta keseimbangan dinamis."
    },
    {
      no: 19, materi: "Kebugaran Jasmani", sub: "Keteraturan latihan, gizi, dan istirahat", level: "C3",
      indikator: "Peserta didik dapat menentukan kebiasaan yang mendukung kebugaran jasmani.",
      question: "Agar kebugaran jasmani terjaga secara optimal, seseorang tidak cukup hanya berolahraga sesekali. Kebiasaan terpadu yang paling mendukung kebugaran jasmani adalah...",
      options: {
        A: "Latihan fisik teratur, pemenuhan gizi seimbang, serta tidur/istirahat yang cukup",
        B: "Begadang setiap malam dan melewatkan sarapan",
        C: "Latihan berat sekali sebulan tanpa pemanasan",
        D: "Mengurangi minum air putih saat cuaca panas",
        E: "Mengganti makan utama dengan camilan manis"
      },
      correct: "A",
      explanation: "Kebugaran jasmani optimal didukung oleh kombinasi latihan teratur, gizi seimbang, hidrasi, dan istirahat cukup."
    },
    {
      no: 20, materi: "Kebugaran Jasmani", sub: "Aktivitas side to side touch", level: "C3",
      indikator: "Peserta didik dapat menghubungkan gerakan dengan komponen kelincahan dan koordinasi.",
      question: "Dalam sesi latihan kondisi fisik, peserta didik bergerak menyamping ke kiri dan ke kanan secara cepat untuk menyentuh titik sasaran (side to side touch). Gerakan ini erat kaitannya dengan peningkatan komponen...",
      options: {
        A: "Kelincahan dan koordinasi",
        B: "Kelenturan pasif sendi pinggul",
        C: "Kekuatan genggaman tangan",
        D: "Keseimbangan statis satu titik",
        E: "Daya tahan otot jari"
      },
      correct: "A",
      explanation: "Side to side touch melatih perubahan arah cepat (kelincahan) sekaligus koordinasi gerak tubuh."
    },
    {
      no: 21, materi: "Kebugaran Jasmani", sub: "Identifikasi aktivitas kebugaran melalui gambar", level: "C2",
      indikator: "Peserta didik dapat mengidentifikasi nama aktivitas berdasarkan gambar pada soal.",
      question: "Perhatikan ilustrasi gambar pada soal. Aktivitas latihan kebugaran jasmani yang ditunjukkan pada gambar tersebut adalah...",
      options: {
        A: "Plank (latihan kekuatan dan stabilitas otot inti)",
        B: "Lari gawang",
        C: "Lempar lembing",
        D: "Lompat jauh gaya jongkok",
        E: "Renang gaya punggung"
      },
      correct: "A",
      explanation: "Sikap menahan tubuh lurus dengan tumpuan lengan/tangan dan ujung kaki merupakan gerakan plank."
    },
    {
      no: 22, materi: "Kebugaran Jasmani", sub: "Manfaat kebugaran dalam aktivitas jalan sehat", level: "C4",
      indikator: "Peserta didik dapat menyimpulkan manfaat kebugaran jasmani dari ilustrasi aktivitas.",
      question: "Setiap akhir pekan, warga sekolah mengikuti kegiatan jalan sehat bersama selama 45 menit dengan intensitas sedang. Kesimpulan yang paling tepat mengenai manfaat aktivitas tersebut bagi kebugaran jasmani adalah...",
      options: {
        A: "Meningkatkan sirkulasi darah, menyegarkan pikiran, dan menjaga daya tahan kardiorespirasi secara aman",
        B: "Menggantikan kebutuhan tidur malam menjadi hanya 2 jam",
        C: "Meningkatkan massa otot maksimal seperti angkat besi berat",
        D: "Menghilangkan kebutuhan pemanasan sebelum beraktivitas",
        E: "Hanya bermanfaat bagi atlet profesional"
      },
      correct: "A",
      explanation: "Jalan sehat berintensitas sedang merupakan latihan aerobik ringan-sedang yang menyehatkan jantung, melancarkan peredaran darah, dan menurunkan stres."
    },
    {
      no: 23, materi: "Kebugaran Jasmani", sub: "Manfaat latihan kebugaran secara rutin", level: "C4",
      indikator: "Peserta didik dapat menganalisis manfaat latihan terhadap stamina dan produktivitas.",
      question: "Peserta didik yang rutin berlatih kebugaran jasmani 3–4 kali seminggu cenderung lebih fokus saat belajar dan tidak mudah mengantuk di siang hari. Analisis yang tepat atas fenomena tersebut adalah...",
      options: {
        A: "Latihan rutin meningkatkan efisiensi sistem energi dan suplai oksigen sehingga stamina terjaga dan produktivitas meningkat",
        B: "Latihan rutin membuat tubuh tidak membutuhkan istirahat sama sekali",
        C: "Stamina tinggi hanya dipengaruhi oleh faktor usia tanpa latihan",
        D: "Latihan fisik menurunkan aliran darah ke otak saat belajar",
        E: "Produktivitas belajar hanya ditentukan oleh durasi duduk di kursi"
      },
      correct: "A",
      explanation: "Kebugaran jasmani yang baik meningkatkan efisiensi kardiorespirasi dan stamina sehingga menunjang konsentrasi serta produktivitas."
    },
    {
      no: 24, materi: "Permainan Bola Basket", sub: "Tokoh pencipta permainan bola basket", level: "C1",
      indikator: "Peserta didik dapat menyebutkan tokoh pencipta permainan bola basket.",
      question: "Permainan bola basket diciptakan untuk mengisi waktu luang siswa di dalam ruangan pada musim dingin. Tokoh pencipta permainan bola basket adalah...",
      options: {
        A: "Dr. James Naismith",
        B: "William G. Morgan",
        C: "George Hancock",
        D: "Hasbullah",
        E: "Tony Sidharta"
      },
      correct: "A",
      explanation: "Dr. James Naismith menciptakan permainan bola basket di Springfield, Massachusetts."
    },
    {
      no: 25, materi: "Permainan Bola Basket", sub: "Tahun penciptaan permainan bola basket", level: "C1",
      indikator: "Peserta didik dapat mengidentifikasi tahun awal penciptaan bola basket.",
      question: "Permainan bola basket pertama kali diciptakan oleh Dr. James Naismith pada tahun...",
      options: {
        A: "1891",
        B: "1895",
        C: "1924",
        D: "1948",
        E: "1951"
      },
      correct: "A",
      explanation: "Bola basket diciptakan pada bulan Desember tahun 1891."
    },
    {
      no: 26, materi: "Permainan Bola Basket", sub: "Tujuan utama permainan bola basket", level: "C2",
      indikator: "Peserta didik dapat menjelaskan tujuan utama permainan bola basket.",
      question: "Dalam pertandingan bola basket, dua tim saling berhadapan di lapangan. Tujuan utama permainan bola basket adalah...",
      options: {
        A: "Memasukkan bola ke keranjang lawan sebanyak-banyaknya dan mencegah lawan mencetak angka",
        B: "Menjatuhkan bola ke lantai daerah lawan sebanyak mungkin",
        C: "Mempertahankan bola agar tidak menyentuh lantai selama 40 menit",
        D: "Menggiring bola melewati garis gawang lawan",
        E: "Mengumpulkan pelanggaran tim sebanyak-banyaknya"
      },
      correct: "A",
      explanation: "Tujuan utama bola basket adalah mencetak poin dengan memasukkan bola ke ring/keranjang lawan dan menjaga keranjang sendiri."
    },
    {
      no: 27, materi: "Permainan Bola Basket", sub: "Jumlah pemain inti di lapangan", level: "C1",
      indikator: "Peserta didik dapat menyebutkan jumlah pemain inti satu tim di lapangan.",
      question: "Dalam satu pertandingan resmi bola basket, jumlah pemain inti dari setiap tim yang berada di lapangan pada saat bersamaan adalah...",
      options: {
        A: "5 orang",
        B: "6 orang",
        C: "7 orang",
        D: "11 orang",
        E: "12 orang"
      },
      correct: "A",
      explanation: "Setiap tim bola basket memainkan 5 pemain inti di lapangan."
    },
    {
      no: 28, materi: "Permainan Bola Basket", sub: "Teknik dasar dribbling", level: "C1",
      indikator: "Peserta didik dapat mengidentifikasi teknik menggiring bola.",
      question: "Teknik dasar membawa bola dengan cara memantulkannya ke lantai secara berulang menggunakan satu tangan sambil berjalan atau berlari dalam permainan bola basket disebut...",
      options: {
        A: "Dribbling",
        B: "Pivot",
        C: "Rebound",
        D: "Screen",
        E: "Block"
      },
      correct: "A",
      explanation: "Dribbling adalah teknik menggiring bola dengan memantulkannya ke lantai."
    },
    {
      no: 29, materi: "Permainan Bola Basket", sub: "Ukuran lapangan bola basket", level: "C1",
      indikator: "Peserta didik dapat menentukan ukuran panjang dan lebar lapangan sesuai opsi pada soal.",
      question: "Ukuran panjang dan lebar lapangan bola basket standar pertandingan resmi FIBA adalah...",
      options: {
        A: "28 meter x 15 meter",
        B: "18 meter x 9 meter",
        C: "22 meter x 12 meter",
        D: "32 meter x 18 meter",
        E: "20 meter x 11 meter"
      },
      correct: "A",
      explanation: "Lapangan bola basket standar FIBA memiliki panjang 28 meter dan lebar 15 meter."
    },
    {
      no: 30, materi: "Permainan Bola Basket", sub: "Ukuran keliling dan berat bola basket", level: "C1",
      indikator: "Peserta didik dapat mengidentifikasi ukuran bola basket berdasarkan pilihan jawaban.",
      question: "Berdasarkan ketentuan standar bola basket ukuran resmi (ukuran 7 / putra), keliling bola umumnya berkisar antara 74,9–78 cm dengan berat sekitar...",
      options: {
        A: "567–650 gram",
        B: "260–280 gram",
        C: "410–450 gram",
        D: "800–900 gram",
        E: "150–200 gram"
      },
      correct: "A",
      explanation: "Bola basket standar resmi putra memiliki keliling sekitar 74,9–78 cm dan berat 567–650 gram."
    },
    {
      no: 31, materi: "Permainan Bola Basket", sub: "Durasi dua quarter menurut FIBA", level: "C3",
      indikator: "Peserta didik dapat menghitung durasi dua quarter berdasarkan ketentuan yang dicantumkan dalam soal.",
      question: "Dalam pertandingan bola basket FIBA, setiap quarter berlangsung selama 10 menit waktu efektif. Jika suatu tim telah menjalani dua quarter penuh, berapakah total durasi waktu bermain yang telah dijalani?",
      options: {
        A: "20 menit",
        B: "10 menit",
        C: "30 menit",
        D: "40 menit",
        E: "15 menit"
      },
      correct: "A",
      explanation: "2 quarter x 10 menit = 20 menit."
    },
    {
      no: 32, materi: "Permainan Bola Basket", sub: "Sejarah pendirian PERBASI", level: "C1",
      indikator: "Peserta didik dapat mengidentifikasi tanggal pendirian organisasi bola basket nasional.",
      question: "Organisasi induk olahraga bola basket di Indonesia adalah PERBASI (Persatuan Bola Basket Seluruh Indonesia). Tanggal pendirian PERBASI diperingati pada...",
      options: {
        A: "23 Oktober 1951",
        B: "9 Februari 1929",
        C: "18 Juni 1932",
        D: "22 Januari 1955",
        E: "17 Agustus 1945"
      },
      correct: "A",
      explanation: "PERBASI berdiri pada tanggal 23 Oktober 1951 (sebelumnya bernama Persatuan Basketball Seluruh Indonesia)."
    },
    {
      no: 33, materi: "Permainan Bola Basket", sub: "Teknik chest pass dalam situasi permainan", level: "C3",
      indikator: "Peserta didik dapat mengidentifikasi teknik operan dari depan dada berdasarkan ilustrasi.",
      question: "Dalam situasi permainan terbuka tanpa halangan lawan di antara dua pemain, pemain memegang bola di depan dada lalu meluruskannya ke arah dada rekan setim dengan dorongan kedua tangan. Teknik operan yang dilakukan adalah...",
      options: {
        A: "Chest pass",
        B: "Bounce pass",
        C: "Overhead pass",
        D: "Underhand pass",
        E: "Baseball pass"
      },
      correct: "A",
      explanation: "Chest pass adalah operan lurus setinggi dada yang cepat dan akurat pada jarak dekat/menengah."
    },
    {
      no: 34, materi: "Permainan Bola Basket", sub: "Teknik jump shoot dalam situasi permainan", level: "C3",
      indikator: "Peserta didik dapat mengidentifikasi teknik menembak sambil melompat berdasarkan ilustrasi.",
      question: "Ketika dijaga ketat oleh pemain bertahan, seorang penembak melakukan tolakan kaki ke atas hingga mencapai titik tertinggi lompatan sebelum melepaskan bola ke arah ring. Teknik menembak tersebut dinamakan...",
      options: {
        A: "Jump shoot",
        B: "Free throw",
        C: "Chest pass",
        D: "Pivot",
        E: "Screen"
      },
      correct: "A",
      explanation: "Jump shoot dilakukan dengan melompat vertikal dan melepaskan tembakan di titik tertinggi untuk menghindari blok lawan."
    },
    {
      no: 35, materi: "Permainan Bola Basket", sub: "Teknik bounce pass dalam situasi permainan", level: "C3",
      indikator: "Peserta didik dapat mengidentifikasi teknik operan pantul berdasarkan ilustrasi.",
      question: "Saat lawan berada tepat di depan dan berupaya memotong operan langsung, pemain mengarahkan bola ke lantai agar memantul menuju rekan satu tim yang berada di area kosong. Teknik operan tersebut adalah...",
      options: {
        A: "Bounce pass",
        B: "Chest pass",
        C: "Overhead pass",
        D: "Set shoot",
        E: "Dribble rendah"
      },
      correct: "A",
      explanation: "Bounce pass (operan pantul) efektif digunakan untuk melewati jangkauan lengan lawan yang menjaga di depan."
    },
    {
      no: 36, materi: "Permainan Bola Basket", sub: "Teknik overhead pass dalam situasi permainan", level: "C3",
      indikator: "Peserta didik dapat mengidentifikasi teknik operan dari atas kepala berdasarkan ilustrasi.",
      question: "Untuk mengirimkan bola ke rekan setim yang berada di sisi lapangan jauh melewati pemain bertahan di depan, pemain mengangkat bola ke atas kepala dan melemparkannya dengan dorongan pergelangan tangan serta jari. Teknik ini disebut...",
      options: {
        A: "Overhead pass",
        B: "Bounce pass",
        C: "Chest pass",
        D: "Lay up",
        E: "Rebound"
      },
      correct: "A",
      explanation: "Overhead pass (operan dari atas kepala) digunakan untuk operan jarak jauh atau melewati penjagaan di depan."
    },
    {
      no: 37, materi: "Permainan Bola Voli", sub: "Tokoh pencipta permainan bola voli", level: "C1",
      indikator: "Peserta didik dapat menyebutkan tokoh pencipta permainan bola voli.",
      question: "Tokoh yang menciptakan permainan bola voli di Holyoke, Massachusetts, Amerika Serikat adalah...",
      options: {
        A: "William G. Morgan",
        B: "Dr. James Naismith",
        C: "W.J. Latumeten",
        D: "Paul Libaud",
        E: "H.R. Sondakh"
      },
      correct: "A",
      explanation: "William G. Morgan menciptakan permainan bola voli pada tahun 1895."
    },
    {
      no: 38, materi: "Permainan Bola Voli", sub: "Perubahan nama Mintonette menjadi Volley Ball", level: "C1",
      indikator: "Peserta didik dapat mengidentifikasi tahun perubahan nama permainan.",
      question: "Pada awalnya permainan ini diberi nama Mintonette, lalu nama tersebut diubah menjadi Volley Ball setelah saran dari Alfred Halstead pada tahun...",
      options: {
        A: "1896",
        B: "1891",
        C: "1947",
        D: "1955",
        E: "1962"
      },
      correct: "A",
      explanation: "Nama Mintonette diubah menjadi Volley Ball pada tahun 1896."
    },
    {
      no: 39, materi: "Permainan Bola Voli", sub: "Organisasi bola voli dunia dan tahun berdiri", level: "C1",
      indikator: "Peserta didik dapat mengenali nama organisasi internasional dan tahun pendiriannya sesuai materi pada soal.",
      question: "Organisasi bola voli tingkat dunia adalah FIVB (Federation Internationale de Volleyball) yang didirikan di Prancis pada tahun...",
      options: {
        A: "1947",
        B: "1895",
        C: "1924",
        D: "1955",
        E: "1964"
      },
      correct: "A",
      explanation: "FIVB didirikan pada tahun 1947 di Paris, Prancis."
    },
    {
      no: 40, materi: "Permainan Bola Voli", sub: "Tanggal pendirian PBVSI", level: "C1",
      indikator: "Peserta didik dapat mengidentifikasi tanggal pendirian organisasi bola voli nasional.",
      question: "Induk organisasi bola voli nasional di Indonesia adalah PBVSI (Persatuan Bola Voli Seluruh Indonesia). Tanggal pendirian PBVSI adalah...",
      options: {
        A: "22 Januari 1955",
        B: "23 Oktober 1951",
        C: "18 Agustus 1945",
        D: "10 November 1948",
        E: "5 Mei 1960"
      },
      correct: "A",
      explanation: "PBVSI didirikan pada tanggal 22 Januari 1955 di Jakarta."
    },
    {
      no: 41, materi: "Permainan Bola Voli", sub: "Teknik passing bawah", level: "C3",
      indikator: "Peserta didik dapat mengidentifikasi passing bawah berdasarkan gerakan menerima bola.",
      question: "Saat menerima bola servis atau bola rendah yang datang ke arah area pertahanan, pemain merapatkan dan meluruskan kedua lengan ke depan bawah lalu mengayunkannya bersama lutut. Gerakan tersebut merupakan teknik...",
      options: {
        A: "Passing bawah",
        B: "Passing atas",
        C: "Servis atas",
        D: "Smash/spike",
        E: "Block"
      },
      correct: "A",
      explanation: "Passing bawah dilakukan dengan merapatkan kedua lengan dan mendorong/mengayunkan bola menggunakan perkenaan lengan bawah."
    },
    {
      no: 42, materi: "Permainan Bola Voli", sub: "Teknik passing atas", level: "C3",
      indikator: "Peserta didik dapat mengidentifikasi passing atas berdasarkan posisi tangan dan arah bola.",
      question: "Ketika bola datang melambung di atas kepala, pemain menempatkan kedua tangan di atas depan dahi dengan jari-jari terbuka membentuk cekungan lalu mendorong bola ke arah sasaran. Teknik ini disebut...",
      options: {
        A: "Passing atas",
        B: "Passing bawah",
        C: "Servis bawah",
        D: "Block",
        E: "Dig pertahanan"
      },
      correct: "A",
      explanation: "Passing atas menggunakan ujung jari-jari tangan yang terbuka di atas depan dahi untuk mengarahkan bola."
    },
    {
      no: 43, materi: "Permainan Bola Voli", sub: "Teknik servis bawah", level: "C3",
      indikator: "Peserta didik dapat mengidentifikasi servis bawah berdasarkan cara melakukan pukulan awal.",
      question: "Seorang pemain berdiri di belakang garis akhir lapangan, melambungkan bola pelan di depan badan, lalu mengayunkan lengan dari arah belakang ke depan bawah untuk memukul bagian bawah bola melewati net. Cara melakukan pukulan awal tersebut merupakan teknik...",
      options: {
        A: "Servis bawah",
        B: "Passing atas",
        C: "Spike/smash",
        D: "Bendungan (block)",
        E: "Set-up"
      },
      correct: "A",
      explanation: "Servis bawah dilakukan dengan ayunan lengan dari bawah ke atas/depan untuk memukul bola melewati net."
    },
    {
      no: 44, materi: "Permainan Bola Voli", sub: "Teknik smash atau spike", level: "C3",
      indikator: "Peserta didik dapat mengidentifikasi teknik serangan melalui pukulan keras di dekat net.",
      question: "Setelah bola diumpankan tinggi di dekat net, penyerang melakukan awalan, melompat ke udara, dan memukul bola dengan keras serta menukik ke arah lapangan lawan. Teknik serangan tersebut dinamakan...",
      options: {
        A: "Smash atau spike",
        B: "Passing bawah",
        C: "Servis bawah",
        D: "Rotasi posisi",
        E: "Time-out"
      },
      correct: "A",
      explanation: "Smash atau spike adalah pukulan keras dan menukik di dekat net yang bertujuan mematikan bola di daerah lawan."
    },
    {
      no: 45, materi: "Permainan Bola Voli", sub: "Sistem skor dan keunggulan dua angka", level: "C3",
      indikator: "Peserta didik dapat menentukan skor minimal untuk memenangkan set ketika terjadi skor 24-24.",
      question: "Dalam pertandingan bola voli rally point (set 1–4), set berakhir pada poin 25 dengan selisih minimal 2 angka. Apabila kedudukan imbang pada skor 24–24, skor minimal untuk memenangkan set tersebut adalah...",
      options: {
        A: "26–24",
        B: "25–24",
        C: "25–23",
        D: "27–26",
        E: "28–27"
      },
      correct: "A",
      explanation: "Jika terjadi skor 24–24, tim harus unggul selisih 2 angka sehingga skor minimal kemenangan adalah 26–24."
    },
    {
      no: 46, materi: "Permainan Bola Voli", sub: "Ukuran lapangan bola voli", level: "C1",
      indikator: "Peserta didik dapat menentukan ukuran panjang dan lebar lapangan bola voli.",
      question: "Ukuran panjang dan lebar lapangan permainan bola voli standar resmi adalah...",
      options: {
        A: "18 meter x 9 meter",
        B: "28 meter x 15 meter",
        C: "20 meter x 10 meter",
        D: "16 meter x 8 meter",
        E: "24 meter x 12 meter"
      },
      correct: "A",
      explanation: "Lapangan bola voli standar berukuran panjang 18 meter dan lebar 9 meter."
    },
    {
      no: 47, materi: "Permainan Bola Voli", sub: "Tinggi net putra dan putri", level: "C3",
      indikator: "Peserta didik dapat menganalisis perbedaan tinggi net pada kategori putra dan putri.",
      question: "Tinggi net bola voli ditetapkan berbeda antara kategori putra dan putri. Perbedaan tinggi net yang tepat untuk kategori putra dan putri adalah...",
      options: {
        A: "Putra 2,43 meter dan Putri 2,24 meter",
        B: "Putra 2,45 meter dan Putri 2,25 meter",
        C: "Putra 2,40 meter dan Putri 2,20 meter",
        D: "Putra 2,24 meter dan Putri 2,43 meter",
        E: "Putra 2,50 meter dan Putri 2,30 meter"
      },
      correct: "A",
      explanation: "Standar tinggi net bola voli resmi adalah 2,43 m untuk putra dan 2,24 m untuk putri."
    },
    {
      no: 48, materi: "Permainan Bola Voli", sub: "Posisi dan tugas libero", level: "C3",
      indikator: "Peserta didik dapat mengidentifikasi posisi pemain berdasarkan tugas khusus dalam pertahanan.",
      question: "Dalam permainan bola voli modern terdapat pemain dengan seragam berbeda yang bertugas khusus memperkuat pertahanan baris belakang dan menerima servis/serangan lawan, namun tidak boleh melakukan servis atau serangan di atas tinggi net. Posisi pemain tersebut adalah...",
      options: {
        A: "Libero",
        B: "Tosser / Setter",
        C: "Spiker / Opposite",
        D: "Blocker tengah",
        E: "Kapten tim"
      },
      correct: "A",
      explanation: "Libero adalah pemain spesialis bertahan (defensive specialist) dengan kostum berbeda."
    },
    {
      no: 49, materi: "Permainan Bola Voli", sub: "Aturan rotasi pemain", level: "C4",
      indikator: "Peserta didik dapat menganalisis ketepatan tindakan rotasi setelah memperoleh hak servis.",
      question: "Tim A sedang menerima servis dari Tim B, lalu Tim A berhasil memenangkan reli sehingga memperoleh poin dan hak servis berikutnya. Berdasarkan aturan permainan bola voli, analisis yang tepat mengenai tindakan rotasi Tim A adalah...",
      options: {
        A: "Tim A wajib melakukan rotasi satu posisi searah jarum jam sebelum melakukan servis",
        B: "Tim A tidak boleh melakukan rotasi saat mendapatkan hak servis",
        C: "Tim A merotasi pemain berlawanan arah jarum jam sebanyak dua kali",
        D: "Rotasi hanya dilakukan saat pergantian set baru",
        E: "Hanya pemain depan yang bertukar tempat tanpa menyentuh posisi belakang"
      },
      correct: "A",
      explanation: "Tim yang merebut hak servis dari lawan harus memutar (merotasi) seluruh posisi pemain satu langkah searah jarum jam."
    },
    {
      no: 50, materi: "Permainan Bola Voli", sub: "Rotasi searah jarum jam dan perubahan posisi", level: "C3",
      indikator: "Peserta didik dapat menentukan pemain yang menempati posisi 1 setelah rotasi berdasarkan susunan awal.",
      question: "Susunan posisi pemain sebelum rotasi adalah: Posisi 1 = Raka, Posisi 2 = Dimas, Posisi 3 = Fajar, Posisi 4 = Galih, Posisi 5 = Hendra, Posisi 6 = Ivan. Setelah tim melakukan rotasi satu langkah searah jarum jam, pemain yang menempati posisi 1 adalah...",
      options: {
        A: "Dimas",
        B: "Ivan",
        C: "Fajar",
        D: "Galih",
        E: "Hendra"
      },
      correct: "A",
      explanation: "Pada rotasi searah jarum jam, pemain di posisi 2 (Dimas) bergeser menempati posisi 1."
    }
  ];

  // State Simulasi
  let simList = [];
  let simIndex = 0;
  let simAnswers = {};
  let simFlags = {};
  let simFinished = false;
  let simSeconds = 0;
  let simTimer = null;
  let showAllKeys = true;

  function switchTab(name, btn) {
    document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
    document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
    document.getElementById("panel-" + name).classList.add("active");
    if (btn) btn.classList.add("active");
    if (name === "semua") renderAllQuestions();
    if (name === "kisi") renderKisiDetail();
  }

  function startSimTimer() {
    clearInterval(simTimer);
    simSeconds = 0;
    renderTimer();
    simTimer = setInterval(() => {
      if (!simFinished) {
        simSeconds++;
        renderTimer();
      }
    }, 1000);
  }

  function renderTimer() {
    const m = String(Math.floor(simSeconds / 60)).padStart(2, "0");
    const s = String(simSeconds % 60).padStart(2, "0");
    document.getElementById("timer-display").textContent = `⏱️ ${m}:${s}`;
  }

  function hideAllAnsweredReview() {
    const box = document.getElementById("all-answered-review");
    const banner = document.getElementById("all-answered-banner");
    const list = document.getElementById("all-answered-list");
    if (box) box.style.display = "none";
    if (banner) {
      banner.style.display = "none";
      banner.innerHTML = "";
    }
    if (list) list.innerHTML = "";
  }

  function renderAllAnsweredReview() {
    if (simList.length === 0) return;
    const allAnswered = simList.every(item => Boolean(simAnswers[item.no]));
    const box = document.getElementById("all-answered-review");
    const banner = document.getElementById("all-answered-banner");
    const list = document.getElementById("all-answered-list");
    if (!allAnswered) {
      hideAllAnsweredReview();
      return;
    }

    let benar = 0;
    simList.forEach(q => {
      if (simAnswers[q.no] === q.correct) benar++;
    });
    const nilai = Math.round((benar / simList.length) * 100);

    box.style.display = "block";
    banner.style.display = "block";
    banner.innerHTML = `
      <div style="font-size:1.05rem;font-weight:700">🎉 Semua ${simList.length} Soal Telah Dijawab — Seluruh Kunci Jawaban Ditampilkan!</div>
      <div style="font-size:0.9rem;margin-top:4px">Skor sementara/akhir: <strong>${nilai} / 100</strong> (${benar} benar dari ${simList.length} soal). Di bawah ini seluruh kunci jawaban dan pembahasan lengkap langsung terlihat.</div>
    `;

    list.innerHTML = `<h2 style="margin-bottom:12px">Kunci Jawaban & Pembahasan Lengkap (${simList.length} Soal)</h2>` + simList.map(q => {
      const userAns = simAnswers[q.no];
      const isRight = userAns === q.correct;
      return `
        <div class="all-review-card ${isRight ? "is-correct" : "is-wrong"}">
          <div class="q-meta" style="margin-bottom:8px">
            <span class="pill">Soal No. ${q.no}</span>
            <span class="pill">${q.materi}</span>
            <span class="pill c-level">Level ${q.level}</span>
            <span class="kunci-badge" style="margin-bottom:0">Kunci Jawaban: ${q.correct}. ${q.options[q.correct]}</span>
          </div>
          <p style="font-weight:600;margin-bottom:6px">${q.no}. ${q.question}</p>
          <p style="font-size:0.88rem;margin-bottom:6px">
            Jawaban Anda: <strong>${userAns}</strong> (${q.options[userAns]}) &mdash;
            <strong style="color:${isRight ? "var(--success)" : "var(--danger)"}">${isRight ? "Benar" : "Kurang Tepat"}</strong>
          </p>
          <p style="font-size:0.88rem;color:#334155"><strong>Pembahasan:</strong> ${q.explanation}</p>
        </div>
      `;
    }).join("");
  }

  function resetSimulasi() {
    const mat = document.getElementById("sim-materi").value;
    const lev = document.getElementById("sim-level").value;
    simList = SOAL_50.filter(q => (mat === "ALL" || q.materi === mat) && (lev === "ALL" || q.level === lev));
    simIndex = 0;
    simAnswers = {};
    simFlags = {};
    simFinished = false;
    document.getElementById("sim-result").style.display = "none";
    hideAllAnsweredReview();
    startSimTimer();
    renderSimQuestion();
  }

  function shuffleSimulasi() {
    for (let i = simList.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [simList[i], simList[j]] = [simList[j], simList[i]];
    }
    simIndex = 0;
    simAnswers = {};
    simFlags = {};
    simFinished = false;
    document.getElementById("sim-result").style.display = "none";
    hideAllAnsweredReview();
    renderSimQuestion();
  }

  function renderSimQuestion() {
    if (simList.length === 0) {
      document.getElementById("sim-meta").innerHTML = "";
      document.getElementById("sim-visual").innerHTML = "";
      document.getElementById("sim-question").textContent = "Tidak ada soal untuk kombinasi filter ini.";
      document.getElementById("sim-choices").innerHTML = "";
      document.getElementById("sim-explanation").style.display = "none";
      document.getElementById("sim-nav-grid").innerHTML = "";
      return;
    }

    const q = simList[simIndex];
    const mode = document.getElementById("sim-mode").value;
    const chosen = simAnswers[q.no];
    const reveal = simFinished || (mode === "instant" && Boolean(chosen));

    document.getElementById("sim-meta").innerHTML = `
      <span class="pill">Urutan ${simIndex + 1} / ${simList.length}</span>
      <span class="pill">Soal No. ${q.no}</span>
      <span class="pill">${q.materi}</span>
      <span class="pill c-level">Level ${q.level}</span>
      <span class="pill ind-pill">${q.sub}</span>
    `;

    document.getElementById("sim-visual").innerHTML = VISUAL_ASSETS[q.no] || "";
    document.getElementById("sim-question").textContent = `${q.no}. ${q.question}`;

    const choicesEl = document.getElementById("sim-choices");
    choicesEl.innerHTML = "";
    ["A", "B", "C", "D", "E"].forEach(letter => {
      const btn = document.createElement("button");
      btn.className = "choice-btn";
      if (chosen === letter) btn.classList.add("selected");
      if (reveal) {
        if (letter === q.correct) btn.classList.add("correct-ans");
        else if (chosen === letter && letter !== q.correct) btn.classList.add("wrong-ans");
      }
      btn.innerHTML = `<span class="choice-key">${letter}</span><span>${q.options[letter]}</span>`;
      btn.onclick = () => {
        if (simFinished) return;
        simAnswers[q.no] = letter;
        renderSimQuestion();
        renderAllAnsweredReview();
      };
      choicesEl.appendChild(btn);
    });

    const expEl = document.getElementById("sim-explanation");
    if (reveal) {
      expEl.style.display = "block";
      expEl.innerHTML = `<strong>Kunci Jawaban: ${q.correct}</strong><br>${q.explanation}`;
    } else {
      expEl.style.display = "none";
    }

    const navGrid = document.getElementById("sim-nav-grid");
    navGrid.innerHTML = "";
    simList.forEach((item, idx) => {
      const b = document.createElement("button");
      b.className = "nav-num";
      if (idx === simIndex) b.classList.add("current");
      if (simAnswers[item.no]) b.classList.add("answered");
      if (simFlags[item.no]) b.classList.add("flagged");
      b.textContent = item.no;
      b.onclick = () => { simIndex = idx; renderSimQuestion(); };
      navGrid.appendChild(b);
    });

    const answered = simList.filter(item => simAnswers[item.no]).length;
    document.getElementById("sim-progress").textContent = `Terjawab: ${answered} dari ${simList.length} soal`;
    renderAllAnsweredReview();
    document.getElementById("btn-prev").disabled = simIndex === 0;
    document.getElementById("btn-next").disabled = simIndex === simList.length - 1;
         }

  function moveSim(step) {
    const next = simIndex + step;
    if (next >= 0 && next < simList.length) {
      simIndex = next;
      renderSimQuestion();
    }
  }

  function toggleFlagSim() {
    const q = simList[simIndex];
    if (!q) return;
    simFlags[q.no] = !simFlags[q.no];
    renderSimQuestion();
  }

  function finishSim() {
    if (simList.length === 0) return;
    simFinished = true;
    clearInterval(simTimer);
    let benar = 0;
    simList.forEach(q => {
      if (simAnswers[q.no] === q.correct) benar++;
    });
    const nilai = Math.round((benar / simList.length) * 100);
    const res = document.getElementById("sim-result");
    res.style.display = "block";
    res.innerHTML = `
      <h2 style="margin-bottom:6px">Rekap Nilai Simulasi</h2>
      <p style="font-size:1.05rem">Nilai: <strong style="font-size:1.35rem;color:var(--primary)">${nilai} / 100</strong> (${benar} benar dari ${simList.length} soal)</p>
      <p style="font-size:0.86rem;color:var(--muted);margin-top:4px">Kunci jawaban dan pembahasan tampil pada setiap soal.</p>
    `;
    renderSimQuestion();
    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  // TAB 2: SEMUA 50 SOAL
  function toggleAllKeys() {
    showAllKeys = !showAllKeys;
    renderAllQuestions();
  }

  function renderAllQuestions() {
    const txt = document.getElementById("all-search").value.trim().toLowerCase();
    const mat = document.getElementById("all-materi").value;
    const container = document.getElementById("all-questions-container");
    container.innerHTML = "";

    const filtered = SOAL_50.filter(q => {
      const mOk = mat === "ALL" || q.materi === mat;
      const tOk = !txt || String(q.no) === txt || q.question.toLowerCase().includes(txt) || q.sub.toLowerCase().includes(txt);
      return mOk && tOk;
    });

    filtered.forEach(q => {
      const div = document.createElement("div");
      div.className = "soal-item";
      div.innerHTML = `
        <div class="q-meta">
          <span class="pill">Soal No. ${q.no}</span>
          <span class="pill">${q.materi}</span>
          <span class="pill c-level">Level ${q.level}</span>
          <span class="pill ind-pill">${q.sub}</span>
        </div>
        ${VISUAL_ASSETS[q.no] || ""}
        <p style="font-weight:600;margin-bottom:6px">${q.no}. ${q.question}</p>
        <ul class="opsi-list">
          ${["A","B","C","D","E"].map(l => `<li><strong>${l}.</strong> ${q.options[l]}</li>`).join("")}
        </ul>
        ${showAllKeys ? `<div class="kunci-badge">Kunci Jawaban: ${q.correct}</div><div style="font-size:0.88rem;color:#334155"><strong>Pembahasan:</strong> ${q.explanation}</div>` : ""}
      `;
      container.appendChild(div);
    });
  }

  // TAB 3: KISI-KISI
  function jumpToQuestionNo(no) {
    switchTab("simulasi", document.querySelectorAll(".tab-btn")[0]);
    document.getElementById("sim-materi").value = "ALL";
    document.getElementById("sim-level").value = "ALL";
    resetSimulasi();
    const idx = simList.findIndex(item => item.no === no);
    if (idx !== -1) {
      simIndex = idx;
      renderSimQuestion();
    }
  }

  function renderKisiDetail() {
    const tbody = document.getElementById("kisi-detail-body");
    tbody.innerHTML = "";
    SOAL_50.forEach(q => {
      const tr = document.createElement("tr");
      tr.innerHTML = `
        <td><strong>${q.no}</strong></td>
        <td>${q.materi}</td>
        <td><strong>${q.sub}</strong></td>
        <td>${q.indikator}</td>
        <td><span class="pill c-level">${q.level}</span></td>
        <td><button class="btn btn-primary btn-sm" onclick="jumpToQuestionNo(${q.no})">Buka Soal</button></td>
      `;
      tbody.appendChild(tr);
    });
  }

  resetSimulasi();
  renderAllQuestions();
  renderKisiDetail();
</script>
</body>
</html>
