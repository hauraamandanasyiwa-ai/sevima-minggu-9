# Laporan Pembuatan Sistem — Minggu 9

## Implementasi Modul Nilai & Transkrip — GPA Calculator, Audit Trail & PDF ReportLab

> **Proyek:** SEVIMA-Mini (Sistem Informasi Akademik) — Modul Nilai & Transkrip Akademik — Minggu 9  
> **Mata Kuliah:** Pemrograman Berorientasi Objek (OOP) — AI-First Development  
> **Repository Minggu 9:** https://github.com/hauraamandanasyiwa-ai/sevima-minggu-9  
> **Arsip Branch Utama:** https://github.com/hauraamandanasyiwa-ai/sevima-mini-uml/tree/minggu-9  
> **Versi PDF (Download Langsung):** [Laporan-Pembuatan-SEVIMA-Minggu-9.pdf](https://raw.githubusercontent.com/hauraamandanasyiwa-ai/sevima-minggu-9/main/docs/Laporan-Pembuatan-SEVIMA-Minggu-9.pdf)

---

## 1. Ringkasan & Tujuan Pembuatan

Pembangunan Modul Nilai & Transkrip yang mencakup pengelolaan nilai per semester berbasis presisi Decimal, pencatatan audit trail wajib pada setiap perubahan nilai, perhitungan IPS/IPK otomatis sesuai aturan akademik, generator transkrip PDF resmi menggunakan ReportLab, serta Portal Web Dosen.

## 2. Komponen & Fitur Utama yang Dibangun

- Grade Management dengan konversi nilai huruf (A s.d. E) ke bobot angka menggunakan Decimal dan pencatatan audit trail wajib pada tabel grade_history.
- GPA Calculator (calculate_ips, calculate_ipk, get_transcript): hanya menghitung MK lulus (>= D), mengambil nilai tertinggi untuk MK mengulang, dan menangani mahasiswa tanpa nilai (0.00).
- Aturan bisnis ketat: penolakan input nilai jika presensi < 75% (HTTP 400) serta penentuan predikat kelulusan otomatis (Cum Laude, Sangat Memuaskan, Memuaskan, Cukup).
- Generator Transkrip Akademik dalam 3 format: PDF resmi berbasis ReportLab (/transcripts/{nim}/pdf), tampilan HTML profesional (/html), dan ekspor CSV (/csv).
- Portal Web Dosen (/grades-portal) untuk input/edit nilai secara live dengan pembaruan IPK otomatis, riwayat audit trail, dan tombol unduh transkrip PDF.

## 3. Struktur File & Artefak Utama

| File / Modul | Deskripsi & Peran |
| :--- | :--- |
| [`app/models/grade.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-9/blob/main/app/models/grade.py) | Model ORM grade dan grade_history (audit trail) |
| [`app/services/grade_service.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-9/blob/main/app/services/grade_service.py) | Service input/edit nilai, cek presensi >= 75%, audit trail |
| [`app/services/gpa_calculator.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-9/blob/main/app/services/gpa_calculator.py) | Perhitungan akurat IPS, IPK, MK mengulang & predikat |
| [`app/services/transcript_pdf.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-9/blob/main/app/services/transcript_pdf.py) | Generator Transkrip Akademik PDF resmi (ReportLab) |
| [`app/routers/grades.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-9/blob/main/app/routers/grades.py) | API nilai, riwayat audit, dan ekspor transkrip PDF/HTML/CSV |

## 4. Pengujian, Validasi & Cara Menjalankan

Lulus 12+ kasus unit test perhitungan IPK (termasuk MK mengulang & nilai E), uji batas presensi 75%, uji audit trail grade_history, serta verifikasi output PDF/HTML/CSV.

```bash
python -m uvicorn app.main:app --reload (buka http://127.0.0.1:8000/grades-portal)
```

## 5. Riwayat Commit GitHub (Minggu 9)

| Commit | Tanggal | Pesan Commit |
| :--- | :--- | :--- |
| [`2e9359d`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-9/commit/2e9359d) | 2026-11-22 | feat(grades): implementasi Minggu 9-10 Modul Nilai & Transkrip (Grade Management, GPA Calculator IPS/IPK, Audit Trail grade_history, PDF ReportLab + HTML + CSV, Portal Web Dosen, 12+ IPK tests) |
| [`2a4f2c8`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-9/commit/2a4f2c8) | 2026-11-22 | feat(schedule): implementasi Minggu 8 (Observer + Outbox, 3 kanal log, integrasi KRS system->revision, AI Rescheduler 4-stage, Conflict Resolver UI, iCalendar .ics, UML sequence diagram) |
| [`2390dbe`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-9/commit/2390dbe) | 2026-11-20 | feat(schedule): implementasi modul Jadwal & Ruang Minggu 7 (model, detektor 3D naive+sweep, SchedulingService, capacity check, tests, docs) |
