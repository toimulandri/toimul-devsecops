# TUGAS 06

## Praktikum Bab 6

Matakuliah Workshop DevOps

Dosen Pengampu : Bapak Dr. Ferry Astika Saputra,ST, M.Sc

Oleh :

**Politeknik Elektronika Negeri Surabaya**

**Departemen Teknik Informatika dan Komputer**

**Program Studi Teknik Informatika**

### Kotak Perintah A – Menyiapkan Directory Bab 6

![Screenshot 1](images/ss-01.png)

### Kotak Script 1 – File .env.example

![Screenshot 2](images/ss-02.png)

![Screenshot 3](images/ss-03.png)

![Screenshot 4](images/ss-04.png)

### Kotak Script 2 – File .gitignore

![Screenshot 5](images/ss-05.png)

![Screenshot 6](images/ss-06.png)

### Kotak Script 3 – File compose.yaml

![Screenshot 7](images/ss-07.png)

![Screenshot 8](images/ss-08.png)

![Screenshot 9](images/ss-09.png)

![Screenshot 10](images/ss-10.png)

![Screenshot 11](images/ss-11.png)

![Screenshot 12](images/ss-12.png)

![Screenshot 13](images/ss-13.png)

### Kotak Script 4 – File init/01-init-logging.sh

![Screenshot 14](images/ss-14.png)

![Screenshot 15](images/ss-15.png)

![Screenshot 16](images/ss-16.png)

![Screenshot 17](images/ss-17.png)

![Screenshot 18](images/ss-18.png)

### Kotak Script 5 – File fluent-bit/fluent-bit.conf

![Screenshot 19](images/ss-19.png)

![Screenshot 20](images/ss-20.png)

![Screenshot 21](images/ss-21.png)

### Kotak Script 6 – File queries/analysis.sql

![Screenshot 22](images/ss-22.png)

![Screenshot 23](images/ss-23.png)

![Screenshot 24](images/ss-24.png)

![Screenshot 25](images/ss-25.png)

### Kotak Script 7 – File scripts/generate-logs.sh

![Screenshot 26](images/ss-26.png)

![Screenshot 27](images/ss-27.png)

![Screenshot 28](images/ss-28.png)

### Kotak Script 8 – File scripts/test-buffering.sh

![Screenshot 29](images/ss-29.png)

![Screenshot 30](images/ss-30.png)

![Screenshot 31](images/ss-31.png)

![Screenshot 32](images/ss-32.png)

### Kotak Perintah B – Memberi Izin Eksekusi dan Memvalidasi Berkas

![Screenshot 33](images/ss-33.png)

Validasi konfigurasi Fluent Bit tanpa menjalankan seluruh stack

![Screenshot 34](images/ss-34.png)

![Screenshot 35](images/ss-35.png)

### Kotak Perintah C – Menjalankan pipeline dan Menghasilkan Log

![Screenshot 36](images/ss-36.png)

### Kotak Perintah D – Memeriksa Monitoring Fluent Bit

![Screenshot 37](images/ss-37.png)

![Screenshot 38](images/ss-38.png)

### Kotak Perintah E – Memverifikasi Record PostgreSQl

![Screenshot 39](images/ss-39.png)

![Screenshot 40](images/ss-40.png)

Pemerikasaan ringkas terhadap view 

![Screenshot 41](images/ss-41.png)

![Screenshot 42](images/ss-42.png)

### Kotak F – Menguji Buffering dan Pemulihan

![Screenshot 43](images/ss-43.png)

Selama PostgreSQL berhenti, perhatikan retry Fluent Bit dan kondisi buffer

![Screenshot 44](images/ss-44.png)

![Screenshot 45](images/ss-45.png)

![Screenshot 46](images/ss-46.png)

![Screenshot 47](images/ss-47.png)

?? lalu diganti dengan docker volume ls

![Screenshot 48](images/ss-48.png)

Verifikasi tipe data dapat dilakukan dengan: 

![Screenshot 49](images/ss-49.png)

### Kotak Perintah G - Cleanup

![Screenshot 50](images/ss-50.png)

## Pengerjaan Evaluasi dan Latihan Mandiri

