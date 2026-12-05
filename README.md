# 🎓 Integrated Academic Management Information System (IAMIS)

**Proyek Mata Kuliah Rekayasa Perangkat Lunak (RPL) 2026 — Sistem Informasi UNHAS**  
**Kasus Kelompok 9:** Sistem Informasi Manajemen Akademik Terintegrasi

---

## 📌 Deskripsi Proyek

**Integrated Academic Management Information System (IAMIS)** adalah aplikasi berbasis web yang dirancang untuk mengintegrasikan proses administrasi dan operasional akademik perguruan tinggi ke dalam satu sistem terpusat. IAMIS mengatasi permasalahan duplikasi data, ketidaksinkronan jadwal, serta ketidakefisienan pengelolaan akademik dengan menghubungkan siklus data **Mahasiswa, Dosen, Program Studi, Mata Kuliah, Kelas, Jadwal Perkuliahan, Kartu Rencana Studi (KRS), Presensi, hingga Kartu Hasil Studi (KHS)**.

---

## 👥 Anggota Kelompok 9

| No. | Nama Mahasiswa | NIM |
| :---: | :--- | :--- |
| 1 | Ahmad Panrita | H071251060 |
| 2 | Heindro Paksi Hidayat | H071251046 |
| 3 | Ilmi Ahmad Alfaridzi | H071251052 |
| 4 | Muh. Alief Nur Afanni Arfan | H071251031 |

---

## ⚙️ Fitur Utama & Peran Pengguna (SRS)

Sistem ini mengimplementasikan **Role-Based Access Control (RBAC)** dengan **3 aktor utama**:

### 1. Administrator
* **Manajemen Data Master:** Pengelolaan data Mahasiswa, Dosen, Program Studi, dan katalog Mata Kuliah (termasuk SKS dan prasyarat).
* **Penjadwalan Kelas:** Pembukaan kelas semester aktif, penentuan dosen pengampu, ruang, waktu, dan kuota dengan validasi anti-bentrok jadwal.
* **Monitoring & Laporan:** Pemantauan transaksi KRS aktif serta ekspor laporan akademik institusional.

### 2. Dosen
* **Jadwal Mengajar:** Melihat daftar kelas dan jadwal perkuliahan yang diampu pada semester berjalan.
* **Pengelolaan Presensi:** Membuka sesi pertemuan dan mencatat kehadiran mahasiswa (*Hadir, Izin, Sakit, Alpa*).
* **Penginputan & Pengelolaan Nilai:** Menginput komponen penilaian (Tugas, UTS, UAS) dan memfinalisasi nilai akhir mahasiswa.

### 3. Mahasiswa
* **Kartu Rencana Studi (KRS):** Mengambil mata kuliah/kelas dengan validasi otomatis (batas maksimal SKS, ketersediaan kuota kelas, kelulusan prasyarat, dan anti-bentrok jadwal) serta mencetak KRS.
* **Jadwal & Presensi:** Melihat jadwal kuliah pribadi dan memantau persentase kehadiran per mata kuliah secara *real-time*.
* **Kartu Hasil Studi (KHS):** Melihat rincian nilai per semester, Indeks Prestasi Semester (IPS), dan Indeks Prestasi Kumulatif (IPK).

---

## 🛠️ Teknologi yang Digunakan

* **Frontend:** Next.js / React.js + Tailwind CSS
* **Backend:** Next.js API Routes / Node.js
* **Database:** PostgreSQL / MySQL (Relational Database dengan *Referential Integrity* & transaksi ACID)
* **Design & Modeling:** Figma (UI/UX), Draw.io / StarUML (UML & ERD)

---

## 🔒 Ketentuan Keamanan & Privasi Data

Sesuai pedoman Proyek RPL 2026:
1. **Data Sintetis:** Seluruh data akun, NIM, NIP/NIDN, nama, maupun nilai yang tersimpan di dalam repositori dan database adalah **data sintetis (dummy)** dan tidak menggunakan data asli civitas academica.
2. **Kontribusi Git:** Setiap anggota kelompok melakukan *commit* secara berkala sebagai bukti riwayat pengembangan.