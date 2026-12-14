**TUGAS 08**

**Praktikum Bab 8**

Matakuliah Workshop DevOps

Dosen Pengampu : Bapak Dr.Ferry Astika Saputra,ST, M.Sc

Oleh : Toimul (3126640021)

**Politeknik Elektronika Negeri Surabaya**  
**Departemen Teknik Informatika dan Komputer**  
**Program Studi Teknik Informatika**

---

## Kotak Perintah A — Menyiapkan Direktori Bab 8

![Gambar 2](images/image2.png)

## Kotak Script 1 — File .env.example

![Gambar 3](images/image3.png)

![Gambar 4](images/image4.png)

![Gambar 5](images/image5.png)

## Kotak Script 2 — File .gitignore

![Gambar 6](images/image6.png)

![Gambar 7](images/image7.png)

## Kotak Script 3 — File .dockerignore

![Gambar 8](images/image8.png)

![Gambar 9](images/image9.png)

## Kotak Script 4 — File app/requirements.txt

![Gambar 10](images/image10.png)

![Gambar 11](images/image11.png)

## Kotak Script 5 — File app/app.py

![Gambar 12](images/image12.png)

![Gambar 13](images/image13.png)

## Kotak Script 6 — File app/Dockerfile

![Gambar 14](images/image14.png)

![Gambar 15](images/image15.png)

## Kotak Script 7 — File secrets/app_secret.txt.example

![Gambar 16](images/image16.png)

## Kotak Script 8 — File compose.yaml

![Gambar 17](images/image17.png)

![Gambar 18](images/image18.png)

![Gambar 19](images/image19.png)

## Kotak Script 9 — File scripts/generate-registry-assets.sh

![Gambar 20](images/image20.png)

![Gambar 21](images/image21.png)

![Gambar 22](images/image22.png)

## Kotak Script 10 — File scripts/scan-image.sh

![Gambar 23](images/image23.png)

![Gambar 24](images/image24.png)

![Gambar 25](images/image25.png)

## Kotak Script 11 — File scripts/push-registry.sh

![Gambar 26](images/image26.png)

![Gambar 27](images/image27.png)

![Gambar 28](images/image28.png)

## Kotak Script 12 — File scripts/verify-hardening.sh

![Gambar 29](images/image29.png)

![Gambar 30](images/image30.png)

![Gambar 31](images/image31.png)

![Gambar 32](images/image32.png)

## Kotak Perintah B — Izin Eksekusi dan Validasi Statis

![Gambar 33](images/image33.png)

## Kotak Perintah C — Membuat Secret, Sertifikat, dan Akun Registry

![Gambar 34](images/image34.png)

![Gambar 35](images/image35.png)

Periksa mode terakhir: 

![Gambar 36](images/image36.png)

Periksa SAN dan masa berlaku sertifikat: 

![Gambar 37](images/image37.png)

## Kotak Perintah D — Memahami Validasi TLS pada Docker Engine

![Gambar 38](images/image38.png)

## Kotak Perintah E — Build dan Menjalankan Runtime yang Diperkeras

![Gambar 39](images/image39.png)

![Gambar 40](images/image40.png)

![Gambar 41](images/image41.png)

Verifikasi response aplikasi:

![Gambar 42](images/image42.png)

![Gambar 43](images/image43.png)

## Kotak Perintah F — Menjalankan Negative Test Hardening

![Gambar 44](images/image44.png)

Periksa konfigurasi runtime efektif sebagai evidence tambahan: 

![Gambar 45](images/image45.png)

## Kotak Perintah G — Trivy, SBOM, dan Security Gate

![Gambar 46](images/image46.png)

![Gambar 47](images/image47.png)

Periksa status gate dan checksum: 

![Gambar 48](images/image48.png)

## Kotak Perintah H — Menguji dan Mengisi Private Registry

![Gambar 49](images/image49.png)

Oke hasil sesuai harapan 401

Setelah gate lulus: 

![Gambar 50](images/image50.png)

## Kotak Perintah I — Membuktikan Secret Tidak Masuk Image

![Gambar 51](images/image51.png)

![Gambar 52](images/image52.png)

## Kotak Perintah J — Cleanup

![Gambar 53](images/image53.png)

## Evaluasi & Latihan Mandiri

**1. Mengapa root di container tetap berbahaya meskipun bukan selalu root host?**

Walaupun container punya isolasi sendiri, seluruh container sebenarnya **masih berbagi satu kernel yang sama dengan sistem host** (komputer/server induknya). Jika aplikasi di dalam container berhasil diretas saat berjalan sebagai root (UID 0):

- **Akses penuh di dalam container:** Penyerang bebas mengubah kode aplikasi, memasang *malware* atau alat peretas tambahan, mengubah konfigurasi, serta membaca seluruh file sensitif di dalam container (seperti file secret atau sertifikat).

- **Peluang kabur ke host (*container escape*):** Jika ada celah keamanan pada kernel Linux atau konfigurasi container yang longgar (seperti tidak membuang *Linux capabilities* atau ada *volume* host yang terpasang), user root di dalam container jauh lebih mudah menembus batas isolasi untuk mengambil alih server host dibandingkan user biasa (UID 10001 seperti appuser yang kamu buat di Dockerfile).

