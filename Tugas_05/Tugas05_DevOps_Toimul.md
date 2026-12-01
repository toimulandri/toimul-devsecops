# TUGAS 05

## Praktikum Bab 5

Matakuliah Workshop DevOps

Dosen Pengampu : Bapak Dr. Ferry Astika Saputra,ST, M.Sc

Oleh :

**Politeknik Elektronika Negeri Surabaya**

**Departemen Teknik Informatika dan Komputer**

**Program Studi Teknik Informatika**

## Praktikum Devsecops 5

### Kotak Perintah A – Menyiapkan Direktori Bab 5

![Screenshot 1](images/ss-01.png)

### Script 1 -file .env.example

![Screenshot 2](images/ss-02.png)

![Screenshot 3](images/ss-03.png)

![Screenshot 4](images/ss-04.png)

### Script 2- file .gitignore

![Screenshot 5](images/ss-05.png)

![Screenshot 6](images/ss-06.png)

### Script 3- file compose.yaml

![Screenshot 7](images/ss-07.png)

![Screenshot 8](images/ss-08.png)

### Script 4- file init/01-schema.sql

![Screenshot 9](images/ss-09.png)

![Screenshot 10](images/ss-10.png)

### Script 5- file pgadmin/servers.json

![Screenshot 11](images/ss-11.png)

![Screenshot 12](images/ss-12.png)

### Script 6- file script/backup.sh

![Screenshot 13](images/ss-13.png)

![Screenshot 14](images/ss-14.png)

### Script 7- file scripts/restore-test.sh

![Screenshot 15](images/ss-15.png)

![Screenshot 16](images/ss-16.png)

![Screenshot 17](images/ss-17.png)

### Perintah B – Permission dan Validasi File

![Screenshot 18](images/ss-18.png)

![Screenshot 19](images/ss-19.png)

![Screenshot 20](images/ss-20.png)

### Perintah C – Menjalankan Stack

![Screenshot 21](images/ss-21.png)

![Screenshot 22](images/ss-22.png)

![Screenshot 23](images/ss-23.png)

Catatan: Sebelumnya localhost:5050 tidak dapat diakses, lalu dilakukan perubahan pada email di .env. .local diganti .com baru bisa diakses.

![Screenshot 24](images/ss-24.png)

Setelah login menggunakan email & pass default dari file .env

![Screenshot 25](images/ss-25.png)

### Perintah D – Menguji Schema dan Data Awal

![Screenshot 26](images/ss-26.png)

![Screenshot 27](images/ss-27.png)

### Perintah E – Menguji Persistensi Volume

![Screenshot 28](images/ss-28.png)

![Screenshot 29](images/ss-29.png)

### Perintah F – Backup

Pada perintah ini ada perbaikan dan penyesuaian kerana adanya bug atau error

![Screenshot 30](images/ss-30.png)

![Screenshot 31](images/ss-31.png)

![Screenshot 32](images/ss-32.png)

![Screenshot 33](images/ss-33.png)

### Perintah G – Restore Test

Ada error

![Screenshot 34](images/ss-34.png)

Perbaikan

![Screenshot 35](images/ss-35.png)

![Screenshot 36](images/ss-36.png)

![Screenshot 37](images/ss-37.png)

### Perintah H – Monitoring Dasar

![Screenshot 38](images/ss-38.png)

![Screenshot 39](images/ss-39.png)

![Screenshot 40](images/ss-40.png)

![Screenshot 41](images/ss-41.png)

### Perintah I – Cleanup Aman

![Screenshot 42](images/ss-42.png)

## Checklist Pass

[x] docker compose config tidak menghasilkan galat.

*SS ke-2 Perintah B*

[x] PostgreSQL berstatus healthy.

*SS ke-1 Perintah C*

[x] Tabel students dan data awal tersedia.

*SS ke-1 dan ke-2 dari Perintah D*

[x] pgAdmin dapat terhubung menggunakan hostname postgres-db.

*SS ke-2 Script 5 & SS ke-2 Perintah C*

[x] Data tetap tersedia setelah docker compose down dan up.

*SS ke-2 Perintah E*

[x] Backup dump berukuran lebih dari nol.

*SS ke-3 Perintah F*

[x] Checksum backup valid.

*SS ke-4 Perintah F*

[x] Restore berhasil pada database labdb_restore_test.

*SS ke-1 Perintah G*

[x] Jumlah dan isi record hasil restore sesuai database sumber.

*SS ke-2 pada Perbaikan di Perintah G*

[x] Credential dan dump tidak masuk repository Git.

*SS ke-2 Script 2*

## Evaluasi Mandiri

1.  Mengapa init script tidak dijalankan ulang saat volume lama masih ada?

> Docker image PostgreSQL dirancang hanya mengeksekusi script di /docker-entrypoint-initdb.d/ saat direktori data PostgreSQL masih kosong. Jika volume lama sudah ada, PostgreSQL melihat data atau database sudah terinisialisasi dan langsung melewatinya untuk mencegah penimpaan data.

2.  Apa risiko menaruh password database pada docker-compose.yml?

> File docker-compose.yml umumnya di-commit ke dalam repositori Git. Jika password ditulis langsung di file tersebut, credential sensitif dapat terbaca oleh pihak lain. Praktikum ini mengatasinya dengan memisahkan kredensial ke file .env dan menyembunyikannya via .gitignore.

3.  Bagaimana cara membuktikan backup dapat dipulihkan?

> Dengan menjalankan pengujian restore ke database pengujian terpisah (labdb_restore_test), lalu melakukan query untuk memastikan jumlah dan isi record pada database hasil restore identik dengan database sumber.

4.  Apa bedanya logical backup pg_dump dan backup filesystem volume mentah?

> *Logical Backup (pg_dump):* Mengekstrak data menjadi perintah SQL atau skema. Berukuran lebih kecil, lebih fleksibel untuk di-restore ke versi PostgreSQL atau arsitektur berbeda, namun butuh waktu eksekusi saat pembuatan dan pemulihan.
>
> *Filesystem Volume Backup:* Mengopi langsung folder data fisik PostgreSQL . Pemulihannya sangat cepat, tetapi ukurannya besar, harus di-restore ke versi PostgreSQL yang sama persis, dan berisiko korupsi jika diambil saat database sedang aktif menulis.

5.  Apa dampak docker compose down -v terhadap database?

> Opsi -v (volumes) akan menghapus secara permanen named volume yang terhubung (bab-5_pg-data), sehingga seluruh data PostgreSQL di dalamnya akan hilang total. Jika ingin data tetap aman (persistent), gunakan perintah docker compose down tanpa opsi -v.
