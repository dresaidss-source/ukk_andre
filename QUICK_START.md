# 🚀 Quick Start Guide - Firebase Integration

Selamat! Aplikasi Anda sudah dipersiapkan untuk Firebase Integration. Ikuti langkah-langkah di bawah untuk menyelesaikan setup.

## ⚡ Quick Setup (5-10 Menit)

### 1. Buat Firebase Project
```
1. Buka https://console.firebase.google.com/
2. Klik "Buat Proyek" atau "Add Project"
3. Nama: "Pengaduan Sekolah" (atau nama pilihan Anda)
4. Klik "Lanjutkan" → "Buat Proyek"
5. Tunggu hingga selesai
```

### 2. Ambil Konfigurasi Firebase

**Untuk Android:**
1. Di Firebase Console, klik ⚙️ (Project Settings)
2. Pilih tab "Your apps"
3. Klik aplikasi Android (atau tambah jika belum ada)
4. Klik tombol unduh `google-services.json`
5. Simpan file ke folder: `android/app/google-services.json`

**Untuk iOS:**
1. Di Firebase Console, klik ⚙️ (Project Settings)
2. Pilih tab "Your apps"
3. Klik aplikasi iOS (atau tambah jika belum ada)
4. Klik tombol unduh `GoogleService-Info.plist`
5. Buka folder `ios/Runner/` dengan Xcode
6. Drag & drop file ke Xcode
7. Pilih "Copy if needed"

### 3. Update File `.env`
Buka file `.env` di root project:

```env
FIREBASE_API_KEY=YOUR_API_KEY
FIREBASE_APP_ID=YOUR_APP_ID
FIREBASE_MESSAGING_SENDER_ID=YOUR_MESSAGING_SENDER_ID
FIREBASE_PROJECT_ID=YOUR_PROJECT_ID
FIREBASE_DATABASE_URL=https://YOUR_PROJECT_ID.firebaseio.com
FIREBASE_STORAGE_BUCKET=YOUR_PROJECT_ID.appspot.com
```

**Cara mendapatkan nilai:**
1. Di Firebase Console → Project Settings
2. Scroll ke bawah → Service Accounts tab
3. Klik "Generate New Private Key"
4. Buka file JSON yang terunduh
5. Copy nilai yang sesuai

### 4. Setup Authentication di Firebase

```
1. Firebase Console → Authentication
2. Klik tab "Sign-in method"
3. Klik "Email/Password"
4. Toggle ON untuk "Email/Password"
5. Klik "Save"
```

### 5. Buat Akun Admin Pertama

**Opsi A: Via Firebase Console (Rekomendasi untuk Admin Pertama)**
```
1. Firebase Console → Authentication
2. Klik tab "Users"
3. Klik "Add user"
4. Email: admintampan@gmail.com (atau email pilihan)
5. Password: Masukkan password aman
6. Klik "Add user"
```

**Opsi B: Via Aplikasi**
- Nanti Anda bisa buat akun baru via Register page

### 6. Setup Firestore Database

```
1. Firebase Console → Firestore Database
2. Klik "Create database"
3. Mode: Pilih "Start in test mode" (untuk development)
4. Location: Pilih lokasi terdekat
5. Klik "Create"
```

### 7. Update Firestore Rules (untuk Test Mode)

```
1. Firestore Console → Rules tab
2. Ganti dengan:

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}

3. Klik "Publish"
```

### 8. Install Dependencies dan Jalankan Aplikasi

```bash
# Terminal di root project
flutter pub get
flutter run
```

---

## ✅ Testing Checklist

- [ ] Aplikasi tidak error saat launch
- [ ] Bisa login dengan email admin yang dibuat
- [ ] Login berhasil dan masuk ke Admin Dashboard
- [ ] Bisa submit pengaduan dari Complaint Form
- [ ] Pengaduan muncul di Firestore Console
- [ ] Pengaduan muncul di History tab dengan real-time update
- [ ] Admin bisa lihat pengaduan di Dashboard

---

## 📁 File-File Baru / Diperbarui

### File Baru:
- `lib/services/auth_service.dart` - Authentication service
- `lib/firebase_options.dart` - Firebase configuration
- `.env` - Environment variables
- `FIREBASE_SETUP.md` - Setup guide lengkap
- `CHANGES.md` - Dokumentasi perubahan

### File Diperbarui:
- `pubspec.yaml` - Ditambah Firebase dependencies
- `lib/main.dart` - Firebase initialization
- `lib/login_page.dart` - Menggunakan Firebase Auth
- `lib/complaint_form_page.dart` - Real-time Firestore
- `lib/complaint_model.dart` - Firestore serialization
- `lib/services/complaint_service.dart` - Firestore integration
- `lib/admin_dashboard.dart` - Real-time updates

---

## 🔗 File Penting

- **Setup Firebase Lengkap**: [FIREBASE_SETUP.md](FIREBASE_SETUP.md)
- **Dokumentasi Perubahan**: [CHANGES.md](CHANGES.md)
- **Environment Variables**: [.env](.env)

---

## 💡 Tips

1. **Jangan commit .env dan google-services.json!**
   - File ini sudah di-ignore di .gitignore
   - Setiap developer perlu get copy dari Anda secara terpisah

2. **Testing Mode vs Production Mode**
   - Firestore test mode: allow semua (hanya untuk development)
   - Sebelum deploy, update rules sesuai security best practices

3. **Backup Credentials**
   - Simpan backup dari `.env` di tempat aman
   - Don't forget password admin Anda!

4. **Error Debugging**
   - Check Firestore Console untuk melihat data
   - Check Firebase Auth Console untuk melihat user
   - Check Android Studio / Xcode logcat untuk errors

---

## 🆘 Jika Ada Error

1. **"Firebase not initialized"**
   ```bash
   flutter clean
   flutter pub get
   flutter run
   ```

2. **"Plugin not found"**
   ```bash
   flutter pub get
   flutter clean
   flutter run
   ```

3. **"Permission denied" di Firestore**
   - Check Firestore rules
   - Update ke test mode untuk development

4. **".env file not found"**
   - Pastikan file `.env` di root project
   - Run `flutter clean` dan `flutter pub get`

Untuk troubleshooting lengkap, lihat [FIREBASE_SETUP.md](FIREBASE_SETUP.md#troubleshooting)

---

## 📧 Next Steps

1. ✅ Setup Firebase Project (sudah dijelaskan di atas)
2. ✅ Install dependencies dengan `flutter pub get`
3. ✅ Update .env dengan credentials Firebase
4. ✅ Jalankan aplikasi dengan `flutter run`
5. ✅ Test login dan fungsi-fungsi
6. ✅ (Opsional) Setup Firestore security rules sebelum production

---

Selamat setup! 🎉 Jika ada pertanyaan, check [FIREBASE_SETUP.md](FIREBASE_SETUP.md) untuk dokumentasi lengkap.
