# Ruang Kilas

Web photobooth berbasis browser dan galeri kenangan bersama.

## Latar Belakang

Foto photobooth biasanya berhenti di galeri HP. Ruang Kilas menggabungkan photobooth dengan dinding kenangan, jadi tiap foto bisa disimpan beserta ceritanya.

## Fitur

### Photobooth
- Ambil foto langsung dari kamera browser dengan hitung mundur
- Ganti kamera depan atau belakang, dengan opsi mirror
- 10 template bingkai
- 8 filter warna yang aman di Safari iOS
- Stempel tanggal pada hasil foto
- Unduh hasil tanpa login
- Draft foto tersimpan di browser

### Galeri Kenangan
- Dinding kenangan yang bisa dilihat siapa saja
- Detail kenangan berisi foto, judul, tanggal, dan cerita
- Simpan hasil photobooth ke dinding kenangan
- Buat kenangan dengan beberapa foto dari galeri
- Ubah dan hapus kenangan milik sendiri
- Salin tautan kenangan

### Akun
- Login Google, hanya diperlukan untuk menyimpan dan mengelola kenangan

## Teknologi

PHP 8.4, Laravel, Blade, Tailwind CSS, Vanilla JavaScript (Canvas, getUserMedia, IndexedDB)

## Alur Git

- `main`: versi rilis
- `develop`: gabungan pengembangan
- `feature/*`: satu fitur per branch
- `release/*`: persiapan rilis