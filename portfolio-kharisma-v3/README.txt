KHARISMA AULIA — ONE-PAGE CREATIVE PORTFOLIO

Teknologi: HTML, CSS, JavaScript. Website satu halaman dengan navigasi anchor.

MENJALANKAN DI KOMPUTER
1. Ekstrak ZIP.
2. Buka folder portfolio-kharisma-v3 melalui VS Code.
3. Jalankan Live Server dari index.html, atau jalankan: python -m http.server 8000
4. Buka http://localhost:8000

BAGIAN WEBSITE
- Home dan About Me
- Education (foto UNU dan foto PDL biru)
- Experience (foto terbaru tim Orick)
- Selected Projects: album, filter kategori, popup detail, dan CRUD
- Video YouTube (4 video)
- Download CV
- Contact

FITUR CRUD PROJECT
- Create: tombol Tambah project untuk memasukkan karya baru.
- Read: album menampilkan karya dan popup detail.
- Update: tombol Edit pada tiap kartu.
- Delete: tombol Hapus pada tiap kartu dengan konfirmasi.
- Data project disimpan pada localStorage browser. Data perubahan berlaku pada browser/perangkat yang digunakan dan tidak otomatis tersinkron ke pengunjung lain.
- Gambar upload maksimal 1,2 MB.

ANIMASI
Judul, teks, paragraf, dan kartu muncul lembut dari bawah saat discroll. Animasi menghormati pengaturan reduced motion perangkat.

FOTO TERBARU
- Foto profil: foto casual di depan RAKKU.
- Education SMK: foto berseragam PDL biru.
- Experience Orick: foto tim terbaru.
- Education UNU tetap menggunakan foto berjas UNU sebelumnya.

GITHUB & DEPLOY
Upload seluruh isi folder portfolio-kharisma-v3 ke repository GitHub. Hubungkan repository ke Netlify atau GitHub Pages dengan folder ini sebagai publish directory.

CATATAN
CRUD berjalan di browser (localStorage), bukan database server. Jika ingin data project bisa dikelola lintas perangkat dan tampil sama untuk semua pengunjung, perlu backend/database.