**2. Apa kelemahan menyimpan *secret* pada *environment variable*?**

Menyimpan password, token, atau *API key* di *environment variable* memang praktis, tetapi sangat mudah bocor karena sifatnya yang terbuka ke berbagai lapisan sistem:

- **Terlihat di perintah inspeksi:** Siapa saja yang bisa menjalankan perintah docker inspect atau docker compose exec app env akan langsung melihat isi *secret* dalam bentuk teks biasa (*plaintext*).

- **Tercatat di log dan pesan error:** Saat aplikasi mengalami *crash* atau *debug dump*, banyak *framework* otomatis mencetak seluruh daftar *environment variable* ke file log atau layar error.

- **Diwariskan ke proses turunan:** Setiap sub-proses (*child process*) yang dijalankan oleh aplikasi di dalam container otomatis mewarisi *environment variable* induknya, sehingga memperluas risiko kebocoran.

- **Sulit dirotasi tanpa restart:** Mengganti nilai *environment variable* biasanya mengharuskan container dimatikan dan dibuat ulang. Karena itu, di praktikum ini kamu menyimpannya sebagai **file secret** (/run/secrets/app_secret) dengan izin baca terbatas (0444), bukan sebagai APP_SECRET di env.

**3. Bagaimana menentukan apakah CVE harus segera diperbaiki atau dapat ditoleransi sementara?**

Tingkat keparahan tinggi (HIGH atau CRITICAL) pada laporan Trivy belum tentu otomatis berbahaya bagi aplikasi kita. Untuk memutuskan prioritas penanganannya, lakukan penyaringan (*triage*) berdasarkan kondisi nyata aplikasi:

1.  **Ketersediaan perbaikan (*fix*):** Cek apakah vendor/paket sudah merilis versi tambalannya (*patch*). Di skrip scan-image.sh milikmu, flag --ignore-unfixed dipakai agar *build* tidak langsung terblokir oleh celah yang memang belum ada obatnya dari pembuat resminya.

2.  **Apakah komponennya benar-benar dipakai:** Celah keamanan bisa saja berada di pustaka (*library*) bawaan OS di dalam *base image* yang tidak pernah dipanggil atau dijalankan oleh kode aplikasi kita.

3.  **Keterjangkauan jalur serangan (*reachability*):** Apakah penyerang dari luar bisa mengakses bagian kode yang rentan tersebut, atau celahnya hanya bisa dipicu jika seseorang sudah masuk ke dalam server secara lokal.

4.  **Adanya kontrol pelindung tambahan (*compensating controls*):** Apakah risiko celah tersebut sudah diredam oleh lapisan keamanan lain—misalnya aplikasi berjalan sebagai *non-root*, filesystem *read-only*, atau port aplikasi hanya dibuka ke 127.0.0.1. Jika celahnya bisa dieksploitasi dari luar dan patch-nya sudah tersedia, **wajib segera diperbaiki**. Jika belum ada patch atau fiturnya tidak terpakai dan sudah terlindungi kontrol lain, celah tersebut dapat **ditoleransi sementara** dengan catatan batas waktu dan penanggung jawab yang jelas.

**4. Apa perbedaan *registry private* biasa dan *registry* dengan *policy scanning gate*?**

- **Registry private biasa:** Hanya berfungsi sebagai "gudang penyimpanan" tertutup untuk menaruh (*push*) dan mengambil (*pull*) image Docker internal. Keamanannya biasanya sebatas login (*username/password*) dan enkripsi jaringan (TLS). Selama user punya akun yang sah, image apa pun—termasuk yang penuh celah keamanan atau salah konfigurasi—tetap bisa masuk dan di-deploy.

- **Registry dengan *policy scanning gate*:** Berfungsi sebagai "gudang dengan pos pemeriksaan ketat". Sebelum image diizinkan masuk ke registry (atau sebelum boleh di-deploy ke server), image wajib dipindai terlebih dahulu (misalnya dengan Trivy). Jika ditemukan celah HIGH/CRITICAL yang sudah ada patch-nya atau identitas image berubah setelah dipindai, *gate* akan otomatis menolak (BLOCKED) proses push—persis seperti cara kerja scan-image.sh dan push-registry.sh di praktikum kamu.

**5. Mengapa Docker socket setara dengan akses administratif ke Docker host?**

File /var/run/docker.sock adalah jalur komunikasi utama menuju *Docker daemon* (otak pengelola seluruh Docker di server host). Jika file ini dipasang (*mount*) ke dalam sebuah container:

- Container tersebut bisa mengirim perintah langsung ke *Docker daemon* di host tanpa perlu password lagi.

- Penyerang yang berhasil masuk ke container itu bisa menyuruh *Docker daemon* membuat container baru yang bersifat --privileged dan memasang direktori utama host (/) ke dalamnya.

- Dengan cara itu, penyerang bisa membaca, mengubah, atau menghapus seluruh file sistem milik server host (termasuk file /etc/shadow atau kunci SSH), yang artinya **kendali penuh atas server host berpindah ke tangan penyerang**.
