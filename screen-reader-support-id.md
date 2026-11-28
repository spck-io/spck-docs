# <a name="screen-reader-support"></a>Dukungan Pembaca Layar (Eksperimental)

Dukungan pembaca layar masih **eksperimental**. Fitur ini mencakup alur kerja pengeditan utama, dan hasilnya bisa berbeda menurut perangkat, sistem operasi, dan pembaca layar.

## <a name="screen-reader-activation"></a>Mengaktifkannya

Aktifkan pembaca layar perangkat Anda (TalkBack atau VoiceOver). Di aplikasi Android dan iOS, Spck mendeteksinya dan mengubah file yang terbuka menjadi bidang teks yang aksesibel. Tidak ada pengaturan di Spck yang perlu diubah.

Dalam mode ini Anda dapat membaca, memilih, dan mengedit teks seperti biasa. Simpan otomatis, urungkan, dan ulangi tetap berfungsi, dan file hanya-baca tetap hanya-baca. Matikan pembaca layar untuk kembali ke editor biasa.

## <a name="screen-reader-navigation"></a>Yang berfungsi

- Tombol, tab, tab file, pencarian, dan tindakan Git memiliki label dalam bahasa aplikasi Anda.
- Baris file dan proyek dapat dibuka dengan pembaca layar atau keyboard. Folder mengumumkan apakah sedang terbuka.
- Huruf status Git dibacakan bersama nama file, jadi Anda tidak perlu mengandalkan warna.
- Pengaturan mengumumkan label dan statusnya. Formulir mengumumkan error.
- Dialog menjaga fokus tetap di dalam selama terbuka dan mengembalikannya saat ditutup.

**Dengan keyboard fisik:** **Tab** berpindah antar-kontrol, **Enter** atau **Space** mengaktifkan, **Escape** menutup menu, dan **←** / **→** menutup dan membuka folder.

## <a name="screen-reader-limitations"></a>Keterbatasan

- Bidang teks aksesibel hanya aktif di aplikasi Android dan iOS. Browser dan editor tersemat tidak beralih secara otomatis.
- Fitur pengeditan lanjutan dan beberapa layar lain mungkin tidak berfungsi baik dengan semua pembaca layar.

## <a name="screen-reader-feedback"></a>Kirim masukan

Jika sebuah kontrol tidak berlabel, fokus hilang, atau membaca maupun mengedit tidak berfungsi, kirim email ke [support@spck.io](mailto:support@spck.io). Sertakan versi aplikasi, perangkat, versi OS, pembaca layar, dan langkah-langkah untuk memunculkan masalahnya.