### 1. Risiko kehilangan log kalau Fluent Bit mati/tidak tersedia

- **Antrean Docker Cepat Penuh:** Docker bakal menampung sementara log aplikasi di memori (*buffer*). Tapi karena kapasitasnya sangat terbatas, begitu memorinya penuh, log-log baru berikutnya akan langsung dibuang (*dropped*).

- **Titik Buta Monitoring (*Observability Gap*):** Selama Fluent Bit mati, log tidak akan tersimpan ke database. Kamu bakal kehilangan jejak dan histori aktivitas aplikasi pada rentang waktu tersebut.

- **Pencegahan di Lab:** Di praktikum ini, Fluent Bit sudah dipasangi *disk buffer* (flb-storage). Jadi kalau databasenya yang mati sementara, log-nya tetap aman tersimpan di disk Fluent Bit dan tidak bakal hilang.

### 2. Alasan *structured logging* (JSON) lebih gampang dianalisis dibanding teks biasa (*plain text*)

- **Data Rapi Berdasarkan Kunci (*Key-Value*):** Log berbentuk JSON seperti {"severity":"ERROR", "service":"auth"} langsung terpisah menurut kategorinya.

- **Query Database Lebih Cepat:** PostgreSQL bisa langsung mengambil field tertentu menggunakan operator bawaan ->> tanpa perlu melakukan *search* teks berat menggunakan Regex.

- **Bisa Pakai Indeks Khusus:** Struktur data JSONB di PostgreSQL mendukung indeks GIN (idx_fb_data), yang membuat pencarian kata atau filter data jadi sangat cepat.

### 3. Kapan PostgreSQL sudah tidak cocok lagi dipakai buat penyimpanan log utama?

- **Volume Log Sangat Masif (Terabyte/Hari):** Penulisan log yang terlalu tinggi membuat PostgreSQL kelelahan karena harus memperbarui indeks (*B-Tree* dan *GIN*) di setiap baris log baru.

- **Database Membengkak (*Table Bloat*):** Proses hapus-menghapus log lama (*retention cleanup*) di tabel yang sangat besar bakal membuat ukuran database membengkak dan membebankan disk I/O.

- **Sudah Butuh *Dedicated Storage*:** Kalau sudah skala produksi besar, sistem lebih cocok beralih ke engine khusus penyimpanan log seperti **ClickHouse**, **Grafana Loki**, atau **Elasticsearch** yang ukuran kompresinya jauh lebih hemat.

### 4. Perbedaan log untuk *Observability* vs log untuk *Forensik*

| **Pembeda**          | **Log Observability**                                                   | **Log Forensik (Keamanan/Audit)**                                                                       |
|----------------------|-------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| **Fokus Utama**      | Memantau kesehatan sistem, performa, dan mendeteksi error secara cepat. | Membuktikan *siapa* melakukan *apa*, *kapan*, dan *di mana* untuk kebutuhan investigasi/keamanan.       |
| **Toleransi Data**   | Log boleh diambil sampelnya (*sampling*) atau dibuang jika disk penuh.  | Data wajib 100% utuh (*zero data loss*), tidak boleh ada yang terlewat atau dimanipulasi.               |
| **Akses & Keamanan** | Biasa diakses tim pengembang (*developer*) untuk perbaikan bug.         | Diisi akses *read-only* yang sangat ketat dan catatannya tidak boleh bisa diubah/dihapus (*immutable*). |

### 5. Query SQL jumlah log per menit dalam 10 menit terakhir

```sql
SELECT
  date_trunc('minute', time) AS menit,
  count(*) AS total_log
FROM logs.fluentbit
WHERE time >= NOW() - INTERVAL '10 minutes'
GROUP BY menit
ORDER BY menit DESC;
```

**Penjelasan Singkat:**

- date_trunc('minute', time) berfungsi membulatkan waktu log ke menit terdekat.

- WHERE time >= NOW() - INTERVAL '10 minutes' membatasi pencarian hanya pada kurun waktu 10 menit terakhir saja.

- GROUP BY menit mengelompokkan dan menghitung total baris log di tiap-tiap menit tersebut.
