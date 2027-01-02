# Kode error PACE Dev Cleaner

<!-- Dibuat otomatis dari errors.json oleh plugin kode-error. Jangan diedit langsung. -->

Format: `PDC-NNNN`. Angka pertama menunjukkan jenis masalahnya. Cari kodenya dengan Ctrl/⌘+F.

## 3xxx · Data

Data tidak ada, bentrok, atau statusnya tidak sesuai.

| Kode | Pesan ke pengguna | Penyebab | Cara mengatasi |
| :- | :- | :- | :- |
| **PDC-3001**<br>`APLIKASI_MASIH_BERJALAN` | Aplikasinya masih berjalan. | Aplikasi yang mau dihapus atau diupdate belum tertutup, misalnya karena menunggu pekerjaan disimpan. | Simpan pekerjaan di aplikasi itu, tutup, lalu ulangi. |
| **PDC-3002**<br>`ITEM_DITOLAK` | Item ini tidak boleh dihapus dari sini. | Mesin menolak path atau ID yang tidak ada di daftar hasil pemindaian, sudah berubah, atau di luar folder yang diizinkan. | Pindai ulang, lalu pilih lagi. |
| **PDC-3003**<br>`SERVER_MASIH_JALAN` | Server masih jalan setelah diminta berhenti. | Server mengabaikan SIGTERM selama 5 detik, atau masih menyelesaikan pekerjaannya. | Tunggu sebentar lalu muat ulang, atau pilih Paksa hentikan. |
| **PDC-3004**<br>`SERVER_SUDAH_BERUBAH` | Server sudah berhenti atau berubah sejak dipindai. | PID, waktu mulai, pemilik, atau port-nya tidak sama lagi dengan hasil pemindaian, jadi server itu dilewati. | Muat ulang layar Server lokal, lalu pilih lagi. |
| **PDC-3005**<br>`SERVER_HIDUP_LAGI` | Port server masih dipakai setelah server dihentikan. | Server dinyalakan ulang oleh program lain (pm2, nodemon, brew services), atau ada proses anaknya yang tertinggal. | Hentikan dari program yang menyalakannya. Kalau yang tersisa proses lama, muat ulang lalu hentikan barisnya. |
| **PDC-3006**<br>`TEMUAN_SUDAH_BERUBAH` | Yang mau dipindahkan sudah tidak ada di tempatnya. | Skill atau LaunchAgent di layar Cek malware dihapus atau dipindahkan program lain setelah dipindai, jadi tidak ada yang dipindahkan. | Pindai ulang layar Cek malware, lalu pilih lagi. |

## 4xxx · Layanan luar dan koneksi

Internet, pembayaran, email, WhatsApp, atau API pihak lain.

| Kode | Pesan ke pengguna | Penyebab | Cara mengatasi |
| :- | :- | :- | :- |
| **PDC-4001**<br>`GITHUB_MENOLAK` | GitHub menolak permintaan. | Batas permintaan GitHub API tercapai, atau GitHub sedang bermasalah (HTTP 4xx/5xx). | Tunggu sekitar satu jam, lalu coba lagi. |
| **PDC-4002**<br>`KONEKSI_PUTUS` | Tidak bisa terhubung ke internet. | Perangkat offline, DNS gagal, atau server tidak bisa dijangkau. | Periksa koneksi internet, lalu coba lagi. |
| **PDC-4003**<br>`DOCKER_TIDAK_ADA` | Docker tidak ditemukan di Mac ini. | Perintah docker atau orb tidak ada, atau tidak ada di lokasi yang dicari. | Pasang OrbStack atau Docker Desktop. |
| **PDC-4004**<br>`DOCKER_BELUM_SIAP` | Docker belum siap. | Daemon Docker belum berjalan, atau OrbStack/Docker Desktop gagal dibuka dalam batas waktu. | Buka OrbStack atau Docker Desktop, tunggu sampai siap, lalu coba lagi. |
| **PDC-4005**<br>`DOCKER_BUILDX_TIDAK_ADA` | Daftar build cache butuh docker buildx. | Plugin docker buildx tidak terpasang. Tombol hapus semua build cache tetap bisa dipakai. | Pasang docker buildx, atau pakai tombol hapus semua build cache. |
| **PDC-4006**<br>`DOCKER_GAGAL` | Docker tidak bisa membaca datanya. | Perintah docker mengembalikan error saat membaca daftar. | Muat ulang layar Docker. Kalau tetap gagal, mulai ulang OrbStack atau Docker Desktop. |

## 6xxx · Perangkat dan file

Izin sistem, file, penyimpanan, atau perangkat keras.

