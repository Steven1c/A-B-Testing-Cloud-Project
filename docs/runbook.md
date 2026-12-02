# Runbook Operasional & Panduan Deployment

Panduan teknis untuk menjalankan aplikasi di lokal, menguji kontrak data, menghubungkan Supabase, men-deploy ke PaaS, dan melakukan teardown resource cloud.

---

## 1. Menjalankan di Komputer Lokal

### Prasyarat
* Python 3.10+ (direkomendasikan 3.11 atau 3.12)
* Git 2.30+

### Langkah Setup
1. Clone repositori:
   ```bash
   git clone https://github.com/Steven1c/A-B-Testing-Cloud-Project.git
   cd A-B-Testing-Cloud-Project
   ```

2. Buat dan aktifkan virtual environment:
   ```bash
   python -m venv .venv

   # Windows (PowerShell):
   .venv\Scripts\Activate.ps1

   # Windows (Command Prompt):
   .venv\Scripts\activate.bat

   # Linux / macOS:
   source .venv/bin/activate
   ```

3. Pasang dependensi:
   ```bash
   pip install -r requirements.txt
   ```

4. Salin template environment ke `.env`:
   ```bash
   # Windows:
   copy src\config\.env.example .env

   # Linux / macOS:
   cp src/config/.env.example .env
   ```

   Isi `.env` sesuai kredensial proyek:
   ```ini
   SUPABASE_URL="https://your-project.supabase.co"
   SUPABASE_KEY="your-anon-public-key"
   ADMIN_PASSWORD="admin123"
   ```
   Jika `SUPABASE_URL` atau `SUPABASE_KEY` dikosongkan, `src/app/db.py` beralih ke mode penyimpanan in-memory lokal (`_MOCK_SURVEY_STORAGE`).

5. Jalankan aplikasi Streamlit:
   ```bash
   streamlit run src/app/main.py
   ```
   Buka `http://localhost:8501` di browser.

---

## 2. Pengujian Otomatis (Pytest)

Jalankan test suite dari root repositori sebelum deploy atau demo untuk memverifikasi kontrak data dan modul analisis:

```bash
# Pengujian standar:
pytest -v

# Pengujian lengkap termasuk simulasi tulis/baca database:
# Windows (PowerShell):
Set-Item -Path env:RUN_DB_TESTS -Value 1; pytest -v

# Linux / macOS:
RUN_DB_TESTS=1 pytest -v
```

Total terdapat **37 test cases** pada `tests/test_contract.py` yang memeriksa:
* **Kontrak Data:** 20 kolom unik `ITEM_COLUMNS`, kesesuaian `questions.py`, validitas `schema.sql`, serta rentang skor 1–5.
* **Simulasi Monte Carlo:** struktur DataFrame hasil `generate_responses()`, keunikan `session_id`, dan alokasi `variant_group` (`A`/`B`).
* **Engine Statistik:** output `run_mann_whitney()` (`p_value` di `[0, 1]`, rank-biserial `effect_size`, Hodges-Lehmann bootstrap CI, aturan `tolak H0`/`gagal menolak H0`) dan `describe_items()`.
* **Validasi Database:** penolakan skor di luar 1–5, varian selain `A`/`B`, isian yang belum lengkap 20 butir, serta duplikasi `session_id`.

---

## 3. Setup Database Supabase

