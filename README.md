## Menjalankan Docker Compose (WordPress + MySQL + Redis)

### 1. Prasyarat

* Sudah install Docker Desktop
* Docker Compose sudah tersedia
* Port 8000 dan 6379 tidak sedang digunakan

---

### 2. Clone Repository

```bash
git clone https://github.com/Lord-of-Melon/docker-wordpress.git
cd docker-wordpress
```

---

### 3. Jalankan Container

```bash
docker compose up -d
```

---

### 4. Cek Status Container

```bash
docker ps
```

Pastikan service `wordpress`, `mysql`, dan `redis` dalam kondisi running.

---

### 5. Akses WordPress

Buka browser:

```
http://localhost:8000
```

Lanjutkan instalasi WordPress melalui tampilan web.

---

### 6. Menghentikan Container

```bash
docker compose down
```

---


### 7. Catatan

* Data MySQL disimpan di volume `mysql-db`
* File WordPress disimpan di `C:/laragon/www/wordpress-db`
* Redis berjalan di port 6379 (opsional, perlu konfigurasi tambahan di WordPress agar digunakan)

---

Screenshot WordPress installation page
<img width="1365" height="767" alt="Installation page" src="https://github.com/user-attachments/assets/f365342e-c807-4ee0-8603-143ef640a5c3" />
<img width="1366" height="768" alt="Installation  done" src="https://github.com/user-attachments/assets/87f665ed-ec49-432d-8c50-fe26085569cf" />

Screenshot WordPress dashboard & post
<img width="1366" height="768" alt="dashboard" src="https://github.com/user-attachments/assets/c2bb8cd7-1d7b-4892-a4c1-2d7fd1ea4b9e" />
<img width="1366" height="768" alt="wp post" src="https://github.com/user-attachments/assets/74909e3c-0df8-4e37-95a9-facbf938e2aa" />

Screenshot docker ps menunjukkan 3 containers running setelah restart
<img width="1366" height="768" alt="docker ps" src="https://github.com/user-attachments/assets/557a6cfc-8309-4373-8cb1-ede0e08c223a" />

Screenshot Redis CLI ping test
<img width="1366" height="768" alt="ping CLI" src="https://github.com/user-attachments/assets/1309624c-e610-4e4b-8d48-1144fed71efe" />

1. Kenapa perlu volume untuk MySQL?
Agar data database tidak hilang saat container restart atau dihapus. Tanpa volume, semua data akan hilang karena container bersifat ephemeral.

2. Apa fungsi depends_on?
Mengatur urutan start antar service. Bukan menjamin service sudah siap, hanya memastikan container dijalankan lebih dulu.

3. Bagaimana cara WordPress container connect ke MySQL?
Lewat environment variable (WORDPRESS_DB_HOST) yang mengarah ke nama service MySQL (misalnya mysql:3306). Docker menyediakan DNS internal untuk itu.

4. Apa keuntungan pakai Redis untuk WordPress?
Sebagai cache untuk query/database sehingga load lebih cepat, mengurangi beban MySQL, dan meningkatkan performa terutama saat traffic tinggi.
