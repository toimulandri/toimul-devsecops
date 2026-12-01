# TUGAS 04

## Praktikum BAB 4 & Peta Konsepnya

Matakuliah Workshop DevOps

Dosen Pengampu : Bapak Dr. Ferry Astika Saputra,ST, M.Sc

Oleh :

**Politeknik Elektronika Negeri Surabaya**

**Departemen Teknik Informatika dan Komputer**

**Program Studi Teknik Informatika**

## Langkah 1: Buat Direktori dan Struktur Proyek

1.1

![Screenshot 1](images/ss-01.png)

## Langkah 2: Buat Komponen Application (Flask App)

#### 2.1 app/requirements.txt

![Screenshot 2](images/ss-02.png)

#### 2.2 app/app.py

![Screenshot 3](images/ss-03.png)

#### 2.3 app/Dockerfile

![Screenshot 4](images/ss-04.png)

#### 2.4 Verifikasi

![Screenshot 5](images/ss-05.png)

## Langkah 3: Buat Konfigurasi Nginx dan HTML

#### 3.1 nginx.conf

![Screenshot 6](images/ss-06.png)

#### 3.2 html/index.html

![Screenshot 7](images/ss-07.png)

#### 3.3 Verifikasi

![Screenshot 8](images/ss-08.png)

## Langkah 4: Buat File docker-compose.yml

#### 4.1 Membuat file compose

![Screenshot 9](images/ss-09.png)

![Screenshot 10](images/ss-10.png)

#### 4.2 Verifikasi: menjalankan docker compose config

![Screenshot 11](images/ss-11.png)

![Screenshot 12](images/ss-12.png)

![Screenshot 13](images/ss-13.png)

## Langkah 5: Jalankan dan Verifikasi Stack Multi-Container

#### 5.1 Menjalankan Compose stack di background

![Screenshot 14](images/ss-14.png)

**5.2** Tunggu beberapa detik (healthcheck PostgreSQL akan memverifikasi kesiapan DB), lalu periksa status service dan pastikan Pastikan kontainer db berstatus healthy, serta web dan app berstatus running.

![Screenshot 15](images/ss-15.png)

**5.3** Verifikasi Web Static (Nginx): Output harus menampilkan tag *<h1>Welcome to Nginx-Flask-Postgres Toi App</h1>*

![Screenshot 16](images/ss-16.png)

**5.4** Verifikasi API Connection (Nginx -> Flask -> PostgreSQL): Output harus mengembalikan balasan JSON dengan status success dan rincian db_version PostgreSQL 16.

![Screenshot 17](images/ss-17.png)

## Langkah 6 Kesimpulan

Praktikum ini berhasil membuktikan bagaimana **Docker Compose** menyatukan dan mengorkestrasi tiga komponen utama aplikasi web (*Nginx, Flask, PostgreSQL*) ke dalam satu ekosistem yang terisolasi dan dapat diandalkan:

1.  **Segmentasi Jaringan (Network Isolation)**

    - **Network Frontend:** Menghubungkan Nginx dan Flask. Nginx bertindak sebagai satu-satunya pintu masuk (*reverse proxy*) yang mengekspos port ke host (8080:80).

    - **Network Backend:** Menghubungkan Flask dan PostgreSQL. Database dibuat sepenuhnya privat tanpa memublikasikan port ke host, sehingga terlindungi dari akses luar.

2.  **Resolusi DNS Internal**

    - Antar-container saling berkomunikasi menggunakan nama service (misalnya, Flask menghubungi db dan Nginx meneruskan request ke app:5000) tanpa perlu bergantung pada alamat IP dinamis.

3.  **Orkestrasi dan Healthcheck**

    - Penggunaan depends_on yang dikombinasikan dengan condition: service_healthy memastikan Flask tidak akan dinyalakan sebelum PostgreSQL benar-benar siap menerima koneksi.

4.  **Persistensi Data**

    - Menggunakan *Named Volume* (pg-data) untuk PostgreSQL sehingga data database tetap aman dan tidak hilang meskipun container dihentikan atau dihapus.
