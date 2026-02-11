# 🔥 Setup Firebase CLI - Full Guide

## Step 1: Install Node.js (REQUIRED)

Firebase CLI memerlukan Node.js untuk bekerja.

### Download & Install Node.js

1. **Buka website**: https://nodejs.org/
2. **Download versi LTS** (Recommended for Most Users)
   - Pilih versi "LTS" bukan "Current"
   - File akan berupa `.msi` untuk Windows
3. **Install dengan default settings**
   - Next → Next → Install
   - Tunggu selesai
4. **Verify instalasi** - Buka terminal baru dan jalankan:
   ```bash
   node --version
   npm --version
   ```
   Harusnya output versi Node.js dan npm

---

## Step 2: Install Firebase CLI

Setelah Node.js terinstall, kita bisa install Firebase CLI.

### Via NPM (Recommended)

Buka PowerShell / Command Prompt dan jalankan:

```bash
npm install -g firebase-tools
```

Tunggu proses selesai... (± 2-3 menit)

### Verify Firebase CLI

Setelah selesai, cek dengan:

```bash
firebase --version
```

Harusnya output versi Firebase CLI (contoh: `12.4.0`)

---

## Step 3: Login ke Firebase

```bash
firebase login
```

**Prosesnya:**
1. Terminal akan buka browser Chrome/Firefox
2. Login dengan akun Google Anda (yang terdaftar di Firebase)
3. Berikan permission ke Firebase CLI
4. Kembali ke terminal, seharusnya sudah login

Verify dengan:
```bash
firebase projects:list
```

---

## Step 4: Initialize Firebase di Project

Masuk ke folder project Flutter Anda:

```bash
cd c:\Users\Toshiba\Downloads\ukk_andre\ukk_andre\ukk
firebase init
```

**Proses interactive:**

1. **Which Firebase features?**
   - Pilih: `Firestore`, `Authentication`
   - Gunakan arrow keys untuk navigate, space untuk select
   - Enter untuk next

2. **Use existing project or create new?**
   - Pilih: `Use an existing project`
   - Select project "Pengaduan Sekolah" dari list

3. **What file should be used for Firestore rules? (firestore.rules)**
   - Ketik: `firestore.rules`
   - Press Enter

4. **What file should be used for Firestore indexes? (firestore.indexes.json)**
   - Ketik: `firestore.indexes.json`
   - Press Enter

**Selesai!** Firebase sudah initialize di project Anda.

---

## Step 5: Deploy Firestore Rules (Optional)

Untuk deploy security rules ke Firestore:

```bash
firebase deploy --only firestore:rules
```

Ini akan deploy rules dari file `firestore.rules`

---

## Step 6: Update Firestore Rules untuk Testing

Edit file `firestore.rules` (akan dibuat otomatis di root folder):

```dart
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // FOR TESTING ONLY - Allow all access
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

Kemudian deploy:
```bash
firebase deploy --only firestore:rules
```

---

## Step 7: Download Config ke Project Flutter

Firebase CLI tidak auto-setup Flutter project. Kita perlu manual ambil credentials.

### Untuk Android

1. Di Firebase Console, buka **"Project Settings"** (⚙️)
2. Pilih tab **"Your apps"**
3. Klik Android app Anda atau create new
4. Download `google-services.json`
5. Simpan di: `android/app/google-services.json`

### Update .env File

Ambil credentials dari Firebase Console:

```bash
# Project Settings → Service Accounts tab
# Download private key (JSON)

FIREBASE_API_KEY=AIzaSyxxxxxxxxxxxxxxxxxxxxx
FIREBASE_APP_ID=1:123456789:android:abcdefghijklmnop
FIREBASE_MESSAGING_SENDER_ID=123456789
FIREBASE_PROJECT_ID=pengaduan-sekolah-xxxx
FIREBASE_DATABASE_URL=https://pengaduan-sekolah-xxxx.firebaseio.com
FIREBASE_STORAGE_BUCKET=pengaduan-sekolah-xxxx.appspot.com
```

---

## Step 8: Test Aplikasi

```bash
flutter pub get
flutter run
```

---

## 📚 Useful Firebase CLI Commands

```bash
# List semua Firebase projects
firebase projects:list

# Copy project ID
firebase projects:addfirebaserc --project=PROJECT_ID

# Deploy semua
firebase deploy

# Deploy hanya Firestore rules
firebase deploy --only firestore:rules

# Lihat Firestore data
firebase firestore:delete --all  # (hati-hati! delete semua data)

# Export data
firebase firestore:export backup/

# Import data
firebase firestore:import backup/
```

---

## ⚠️ Important Notes

1. **Node.js wajib terinstall dulu** sebelum Firebase CLI bisa bekerja
2. **Firebase CLI bersifat optional** - Aplikasi bisa berjalan tanpa CLI
3. CLI lebih berguna untuk **batch operations** dan deployment
4. Untuk development awal, gunakan **Firebase Console** (web UI) lebih praktis

---

## 🎯 Recommended Workflow

1. **Setup project via Firebase Console** (faster untuk awal)
2. **Use Firebase CLI** untuk advanced operations (deployment, bulk operations)

---

## 🆘 Troubleshooting

### "firebase is not recognized"
- **Solusi**: Restart PowerShell / terminal setelah install Node.js

### "Permission denied" saat login
- **Solusi**: Run terminal sebagai Administrator
- **Atau**: Use `firebase login --no-localhost`

### "Project not found"
- **Solusi**: Run `firebase projects:list` untuk lihat projects
- Pastikan project sudah ada di Firebase Console

### Port 9005 already in use
- **Solusi**: Ganti port dengan `firebase emulators:start --only auth --port 9006`

---

## ✅ Selesai!

Sekarang Anda bisa menggunakan Firebase CLI untuk:
- Managing Firestore
- Deploy security rules  
- Manage authentication
- Dan banyak lagi...

**Next Step**: Run `firebase login` dan `firebase init` di project folder Anda!
