**TUGAS 09**

**Praktikum Bab 9**

Matakuliah Workshop DevOps

Dosen Pengampu : Bapak Dr.Ferry Astika Saputra,ST, M.Sc

Oleh : Toimul (3126640021)

**Politeknik Elektronika Negeri Surabaya**  
**Departemen Teknik Informatika dan Komputer**  
**Program Studi Teknik Informatika**

---

## Kotak Perintah A — Menyiapkan Direktori Bab 9

![Gambar 2](images/image2.png)

## Kotak Script 1 — File .env.example

![Gambar 3](images/image3.png)

![Gambar 4](images/image4.png)

## Kotak Script 2 — File .gitignore

![Gambar 5](images/image5.png)

![Gambar 6](images/image6.png)

Membuat placeholder agar direktori laporan tetap dapat dilacak tanpa memasukkan evidence sensitif.

![Gambar 7](images/image7.png)

## Kotak Script 3 — File .dockerignore

![Gambar 8](images/image8.png)

![Gambar 9](images/image9.png)

## Kotak Script 4 — File realm/devsecops-lab-realm.json

![Gambar 10](images/image10.png)

![Gambar 11](images/image11.png)

![Gambar 12](images/image12.png)

![Gambar 13](images/image13.png)

![Gambar 14](images/image14.png)

## Kotak Script 5 — File app/requirements.txt

![Gambar 15](images/image15.png)

![Gambar 16](images/image16.png)

## Kotak Script 6 — File app/app.py

![Gambar 17](images/image17.png)

![Gambar 18](images/image18.png)

![Gambar 19](images/image19.png)

![Gambar 20](images/image20.png)

![Gambar 19](images/image19.png)

![Gambar 21](images/image21.png)

![Gambar 22](images/image22.png)

## Kotak Script 7 — File app/Dockerfile

![Gambar 23](images/image23.png)

![Gambar 24](images/image24.png)

## Kotak Script 8 — File compose.yaml

![Gambar 25](images/image25.png)

![Gambar 26](images/image26.png)

![Gambar 27](images/image27.png)

![Gambar 28](images/image28.png)

## Kotak Script 9 — File scripts/generate-env.sh

![Gambar 29](images/image29.png)

![Gambar 30](images/image30.png)

## Kotak Script 10 — File scripts/validate-lab.sh

![Gambar 31](images/image31.png)

![Gambar 32](images/image32.png)

![Gambar 33](images/image33.png)

## Kotak Script 11 — File scripts/negative-tests.sh

![Gambar 34](images/image34.png)

![Gambar 35](images/image35.png)

![Gambar 36](images/image36.png)

## Kotak Script 12 — File scripts/collect-evidence.sh

![Gambar 37](images/image37.png)

![Gambar 38](images/image38.png)

## Kotak Perintah B — Memberikan Izin Eksekusi dan Membuat .env

![Gambar 39](images/image39.png)

## Kotak Perintah C — Validasi Statis

![Gambar 40](images/image40.png)

## Kotak Perintah D — Build dan Menjalankan Laboratorium

![Gambar 41](images/image41.png)

![Gambar 42](images/image42.png)

![Gambar 43](images/image43.png)

![Gambar 44](images/image44.png)

![Gambar 45](images/image45.png)

![Gambar 46](images/image46.png)

![Gambar 47](images/image47.png)

Tunggu sampai endpoint readiness dan aplikasi memberikan respons sukses. 

![Gambar 48](images/image48.png)

![Gambar 49](images/image49.png)

![Gambar 50](images/image50.png)

![Gambar 51](images/image51.png)

## Kotak Perintah E — Menguji Login dan RBAC

![Gambar 52](images/image52.png)

![Gambar 53](images/image53.png)

![Gambar 54](images/image54.png)

![Gambar 55](images/image55.png)

![Gambar 56](images/image56.png)

![Gambar 57](images/image57.png)

![Gambar 58](images/image58.png)

![Gambar 59](images/image59.png)

![Gambar 60](images/image60.png)

## Kotak Perintah F — Menjalankan Negative Test Otomatis

![Gambar 61](images/image61.png)

## Kotak Perintah G — Memeriksa Hardening dan Persistensi

![Gambar 62](images/image62.png)

## Kotak Perintah H — Mengumpulkan Evidence

![Gambar 63](images/image63.png)

## Kotak Perintah I — Cleanup

![Gambar 64](images/image64.png)

## Latihan & Evaluasi Mandiri

> **1. Apa perbedaan autentikasi dan otorisasi?**

- **Autentikasi (*Authentication*):** Proses memastikan **siapa** pengguna yang sedang masuk (verifikasi identitas). Pada praktikum ini, autentikasi terjadi saat pengguna memasukkan username dan password di halaman login Keycloak (mahasiswa1 atau adminlab). Jika kredensial salah, sistem menolak identitas tersebut (Invalid username or password).

- **Otorisasi (*Authorization*):** Proses menentukan **hak akses atau tindakan apa saja yang boleh dilakukan** oleh pengguna yang sudah dikenali tadi. Pada praktikum ini, otorisasi diterapkan oleh aplikasi Flask melalui decorator @require_role. Akun mahasiswa1 berhasil diautentikasi (identitasnya sah), sehingga diizinkan membuka endpoint /viewer (HTTP 200), tetapi ditolak dengan HTTP 403 (forbidden) saat membuka /admin karena tidak memiliki role admin.

