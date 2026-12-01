# TUGAS 07

## Praktikum Bab 7

Matakuliah Workshop DevOps

Dosen Pengampu : Bapak Dr. Ferry Astika Saputra,ST, M.Sc

Oleh :

**Politeknik Elektronika Negeri Surabaya**

**Departemen Teknik Informatika dan Komputer**

**Program Studi Teknik Informatika**

## Persiapan Awal

### Kotak Perintah A — Menyiapkan Direktori Bab 7

![Screenshot 1](images/ss-01.png)

## Pembuatan File Konfigurasi dan Script

### Kotak Script 1 — File .env.example

![Screenshot 2](images/ss-02.png)

![Screenshot 3](images/ss-03.png)

![Screenshot 4](images/ss-04.png)

### Kotak Script 2 — File .gitignore

![Screenshot 5](images/ss-05.png)

![Screenshot 6](images/ss-06.png)

### Kotak Script 3 — File compose.yaml

![Screenshot 7](images/ss-07.png)

![Screenshot 8](images/ss-08.png)

![Screenshot 9](images/ss-09.png)

![Screenshot 10](images/ss-10.png)

![Screenshot 11](images/ss-11.png)

![Screenshot 12](images/ss-12.png)

### Kotak Script 4 — File prometheus/prometheus.yml

![Screenshot 13](images/ss-13.png)

![Screenshot 14](images/ss-14.png)

### Kotak Script 5 — File prometheus/rules/recording-rules.yml

![Screenshot 15](images/ss-15.png)

![Screenshot 16](images/ss-16.png)

![Screenshot 17](images/ss-17.png)

### Kotak Script 6 — File prometheus/rules/alert-rules.yml

![Screenshot 18](images/ss-18.png)

![Screenshot 19](images/ss-19.png)

![Screenshot 20](images/ss-20.png)

![Screenshot 21](images/ss-21.png)

### Kotak Script 7 — File prometheus/tests/rules.test.yml

![Screenshot 22](images/ss-22.png)

![Screenshot 23](images/ss-23.png)

### Kotak Script 8 — File grafana/provisioning/datasources/datasources.yml

![Screenshot 24](images/ss-24.png)

![Screenshot 25](images/ss-25.png)

![Screenshot 26](images/ss-26.png)

### Kotak Script 9 — File grafana/provisioning/dashboards/provider.yml

![Screenshot 27](images/ss-27.png)

![Screenshot 28](images/ss-28.png)

### Kotak Script 10 — File grafana/dashboards/bab-7-overview.json

![Screenshot 29](images/ss-29.png)

![Screenshot 30](images/ss-30.png)

![Screenshot 31](images/ss-31.png)

![Screenshot 32](images/ss-32.png)

![Screenshot 33](images/ss-33.png)

![Screenshot 34](images/ss-34.png)

![Screenshot 35](images/ss-35.png)

![Screenshot 36](images/ss-36.png)

![Screenshot 37](images/ss-37.png)

![Screenshot 38](images/ss-38.png)

![Screenshot 39](images/ss-39.png)

### Kotak Script 11 — File scripts/verify-stack.sh

![Screenshot 40](images/ss-40.png)

![Screenshot 41](images/ss-41.png)

![Screenshot 42](images/ss-42.png)

![Screenshot 43](images/ss-43.png)

### Kotak Script 12 — File scripts/connect-bab6.sh

![Screenshot 44](images/ss-44.png)

![Screenshot 45](images/ss-45.png)

![Screenshot 46](images/ss-46.png)

![Screenshot 47](images/ss-47.png)

![Screenshot 48](images/ss-48.png)

## Eksekusi, Validasi, dan Pengujian

### Kotak Perintah B — Memberi Izin dan Memvalidasi Konfigurasi

![Screenshot 49](images/ss-49.png)

![Screenshot 50](images/ss-50.png)

![Screenshot 51](images/ss-51.png)

![Screenshot 52](images/ss-52.png)

![Screenshot 53](images/ss-53.png)

### Kotak Perintah C — Menjalankan Stack Monitoring

![Screenshot 54](images/ss-54.png)

![Screenshot 55](images/ss-55.png)

![Screenshot 56](images/ss-56.png)

![Screenshot 57](images/ss-57.png)

### Kotak Perintah D — Query PromQL Dasar

![Screenshot 58](images/ss-58.png)

![Screenshot 59](images/ss-59.png)

![Screenshot 60](images/ss-60.png)

![Screenshot 61](images/ss-61.png)

![Screenshot 62](images/ss-62.png)

![Screenshot 63](images/ss-63.png)

### Kotak Perintah E — Menguji Beban Container

![Screenshot 64](images/ss-64.png)

![Screenshot 65](images/ss-65.png)

![Screenshot 66](images/ss-66.png)

![Screenshot 67](images/ss-67.png)

![Screenshot 68](images/ss-68.png)

### Kotak Perintah F — Negative Test Target Down

![Screenshot 69](images/ss-69.png)

![Screenshot 70](images/ss-70.png)

![Screenshot 71](images/ss-71.png)

![Screenshot 72](images/ss-72.png)

### Kotak Perintah G — Clean up

![Screenshot 73](images/ss-73.png)

## Evaluasi

### 1. Mengapa Prometheus menggunakan *scrape model* (pull) dan bukan hanya *push model*?

