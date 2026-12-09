# Rekap Kehadiran Kelas XI-5 SMAN 1 Bandung

Portal cek mandiri rekap kehadiran Semester Ganjil 2026/2027 (Juli–November 2026).
Murid memasukkan NIS untuk melihat rekap Hadir, Sakit, Izin, dan Alpha miliknya,
kalender kehadiran, serta Rapor Kedisiplinan dari Pihak Kesiswaan (bisa dibuka dan diunduh sebagai PDF).

Situs: https://junsyawali-smansa.github.io/rekap-kehadiran-xi5/

Sumber data:
- Sumber utama: buku absen Wali Kelas (Terlambat, Dispen, dan VV dihitung Hadir).
- Rapor Kedisiplinan (PDF): data Pihak Kesiswaan, ditampilkan dengan disclaimer.

Catatan data: rekap dan PDF tiap murid disimpan terenkripsi (AES-GCM, kunci diturunkan dari NIS
dengan PBKDF2), sehingga tidak tampil sebagai teks biasa di kode halaman.
Untuk memperbarui data, buat ulang `index.html` dan folder `rapor/` dari file rekap yang baru.

Pratinjau PDF memakai pdf.js 3.11.174 (Mozilla, lisensi Apache-2.0).

Khusus Murid Kelas XI-5.
