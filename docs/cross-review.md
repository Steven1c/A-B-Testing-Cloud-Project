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

---

## 2. Review dari Infrastructure & Operations Layer terhadap Analysis Layer

- **Peninjau (Reviewer):** Anggota Infrastructure & Operations Layer
- **Artefak yang Ditinjau:** Modul `src/analysis/stats_engine.py`, script `src/analysis/simulate_data.py`, dan laporan `docs/analysis-report.md`.
- **Catatan Evaluasi:**
  > "Modul analisis statistik inferensial yang disediakan sangat rapi dan modular. Struktur output dictionary mematuhi spesifikasi Interface Contract secara presisi, sehingga tidak memerlukan adaptasi kode tambahan di sisi web Streamlit. Script simulasi Monte Carlo juga sangat membantu proses pengujian beban dan verifikasi perhitungan statistik sebelum link survei disebarkan ke publik."
