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

## 6. Lampiran Cuplikan Kode Utama (Minggu 9)

### `app/models/grade.py` ([Lihat kode lengkap di GitHub (120 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-9/blob/main/app/models/grade.py))

````python
from datetime import datetime, timezone
from decimal import Decimal
from typing import Optional

from sqlalchemy import (
    CheckConstraint,
    DateTime,
    ForeignKey,
    Integer,
    Numeric,
    String,
    Text,
    UniqueConstraint,
)
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.database import Base


def _utcnow() -> datetime:
    return datetime.now(timezone.utc)


class Grade(Base):
    """Tabel nilai mahasiswa per mata kuliah per semester (Modul Nilai & Transkrip).

    Menyimpan huruf nilai, konversi angka (Decimal), serta persentase presensi
    sebagai dasar penegakan business rule presensi minimal 75%.
    """

    __tablename__ = "grades"
    __table_args__ = (
        UniqueConstraint("nim", "kode_mk", "semester", name="uq_grades_nim_mk_sem"),
        CheckConstraint("LENGTH(semester) = 5", name="ck_grades_semester_len"),
        CheckConstraint(
            "presensi_persen >= 0 AND presensi_persen <= 100",
            name="ck_grades_presensi_range",
        ),
        CheckConstraint(
            "nilai_angka >= 0 AND nilai_angka <= 4",
            name="ck_grades_angka_range",
        ),
    )

    id: Mapped[int] = mapped_column(Integer, primary_key=True, autoincrement=True)
    nim: Mapped[str] = mapped_column(
        String(20),
        ForeignKey("mahasiswa.nim", ondelete="RESTRICT"),
        nullable=False,
        index=True,
    )
    kode_mk: Mapped[str] = mapped_column(
        String(16),
        ForeignKey("mata_kuliah.kode_mk", ondelete="RESTRICT"),
        nullable=False,
# ... (dipotong untuk ringkasan laporan; total 120 baris — lihat lengkap di GitHub)
````
### `app/services/gpa_calculator.py` ([Lihat kode lengkap di GitHub (270 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-9/blob/main/app/services/gpa_calculator.py))

````python
from collections import defaultdict
from collections.abc import Sequence
from dataclasses import dataclass
from decimal import Decimal, ROUND_HALF_UP

from sqlalchemy import select
from sqlalchemy.orm import Session

from app.exceptions import MahasiswaNotFoundError
from app.models.grade import Grade
from app.models.krs import DEFAULT_SKALA_NILAI
from app.models.mahasiswa import Mahasiswa

TWO_PLACES = Decimal("0.01")
ZERO_GPA = Decimal("0.00")

# Huruf nilai yang dinyatakan LULUS (nilai >= D sesuai Step 1 spesifikasi)
PASSING_GRADE_LETTERS: frozenset[str] = frozenset(
    {"A", "A-", "B+", "B", "B-", "C+", "C", "D"}
)


@dataclass(frozen=True)
class GradeRecord:
    """Representasi ringan satu baris nilai untuk perhitungan GPA murni tanpa DB."""

    kode_mk: str
    nama_mk: str
    sks: int
    semester: str
    nilai_huruf: str
    nilai_angka: Decimal


@dataclass(frozen=True)
class TranscriptCourseItem:
    kode_mk: str
    nama_mk: str
    sks: int
    nilai_huruf: str
    nilai_angka: Decimal
    mutu: Decimal
    is_lulus: bool


@dataclass(frozen=True)
class TranscriptSemesterBlock:
    semester: str
    semester_label: str
    courses: list[TranscriptCourseItem]
    total_sks: int
    total_mutu: Decimal
    ips: Decimal


@dataclass(frozen=True)
class TranscriptData:
    nim: str
    nama: str
    prodi: str
# ... (dipotong untuk ringkasan laporan; total 270 baris — lihat lengkap di GitHub)
````
### `app/services/transcript_pdf.py` ([Lihat kode lengkap di GitHub (306 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-9/blob/main/app/services/transcript_pdf.py))

````python
from datetime import date
from io import BytesIO

from reportlab.graphics.shapes import Circle, Drawing, Rect, String
from reportlab.lib import colors
from reportlab.lib.enums import TA_CENTER, TA_LEFT, TA_RIGHT
from reportlab.lib.pagesizes import A4
from reportlab.lib.styles import ParagraphStyle, getSampleStyleSheet
from reportlab.lib.units import mm
from reportlab.platypus import (
    HRFlowable,
    Paragraph,
    SimpleDocTemplate,
    Spacer,
    Table,
    TableStyle,
)

from app.services.gpa_calculator import TranscriptData

_NAVY = colors.HexColor("#0f172a")
_ACCENT = colors.HexColor("#1d4ed8")
_GOLD = colors.HexColor("#b45309")
_SLATE = colors.HexColor("#475569")
_LIGHT_BG = colors.HexColor("#f1f5f9")
_BORDER = colors.HexColor("#cbd5e1")


def _build_university_logo() -> Drawing:
    """Logo vektor universitas sederhana memakai ReportLab Drawing (tanpa file gambar eksternal)."""
    d = Drawing(44, 44)
    d.add(Circle(22, 22, 20, fillColor=_NAVY, strokeColor=_GOLD, strokeWidth=2))
    d.add(Circle(22, 22, 16, fillColor=None, strokeColor=colors.white, strokeWidth=0.8))
    d.add(Rect(14, 15, 16, 12, fillColor=_GOLD, strokeColor=colors.white, strokeWidth=0.6))
    d.add(String(22, 18.5, "SM", fontName="Helvetica-Bold", fontSize=10, fillColor=colors.white, textAnchor="middle"))
    return d


def generate_transcript_pdf(
    transcript: TranscriptData,
    *,
    university_name: str = "UNIVERSITAS SIMAK MINI NUSANTARA",
    faculty_name: str = "FAKULTAS TEKNOLOGI INFORMASI & ILMU KOMPUTER",
    dean_name: str = "Prof. Dr. Ir. Hendra Kusuma, M.T.",
    dean_nip: str = "NIP. 19720415 199803 1 002",
    issue_date: date | None = None,
) -> bytes:
    """Menghasilkan dokumen PDF resmi 'TRANSKRIP AKADEMIK' memakai ReportLab.

    Layout sesuai Step 2 spesifikasi:
# ... (dipotong untuk ringkasan laporan; total 306 baris — lihat lengkap di GitHub)
````
