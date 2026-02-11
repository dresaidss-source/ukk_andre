# Panduan Setup Firebase untuk Aplikasi Pengaduan Sekolah

## 📋 Daftar Isi
1. [Langkah-langkah Setup Firebase](#langkah-langkah-setup-firebase)
2. [Konfigurasi Android](#konfigurasi-android)
3. [Konfigurasi iOS](#konfigurasi-ios)
4. [Setup Authentication](#setup-authentication)
5. [Setup Firestore Database](#setup-firestore-database)
6. [Menjalankan Aplikasi](#menjalankan-aplikasi)
7. [Troubleshooting](#troubleshooting)

---

## 🔧 Langkah-langkah Setup Firebase

### 1. Membuat Proyek Firebase
- Buka [Firebase Console](https://console.firebase.google.com/)
- Klik **"Buat Proyek"** atau **"Add Project"**
- Isi nama proyek (contoh: "Pengaduan Sekolah")
- Pilih lokasi dan konfigurasi lainnya
- Klik **"Buat Proyek"**

### 2. Dapatkan Konfigurasi Firebase
- Di Firebase Console, klik ikon ⚙️ (Settings)
- Pilih **"Project settings"**
- Di tab "Your apps", temukan konfigurasi untuk platform Anda:

#### Untuk Android:
- Scroll ke bawah dan download file `google-services.json`
- Letakkan file ini di folder `android/app/`

#### Untuk iOS:
- Download file `GoogleService-Info.plist`
- Simpan di folder `ios/Runner/` menggunakan Xcode

### 3. Perbarui File Konfigurasi .env
- Buka file `.env` di root project
- Isi dengan data Firebase Anda:

```env
FIREBASE_API_KEY=YOUR_API_KEY
FIREBASE_APP_ID=YOUR_APP_ID
FIREBASE_MESSAGING_SENDER_ID=YOUR_MESSAGING_SENDER_ID
FIREBASE_PROJECT_ID=YOUR_PROJECT_ID
FIREBASE_DATABASE_URL=https://YOUR_PROJECT_ID.firebaseio.com
FIREBASE_STORAGE_BUCKET=YOUR_PROJECT_ID.appspot.com
```

**Cara menemukan nilai-nilai ini:**
1. Di Firebase Console, buka **Project Settings**
2. Pilih tab **Service Accounts**
3. Klik **Generate New Private Key**
4. File JSON akan berisi semua informasi yang diperlukan

---

## 📱 Konfigurasi Android

### 1. Update `android/build.gradle`
```gradle
buildscript {
  dependencies {
    // Add this line
    classpath 'com.google.gms:google-services:4.3.15'
  }
}
```

### 2. Update `android/app/build.gradle`
```gradle
plugins {
  id 'com.android.application'
  id 'kotlin-android'
  // Add this line
  id 'com.google.gms.google-services'
}
```

### 3. Pastikan `google-services.json` ada di `android/app/`

---

## 🍎 Konfigurasi iOS

### 1. Buka Project dengan Xcode
```bash
open ios/Runner.xcworkspace
```

### 2. Tambahkan GoogleService-Info.plist
- Di Xcode, klik kanan pada folder "Runner"
- Pilih **Add Files to "Runner"**
- Pilih file `GoogleService-Info.plist`
- Pastikan checkbox "Copy if needed" dicentang

### 3. Jalankan Pod Install (jika diperlukan)
```bash
cd ios
pod install
cd ..
```

---

## 🔐 Setup Authentication

### Mengaktifkan Email/Password Authentication di Firebase

1. Di Firebase Console, buka **Authentication**
2. Klik tab **Sign-in method**
3. Klik **Email/Password**
4. Aktifkan toggle **Email/Password**
5. Klik **Save**

### Membuat Akun Admin Pertama

**Opsi 1: Menggunakan Firebase Console**
1. Di Firebase Console, buka **Authentication**
2. Klik tab **Users**
3. Klik **Add user**
4. Masukkan email dan password admin
5. Klik **Add user**

**Opsi 2: Menggunakan Aplikasi**
- Gunakan halaman Register untuk membuat akun baru
- Pastikan email yang dibuat adalah akun admin Anda

### Membuat Custom Claims untuk Admin (Opsional tapi Disarankan)
1. Di Firebase Console, buka **Cloud Functions** (Setup jika belum)
2. Buat function untuk set custom claims:

```javascript
exports.setAdminClaim = functions.https.onCall((data, context) => {
  return admin.auth().setCustomUserClaims(data.uid, {isAdmin: true})
    .then(() => {
      return {message: 'Custom claims set for user ' + data.uid};
    });
});
```

---

## 🗄️ Setup Firestore Database

### 1. Membuat Database
- Di Firebase Console, buka **Firestore Database**
- Klik **Create database**
- Pilih mode: **Start in test mode** (untuk development)
- Pilih lokasi data center
- Klik **Create**

### 2. Membuat Collection untuk Complaints
Firestore akan otomatis membuat collection saat data pertama kali disimpan dari aplikasi. Namun, Anda bisa membuat secara manual:

1. Klik **Start collection**
2. Nama collection: `complaints`
3. Tambahkan dokumen pertama (atau biarkan kosong untuk sekarang)

### 3. Mengatur Firestore Rules untuk Production

**PENTING: Jangan gunakan rule di bawah untuk production!**

Untuk Development (test mode):
```rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

Untuk Production (recommended):
```rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Complaints collection
    match /complaints/{complaintId} {
      // Semua orang bisa baca
      allow read: if true;
      
      // Hanya pemilik atau admin bisa tulis/update
      allow create: if request.auth != null;
      allow update, delete: if request.auth.uid == resource.data.userId || 
                               request.auth.token.isAdmin == true;
    }
  }
}
```

---

## 🚀 Menjalankan Aplikasi

### 1. Install Dependencies
```bash
flutter pub get
```

### 2. Jalankan pada Device/Emulator

**Android:**
```bash
flutter run -d android
```

**iOS:**
```bash
flutter run -d ios
```

**Web:**
```bash
flutter run -d web
```

---

## 🧪 Testing

### Test Login
1. Buka aplikasi dan masuk ke halaman Login Admin
2. Masukkan email dan password admin yang sudah dibuat di Firebase
3. Jika berhasil, Anda akan diarahkan ke Admin Dashboard

### Test Pengaduan
1. Buka halaman Complaint Form
2. Isi semua field dan klik "Kirim Pengaduan"
3. Pengaduan akan muncul di Firestore dan dapat dilihat di tab "Riwayat Pengaduan"

### Cek di Firebase Console
- Buka Firestore Database
- Lihat collection `complaints`
- Data pengaduan harus muncul di sini

---

## 🐛 Troubleshooting

### Error: "Firebase app not initialized"
**Solusi:**
- Pastikan `google-services.json` (Android) atau `GoogleService-Info.plist` (iOS) sudah diletakkan dengan benar
- Pastikan Firebase.initializeApp() dipanggil di main.dart sebelum runApp()

### Error: "Plugin not found"
**Solusi:**
```bash
flutter pub get
flutter clean
flutter pub get
```

### Firestore error: "Permission denied"
**Solusi:**
- Cek Firestore rules di Firebase Console
- Untuk testing, ubah ke test mode (allow all)
- Pastikan user sudah login dengan Firebase Auth

### Error: ".env file not found"
**Solusi:**
- Pastikan file `.env` ada di root project
- Pastikan `.env` sudah ditambahkan ke `pubspec.yaml` di bagian assets
- Jalankan `flutter clean` dan `flutter pub get` lagi

### iOS Build Error
**Solusi:**
```bash
cd ios
pod install
cd ..
flutter clean
flutter pub get
flutter run
```

---

## 📚 Struktur Database Firestore

```
complaints/
  └── {complaintId}
      ├── id: string (nomor unik pengaduan)
      ├── studentName: string
      ├── nis: string (nomor induk siswa)
      ├── className: string
      ├── category: string (Bullying, Akademik, Fasilitas, Lainnya)
      ├── description: string
      ├── submittedDate: timestamp
      ├── status: string (Menunggu, Proses, Selesai)
      └── feedback: string (optional)
```

---

## 📖 Referensi Tambahan

- [Firebase Documentation](https://firebase.google.com/docs)
- [FlutterFire Documentation](https://firebase.flutter.dev/)
- [Firestore Best Practices](https://firebase.google.com/docs/firestore/best-practices)

---

**Jika ada pertanyaan atau error, silakan check bagian Troubleshooting atau baca dokumentasi resmi Firebase!** 🎉