Cara kerja *scrape* (pull) itu ibarat **guru yang mengabsen murid satu per satu**, sedangkan *push* ibarat semua murid berteriak melapor bersamaan ke guru. Prometheus memilih cara *pull* karena:

- **Server tidak mudah kewalahan:** Prometheus sendiri yang mengatur jadwal kapan ia mengambil data. Kalau ada banyak layanan yang lagi sibuk berat, layanan tersebut tidak akan membanjiri server Prometheus dengan kiriman data terus-menerus.

- **Langsung ketahuan kalau layanan mati:** Saat Prometheus "mengetuk pintu" alamat /metrics sebuah layanan dan tidak ada jawaban, Prometheus langsung tahu layanan itu sedang mati (up = 0). Kalau pakai sistem *push*, saat tidak ada laporan masuk, Prometheus bingung apakah layanan itu benar-benar mati atau memang sedang tidak ada aktivitas.

- **Aplikasi tetap ringan:** Aplikasi yang dipantau cukup menyediakan halaman data saja. Aplikasi tidak perlu repot menyimpan alamat server Prometheus atau membuat antrean data cadangan saat server monitoring sedang mati.

### 2. Apa dampak scrape_interval terlalu kecil terhadap *storage* dan *network*?

scrape_interval adalah jeda waktu pengambilan data (misalnya setiap 15 detik). Jika diatur terlalu cepat/kecil (misalnya setiap 1 detik):

- **Penyimpanan (*storage*) cepat penuh:** Catatan angka yang masuk ke database Prometheus jadi berlipat ganda dalam waktu singkat. Akibatnya, kapasitas hardisk/SSD cepat habis dan pemakaian RAM server ikut membengkak karena harus menampung terlalu banyak data baru.

- **Jaringan (*network*) jadi padat:** Prometheus jadi terlalu sering bolak-balik meminta data lewat jaringan. Jika container atau server yang dipantau jumlahnya banyak, lalu lintas jaringan internal bisa penuh, bahkan proses pengambilan data berisiko gagal (*timeout*) karena pengambilan pertama belum selesai sudah disusul jadwal pengambilan berikutnya.

### 3. Mengapa rate() diperlukan untuk *counter* seperti node_cpu_seconds_total?

Metrik bertipe *counter* cara kerjanya persis seperti **odometer (pengukur total jarak tempuh) pada motor atau mobil**—angkanya hanya terus bertambah naik dan tidak pernah turun.

- **Melihat kecepatan kerja, bukan total akumulasi:** Jika dibaca tanpa rate(), grafik akan selalu menanjak lurus seperti tangga, sehingga kita tidak bisa membedakan kapan CPU sedang santai dan kapan sedang bekerja keras. Fungsi rate() mengubah total angka tersebut menjadi **kecepatan kenaikan per detik** (ibarat melihat jarum *speedometer*).

- **Aman saat server di-restart:** Saat komputer atau container di-restart, angka *counter* akan kembali ke 0. Fungsi rate() secara otomatis mengenali kondisi reset tersebut sehingga hasil hitungannya tetap normal dan grafiknya tidak rusak.

### 4. Apa indikator awal sebuah container mengalami *memory pressure* (tekanan memori)?

*Memory pressure* terjadi saat jatah RAM milik container mulai sesak dan hampir habis. Tanda-tanda awalnya bisa dilihat dari tiga tahap berikut:

- **Memori aktif mendekati batas limit:** Di dalam RAM container ada memori sementara (*cache*) yang gampang dibuang kapan saja, dan ada memori aktif yang benar-benar sedang dipakai aplikasi (container_memory_working_set_bytes). Jika nilai memori aktif ini terus naik mendekati batas maksimal RAM container (misalnya sudah di atas 85–90%), itu tanda awal RAM mulai sesak.

- **Sistem mulai melambat (*Major Page Fault*):** Karena ruang RAM mulai sempit, sistem terpaksa meminjam ruang disk yang jauh lebih lambat untuk bongkar-pasang data (ditandai naiknya metrik pgmajfault). Pada tahap ini aplikasi biasanya mulai terasa lemot sebelum benar-benar mati.

- **Tahap akhir (*OOM / Out of Memory*):** Jika memori dibiarkan penuh sampai 100%, sistem operasi akan langsung mematikan paksa container tersebut (*OOM Killer*) agar tidak merusak sistem lain, lalu container akan mengalami *restart*.

### 5. Bagaimana cara menghubungkan *alert metrics* dengan pencarian *log*?

Metrik dan alert berfungsi memberi tahu **"ada masalah apa dan kapan terjadinya"** (gejala), sedangkan log memberi tahu **"kenapa masalah itu bisa terjadi"** (penyebab). Cara menyambungkan keduanya cukup dengan mencocokkan dua petunjuk utama:

1.  **Cocokkan waktunya (Kapan kejadiannya?):** Lihat jam berapa alert mulai aktif (firing), misalnya pukul 10:15. Buka menu pencarian log (**Grafana Explore**), lalu atur filter waktunya di sekitar jam kejadian tersebut (misalnya rentang pukul 10:10 sampai 10:20).

2.  **Cocokkan nama targetnya (Siapa yang bermasalah?):** Lihat identitas nama container yang tertera pada pesan alert. Gunakan nama container yang sama untuk menyaring data log pada database PostgreSQL Bab 6, sehingga yang tampil hanya catatan aktivitas dan pesan error milik container yang bermasalah pada jam tersebut.