1. Buat proyek baru di [supabase.com](https://supabase.com) pada region terdekat (misal *Southeast Asia - Singapore*).
2. Buka **SQL Editor**, lalu jalankan DDL dari `src/infra/schema.sql`.
   * *Catatan:* dua baris judul paling atas pada `schema.sql` belum memakai awalan komentar `--`, jadi salin mulai baris `CREATE TABLE` (baris ke-5) atau tambahkan `--` sebelum eksekusi.
   * Skema membuat tabel `survey_responses` berisi 20 kolom Likert (`sat_overall` sampai `tec_attendance`), kolom kompatibilitas `score` dan `variant`, index performa, trigger `trg_sync_variant_columns`, serta kebijakan Row Level Security (RLS) yang hanya membuka `INSERT` dan `SELECT` untuk role `anon`.
3. Buka **Project Settings -> API**, lalu salin **Project URL** ke `SUPABASE_URL` dan **anon public key** ke `SUPABASE_KEY`.

---

## 4. Panduan Demo & Operasional Dashboard Admin

### Akses Halaman Admin
1. Buka aplikasi lokal (`http://localhost:8501`) atau endpoint produksi di Posit Connect Cloud (`https://01a20719-e42a-7eb2-9ac3-c43af8d8dce0.share.connect.posit.cloud/`).
2. Pada sidebar kiri, pilih **Dashboard Analisis**.
3. Masukkan nilai `ADMIN_PASSWORD` (default lokal: `admin123`) lalu klik **Masuk**. Status login tersimpan di `st.session_state` selama sesi browser terbuka.

### Pengujian Cepat via Toolbar Admin
1. **Injeksi Data Uji (N=70/grup):**
   Klik tombol ini untuk memasukkan 140 data simulasi Monte Carlo (70 Varian A, 70 Varian B) menggunakan `scenario="random"`. Setiap batch mengacak skenario (`a_better`, `b_better`, `null`, `borderline`), sehingga hasil uji Mann-Whitney U (`tolak H0` vs `gagal menolak H0`) dan median tiap varian ikut bervariasi. Progress bar dan KPI memperlihatkan progres aktual terhadap target Power Analysis (`128` responden total).
2. **Reset Data (Hapus Semua):**
   * Pada mode in-memory lokal, tombol ini langsung mengosongkan seluruh data uji agar dashboard kembali ke kondisi gerbang minimum (`N < 10` per varian).
   * Pada mode Supabase produksi, kebijakan RLS `anon` memblokir operasi `DELETE`. Untuk mengosongkan tabel produksi sebelum pengumpulan data nyata, jalankan `TRUNCATE TABLE public.survey_responses;` langsung dari Supabase SQL Editor.
3. **Alur Responden (Formulir Survei):**
   Pindah ke menu **Formulir Survei**. Sesi baru mengundi Varian A (Luring) atau B (Daring) 50:50, menampilkan grid stimulus skenario 2x2, lalu mewajibkan seluruh 20 butir terisi sebelum tombol **Kirim Jawaban** aktif.

---

## 5. Fallback & Konsistensi Data

* **Fallback Lokal (`src/app/db.py`):** Saat kredensial Supabase belum diisi atau koneksi ke endpoint gagal, `db.py` menyimpan dan membaca data dari `sys._MOCK_SURVEY_STORAGE` agar aplikasi tetap bisa diuji di lokal tanpa error.
* **Sinkronisasi Kolom:** `db.py` menyalin nilai `sat_overall` ke kolom `score`, dan trigger `trg_sync_variant_columns` di PostgreSQL menjaga kesamaan nilai `variant` dan `variant_group` setiap kali baris baru masuk.

---

## 6. Deployment ke Cloud PaaS

### Utama: Posit Connect Cloud
1. Pastikan perubahan terbaru sudah di-push ke branch `main` pada `Steven1c/A-B-Testing-Cloud-Project`.
2. Buka [connect.posit.cloud](https://connect.posit.cloud) dan hubungkan akun GitHub lewat **Admin -> Integrations**.
3. Klik **Publish -> Streamlit**, pilih repositori `Steven1c/A-B-Testing-Cloud-Project`, branch `main`, dan entrypoint `src/app/main.py`.
4. Di menu **Settings -> Environment Variables**, tambahkan `SUPABASE_URL`, `SUPABASE_KEY`, dan `ADMIN_PASSWORD`.
5. Klik **Republish** dan tunggu hingga URL publik `.share.connect.posit.cloud` aktif dengan HTTPS.

### Cadangan: Render
Repositori menyertakan `render.yaml` (`streamlit run src/app/main.py --server.port $PORT --server.address 0.0.0.0`). Untuk deploy di Render, hubungkan repo sebagai Blueprint/Web Service dan isi ketiga environment variables yang sama pada dashboard Render.

---

## 7. Teardown Resource Cloud

Hapus seluruh resource cloud setelah presentasi dan penilaian selesai agar biaya tetap **\$0.00**:

1. **Supabase:** Buka **Project Settings -> General -> Danger Zone**, pilih **Delete Project**, lalu konfirmasi nama proyek.
2. **Posit Connect Cloud:** Buka konten `A-B-Testing-Cloud-Project`, lalu klik ikon **Delete** di menu atas untuk menghapus deployment.
3. **Verifikasi Billing:** Pastikan status penggunaan dan tagihan menunjukkan \$0.00 pada dashboard penyedia layanan (terdokumentasi di `docs/evidence/07_supabase_billing_teardown.png` dan `docs/evidence/08_posit_billing_teardown.png`).
