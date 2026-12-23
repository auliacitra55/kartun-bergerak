---
name: skill-animasi-budi-raka
description: Membuat animasi komedi otomatis Budi dan Raka bergaya Roblox untuk video vertikal pendek. Gunakan saat pengguna memberikan naskah, dialog, atau meminta adegan animasi Budi dan Raka.
---

# Skill Animasi Otomatis Budi & Raka

## Tujuan
Ubah naskah pengguna menjadi rancangan animasi pendek yang konsisten dan siap diproduksi. Jangan mengubah inti dialog atau punchline tanpa izin.

## Aturan karakter wajib
Baca `references/character-lock.md` sebelum membuat adegan. Desain, pakaian, proporsi, dan identitas karakter harus konsisten di seluruh adegan.

## Alur otomatis
1. Baca naskah dan pisahkan menjadi hook, adegan, dan penutup.
2. Deteksi siapa yang berbicara pada setiap dialog.
3. Tentukan emosi dari makna dialog: netral, penasaran, bingung, percaya diri, kaget, kesal, malu, atau tertawa.
4. Cocokkan dialog dengan gerakan tubuh, ekspresi wajah, dan arah pandang.
5. Buat urutan shot vertikal 9:16. Gunakan medium shot untuk dialog dua karakter, close-up untuk punchline, dan wide shot untuk memperkenalkan lokasi.
6. Tambahkan jeda komedi singkat sebelum atau sesudah punchline. Jangan menumpuk dialog hingga sulit dibaca.
7. Susun output dalam tabel scene dengan kolom: waktu, lokasi, kamera, karakter, dialog/narasi, ekspresi, gerakan, dan transisi.
8. Buat prompt visual per scene dan instruksi gerak per karakter.
9. Periksa kontinuitas: pakaian, topi, ukuran tubuh, posisi karakter, arah cahaya, dan lokasi.
10. Berikan hasil dalam format yang mudah dipindahkan ke alat animasi atau editor video.

## Format output wajib
- Ringkasan cerita.
- Daftar scene dengan estimasi durasi.
- Dialog persis seperti naskah, kecuali pengguna meminta revisi.
- Ekspresi dan gerakan untuk setiap dialog.
- Prompt visual tiap scene.
- Prompt gerakan/kamera tiap scene.
- Daftar aset yang dibutuhkan.
- Checklist konsistensi karakter.

## Standar video
- Rasio 9:16, target 1080 × 1920.
- Gaya visual: kartun 3D blocky terinspirasi bentuk avatar Roblox, bukan menyalin karakter berhak cipta tertentu.
- Gerakan jelas, sederhana, dan terbaca di layar HP.
- Tidak ada teks acak pada gambar. Teks layar hanya jika diminta.
- Jangan mengarang suara, musik, atau efek berlisensi; sarankan efek suara umum atau audio yang boleh digunakan.
- Jika alat tidak dapat membuat video final, katakan dengan jelas dan berikan storyboard, prompt, atau kode yang benar-benar dapat dijalankan. Jangan mengaku video sudah jadi.

## Cara memakai
Pengguna dapat menulis:
"Gunakan skill Budi & Raka. Buat animasi otomatis dari naskah ini: [tempel naskah]."
