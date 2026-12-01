# TUGAS 04

## Praktikum Bab 4 & Peta Konsepnya

Matakuliah Workshop DevOps

Dosen Pengampu : Bapak Dr. Ferry Astika Saputra,ST, M.Sc

Oleh :

**Politeknik Elektronika Negeri Surabaya**

**Departemen Teknik Informatika dan Komputer**

**Program Studi Teknik Informatika**

## Praktikum 4

### 1. Direktori Kerja

![Screenshot 1](images/ss-01.png)

### 2. Sertifikat TLS Laboratorium

![Screenshot 2](images/ss-02.png)

### 3. File compose.yaml

![Screenshot 3](images/ss-03.png)

![Screenshot 4](images/ss-04.png)

### 4. File Nginx/conf/default.conf

![Screenshot 5](images/ss-05.png)

![Screenshot 6](images/ss-06.png)

### 5. File apache/sites/index.html

![Screenshot 7](images/ss-07.png)

![Screenshot 8](images/ss-08.png)

### 6. File app/requirements.txt

![Screenshot 9](images/ss-09.png)

![Screenshot 10](images/ss-10.png)

### 7. File app/app.py

![Screenshot 11](images/ss-11.png)

![Screenshot 12](images/ss-12.png)

### 8. File app/Dockerfile

![Screenshot 13](images/ss-13.png)

![Screenshot 14](images/ss-14.png)

### 9. Validasi

![Screenshot 15](images/ss-15.png)

![Screenshot 16](images/ss-16.png)

![Screenshot 17](images/ss-17.png)

### 10. Build dan Menjalankan Stack

![Screenshot 18](images/ss-18.png)

![Screenshot 19](images/ss-19.png)

![Screenshot 20](images/ss-20.png)

![Screenshot 21](images/ss-21.png)

### 11. Pengujian Cepat

**HTTP harus redirect ke HTTPS**

![Screenshot 22](images/ss-22.png)

**Halaman Apache melalui Nginx**

![Screenshot 23](images/ss-23.png)

**Flask API melalui Nginx**

![Screenshot 24](images/ss-24.png)

**Health endpoint Flask**

![Screenshot 25](images/ss-25.png)

**Informasi TLS**

![Screenshot 26](images/ss-26.png)

### 12. Pemeriksaan Isolasi

![Screenshot 27](images/ss-27.png)

![Screenshot 28](images/ss-28.png)

![Screenshot 29](images/ss-29.png)

![Screenshot 30](images/ss-30.png)

### 13. Log

![Screenshot 31](images/ss-31.png)

![Screenshot 32](images/ss-32.png)

![Screenshot 33](images/ss-33.png)

![Screenshot 34](images/ss-34.png)

![Screenshot 35](images/ss-35.png)

### 15. Cleanup

![Screenshot 36](images/ss-36.png)

**Beserta image local yang dihapus**

![Screenshot 37](images/ss-37.png)

## Checklist Pass

- [x] docker compose config tidak menghasilkan galat: Pada bagian "9. Validasi", perintah docker compose config berhasil menampilkan struktur konfigurasi YAML tanpa ada pesan error.

- [x] flask-app berstatus healthy: Pada bagian "10. Build dan Menjalankan Stack", hasil output dari docker compose ps dengan jelas menampilkan status Up 2 minutes (healthy) untuk service flask-app.

- [x] HTTP port 8080 menghasilkan redirect 301: Pada bagian "11. Pengujian Cepat", eksekusi curl -I http://localhost:8080/ berhasil mendapatkan respons HTTP/1.1 301 Moved Permanently.

- [x] HTTPS port 8443 menampilkan halaman Apache: Pada pengujian curl -k -i https://localhost:8443/, respons menampilkan status 200 OK beserta kode HTML yang berisi <h1>Apache di Belakang Nginx</h1>.

- [x] /api/ menghasilkan JSON Flask: Pengujian ke endpoint https://localhost:8443/api/ berhasil mengembalikan respons berformat JSON yang berisi pesan "API Bab 4 berhasil diakses melalui Nginx".

- [x] TLS 1.2 atau TLS 1.3 berhasil dinegosiasikan: Pada bagian "Informasi TLS", output dari perintah openssl s_client menunjukkan bahwa Protocol version: TLSv1.3 dan Negotiated TLS1.3 group berhasil digunakan.

