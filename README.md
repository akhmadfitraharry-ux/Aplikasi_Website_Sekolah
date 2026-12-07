# Website SD Negeri Pelangi

**Pemula? Ikuti `PANDUAN.md` dari awal sampai situs tayang.**

Website sekolah dasar satu halaman (HTML, CSS, JavaScript) dengan panel admin khusus di bagian paling atas dan tampilan 3D.

## Fitur
- Beranda, berita, kelas 1–6, agenda, galeri, dan kontak
- Admin dapat mengubah nama sekolah, alamat, telepon, email, jam layanan
- Admin dapat mengunggah logo, foto beranda, foto kontak, dan foto galeri
- Admin dapat menerbitkan dan menghapus berita
- Responsif di ponsel

## Cara admin masuk
1. Klik **Masuk admin** pada bar paling atas halaman. Panel admin terbuka di atas, di atas menu.
2. Masukkan kata sandi (awal: `admin123`).
3. Ubah teks atau unggah foto, lalu klik **Simpan perubahan**.

Ganti kata sandi pada baris `ADMIN_PASSWORD` di `index.html`.

## Pengaturan aplikasi (panel admin)
Panel **Pengaturan aplikasi** mengatur: urutan bagian (tombol panah), teks menu dan judul setiap bagian, warna utama dan aksen, efek 3D, koin logo, tombol WhatsApp, peta, bagian mana yang tampil di menu, buka tutup PPDB beserta batas akhirnya, berkas persyaratan (wajib, opsional, atau tidak dipakai), NPSN, akreditasi, tahun ajaran, tautan media sosial, teks footer, ganti kata sandi, serta unduh dan pulihkan cadangan (teks dan pengaturan, tanpa foto).

## Profil, kelas, dan pengumuman
Semua bisa diedit dari panel admin di atas:
- Sambutan kepala sekolah (dengan foto), visi, misi, prestasi, dan daftar guru dengan foto
- Statistik: jumlah siswa, guru, dan prestasi
- Wali kelas dan jadwal pelajaran per rombel (1A, 1B, 1C sampai 6A, 6B, 6C), serta agenda
- Pengumuman dengan lampiran PDF (maksimal 700 KB per berkas)
- Tombol WhatsApp dan peta Google Maps di Kontak Kami (peta memakai alamat, atau isi lokasi khusus)

## Pendaftaran siswa baru (PPDB)
Formulir ada di bagian **PPDB**: data anak (NIK, KK, tempat dan tanggal lahir, agama), data ayah dan ibu (NIK, pekerjaan), kontak, dan unggah berkas: Kartu Keluarga, KTP ayah, KTP ibu, akta kelahiran, pas foto, serta KIA anak, surat keterangan lulus TK, dan KIP/KKS (opsional). Foto dikecilkan otomatis; PDF maksimal 700 KB.

**Data pribadi:** KK, KTP, dan NIK adalah data sensitif. Batasi siapa yang punya akun admin, jangan bagikan berkasnya, dan hapus data pendaftar yang sudah tidak diperlukan. Mode demo hanya untuk mencoba, karena penyimpanan peramban cepat penuh.

Formulir ada di bagian **PPDB**. Admin melihat pendaftar di panel admin: tandai Terima atau Tolak, hapus, dan unduh CSV untuk dibuka di Excel.

## Mode Firebase (login asli dan data dibagikan ke semua pengunjung)
Tanpa pengaturan, situs berjalan dalam mode demo (data hanya di peramban). Agar nyata:
1. Buat proyek di https://console.firebase.google.com, lalu tambahkan **Web app** dan salin konfigurasinya ke `config.js`.
2. **Authentication** → aktifkan Email/Password → buat satu pengguna admin. Di **Settings → User actions**, matikan *Enable create (sign-up)*.
3. **Firestore Database** → buat database, lalu tab **Rules**, tempel isi `firestore.rules` dan ganti email admin dengan email Anda → Publish.
4. **Authentication → Settings → Authorized domains**, tambahkan `USERNAME.github.io`.
5. Push ke GitHub. Masuk admin dengan email dan kata sandi tadi.

Keamanan sebenarnya ada pada `firestore.rules`, bukan pada tampilan panel. Kunci API Firebase memang boleh terlihat publik.

Foto disimpan di Firestore (dikecilkan otomatis), tanpa Firebase Storage berbayar.

## Catatan penting (mode demo)
Data disimpan di `localStorage` peramban dan kata sandi ada di kode, jadi mode ini hanya untuk mencoba. Untuk situs sungguhan gunakan mode Firebase di atas.

## Menayangkan di GitHub
```bash
git init
git add .
git commit -m "Website SD Negeri Pelangi"
git branch -M main
git remote add origin https://github.com/USERNAME/sd-pelangi.git
git push -u origin main
```
Lalu di GitHub: **Settings → Pages → Branch: main / root → Save**. Situs tayang di `https://USERNAME.github.io/sd-pelangi/`.

## Penutupan PPDB yang terkunci
Di mode Firebase, tombol "Pendaftaran dibuka" dan batas akhir juga dibaca oleh `firestore.rules`, jadi pendaftaran yang ditutup benar-benar ditolak server (bukan hanya disembunyikan). Setelah mengubah `firestore.rules`, tempel ulang di tab Rules lalu Publish. Simpan pengaturan sekali agar batas akhir tercatat.
