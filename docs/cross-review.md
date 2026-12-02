# Evaluasi Silang Antar-Layer (Cross-Review)

*Dokumen review silang yang disusun di Minggu 3. Masing-masing layer mengulas artefak dan kerja layer mitra.*

---

## 1. Review dari Analysis Layer terhadap Infrastructure & Operations Layer

**Peninjau (Reviewer):** Anggota Analysis Layer

**Artefak yang Ditinjau:**

`src/analysis/stats_engine.py`, `src/analysis/simulate_data.py`, `src/contract.py`, `src/errors.py`, `tests/test_contract.py`, `docs/analysis-report.md`, dan `docs/interface-contract.md`

### A. Sudah Berjalan Baik

1. **Struktur output (`TestResult`).** `run_mann_whitney()` mengembalikan dataclass `TestResult` dengan 14 field: `test_name`, `outcome_column`, `n_a`, `n_b`, `median_a`, `median_b`, `statistic`, `p_value`, `effect_size`, `ci_lower`, `ci_upper`, `alpha`, `decision`, dan `interpretation`. Tipe datanya langsung cocok dengan komponen KPI dan visualisasi di `src/app/main.py`, jadi layer UI tidak perlu transformasi tambahan.
2. **Validasi input dan error handling.** `_validate()` di `stats_engine.py` menolak skor di luar integer 1–5 (`InvalidScoreError`) dan menolak uji jika sampel per varian kurang dari `MIN_N = 10` (`InsufficientSampleError`). Dengan begitu container web PaaS tidak crash karena data korup atau sampel yang belum cukup.
3. **Generator simulasi untuk pengujian cloud.** `generate_responses()` di `simulate_data.py` punya dua mode: deterministik (`scenario="significant"`, default) untuk pengujian otomatis, dan variatif (`scenario="random"`) yang mencakup `a_better`, `b_better`, `null`, dan `borderline`. Mode ini memudahkan verifikasi dashboard di Posit Connect Cloud dan demo live tanpa menunggu 128 responden riil.
4. **Cakupan contract test otomatis.** `tests/test_contract.py` memuat 37 test case yang memvalidasi kontrak lintas layer: konsistensi 20 kolom `ITEM_COLUMNS` dengan `schema.sql` dan `questions.py`, rentang nilai uji statistik, dan validasi client database.

### B. Catatan Teknis dan Rekomendasi

1. **Nama kolom salah di blok `__main__` (`simulate_data.py`).** Blok `if __name__ == "__main__":` masih mengakses kolom `variant` dan `score`, padahal DataFrame dari `generate_responses()` memakai `variant_group` dan 20 kolom butir (`sat_overall`, dst.). Menjalankan file secara standalone akan memicu `KeyError`. Blok contoh perlu disesuaikan dengan nama kolom v1.3.
2. **Memori bootstrap pada sampel besar (`stats_engine.py`).** CI Hodges-Lehmann di `run_mann_whitney()` menjalankan `n_boot = 2000` iterasi dengan `np.subtract.outer(x, y)`. Untuk sampel target (N = 64–70 per grup) prosesnya ringan (< 1 detik). Jika data tumbuh ke ribuan baris per grup (N ≥ 5.000), matriks pairwise sementara di tiap iterasi bisa membebani RAM tier gratis PaaS. Saran: batasi ukuran subsample bootstrap, atau catat batas kapasitas di dokumentasi.
3. **Placeholder kontrak belum terisi (`interface-contract.md`).** Beberapa bagian di `docs/interface-contract.md`, seperti kolom hasil ukur di Bagian 6 dan kebijakan backup di Bagian 4, masih berisi placeholder `_isi ..._`. Isi dengan hasil observasi aktual di `docs/evidence/`.

---

## 2. Review Analysis Layer terhadap Infrastructure & Operations Layer

**Peninjau:** Musthafa Kamal & Aufar Radifan (Analysis Layer)  
**Artefak yang ditinjau:** `src/app/main.py`, `src/app/db.py`, `src/app/questions.py`, `src/infra/schema.sql`, konfigurasi deployment (Posit Connect Cloud, `render.yaml`, `.streamlit/config.toml`), `docs/runbook.md`, dan `docs/evidence/`.

### A. Sudah Berjalan Baik

* **Randomisasi dan isolasi sesi survei.** Aplikasi web mengalokasikan responden secara acak 50:50 (`random.choice(["A", "B"])`) di `st.session_state` sebelum responden melihat stimulus skenario 2x2 (`variant_a/` vs `variant_b/`) dan mengisi formulir 20 butir. `session_id` unik dengan constraint `UNIQUE` di PostgreSQL mencegah satu sesi mengirim data ganda, yang bisa membiaskan distribusi peringkat Mann-Whitney U.
* **Validasi ganda dan konsistensi skema database.** `db.py` memeriksa kelengkapan 20 butir (`IncompleteResponseError`) dan validitas integer 1–5 (`InvalidScoreError`). Kolom `variant` dan `variant_group` disinkronkan lewat trigger `trg_sync_variant_columns` di `schema.sql`. Data dari `fetch_scores()` dan `fetch_all_item_scores()` sudah bersih dan bisa langsung diolah `stats_engine.py`.
* **Metodologi pada visualisasi dan gerbang UI.** Dashboard menerapkan gerbang sampel minimum (`MIN_N = 10` untuk kalkulasi, `TARGET_N = 64` per varian sebagai peringatan tentatif Power Analysis). Dashboard menampilkan median (bukan mean) karena skalanya ordinal, *p-value* dua arah, *effect size* rank-biserial, CI 95% Hodges-Lehmann, dan tabel diagnostik 20 butir lewat `describe_items()`.
* **Keamanan kredensial dan ketahanan sistem.** Koneksi Supabase dan autentikasi admin memakai Environment Variables / Secrets Posit Connect Cloud, tanpa hardcode kredensial di Git. `db.py` juga punya mode *in-memory mock fallback*, sehingga pengembangan dan pengujian lokal tetap jalan.

### B.  Catatan Teknis dan Rekomendasi

* **Kebijakan RLS bentrok dengan `reset_database()`.** Di `src/infra/schema.sql`, RLS untuk role `anon` hanya mengizinkan `INSERT` dan `SELECT`, tanpa kebijakan `DELETE`. Saat aplikasi terhubung ke Supabase produksi dengan `SUPABASE_KEY` (`anon`), tombol **Reset Data** di dashboard admin tidak bisa menghapus baris tabel secara langsung. **Saran:** pakai *service role key* khusus *server-side* untuk operasi admin, atau bersihkan data uji lewat Supabase SQL Editor sebelum pengumpulan data riil.
* **Batas baris query Supabase dan header `schema.sql`.** `fetch_scores()` dan `fetch_all_responses()` menjalankan `select("*")` tanpa paginasi. PostgREST Supabase membatasi hasil hingga 1.000 baris per request secara default. Batas ini aman untuk target studi $N = 128$, tetapi paginasi perlu ditambahkan jika survei diperbesar. Selain itu, baris 1–2 di `src/infra/schema.sql` belum diawali komentar `--`, jadi perlu diberi `--` sebelum dijalankan di SQL Editor.
* **Fallback password default di kode aplikasi.** `os.getenv("ADMIN_PASSWORD", "admin123")` di `src/app/main.py` praktis untuk pengujian lokal. Di produksi, nilai default sebaiknya dihapus dan variabel wajib diisi, sesuai prinsip *least privilege* di `interface-contract.md` Bagian 4.
