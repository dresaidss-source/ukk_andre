# 🔥 Setup Firebase - Panduan Lengkap (Tanpa CLI)

## Tidak perlu install Node.js atau Firebase CLI!

Kita akan gunakan **Firebase Console** yang lebih mudah dan cepat.

---

## 📋 Checklist Setup

- [ ] Step 1: Buat Firebase Project
- [ ] Step 2: Setup Android
- [ ] Step 3: Setup iOS (optional)
- [ ] Step 4: Aktifkan Authentication
- [ ] Step 5: Aktifkan Firestore Database
- [ ] Step 6: Update .env file
- [ ] Step 7: Test aplikasi

---

## 🚀 Step-by-step Setup

### Step 1: Membuat Firebase Project

**1.1** Buka https://console.firebase.google.com/

**1.2** Klik tombol **"Create Project"** atau **"Add Project"**

**1.3** Isi form:
- **Project name**: `Pengaduan Sekolah`
- **Enable Google Analytics**: Matikan (tidak perlu untuk now)
- Klik **"Create Project"**

**1.4** Tunggu proses selesai (± 1-2 menit)

---

### Step 2: Setup untuk Android

**2.1** Di Firebase Console, klik ⚙️ **(Project Settings)** di atas

**2.2** Pilih tab **"Your apps"**

**2.3** Klik tombol **"Add app"** → pilih **Android**

**2.4** Isi form Android:
```
Android package name: com.example.ukk
App nickname: Pengaduan Sekolah (optional)
Debug signing certificate SHA-1: (biarkan kosong untuk now)
```

**2.5** Klik **"Register app"**

**2.6** Download file `google-services.json`
- Klik tombol **"Download google-services.json"**
- Simpan file ke folder ini: 
  ```
  android/app/google-services.json
  ```
  
  ⚠️ **Penting!** Letakkan langsung di folder `android/app/`, bukan di subfolder!

**2.7** Klik **"Next"** sampai selesai

---

### Step 3: Setup untuk iOS (Optional, tapi recommended)

⏭️ **Skip untuk sekarang** - bisa disetup nanti jika ingin build untuk iOS

---

### Step 4: Aktifkan Authentication

**4.1** Di Firebase Console, pilih menu **"Authentication"** (sebelah kiri)

**4.2** Klik tab **"Sign-in method"**

**4.3** Klik provider **"Email/Password"**

**4.4** Toggle ON untuk **"Email/Password"**

**4.5** Klik **"Save"**

✅ Email/Password authentication sekarang aktif!

---

### Step 5: Aktifkan Firestore Database

**5.1** Di Firebase Console, pilih menu **"Firestore Database"** (sebelah kiri)

**5.2** Klik **"Create database"**

**5.3** Di popup:
```
Location: asia-southeast1 (Jakarta) atau terdekat dengan Anda
Mode: Start in test mode (untuk development)
```

**5.4** Klik **"Create"**

✅ Firestore Database sekarang aktif!

---

### Step 6: Update File `.env`

**6.1** Ambil informasi Firebase Anda:
- Buka Project Settings (⚙️)
- Scroll ke bawah section "Your apps"
- Lihat Android app yang baru dibuat
- Di bagian **"google-services.json"** atau klik untuk expand

Atau lebih mudah:

**6.2** Download private key:
- Di Project Settings → **Service Accounts** tab
- Klik **"Generate New Private Key"**
- Buka file JSON yang terdownload di notepad
- Copy nilai-nilai ini:

**6.3** Edit file `.env` di root project:

```bash
# Buka file: .env
FIREBASE_API_KEY=AIzaSyxxxxxxxxxxxxxxxxxxxxx
FIREBASE_APP_ID=1:123456789:android:abcdefghijklmnop
FIREBASE_MESSAGING_SENDER_ID=123456789
FIREBASE_PROJECT_ID=pengaduan-sekolah-xxxx
FIREBASE_DATABASE_URL=https://pengaduan-sekolah-xxxx.firebaseio.com
FIREBASE_STORAGE_BUCKET=pengaduan-sekolah-xxxx.appspot.com
```

**Cara menemukan nilai:**
- `FIREBASE_API_KEY` → Di file JSON, cari key `"apiKey"`
- `FIREBASE_APP_ID` → Cari `"appId"` atau `"bundleId"`
- `FIREBASE_PROJECT_ID` → Cari `"project_id"`
- Lainnya bisa dilihat di Google Services JSON file

---

### Step 7: Buat Akun Admin Test

**7.1** Di Firebase Console, buka **"Authentication"** → **"Users"** tab

**7.2** Klik **"Add user"**

**7.3** Isi:
```
Email: admin@example.com
Password: Admin@123 (atau password aman pilihan Anda)
```

**7.4** Klik **"Add user"**

✅ Akun admin test sudah siap!

---

## 🧪 Testing Aplikasi

### Step 1: Install Dependencies

Buka Terminal dan jalankan:

```bash
cd c:\Users\Toshiba\Downloads\ukk_andre\ukk_andre\ukk
flutter pub get
```

### Step 2: Update google-services.json

Pastikan file `android/app/google-services.json` sudah ada dan benar!

### Step 3: Jalankan Aplikasi

```bash
flutter run
```

### Step 4: Test Login Admin

1. Buka aplikasi
2. Klik **"Login Admin"**
3. Masukkan:
   - Email: `admin@example.com`
   - Password: `Admin@123` (atau password yang Anda buat)
4. Klik **"Login"**

**Expected**: Anda masuk ke Admin Dashboard

### Step 5: Test Submit Pengaduan

1. Kembali ke Home Page
2. Klik **"Form Pengaduan"**
3. Isi form lengkap
4. Klik **"Kirim Pengaduan"**

**Expected**: Pengaduan berhasil dikirim dan muncul di "Riwayat Pengaduan"

### Step 6: Verifikasi di Firebase Console

1. Buka Firestore Database di Firebase Console
2. Cek collection **"complaints"**
3. Lihat data pengaduan yang baru dikirim

---

## ⚠️ Common Issues & Solutions

### Error: "Failed to download google-services.json"
**Solusi**: Manual download dari Firebase Console lalu copy ke `android/app/`

### Error: "No such file or directory: google-services.json"
**Solusi**: Pastikan file ada di `android/app/google-services.json` (bukan subfolder)

### Error: "Authentication not configured"
**Solusi**: 
1. Buka Firebase Console
2. Authentication → Sign-in method
3. Toggle ON Email/Password
4. Klik Save

### Error: ".env file not found"
**Solusi**:
```bash
flutter clean
flutter pub get
flutter run
```

### Error: "Permission denied" saat akses Firestore
**Solusi**: 
1. Firestore Console → Rules tab
2. Pastikan sudah di test mode atau update rules

---

## 📚 File Penting

- `android/app/google-services.json` ← Download dari Firebase!
- `.env` ← Isi dengan credentials Firebase
- `lib/firebase_options.dart` ← Sudah siap, ambil dari .env

---

## ✅ Setup Selesai!

Jika semua step sudah dilakukan:
- ✅ Firebase Project dibuat
- ✅ Android app registered
- ✅ Authentication aktif
- ✅ Firestore aktif
- ✅ .env file diisi
- ✅ Akun admin dibuat
- ✅ Aplikasi siap dijalankan

**Next**: Jalankan `flutter run` dan test aplikasi Anda! 🚀

---

## 📞 Butuh Bantuan?

Jika ada error atau tidak bisa setup, tuliskan error message Anda dan saya bantu solve!