- [x] Apache dan Flask tidak memiliki published port: Pada bagian "12. Pemeriksaan Isolasi" (melalui docker compose ps), terlihat bahwa service apache-web (port 80/tcp) dan flask-app (port 5000/tcp) hanya bersifat internal, sedangkan published port ke host hanya dimiliki oleh service proxy.

- [x] Request tercatat pada access log Nginx: Pada bagian "13. Log", perintah tail -n 20 logs/nginx/access.log menampilkan daftar request yang berhasil tercatat oleh Nginx, seperti request ke /, /api/, dan /api/health.

## Peta Konsep

![Screenshot 38](images/ss-38.png)

## Penjelasan Peta Konsep

Berdasarkan teks tersebut, arsitektur web service dalam *container* dibangun di atas enam pilar utama:

**1. Dasar Web Server Container**

- Penggunaan *container* membuat konfigurasi aplikasi menjadi lebih portabel dan *repeatable*.

- Terdapat perbedaan arsitektur mendasar antara Apache (berbasis proses/thread per *request*, digunakan untuk *virtual host* dan kompatibilitas .htaccess) dengan Nginx (bersifat *event-driven asynchronous*, digunakan untuk *reverse proxy* dan terminasi TLS).

- *Reverse proxy* berfungsi untuk memisahkan *interface* publik dari *backend* internal.

**2. Web Service sebagai Boundary Aplikasi**

- *Web service* adalah titik pertemuan antara *client*, jaringan, dan logika aplikasi.

- *Reverse proxy* bertugas menerapkan kebijakan di lapisan depan (seperti terminasi TLS, pencatatan akses, dan pembatasan ukuran *request*).

- Meskipun menggunakan proksi, kontrol keamanan inti seperti validasi input dan autentikasi tetap harus berada di aplikasi *backend*.

- Terdapat pemisahan akses: hanya *reverse proxy* yang boleh memiliki *published port* ke *host*, sedangkan *backend* (seperti *database*) harus diisolasi di dalam *network* privat.

**3. HTTP, Routing, dan Header Terpercaya**

- *Reverse proxy* meneruskan informasi *client* menggunakan *header* (X-Forwarded-For, X-Forwarded-Proto, Host) yang hanya bisa dipercaya jika *request* terbukti datang dari proksi yang sah untuk menghindari manipulasi *header* oleh penyerang.

- Aturan *routing* tidak boleh longgar agar tidak membuka akses ke rute internal atau administratif.

- Sistem harus dirancang agar gagal secara terkendali apabila menerima rute yang tidak dikenal atau metode yang tidak didukung.

**4. TLS dan Siklus Hidup Sertifikat**

- Terminasi TLS dipusatkan pada *reverse proxy*.

- Sertifikat *self-signed* hanya digunakan untuk laboratorium, sedangkan di lingkungan produksi wajib menggunakan *Certificate Authority* (CA) terpercaya dan otomatisasi pembaruan.

- *Private key* dilarang keras dimasukkan ke dalam *image* atau repositori; kuncinya harus dipasang saat *runtime* sebagai *secret* atau *mount read-only*.

**5. Availability, Health Check, dan Failure Mode**

- *Reverse proxy* harus mengatur batas *timeout* yang tepat; tidak terlalu panjang agar tidak menguras *resource*, dan tidak terlalu pendek agar tidak menolak *request* valid.

- Status keandalan dibagi dua: *liveness* (proses aplikasi masih hidup) dan *readiness* (layanan sudah siap menerima trafik dan dependensi kritisnya terpenuhi).

- Log (baik akses maupun *error*) berfungsi sebagai *evidence* (bukti) dengan *timestamp* yang konsisten, namun tidak boleh merekam data rahasia (*secret*) atau data pribadi.

**6. Implikasi Rekayasa dan Tata Kelola Perubahan (DevSecOps)**

- Konfigurasi proksi harus diperlakukan sebagai kode yang melalui proses *review*, uji sintaks, dan pencatatan versi.

- Terdapat kolaborasi tanggung jawab DevSecOps: Developer (menentukan rute dan *header*), Platform (menjaga ketersediaan dan *deployment*), dan Keamanan (menentukan standar TLS dan *logging*).

- Pengujian penerimaan (*acceptance test*) dan pengujian regresi wajib diulang setiap kali ada perubahan dependensi atau *base image* untuk memastikan tidak ada perubahan perilaku HTTP yang tidak disengaja.
