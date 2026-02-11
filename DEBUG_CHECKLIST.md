# 🔍 DEBUG CHECKLIST - Permission Denied Error

## Kemungkinan Penyebab

### 1. ❌ Firestore Rules BELUM dipublikasi
**Cek:**
- Buka Firebase Console → Firestore Database → Rules
- Lihat di **tab "Rules"** apakah ada warning atau error
- Lihat di **bagian bawah**: apakah ada tombol "Publish" (berarti belum di-publish)
- Pastikan status menunjukkan: ✅ "Published" atau ✅ dengan tanggal

**Jika belum published:**
1. Copy rules berikut:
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
2. Paste ke Rules editor
3. Klik "Publish" (tunggu sampai benar-benar selesai)

---

### 2. ❌ Project ID di .env SALAH

**Cek:**
1. Buka Firebase Console
2. Di halaman utama, lihat "Project ID" (biasanya di atas kiri atau settings)
3. Bandingkan dengan `.env`:
```
FIREBASE_PROJECT_ID=ukk-andre
```

**Jika beda, update `.env` dengan Project ID yang benar**

---

### 3. ❌ google-services.json SALAH atau tidak update

**Cek:**
1. Buka `android/app/google-services.json`
2. Cari bagian `"name": "/projects/..."`
3. Pastikan `"project_id"` = `"ukk-andre"`
4. Jika beda, download ulang dari Firebase Console:
   - Firebase Console → Project Settings (roda gigi)
   - Scroll ke bawah → "Your apps"
   - Pilih app Android
   - Klik "Download google-services.json"
   - Replace file `android/app/google-services.json`

---

### 4. ❌ Firestore tidak jadi initialized

**Tambahkan print statement untuk debug:**

Edit `lib/main.dart`:

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Load environment variables
  await dotenv.load(fileName: ".env");
  
  print('PROJECT_ID dari .env: ${dotenv.env['FIREBASE_PROJECT_ID']}');

  // Initialize Firebase
  try {
    await Firebase.initializeApp(
      options: DefaultFirebaseOptions.currentPlatform,
    );
    print('✅ Firebase initialized berhasil');
  } catch (e) {
    print('❌ Firebase initialization error: $e');
  }

  runApp(const MyApp());
}
```

**Jalankan dan lihat di Logcat/Terminal:**
- Jika muncul `❌ Firebase initialization error`, berarti ada masalah setup
- Jika muncul `✅ Firebase initialized berhasil`, berarti Firebase OK

---

### 5. ❌ Emulator atau Device belum di-reset

**Solusi:**
```bash
flutter clean
flutter pub get
flutter run
```

Atau untuk emulator:
```
adb uninstall com.example.ukk
```

---

## ✅ LANGKAH SOLUSI CEPAT

Ikuti ini secara **berurutan**:

### LANGKAH 1: Update Firestore Rules (PALING PENTING)
```
1. Firebase Console → Firestore Database → Rules tab
2. DELETE semua yang ada
3. Paste rules ini:
```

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

```
4. Klik "Publish"
5. Tunggu notifikasi hijau ✅ "Rules published"
6. SCREENSHOT untuk konfirmasi
```

### LANGKAH 2: Verifikasi Project ID
```
1. Firebase Console: lihat Project ID
2. Edit .env: pastikan cocok dengan FIREBASE_PROJECT_ID
3. Save .env
```

### LANGKAH 3: Clean & Rebuild
```bash
flutter clean
flutter pub get
flutter run
```

### LANGKAH 4: Test Update Status
- Buka app
- Register admin baru atau login
- Submit pengaduan
- Buka admin dashboard
- Klik edit
- Ubah status ke "Proses"
- Klik "Simpan Perubahan"
- Cek apakah ada error atau sukses

---

## 📋 INFO YANG PERLU SAYA TAHU

Jika masih error, berikan info:

1. **Firestore Rules Status:**
   - Apakah sudah "Published"?
   - Ada warning/error di rules editor?

2. **Project ID:**
   - Apa itu Project ID di Firebase Console?
   - Apa isi `FIREBASE_PROJECT_ID` di `.env`?

3. **Error Message:**
   - Copas exact error dari Android Studio/Terminal

4. **Test Mode atau Production:**
   - Firestore dibuat dalam "Test mode" atau "Production mode"?

---

## 🆘 JIKA SEMUA TIDAK BEKERJA

**Nuclear Option - Reset Everything:**

```bash
# 1. Clean project
flutter clean
rm -r pub/
rm pubspec.lock

# 2. Get dependencies
flutter pub get

# 3. Rebuild
flutter run --no-fast-start
```

Atau recreate database:
1. Firebase Console → Firestore → Delete Database
2. Create database baru dengan Test Mode
3. Publish rules di atas
4. Run app