| Kode | Pesan ke pengguna | Penyebab | Cara mengatasi |
| :- | :- | :- | :- |
| **PDC-6001**<br>`IZIN_DITOLAK` | Aplikasi belum diberi izin yang dibutuhkan. | Izin sistem (kamera, mikrofon, rekam layar, aksesibilitas, file) ditolak atau dicabut. | Buka pengaturan privasi perangkat, lalu izinkan aplikasi ini. |
| **PDC-6002**<br>`FILE_TIDAK_BISA_DIBUKA` | File tidak bisa dibuka. | File dipindah, rusak, formatnya tidak didukung, atau tidak ada izin baca. | Pastikan file masih ada dan formatnya didukung. |
| **PDC-6003**<br>`FILE_TIDAK_BISA_DISIMPAN` | File tidak bisa disimpan. | Folder tujuan hanya bisa dibaca, hilang, atau tidak ada izin tulis. | Pilih folder lain, lalu simpan lagi. |
| **PDC-6004**<br>`PENYIMPANAN_PENUH` | Ruang penyimpanan tidak cukup. | Sisa ruang disk lebih kecil dari yang dibutuhkan. | Kosongkan sebagian ruang penyimpanan, lalu coba lagi. |
| **PDC-6005**<br>`MESIN_TIDAK_DITEMUKAN` | Mesin PACE Dev Cleaner tidak ditemukan. | Berkas pace-dev-cleaner.command tidak ada di dalam aplikasi, biasanya karena aplikasinya tidak lengkap. | Unduh ulang PACE Dev Cleaner, lalu buka lagi. |
| **PDC-6006**<br>`LANGKAH_GAGAL` | Ada langkah yang gagal. | Salah satu perintah (misalnya brew atau docker) berhenti dengan error. Alasannya ada di log di layar. | Baca detail di bawah pesan ini, lalu coba lagi. |
| **PDC-6007**<br>`SERVER_TIDAK_TERBACA` | Port yang terbuka tidak bisa dibaca. | Perintah lsof atau ps bawaan macOS gagal, atau script dijalankan sebagai root (sudo). | Muat ulang layar Server lokal. Dari Terminal, jalankan script tanpa sudo. |
| **PDC-6008**<br>`TIDAK_BISA_DIKEMBALIKAN` | Tidak bisa dikembalikan dari Trash. | Sudah ada berkas baru di tempat asalnya, Trash sudah dikosongkan, atau Finder gagal memindahkannya. | Buka Trash di Finder, klik kanan berkasnya, lalu pilih Put Back (Kembalikan). |
| **PDC-6009**<br>`CEK_MALWARE_GAGAL` | Folder rumah tidak bisa dibaca. | Pemindaian Cek malware tidak bisa membaca folder rumah pengguna, jadi tidak ada yang diperiksa. | Mulai ulang Mac, lalu pindai lagi. |

## 7xxx · Pembaruan aplikasi

Gagal memeriksa, mengunduh, atau memasang versi baru.

| Kode | Pesan ke pengguna | Penyebab | Cara mengatasi |
| :- | :- | :- | :- |
| **PDC-7001**<br>`UPDATE_CEK_GAGAL` | Tidak bisa memeriksa pembaruan. | Internet terputus, batas GitHub API tercapai, atau tag rilis bukan vX.Y.Z. | Periksa koneksi internet, lalu coba lagi. |
| **PDC-7002**<br>`UPDATE_LOKASI_SALAH` | Aplikasi tidak bisa diperbarui dari lokasi ini. | App dijalankan dari Downloads/DMG (App Translocation) atau foldernya tidak bisa ditulis. | Pindahkan aplikasi ke folder Applications. |
| **PDC-7003**<br>`UPDATE_UNDUH_GAGAL` | Berkas pembaruan tidak bisa diunduh. | Rilis di GitHub belum berisi berkas aplikasi dengan nama yang sesuai. | Coba lagi nanti atau unduh dari halaman rilis. |
| **PDC-7004**<br>`UPDATE_BERKAS_RUSAK` | Unduhan pembaruan rusak atau tidak lengkap. | Zip tidak berisi tepat satu .app, atau unduhan terpotong. | Coba periksa pembaruan lagi. |
| **PDC-7005**<br>`UPDATE_TANDA_TANGAN_SALAH` | Pembaruan tidak ditandatangani oleh pembuat aplikasi ini. | Sertifikat atau bundle ID versi baru berbeda dari aplikasi yang terpasang. | Jangan memasang versi itu secara manual. Laporkan lewat halaman issue. |
| **PDC-7006**<br>`UPDATE_VERSI_TIDAK_COCOK` | Isi pembaruan tidak sesuai dengan versinya. | CFBundleShortVersionString berbeda dari tag rilis. | Tunggu rilis berikutnya. |
| **PDC-7007**<br>`UPDATE_MACOS_LAMA` | Versi baru membutuhkan macOS yang lebih baru. | LSMinimumSystemVersion rilis lebih tinggi dari macOS pengguna. | Perbarui macOS, lalu coba lagi. |
| **PDC-7008**<br>`UPDATE_PASANG_GAGAL` | Aplikasi tidak bisa diganti. | macOS menolak menukar bundel app (izin folder atau App Management). | Izinkan PACE Dev Cleaner di Pengaturan Sistem › Privasi & Keamanan › Manajemen App, lalu coba lagi. |
| **PDC-7009**<br>`UPDATE_TANPA_SERTIFIKAT` | Salinan PACE Dev Cleaner ini tidak bisa memperbarui dirinya. | Aplikasi yang berjalan bertanda tangan ad-hoc (build sendiri), jadi penanda tangan versi baru tidak bisa dicocokkan. | Unduh versi baru dari halaman rilis. |
| **PDC-7010**<br>`UPDATE_RILIS_BERUBAH` | Versi terbaru berubah saat pembaruan berjalan. | Rilis baru terbit atau aplikasi sudah diperbarui di antara pemeriksaan dan pemasangan. | Periksa pembaruan sekali lagi. |

## 9xxx · Tak terduga

Belum punya kode sendiri; cari lewat ID kejadian di log.

| Kode | Pesan ke pengguna | Penyebab | Cara mengatasi | HTTP |
| :- | :- | :- | :- | :- |
| **PDC-9000**<br>`TAK_TERDUGA` | Terjadi kesalahan yang tidak terduga. | Exception yang tidak ditangani. Detailnya ada di log dengan ID kejadian yang sama. | Coba lagi. Kalau tetap muncul, kirim kode dan ID kejadian ke pengelola. | 500 |
