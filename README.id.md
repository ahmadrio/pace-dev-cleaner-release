# PACE Dev Cleaner

![PACE Dev Cleaner: kosongkan ruang disk di Mac Anda](docs/images/social-preview-id.png)

[English](README.md)

PACE Dev Cleaner mengosongkan ruang disk di Mac milik developer: cache package manager, sisa Xcode, Docker, dan aplikasi yang sudah jarang dibuka. Semua temuannya ditampilkan dulu, dan tidak ada yang dihapus sebelum Anda konfirmasi. Gratis, dalam Bahasa Indonesia dan Inggris.

**[Unduh versi terbaru](https://github.com/ahmadrio/pace-dev-cleaner-release/releases/latest)** · macOS 26 atau lebih baru, Apple Silicon

## Fitur

- **Ringkasan:** seberapa penuh disk Anda, satu tombol untuk memindai yang cepat, dan ruang yang sudah pernah dibebaskan.
- **Cache:** npm, Yarn, pnpm, Bun, Composer, pip, Go, Homebrew, CocoaPods, Gradle, Maven, Flutter, NuGet, Xcode, Simulator iOS, cache aplikasi, log, dan Trash.
- **Docker dan OrbStack:** hentikan container, hapus container, image, volume, dan build cache yang Anda pilih, atau bersihkan semua yang tidak dipakai sekaligus.
- **Server lokal:** server dev dan database yang sedang jalan (Next.js, Vite, Laravel, Go, dan lainnya), lengkap dengan port, proyek, CPU, dan RAM. Centang yang mau dihentikan.
- **Aplikasi:** cari yang jarang dibuka, lalu hapus beserta file sisanya.
- **Update:** Homebrew, aplikasi dari DMG, aplikasi dengan pembaru sendiri, dan App Store dalam satu daftar.
- **Folder terbesar:** ke mana ruang disk Anda habis, dan bisa langsung dibuka di Finder.
- **RAM:** tekanan memori dan aplikasi yang paling berat, yang bisa Anda tutup.
- **Cek malware:** tanda malware di skill AI, plugin, hook, server MCP, aplikasi, ekstensi VS Code, Cursor, dan browser, skrip pemasangan npm dan pip, serta program yang jalan sendiri. Setiap temuan menyebut berkas, baris, dan alasannya dengan bahasa sederhana.

| Bersihkan cache | Docker |
|---|---|
| ![Cache dikelompokkan menjadi aman, berat, dan permanen](docs/images/cache-id.png) | ![Container Docker yang bisa dihapus, dengan ringkasan per tab](docs/images/docker-id.png) |
| **Aplikasi jarang dipakai** | **Update aplikasi** |
| ![Aplikasi diurutkan menurut ukuran, dengan kapan terakhir dibuka](docs/images/apps-id.png) | ![Update dari Homebrew, aplikasi DMG, dan App Store](docs/images/updates-id.png) |

*Gambarnya memakai data contoh.*

## Cara memasang

1. Unduh `PACE-Dev-Cleaner-<versi>.zip` dari [Releases](https://github.com/ahmadrio/pace-dev-cleaner-release/releases/latest), buka, lalu seret PACE Dev Cleaner ke folder Applications.
2. Buka PACE Dev Cleaner. macOS akan menahannya karena aplikasi ini belum dinotarisasi Apple. Tutup pesannya (jangan pilih *Pindahkan ke Trash*).
3. Buka Pengaturan Sistem, Privasi & Keamanan. Gulir ke bagian Keamanan, lalu klik **Tetap Buka** di samping PACE Dev Cleaner.
4. Klik **Tetap Buka** sekali lagi, dan masukkan kata sandi Mac kalau diminta.

Langkah 2 sampai 4 cukup sekali. Panduan bergambar: [www.ahmadrio.my.id/install-mac](https://www.ahmadrio.my.id/install-mac).

**Sebelumnya memakai Mac Cleaner?** Ini aplikasi yang sama dengan nama baru. Pasang PACE Dev Cleaner, lalu hapus Mac Cleaner; layar *Uninstall aplikasi* bisa melakukannya. macOS akan meminta izinnya sekali lagi.

## Keamanan

- **Tidak ada yang dihapus tanpa konfirmasi** yang menampilkan setiap item. Aksi paling berisiko juga meminta Anda mengetik sebuah kata.
- **Mode coba**, sakelar di kanan atas, menunjukkan apa yang akan terjadi tanpa menghapus apa pun.
- Tidak pernah disentuh: Desktop, Documents, Downloads, Pictures, Music, Movies, proyek Anda, `~/.ssh`, dan Keychain.
- Aplikasi yang dihapus beserta file sisanya masuk ke **Trash**, jadi bisa dikembalikan.
- **Server lokal** hanya menampilkan server milik Anda yang dikenali, tidak pernah macOS, aplikasi, atau Docker itu sendiri. Tepat sebelum menghentikan, aplikasi memastikan servernya masih sama. Server diminta berhenti; pemaksaan hanya terjadi kalau Anda memilihnya.
- **Cek malware** hanya membaca dan tidak menjalankan apa pun yang ditemukannya. Skill atau LaunchAgent masuk ke Trash hanya kalau Anda memilihnya, dan bisa dikembalikan dengan satu tombol. Plugin dan skill yang dikelola alat lain tidak disentuh; Anda mendapat perintah resmi untuk mencopotnya. Untuk mengenali aplikasi buatan Anda sendiri, sertifikat di Keychain dibaca, bukan kuncinya.

Setiap cache punya jenis:

| Jenis | Setelah dibersihkan | Contoh |
|---|---|---|
| **Aman** | Dibuat ulang sendiri. Langsung tercentang setelah pemindaian | npm, unduhan Homebrew, Xcode DerivedData, cache aplikasi |
| **Berat** | Diunduh lagi saat build berikutnya | Gradle, Maven, modul Go, NuGet |
| **Permanen** | Tidak bisa dikembalikan | Trash |

Kalau Anda melepas centang sebuah cache aman, pemindaian berikutnya tidak mencentangnya lagi. Tombol folder di sampingnya menunjukkan apa yang akan dikosongkan.

**Volume Docker** bisa berisi database. Volume hanya dihapus kalau Anda memilihnya, atau memilih *Hapus semua yang tak dipakai* atau reset, dan mengetik sebuah kata untuk konfirmasi.

**Cek malware bukan antivirus.** Yang dikenali adalah tanda yang sudah dilaporkan peneliti, misalnya unduhan yang langsung dijalankan, perintah yang disamarkan, tulisan yang hanya terbaca AI, atau program yang memakai nama Apple. Kode yang baru diunduh belakangan, perintah jahat dengan kalimat biasa, dan isi program yang sudah dikompilasi tidak terlihat. "Tidak ada tanda yang dikenali" tidak berarti Mac Anda aman.

## Izin

macOS memintanya saat sebuah fitur membutuhkannya. Akses Disk Penuh harus Anda nyalakan sendiri; statusnya ada di halaman sambutan dan di **Bantuan (Help) › Periksa Izin**.

| Izin | Untuk apa |
|---|---|
| Kontrol Finder (Otomatisasi) | Memindahkan aplikasi, file sisanya, dan skill ke Trash, serta mengosongkan Trash |
| Akses Disk Penuh (opsional) | Mengukur data aplikasi sandbox di *Folder terbesar*, dan ukuran Trash |
| Manajemen App | Mengganti aplikasi saat Anda mengupdatenya |
| Notifikasi (opsional) | Memberi tahu saat proses lama selesai. Mati sampai Anda menyalakannya di Pengaturan |

## Pintasan

| Pintasan | Aksi |
|---|---|
| ⌘1 sampai ⌘9, ⌘0 | Pindah layar |
| ⌘R | Memindai ulang layar yang terbuka |
| ⌘, | Pengaturan: bahasa, pembaruan, notifikasi |

Menu **Bantuan (Help)** menampilkan daftar pintasan lengkap dan tour singkat tombol utamanya.

## Pembaruan

PACE Dev Cleaner memeriksa versi baru saat dibuka dan sekali sehari setelahnya. Versi baru dipasang saat Anda memakai aplikasi lain, selama tidak ada proses atau centang yang menunggu, dan hanya kalau ditandatangani dengan sertifikat yang sama. Versi lama masuk ke Trash. Anda bisa mematikannya di Pengaturan, atau memeriksa sendiri lewat **PACE Dev Cleaner › Periksa Pembaruan…**.

## Privasi

- PACE Dev Cleaner tidak mengirim data pemakaian. Riwayat pembersihan (tanggal, jenis, dan ukuran) hanya tersimpan di Mac Anda.
- Cek malware bekerja di Mac Anda saja. Berkas, nama berkas, dan sidik jarinya tidak dikirim ke mana pun, dan kata sandi atau kunci di cuplikannya disamarkan.
- Internet dipakai untuk memeriksa pembaruannya sendiri di GitHub, dan saat Anda mencari update aplikasi: Homebrew, alamat update milik aplikasi, dan App Store.

## Kalau ada masalah

Pesan gagal diakhiri nomor seperti `PDC-4002`. Arti dan cara mengatasinya ada di [docs/KODE-ERROR.md](docs/KODE-ERROR.md). Sebutkan nomor itu saat [membuat issue](https://github.com/ahmadrio/pace-dev-cleaner-release/issues).

- **Ruang kosong tidak langsung bertambah.** macOS kadang menahan ruang di snapshot lokal. Lihat lagi beberapa menit kemudian.
- **Aplikasi tertulis "tidak tercatat".** macOS tidak punya catatan kapan aplikasi itu dibuka: belum pernah, atau hanya lewat Terminal.
- **RAM terlihat penuh.** macOS sengaja mengisi RAM kosong dengan cache. Yang membuat Mac lambat adalah tekanan memori, jadi itulah yang ditampilkan.

## Dukungan

PACE Dev Cleaner gratis. Kalau aplikasi ini membantu Anda, Anda bisa mendukung pengembangannya lewat [Saweria](https://saweria.co/pacedev) (Indonesia) atau [Ko-fi](https://ko-fi.com/pacedev) (luar negeri). Donasi bersifat sukarela dan tidak membuka fitur tambahan.

## Lisensi

PACE Dev Cleaner gratis dipakai dan dibagikan, untuk keperluan pribadi maupun komersial. Lihat [LICENSE](LICENSE).