> **2. Mengapa Authorization Code Flow lebih aman daripada meminta password langsung ke aplikasi?**
>
> Jika aplikasi klien (seperti Flask) meminta username dan password secara langsung lalu mengirimkannya ke server identitas (*Direct Access Grant* / *Resource Owner Password Grant*), risiko kebocoran kredensial sangat tinggi. Melalui **Authorization Code Flow** (yang dikombinasikan dengan **PKCE S256** pada praktikum ini):

- **Password tidak pernah menyentuh aplikasi klien:** Pengguna mengetikkan password langsung di halaman resmi Identity Provider (Keycloak), bukan di form milik aplikasi Flask. Aplikasi Flask hanya menerima kode sementara (*authorization code*) yang kemudian ditukarkan dengan token melalui jalur belakang (*back-channel*) menggunakan client_secret dan code_verifier PKCE.

- **Memperkecil permukaan serangan (*attack surface*):** Jika suatu saat aplikasi klien mengalami celah keamanan (misalnya XSS atau log bocor), penyerang tetap tidak bisa mencuri password asli pengguna.

- **Mendukung fitur keamanan terpusat:** Kebijakan seperti MFA (Multi-Factor Authentication), proteksi *brute force*, dan Single Sign-On dapat langsung diterapkan di Keycloak tanpa perlu mengubah kode di setiap aplikasi.

> **3. Apa yang harus dicek ketika memvalidasi JWT?**
>
> Aplikasi tidak boleh sekadar memecah isi (*decode* Base64) JWT lalu langsung mempercayai klaim di dalamnya. Saat memvalidasi JWT (seperti id_token maupun access_token di app/app.py), sistem wajib memeriksa:

1.  **Tanda tangan kriptografis (*Signature*):** Memastikan token benar-benar ditandatangani oleh private key Keycloak dan isinya tidak diubah di tengah jalan, diverifikasi menggunakan public key dari endpoint JWKS Keycloak.

2.  **Algoritma tanda tangan (alg):** Memastikan algoritma sesuai dengan kebijakan aplikasi (misalnya RS256) dan menolak token tanpa tanda tangan (alg: none).

3.  **Penerbit token (iss / *Issuer*):** Memastikan token diterbitkan oleh realm Keycloak yang sah (pada lab ini: `http://keycloak.localhost:8080/realms/devsecops-lab`).

4.  **Tujuan token (aud / *Audience*):** Memastikan token memang ditujukan untuk aplikasi kita (flask-app), bukan token milik aplikasi lain.

5.  **Masa berlaku (exp dan nbf/iat):** Memastikan token belum kedaluwarsa (exp) dan sudah memasuki waktu aktifnya.

6.  **Parameter anti-replay (state dan nonce):** Pada alur login OIDC, memastikan respons callback cocok dengan permintaan login awal yang dikirim browser.

> **4. Bagaimana SSO mengurangi beban user tetapi juga menambah risiko konsentrasi identitas?**

- **Mengurangi beban user:** Dengan Single Sign-On (SSO), pengguna cukup login satu kali di Keycloak untuk mengakses berbagai aplikasi yang terhubung dalam satu realm tanpa harus mengingat banyak kombinasi username/password atau berulang kali mengisi form login. Tim pengembang juga tidak perlu membangun sistem login berulang-ulang di setiap aplikasi.

- **Menambah risiko konsentrasi identitas:** Karena seluruh akses aplikasi bergantung pada satu akun dan satu pusat identitas (Keycloak), sistem tersebut menjadi **titik kegagalan dan target serangan utama (*single point of failure / high-value target*)**. Jika satu akun pengguna berhasil diretas (misalnya karena password bocor tanpa MFA), penyerang otomatis bisa masuk ke seluruh aplikasi yang terhubung dengan sesi SSO tersebut. Selain itu, jika server Keycloak mengalami gangguan (*downtime*), pengguna tidak bisa login ke aplikasi mana pun.

> **5. Apa strategi logout yang benar pada aplikasi berbasis token?**
>
> Logout pada aplikasi berbasis token dan SSO tidak cukup hanya dengan menghapus sesi lokal di browser, karena sesi SSO di Keycloak dan token yang sudah terbit masih aktif. Strategi logout yang benar meliputi:

1.  **Menghapus sesi lokal aplikasi:** Menghapus cookie sesi dan data pengguna yang tersimpan di sisi aplikasi klien (seperti route /logout yang memanggil session.clear()).

2.  **Mengakhiri sesi SSO di Identity Provider (*RP-Initiated Logout*):** Mengarahkan pengguna ke endpoint logout Keycloak (/logout-sso yang memanggil logout_redirect dengan post_logout_redirect_uri) agar sesi SSO pusat juga dihentikan. Jika tidak dilakukan, saat pengguna menekan tombol Login lagi, Keycloak akan otomatis meloginkan kembali tanpa meminta password.

3.  **Menggunakan masa berlaku token yang singkat & pencabutan (*Token Revocation*):** Karena sifat JWT yang *stateless*, *access token* yang sudah terbit tetap dianggap valid sampai waktu exp-nya habis (pada lab ini diatur accessTokenLifespan: 300 detik / 5 menit). Oleh karena itu, *access token* harus dibuat berumur pendek, sedangkan *refresh token* wajib dicabut (*revoke*) di server saat logout agar tidak bisa dipakai mencetak *access token* baru.
