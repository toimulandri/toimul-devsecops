# TUGAS 02

## Bab 2 — Konsep Container dan Instalasi Docker

Matakuliah Workshop DevOps

Dosen Pengampu : Bapak Dr. Ferry Astika Saputra,ST, M.Sc

Oleh :

**Politeknik Elektronika Negeri Surabaya**

**Departemen Teknik Informatika dan Komputer**

**Program Studi Teknik Informatika**

---

## Langkah Praktikum Exploratif

### 1. Instalasi docker engine ubuntu

#### 1.1. Pembaruan Repository Package

![Screenshot 1](images/ss-01.png)

#### 1.2. Instalasi Dependensi Dasar

![Screenshot 2](images/ss-02.png)

#### 1.3. Konfigurasi GPG Key & Repository Resmi Docker

![Screenshot 3](images/ss-03.png)

#### 1.4. Update Indeks Paket: untuk memuat paket dari repository Docker yang baru ditambahkan

![Screenshot 4](images/ss-04.png)

#### 1.5. Instalasi Docker Engine & Plugin

![Screenshot 5](images/ss-05.png)

#### 1.6. Konfigurasi Hak Akses User Non-Root

![Screenshot 6](images/ss-06.png)

#### 1.7. Pengujian Container Pertama

![Screenshot 7](images/ss-07.png)

### 2. Container Nginx dan Ubuntu Interaktif

#### 2.1. Penarikan Image Nginx

![Screenshot 8](images/ss-08.png)

#### 2.2. Menjalankan Container Web Public

![Screenshot 9](images/ss-09.png)

#### 2.3. Inspeksi Log Container

![Screenshot 10](images/ss-10.png)

#### 2.4. Uji Akses Service

![Screenshot 11](images/ss-11.png)

#### 2.5. Eksplorasi Container Ubuntu Interaktif

![Screenshot 12](images/ss-12.png)

#### 2.6. Pembersihan Resource

![Screenshot 13](images/ss-13.png)

### 3. Dockerfile custom web statis

#### 3.1. Persiapan Workspace & Web Content

![Screenshot 14](images/ss-14.png)

#### 3.2. Penulisan Dockerfile

![Screenshot 15](images/ss-15.png)

#### 3.3. Proses Build Image

![Screenshot 16](images/ss-16.png)

#### 3.4. Deployment & Uji Coba Image Custom

![Screenshot 17](images/ss-17.png)

### 4. Troubleshooting & analisis hasil

#### 4.1 Pemeriksaan Container Berjalan

(`docker ps`): Terlihat hanya container `pens-app` yang berjalan pada port `0.0.0.0:9090->80/tcp`.

![Screenshot 18](images/ss-18.png)

#### 4.2 Pemeriksaan Log Application

(`docker logs --tail 100 pens-app`): Log Nginx menunjukkan status **ready for start up** dan worker process berjalan normal tanpa error.

![Screenshot 19](images/ss-19.png)

#### 4.3 Analisis Kegagalan Koneksi (`curl -v http://localhost:8080`)

**Gejala**: Terjadi error `curl: (7) Failed to connect to localhost port 8080: Connection refused`. **Diagnosis**: Kegagalan ini bukan disebabkan oleh kerusakan Docker Engine, melainkan karena container `web-public` yang sebelumnya menggunakan port 8080 telah dihapus pada langkah 2.6 (`docker rm -f web-public ubuntu-test`). Service yang aktif saat ini berada di port 9090 (`pens-app`).

![Screenshot 20](images/ss-20.png)

#### 4.4 Inspeksi Network & Runtime

(`docker network ls`, `docker inspect`): Driver jaringan berada pada mode `bridge` standar dan status `pens-app` menunjukkan `"Status": "running"`, `"ExitCode": 0`.

![Screenshot 21](images/ss-21.png)

---

## Analisis Wajib

### 1. Analisis Wajib

Masalah yang Muncul: Permintaan HTTP ke http://localhost:8080 mengalami kegagalan koneksi dengan pesan kesalahan curl: (7) Failed to connect to localhost port 8080

**Diagnosis:**

1)  Memeriksa daftar container aktif dengan docker ps, ditemukan bahwa container web-public telah dihapus pada langkah pembersihan *docker rm -f* .

2)  Container yang sedang berjalan saat ini adalah pens-app yang dipetakan ke port 9090

Kegagalan koneksi ke port 8080 terjadi karena tidak ada service/container yang mendengarkan pada port tersebut, sehingga permintaan harus diarahkan ke port 9090.

### 2. Resiko keamanan dan operasional

**Resiko keamanan:**

Menambahkan user toimul ke grup docker, memberikan akses penuh ke socket Docker Daemon. User non-root tersebut dapat mengeksekusi container dengan bind mount ke sistem file host dan memperoleh hak akses root penuh pada sistem host.

**Risiko Operasional:**

Menjalankan container dengan perintah docker run manual tanpa batas memori/CPU (resource limits) berpotensi menyebabkan satu container mengonsumsi seluruh sumber daya host (noisy neighbor problem).

### 3. Rekomendasi Perbaikan

1)  **Implementasi Rootless Docker Mode**: Menjalankan Docker Daemon dalam mode *rootless* untuk mencegah eskalasi akses ke host jika terjadi *container breakout*.

2)  **Konfigurasi Non-Root User pada Dockerfile**: Mengubah Dockerfile agar tidak menggunakan user root saat menjalankan Nginx, dengan menambahkan direktif USER nginx atau *unprivileged user*.

3)  **Penerapan Tagging & SHA-256 Digest**: Mengikat image dasar dengan *digest SHA-256* alih-alih hanya nama tag versi untuk menjamin imutabilitas dan *reproducibility* build.
