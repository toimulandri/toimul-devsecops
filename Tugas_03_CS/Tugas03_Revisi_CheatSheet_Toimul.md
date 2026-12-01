# TUGAS 03 REVISI

## CheatSheet Bab 3

Matakuliah Workshop DevOps

Dosen Pengampu : Bapak Dr. Ferry Astika Saputra,ST, M.Sc

Oleh :

**Politeknik Elektronika Negeri Surabaya**

**Departemen Teknik Informatika dan Komputer**

**Program Studi Teknik Informatika**

### 1. Membuat directory praktikum

![Screenshot 1](images/ss-01.png)

### 2. Menulis compose.yaml

![Screenshot 2](images/ss-02.png)

![Screenshot 3](images/ss-03.png)

### 3. Membuat aplikasi flask

![Screenshot 4](images/ss-04.png)

![Screenshot 5](images/ss-05.png)

![Screenshot 6](images/ss-06.png)

![Screenshot 7](images/ss-07.png)

### 4. Membuat Dockerfile aplikasi

![Screenshot 8](images/ss-08.png)

![Screenshot 9](images/ss-09.png)

### 5. Membuat konfigurasi Nginx

![Screenshot 10](images/ss-10.png)

![Screenshot 11](images/ss-11.png)

### 6. Membuat halaman statis optional

![Screenshot 12](images/ss-12.png)

![Screenshot 13](images/ss-13.png)

#### 7.1. Memvalidasi Compose

![Screenshot 14](images/ss-14.png)

#### 7.2. Memeriksa service yang akan dibuat

![Screenshot 15](images/ss-15.png)

#### 8.1. Menjalankan stack

![Screenshot 16](images/ss-16.png)

![Screenshot 17](images/ss-17.png)

#### 8.2. Periksa status

![Screenshot 18](images/ss-18.png)

### 9. Menguji aplikasi

#### 9.1. Via curl

![Screenshot 19](images/ss-19.png)

#### 9.2. Via browser

![Screenshot 20](images/ss-20.png)

#### 9.3. Uji health endpoint

![Screenshot 21](images/ss-21.png)

#### 9.4. Uji halaman statis

![Screenshot 22](images/ss-22.png)

#### 10.1. Memeriksa log

![Screenshot 23](images/ss-23.png)

#### 10.2. docker compose logs -f => memeriksa log secara real-time

#### 10.3. Memeriksa log tertentu

- docker compose logs app

- docker compose logs db

- docker compose logs web

### 11. Menghentikan lingkungan

#### 11.1. Menghapus data container dan network, tetapi masih mempertahankan data postgreSql

![Screenshot 24](images/ss-24.png)

#### 11.2. Menghapus container, network, sekaligus volume PostgreSQL

> docker compose down -v
