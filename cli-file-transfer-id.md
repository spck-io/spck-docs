# <a name="cli-file-transfer"></a>Transfer File antara Ponsel dan Komputer

<a name="overview"></a><a name="how-it-works"></a>

Saat [Spck CLI](./cli-start) berjalan, folder di komputer Anda muncul di Spck Editor di samping proyek-proyek di ponsel. Salin dan tempel file atau seluruh folder di antara keduanya, ke dua arah. Tanpa kabel, AirDrop, atau penyimpanan cloud.

Folder disalin beserta seluruh isinya.

## <a name="desktop-to-mobile"></a>Komputer → ponsel

1. Di komputer, jalankan CLI di folder sumber salinan: `spck --root ~/projects`
2. Hubungkan Spck Editor ke CLI tersebut.
3. Di proyek jarak jauh, tekan lama file atau folder lalu ketuk **Salin**.
4. Buka proyek di ponsel Anda (atau buat proyek baru), tekan lama folder tujuan, lalu ketuk **Rekatkan**.

## <a name="mobile-to-desktop"></a>Ponsel → komputer

1. Di komputer, jalankan CLI di folder tujuan salinan: `spck --root ~/Desktop/from-phone`
2. Hubungkan Spck Editor ke CLI tersebut.
3. Di proyek pada ponsel Anda, tekan lama file atau folder lalu ketuk **Salin**.
4. Buka proyek jarak jauh, tekan lama folder tujuan, lalu ketuk **Rekatkan**.

<a name="transferring-projects"></a>Untuk menyalin seluruh proyek, salin folder root-nya.

## <a name="tips"></a>Tips

- **File besar:** secara default CLI menerima file hingga 10 MB. Naikkan batasnya dengan `filesystem.maxFileSize`, misalnya `"200MB"`. Lihat [Konfigurasi](./cli-config#options).
- **Kecepatan:** file disalin satu per satu, jadi banyak file kecil membutuhkan waktu lebih lama daripada beberapa file besar. Beberapa ratus file sumber biasanya selesai dalam hitungan detik di Wi-Fi rumah.
- **Beberapa folder:** CLI menyajikan satu folder. Jalankan CLI kedua dengan `--root` lain agar keduanya tersedia sekaligus.
- **Keamanan:** transfer dienkripsi dan ditandatangani seperti semua lalu lintas CLI. Lihat [Keamanan](./cli-config#security).
