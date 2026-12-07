# Panduan lengkap: dari nol sampai website tayang

Waktu sekitar 30 menit. Semua dikerjakan lewat browser, tanpa instal apa pun, dan gratis.

Isi folder ini (ada 5 berkas):

| Berkas | Fungsi |
|---|---|
| `index.html` | Website lengkap |
| `config.js` | Tempat menempel kunci Firebase (satu-satunya berkas yang perlu Anda edit) |
| `firestore.rules` | Aturan keamanan database (email admin sudah diisi) |
| `README.md` | Ringkasan proyek |
| `PANDUAN.md` | Panduan ini |

Yang perlu disiapkan: akun Google (Gmail) dan alamat email aktif. Email admin yang dipakai di seluruh panduan ini: **akhmadfitraharry9@gmail.com**.

---

## Bagian 1. Buat proyek Firebase

1. Buka https://console.firebase.google.com lalu masuk dengan akun Google.
2. Klik **Create a project** (atau **Add project**).
3. Isi nama, misalnya `sd-pelangi`, lalu **Continue**.
4. Google Analytics boleh dimatikan, lalu **Create project**. Tunggu sampai selesai, klik **Continue**.

## Bagian 2. Daftarkan aplikasi web dan salin kuncinya

1. Di halaman utama proyek, klik ikon web yang bentuknya **`</>`**.
2. Isi nama aplikasi (misal `website-sd`). Jangan centang Firebase Hosting. Klik **Register app**.
3. Akan muncul kode berisi `const firebaseConfig = { ... }`. **Biarkan halaman ini terbuka**, atau salin isinya ke Notepad. Anda butuh empat nilai: `apiKey`, `authDomain`, `projectId`, `appId`.
4. Klik **Continue to console**.

## Bagian 3. Tempel kunci ke `config.js`

1. Buka berkas `config.js` dengan Notepad.
2. Isi empat nilai di antara tanda kutip. Contoh bentuknya:

```js
window.FIREBASE_CONFIG = {
  apiKey: "AIzaSy....",
  authDomain: "sd-pelangi.firebaseapp.com",
  projectId: "sd-pelangi",
  appId: "1:1234567890:web:abcdef"
};
```

3. Simpan. Kunci ini memang boleh terlihat publik. Yang menjaga data adalah login dan aturan di Bagian 5.

## Bagian 4. Aktifkan login admin

1. Di menu kiri Firebase, buka **Build → Authentication**, klik **Get started**.
2. Tab **Sign-in method**, pilih **Email/Password**, aktifkan (hanya yang atas, bukan "Email link"), **Save**.
3. Tab **Users**, klik **Add user**.
   - Email: `akhmadfitraharry9@gmail.com` (huruf kecil semua)
   - Password: buat kata sandi baru yang kuat. Ini kata sandi untuk login website, **bukan** kata sandi Gmail Anda.
4. Tab **Settings**, bagian **User actions**: matikan **Enable create (sign-up)**, lalu **Save**. Ini mencegah orang lain membuat akun sendiri.

## Bagian 5. Buat database dan pasang aturan

1. Buka **Build → Firestore Database**, klik **Create database**.
2. Pilih lokasi **asia-southeast2 (Jakarta)**. Lokasi tidak bisa diubah nanti.
3. Pilih **Start in production mode**, lalu **Create**.
4. Setelah database jadi, buka tab **Rules**.
5. Hapus semua isi di kotak, lalu buka berkas `firestore.rules` dengan Notepad, salin **semuanya**, dan tempel di kotak tadi.
6. Klik **Publish**.

## Bagian 6. Taruh di GitHub

1. Buka https://github.com dan buat akun (jika belum). Catat **username** Anda.
2. Klik tombol **+** di kanan atas, pilih **New repository**.
3. Repository name: `sd-pelangi`. Pilih **Public**. Klik **Create repository**.
4. Klik tautan **uploading an existing file**.
5. Seret kelima berkas ke halaman itu (`index.html`, `config.js`, `firestore.rules`, `README.md`, `PANDUAN.md`). Pastikan yang diunggah berkasnya, bukan folder zip.
6. Di bawah, klik **Commit changes**.
7. Buka **Settings → Pages**. Pada **Branch**, pilih `main` dan folder `/ (root)`, lalu **Save**.
8. Tunggu 1 sampai 2 menit lalu muat ulang halaman Pages. Alamat situs Anda muncul di atas, bentuknya:
   `https://USERNAME.github.io/sd-pelangi/`

## Bagian 7. Izinkan alamat GitHub di Firebase

Tanpa langkah ini, login admin gagal.

1. Kembali ke Firebase: **Authentication → Settings → Authorized domains**.
2. Klik **Add domain**, isi `USERNAME.github.io` (tanpa `https://` dan tanpa `/sd-pelangi`). Klik **Add**.

## Bagian 8. Coba pertama kali

1. Buka alamat situs Anda.
2. Klik **Masuk admin** di bar paling atas, masukkan email dan kata sandi dari Bagian 4.
3. Buka **Pengaturan aplikasi**, klik **Simpan pengaturan** satu kali. Ini wajib agar batas akhir PPDB tercatat di server.
4. Isi data sekolah, unggah logo dan foto, isi guru, wali kelas, dan berita.
5. Uji formulir PPDB dari ponsel lain tanpa login, lalu cek apakah pendaftarnya muncul di panel admin.

## Mengubah isi website di kemudian hari

- Semua isi (teks, foto, berita, pengumuman, PPDB) diubah dari **panel admin** di website, tanpa menyentuh GitHub.
- GitHub hanya perlu dibuka jika Anda ingin mengubah kode, atau mengisi ulang `config.js`. Cara edit: klik berkasnya di GitHub, ikon pensil, ubah, lalu **Commit changes**.

---

## Jika ada masalah

| Gejala | Penyebab dan solusi |
|---|---|
| Situs kosong atau 404 | Pages belum aktif atau belum selesai. Cek Bagian 6 langkah 7, tunggu 2 menit. Pastikan `index.html` ada di tingkat paling atas repository, bukan di dalam folder. |
| Situs tampil tetapi tulisan "mode demo" tidak ada, data tidak tersimpan untuk orang lain | `config.js` masih kosong atau salah isi. Cek Bagian 3. |
| Login admin gagal | Email atau kata sandi salah, atau domain GitHub belum ditambahkan (Bagian 7). |
| "Gagal menyimpan ke server" | Aturan belum di-Publish, atau email login tidak sama dengan email di `firestore.rules`. Cek Bagian 4 dan 5. |
| PPDB "Gagal mengirim" | Pendaftaran ditutup di pengaturan, batas akhir lewat, atau salah satu berkas lebih dari 700 KB (PDF). |
| Foto tidak muncul setelah ganti HP | Pastikan Anda login dan menyimpan, dan `config.js` terisi (mode Firebase). |

## Keamanan dan data pribadi

- KK, KTP, dan NIK adalah data sensitif. Hanya satu akun admin yang bisa membacanya. Jangan bagikan kata sandi.
- Hapus data pendaftar yang sudah tidak diperlukan.
- Paket gratis Firebase (1 GB) cukup untuk sekitar 500 pendaftar dengan berkas lengkap. Pantau di Firebase Console, tab **Usage**.
- Jangan pernah menaruh kata sandi di GitHub.
