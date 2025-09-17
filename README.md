# Tunas Gurindam Corps - Student Announcement System

Sistem pengumuman kelulusan siswa Tunas Gurindam Corps dengan sinkronisasi real-time antar perangkat.

## 🚀 Fitur

- ✅ Pengumuman kelulusan siswa secara real-time
- ✅ Sinkronisasi data antar perangkat (Desktop & Android)
- ✅ Panel admin untuk mengelola data siswa
- ✅ Import data dari Excel
- ✅ Otentikasi admin
- ✅ Detail siswa individual
- ✅ Musik latar untuk momen spesial

## 📋 Prasyarat

- Browser modern dengan JavaScript enabled
- Koneksi internet untuk sinkronisasi cloud
- Firebase project (gratis)

## ⚙️ Setup Firebase (Wajib untuk Sinkronisasi Cross-Device)

### 1. Buat Firebase Project

1. Kunjungi [Firebase Console](https://console.firebase.google.com/)
2. Klik "Create a project" atau "Tambah project"
3. Masukkan nama project: `tunas-gurindam`
4. Ikuti langkah-langkah setup sampai selesai

### 2. Aktifkan Realtime Database

1. Di Firebase Console, pilih project Anda
2. Klik "Realtime Database" di menu sebelah kiri
3. Klik "Create Database"
4. Pilih "Start in test mode" (untuk development)
5. Pilih lokasi database (Asia Southeast/asia-southeast1)
6. Klik "Done"

### 3. Dapatkan Konfigurasi Firebase

1. Klik ikon gear ⚙️ > "Project settings"
2. Scroll ke bawah ke bagian "Your apps"
3. Klik ikon web `</>` untuk menambah web app
4. Masukkan nama app: `Tunas Gurindam Web`
5. **PENTING**: Jangan centang "Also set up Firebase Hosting"
6. Klik "Register app"
7. Copy konfigurasi yang ditampilkan

### 4. ✅ Konfigurasi Sudah Diupdate

Konfigurasi Firebase sudah diupdate dengan data project yang benar:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyB0m_WdYbfdfBMjmMgA0rSVeQpeeXpA3UE",
  authDomain: "tunas-gurindam-7b717.firebaseapp.com",
  databaseURL: "https://tunas-gurindam-7b717-default-rtdb.firebaseio.com",
  projectId: "tunas-gurindam-7b717",
  storageBucket: "tunas-gurindam-7b717.firebasestorage.app",
  messagingSenderId: "978786968150",
  appId: "1:978786968150:web:b8478ab74406a189ee51f7",
  measurementId: "G-BQBRQ9QLXY"
};
```

### 5. Set Aturan Database (Opsional - untuk Production)

Jika ingin mengamankan database untuk production:

1. Di Realtime Database > Rules
2. Ganti dengan aturan yang lebih ketat:

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null",
    "students": {
      ".read": true,
      ".write": "auth != null"
    },
    "admins": {
      ".read": "auth != null",
      ".write": "auth != null"
    },
    "settings": {
      ".read": true,
      ".write": "auth != null"
    }
  }
}
```

## 🏃‍♂️ Cara Menjalankan

1. **Setup Firebase** seperti di atas
2. Buka file `TUNAS GURINDAM.html` di browser
3. Sistem akan otomatis tersambung ke Firebase
4. Data akan tersimpan dan tersinkronisasi secara real-time

## 👤 Akses Admin

### Default Admin Credentials:
- Username: `ADMIN`, Password: `ADMIN`
- Username: `OKA`, Password: `OKAJB123`

### Cara Mengakses Panel Admin:
1. Buka `TUNAS GURINDAM.html`
2. Klik tombol "Akses Admin"
3. Masukkan username dan password
4. Kelola data siswa melalui panel admin

## 📱 Fitur Cross-Device Sync

Dengan Firebase, data akan otomatis tersinkronisasi antara:
- ✅ Desktop browser
- ✅ Android browser
- ✅ iOS browser
- ✅ Semua perangkat dengan koneksi internet

### Cara Kerja Sinkronisasi:
1. Ketika admin mengubah data di satu perangkat
2. Data langsung tersimpan ke Firebase cloud
3. Semua perangkat lain yang terbuka akan otomatis update
4. Tidak perlu refresh manual

## 📊 Mengelola Data Siswa

### Melalui Panel Admin:
1. Login ke admin panel
2. Tambah siswa baru dengan nama dan status
3. Edit data siswa yang sudah ada
4. Hapus siswa
5. Import data dari file Excel
6. Set waktu pengumuman

### Format Excel untuk Import:
- Kolom A: NO (nomor urut)
- Kolom B: NAMA (nama lengkap)
- Kolom C: ID PESERTA (opsional)
- Kolom D: LULUS (isi "YES" jika lulus)
- Kolom E: TIDAK LULUS (isi "YES" jika tidak lulus)

## 🔧 Troubleshooting

### Jika Firebase Tidak Terhubung:
1. Periksa koneksi internet
2. Pastikan konfigurasi Firebase sudah benar
3. Buka Developer Tools (F12) dan lihat Console untuk error
4. Sistem akan fallback ke localStorage jika Firebase gagal

### Jika Data Tidak Sync:
1. Refresh halaman di semua perangkat
2. Periksa apakah Firebase Database memiliki data
3. Pastikan semua perangkat menggunakan konfigurasi yang sama

### Jika Admin Login Gagal:
1. Gunakan credentials default di atas
2. Periksa caps lock
3. Clear browser cache jika perlu

## 🎵 Musik & Efek

- Musik latar otomatis untuk siswa yang LULUS
- Efek animasi untuk hasil pengumuman
- Responsive design untuk mobile dan desktop

## 📞 Dukungan

Jika ada masalah:
1. Periksa console browser untuk error messages
2. Pastikan Firebase project sudah benar setup
3. Coba dengan browser berbeda
4. Clear browser cache dan cookies

## 🔒 Keamanan

- Data disimpan di Firebase (aman dan terenkripsi)
- Admin authentication untuk mencegah akses tidak sah
- Fallback ke localStorage jika cloud tidak tersedia
- Tidak ada data sensitif yang disimpan

---

**Versi:** 2.0 - Dengan Firebase Real-time Sync
**Tanggal:** September 2025
**Developer:** Tunas Gurindam Corps