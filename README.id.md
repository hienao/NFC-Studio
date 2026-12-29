<p align="center"><img src="assets/readme/icon-v2.png" width="88" height="88" alt="NFC Studio"></p>

<h1 align="center">NFC Studio</h1>

<p align="center"><strong>Baca. Pahami. Tulis.</strong></p>
<p align="center">Alat tag NFC praktis untuk Android.</p>

<p align="center"><a href="https://play.google.com/store/apps/details?id=com.hienao.nfc.studio&utm_source=github&utm_campaign=read_write_id">Dapatkan di Google Play</a> · <a href="https://apps.51cloud.de/nfc-studio/">Situs web</a></p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · Bahasa Indonesia · <a href="README.ar.md">العربية</a> · <a href="README.ru.md">Русский</a></p>

<p align="center">
  <a href="assets/readme/en-US/read.png"><img src="assets/readme/en-US/read.png" width="31%" alt="NFC Studio — read tags on phone"></a>
  <a href="assets/readme/en-US/write.png"><img src="assets/readme/en-US/write.png" width="31%" alt="NFC Studio — write tags on phone"></a>
  <a href="assets/readme/en-US/tools.png"><img src="assets/readme/en-US/tools.png" width="31%" alt="NFC Studio — tools on phone"></a>
</p>

<p align="center"><a href="assets/readme/en-US/tablet.png"><img src="assets/readme/en-US/tablet.png" width="72%" alt="NFC Studio — write tags on tablet"></a></p>

<p align="center"><sub>Pratinjau aplikasi di ponsel dan tablet. Ketuk untuk memperbesar; tampilan dan ketersediaan dapat berbeda menurut versi.</sub></p>

## Kenali tag Anda

NFC Studio menampilkan teknologi, kapasitas, status tulis, dan rekaman NDEF. Tulis teks, tautan, Wi-Fi, atau kontak ke tag yang kompatibel, lalu verifikasi dengan membaca kembali. Riwayat, templat, dan tag bernama disimpan di perangkat tanpa akun. Impor konten QR yang didukung dan pindahkan data lokal melalui JSON.

> **Hanya dengan izin**
>
> Pembaca memori tidak melewati proteksi. JSON diagnostik dapat memuat NDEF mentah dan UID lengkap jika dipilih. Baca sektor MIFARE Classic (Pro) dan halaman NTAG213/215/216 yang diizinkan dengan kredensial Anda. Bandingkan dua hasil dan tinjau ekspor teks biasa. Lihat blok NFC-V dan halaman Ultralight EV1. Konfirmasikan setiap APDU ISO-DEP hanya pada kartu uji yang diizinkan. Perintah dapat mengubah atau mengunci kartu.
>
> Pembacaan halaman NTAG dengan izin tidak memerlukan Pro. Penulisan terautentikasi memerlukan Pro, kredensial yang valid, dan tag yang kompatibel.

**EN** · [Wi-Fi tamu](https://apps.51cloud.de/nfc-studio/#section-2-en) · [URL menu](https://apps.51cloud.de/nfc-studio/#section-3-en) · [Kartu nama](https://apps.51cloud.de/nfc-studio/#section-4-en) · [Gagal menulis](https://apps.51cloud.de/nfc-studio/#section-5-en)

[Penulisan massal dengan Pro · Google Play](https://play.google.com/store/apps/details?id=com.hienao.nfc.studio&utm_source=github&utm_campaign=batch_id)

## Mulai

1. Instal pada perangkat ber-NFC dengan Android 7.0 atau lebih baru.
2. Aktifkan NFC, buka aplikasi di latar depan, lalu dekatkan tag ke antena.
3. Periksa hasilnya. Untuk menulis, gunakan tag kompatibel yang dapat ditulis dan tahan hingga verifikasi selesai.

Dukungan bergantung pada versi, perangkat keras, kapasitas, dan batasan akses tag. Aplikasi tidak mengkloning UID, mengekstrak kunci, atau melewati autentikasi. Menyalin data yang didukung tidak mereproduksi kredensial terlindungi.

## Gratis dan Pro

Pembacaan, penulisan NDEF standar, verifikasi, riwayat, templat, dan cadangan JSON tersedia gratis. Pro menambahkan penulisan massal, perbandingan, laporan CSV/PDF, penulisan terautentikasi yang didukung, serta alat NTAG21x/MIFARE Classic. Banner tidak ditampilkan selama Pro aktif.

Dalam aplikasi utama, mulai uji coba tujuh hari secara manual atau beli akses permanen sekali bayar. Uji coba tidak memerlukan pembayaran dan tidak menagih saat berakhir. Langganan tahunan diperpanjang otomatis kecuali dibatalkan di Google Play. Paket yang tersedia dan harga lokal ditampilkan sebelum pembelian. Pulihkan pembelian dengan akun Play semula.

## Data dan bantuan

Konten NFC diproses secara lokal. Tampilan UID lengkap dan penyimpanan konten lengkap nonaktif secara bawaan. Riwayat disimpan 30 hari dan entri lama dibersihkan saat aplikasi dimulai; templat dan tag tersimpan tetap ada hingga dihapus. Analitik penggunaan dan laporan kerusakan bersifat opsional dan nonaktif secara bawaan. Iklan, pembayaran, dan diagnostik ML Kit dapat memakai layanan Google; Pro tidak menghapus semua SDK.

Antarmuka dan pengantar tersedia dalam bahasa Inggris, Mandarin, Jepang, Jerman, Spanyol, Portugis, Indonesia, Arab, dan Rusia. Panduan: [Inggris](docs/getting-started.md), [Mandarin sederhana](docs/zh-CN/getting-started.md). FAQ: [Inggris](docs/faq.md), [Mandarin sederhana](docs/zh-CN/faq.md).

[Laporkan masalah](https://github.com/hienao/NFC-Studio/issues/new?template=bug_report.yml) atau [usulkan fitur](https://github.com/hienao/NFC-Studio/issues/new?template=feature_request.yml) dalam bahasa Inggris atau Mandarin. Jangan unggah UID, konten pribadi, kata sandi, kunci, atau cadangan nyata. [Kontribusi (EN/ZH)](CONTRIBUTING.md) · [Perubahan (EN/ZH)](CHANGELOG.md).

Repositori ini berisi pengantar, dokumentasi, dan masukan. Kode aplikasi bersifat privat; repositori tidak memberikan lisensi sumber terbuka untuk aplikasi atau asetnya.

[Situs web (EN/ZH/JA/DE)](https://apps.51cloud.de/nfc-studio/) · [Privasi (EN/ZH/JA/DE)](https://hienao-apps.pages.dev/nfc-studio/privacy/) · [Dukungan](mailto:shiwentao666@gmail.com)
