---
name: formula-evaluasi-akun-vgen
description: Membuat atau memperbarui halaman Evaluasi akun VGen pribadi (review akun dari screenshot, laporan, tab SEO, tab CSing, riwayat, metode). Pakai saat user minta "buatkan halaman evaluasi akun vgen" atau "update halaman evaluasi akun vgen".
---

# Halaman Evaluasi akun VGen

Template halaman ada di `assets/evaluasi-vgen.html` di folder skill ini.

## Membuat halaman baru
1. Cari kurs 1 USD ke Rupiah hari ini dengan web search. Di file template, ganti angka kurs default (cari `18389`) dengan kurs hari ini.
2. Terbitkan file itu sebagai artifact HTML di akun user, judul "Evaluasi akun VGen", icon "chart".
3. Deklarasikan capability halaman: `{"sample": {"images": true}, "db": {"rules": [{"path": "", "read": "view", "write": "interact"}]}}`. `sample` dipakai untuk membaca screenshot dan tab SEO/CSing; `db` menyimpan data supaya bisa dibuka dari perangkat lain.
4. Beri tahu user: saat pertama mengunggah screenshot atau menekan Jalankan, halaman meminta izin memakai Claude; setujui. Admin yang ikut mengisi perlu diundang sebagai Editor dari menu Share halaman.

## Memperbarui halaman
Kalau user sudah punya halaman "Evaluasi akun VGen", cari di daftar artifact miliknya, lalu terbitkan ulang isi template ke artifact yang sama (jangan buat baru) dan pastikan deklarasi capability tetap sama. Data yang sudah diisi tersimpan di database halaman dan tidak hilang.

Halaman milik Arkhan Studio yang sudah ada: https://claude.ai/artifact/DTRyqHu3Bz3f8xDVWkupY6

## Penting
Jangan sarankan membagikan link halaman ke publik: isinya data akun studio.
