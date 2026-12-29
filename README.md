# BandNav · Beta untuk Huawei Band

BandNav menampilkan petunjuk Google Maps dari HP Android melalui notifikasi Huawei Health. Contoh yang muncul di gelang adalah **→ 300 m** dengan teks **BELOK KANAN · Jl. Samanhudi**. Aplikasi dipasang di HP. Proyek independen ini tidak berafiliasi dengan Huawei atau Google.

**Unduh** lewat menu **Releases** di repositori ini. Pilih versi beta yang dituju, buka **Assets**, lalu unduh berkas berakhiran `.apk`. Pembaruan dilakukan manual dengan memasang APK versi berikutnya di atas versi sebelumnya. Jika Play Protect memblokir pemasangan, pertahankan proteksi dan laporkan melalui Issues.

## Perangkat yang ingin kami uji

| Perangkat | Status |
| --- | --- |
| Huawei Band 7, 8, 10 dan 11 | Mencari penguji perangkat fisik |
| Huawei Band 9 | Beberapa fungsi sudah diuji pada versi terdahulu. Perlu konfirmasi ulang untuk beta ini |

Gunakan HP Android 10 atau lebih baru dengan Huawei Health yang terhubung ke gelang. Tersedianya fitur notifikasi belum menjamin semua simbol, getaran dan pembaruan tampil sama. Model di aplikasi dipilih manual untuk keperluan laporan.

## Belok biasa di v0.3.1 Beta

Di tab **Simulasi**, pilih **Belok biasa → 5 dtk → Mulai simulasi**. Gunakan **Format A** di tab Uji band. Uji saat berhenti. Dalam 43 detik, periksa keenam petunjuk berikut.

| Waktu sejak mulai | Judul | Isi pesan |
| --- | --- | --- |
| 6, 11 dan 16 detik | → 300 m, → 100 m, → 50 m | BELOK KANAN · Jl. Samanhudi |
| 21, 26 dan 31 detik | ← 200 m, ← 100 m, ← 25 m | BELOK KIRI · Jl. Merdeka |

**Kirim satu petunjuk** mengirim contoh pertama. Untuk navigasi langsung, label belok tetap tampil bila Maps tidak menyertakan nama jalan. Dalam **Teks tanpa panah**, judul tetap ringkas, misalnya **KANAN 300 m** dengan nama jalan di bawahnya. Panah saat tiba menunjukkan sisi tujuan dan tetap memakai **TIBA DI TUJUAN**.

## Uji selama 68 detik

1. Saat berhenti, akhiri navigasi aktif. Di BandNav pilih **Uji band → Model**. Pilih gelang. Izinkan BandNav mengirim notifikasi jika diminta. Uji ini bisa berjalan tanpa izin membaca notifikasi.
2. Di **Huawei Health → Perangkat → pilih gelang → Notifikasi**, aktifkan BandNav. Jika belum muncul, kirim satu contoh dari tab **Simulasi** lalu periksa kembali.
3. Biarkan **Format A**. Ketuk **Mulai uji** lalu kunci HP. Pesan pertama muncul setelah 6 detik, disusul pembaruan tiap 10 detik. Periksa pesan terbaru saat gelang bergetar. Angkat pergelangan bila perlu.
4. Jika panah tidak terbaca, pilih **Uji band → Tampilan → Teks tanpa panah** lalu ulangi. Pilihan tersimpan untuk simulasi dan navigasi. Di HP, BandNav memperbarui satu notifikasi petunjuk. Gelang dapat menyimpan beberapa entri.
5. Buka **Buat ringkasan uji**. Jika bersedia, salin dan tempel di **Issues → New issue → Uji kompatibilitas**. Lengkapi hasil di gelang, termasuk jika berhasil. Jangan sertakan alamat, rute, nomor seri atau isi notifikasi pribadi.

| Detik | Judul Format A | Isi utama |
| --- | --- | --- |
| 6 | → 300 m | BELOK KANAN · Jl. Samanhudi |
| 16 | ← 100 m | BELOK KIRI · Jl. Merdeka |
| 26 | ↗ 300 m | AGAK KANAN |
| 36 | ↖ 150 m | AGAK KIRI |
| 46 | O 100 m | KELUAR KETIGA |
| 56 | → 200 m | TIBA DI TUJUAN |

## Navigasi Google Maps

Baca [privasi dan izin](PRIVASI.md) terlebih dahulu. Di tab **Google Maps**, izinkan pengiriman dan atur akses baca notifikasi bila setuju. Mulai navigasi di Google Maps. Pastikan notifikasi Maps tetap muncul di HP. Jika pesan ganda, matikan penerusan Maps ke gelang di Huawei Health dan biarkan BandNav aktif.

BandNav bergantung pada teks dan keterangan ikon yang tersedia di notifikasi Maps. Dukungan bahasa Indonesia dan Inggris bersifat eksperimental. Arah atau jarak bisa hilang atau keliru. Gunakan Google Maps sebagai acuan utama. Lakukan pengaturan dan pemeriksaan ketika berhenti.
