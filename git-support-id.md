# <a name="git-support"></a>Dukungan Git

Spck memiliki Git bawaan untuk proyek lokal di Android, iOS, dan browser, serta untuk proyek jarak jauh melalui [Spck CLI](./cli-start).

| Fitur | Gratis | Git Lanjutan |
| --- | :---: | :---: |
| Clone, commit, push, pull, branch, riwayat | ✓ | ✓ |
| [Menyelesaikan konflik merge](#merge-conflict-resolution) | ✓ | ✓ |
| [Pull request](#pull-request-management): buat, tinjau, gabungkan, tutup | — | ✓ |
| [Diff commit](#enhanced-git-integration): file yang berubah di commit mana pun | — | ✓ |

<a name="enhanced-git-integration"></a>**Git Lanjutan** termasuk dalam Lite, serta dalam Pendukung, Emas, atau Node. Lihat [Paket](./plans#feature-access).

## <a name="git-credentials"></a>Tambahkan token penyedia Anda

Anda memerlukan personal access token untuk push dan untuk memakai pull request. Buat token melalui tautan di bawah, lalu tempelkan di **Menu Git → Git Kredensial**.

| Penyedia | Buat token | Izin yang diberikan |
| --- | --- | --- |
| GitHub | <a href="https://github.com/settings/personal-access-tokens/new?contents=write&amp;pull_requests=write&amp;metadata=read&amp;name=Spck-Editor&amp;expires_in=90" target="_blank" rel="noopener noreferrer">Buat token</a> · <a href="https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens" target="_blank" rel="noopener noreferrer">Panduan</a> | Pilih repositorinya. Tautan ini sudah memilih **Contents** dan **Pull requests** (baca dan tulis) serta **Metadata** (baca). |
| GitLab | <a href="https://gitlab.com/-/user_settings/personal_access_tokens?name=Spck-Editor&amp;scopes=api" target="_blank" rel="noopener noreferrer">Buat token</a> · <a href="https://docs.gitlab.com/user/profile/personal_access_tokens/#prefill-personal-access-token-details" target="_blank" rel="noopener noreferrer">Panduan</a> | Tautan ini sudah memilih `api`. |
| Bitbucket Cloud | <a href="https://id.atlassian.com/manage-profile/security/api-tokens" target="_blank" rel="noopener noreferrer">Buat token</a> · <a href="https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/" target="_blank" rel="noopener noreferrer">Panduan</a> | Pilih **Create API token with scopes → Bitbucket**, lalu pilih `read:repository:bitbucket`, `write:repository:bitbucket`, `read:pullrequest:bitbucket`, dan `write:pullrequest:bitbucket`. Login dengan email Atlassian Anda. |
| Azure DevOps | <a href="https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate" target="_blank" rel="noopener noreferrer">Panduan</a> | Di **User settings → Personal access tokens → New Token**, pilih organisasinya lalu pilih **Code (Read & write)**. |

## <a name="pull-request-management"></a>Pull request

Berfungsi dengan GitHub.com, GitLab.com (merge request), Bitbucket Cloud, dan Azure DevOps. Memerlukan [Git Lanjutan](#enhanced-git-integration).

**Membuat pull request:**

1. Commit pekerjaan Anda di sebuah branch. Lakukan fetch branch tujuan.
2. Buka **Menu Git → Buat Pull Request**, lalu pilih remote, kredensial, dan branch tujuan. Jika branch belum di-push, ketuk **Push**.
3. Tulis judul dan deskripsi, atau ketuk **Buat dengan AI** untuk menyusun drafnya dari commit Anda.
4. Ketuk **Buat Pull Request**.

**Meninjau dan menggabungkan:**

1. Buka **Menu Branches → Pull Request**, lalu pilih remote dan kredensial.
2. Pilih permintaan untuk melihat detailnya. Ketuk file yang berubah untuk melihat diff-nya.
3. Ketuk **Gabungkan** atau **Tutup**. Aturan penyedia Anda tetap berlaku: tinjauan wajib, pemeriksaan, dan perlindungan branch. Draf dan permintaan yang berkonflik tidak dapat digabungkan dari sini.

Ketuk **Segarkan** untuk memuat ulang. Untuk tinjauan dan pemeriksaan, ikuti tautan ke penyedia.

Jika ada yang gagal karena izin, perbarui token Anda (lihat [di atas](#git-credentials)) lalu coba lagi. Draf Anda tetap tersimpan.

> **Buat dengan AI** memakai [kredit AI](./plans#ai) Anda, atau Emas jika kredit Anda habis. Di Lite, fitur ini memakai [agen lokal](./cli-acp).

## <a name="commit-diffs"></a>Diff commit

Buka **Git → Riwayat** lalu pilih sebuah commit (atau tekan lama lalu pilih **Tampilkan Commit**). Anda akan melihat file yang ditambahkan, diubah, dan dihapus. Ketuk sebuah file untuk membandingkannya dengan induk commit tersebut. Ini tidak mengubah file kerja Anda. File biner tidak dapat ditampilkan sebagai diff.

## <a name="merge-conflict-resolution"></a>Menyelesaikan konflik merge

1. Buka file yang berkonflik dari daftar perubahan Git.
2. Untuk setiap konflik, ketuk **Terima: Saat ini**, **Masuk**, atau **Keduanya**, atau edit file secara manual.
3. Setelah tidak ada penanda konflik yang tersisa, ketuk **Tandai Terselesaikan** untuk melakukan stage pada file tersebut.
4. Commit hasil merge.

Di layar sentuh, tekan lama file dan entri Git untuk tindakan lainnya.

## <a name="git-limitations"></a>Keterbatasan

<a name="git-limitations-overview"></a>

| Lokasi proyek Anda | Mesin Git | Batasan |
| --- | --- | --- |
| Aplikasi Android atau iOS (termasuk Lite dan NodeJS) | libgit2 native | Proyek harus berada di penyimpanan perangkat. Repo yang sangat besar dapat kehabisan memori atau ruang disk. |
| Browser atau editor tersemat | [isomorphic-git](https://isomorphic-git.org/) | Dibatasi oleh memori dan penyimpanan browser. Repo besar mungkin gagal di-clone. |
| Proyek jarak jauh (Spck CLI) | Git yang terpasang di komputer tersebut | Tidak ada batasan dari Spck. Memakai Git, disk, dan pengaturan komputer tersebut. |

- <a name="git-limitations-memory"></a>**"Native Git requires a device folder":** proyek berada di penyimpanan internal aplikasi. Pindahkan ke penyimpanan perangkat.
- **Repo besar:** gunakan shallow clone, atau bekerja melalui Spck CLI.
- <a name="git-limitations-symlinks"></a>**Symlink:** proyek lokal menyimpan symlink dalam bentuk emulasi, yang tidak dipahami sebagian alat build. Gunakan proyek jarak jauh jika Anda memerlukan symlink sungguhan.
- **Pull request** langsung dikirim ke API penyedia Anda dengan token yang Anda simpan.

## <a name="git-limitations-cli"></a>Gunakan Spck CLI untuk repo besar

Untuk repo besar, symlink sungguhan, atau perintah Git yang tidak tersedia di editor, buka proyek melalui [Spck CLI](./cli-start). Git lalu berjalan di komputer tersebut dengan memori, disk, dan alatnya, dan Anda tetap memakainya dari ponsel. Akun Spck gratis mendapat 30 menit sehari; lihat [Paket](./plans#feature-access).

<a name="git-related-guides"></a>
