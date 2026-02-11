# 🗄️ Setup Firestore Database untuk Pengaduan Siswa

## Overview

Database Firestore akan menyimpan semua pengaduan siswa dengan struktur:

```
complaints/
  ├── ADU-20240207-ABC123/
  │   ├── id: "ADU-20240207-ABC123"
  │   ├── studentName: "Andi Wijaya"
  │   ├── nis: "12345"
  │   ├── className: "XII-A"
  │   ├── category: "Bullying"
  │   ├── description: "Ada teman yang..."
  │   ├── submittedDate: 2024-02-07 10:30:00
  │   ├── status: "Menunggu"
  │   └── feedback: null
  │
  └── ADU-20240207-XYZ789/
      ├── id: "ADU-20240207-XYZ789"
      ├── studentName: "Budi Hartanto"
      ├── ...
```

---

## 🚀 Step-by-Step Setup

### Step 1: Buka Firebase Console

1. Buka: https://console.firebase.google.com/
2. Pilih project **"ukk-andre"**

### Step 2: Buat Firestore Database

**2.1** Di sidebar kiri, cari menu **"Firestore Database"**

**2.2** Klik **"Create database"**

**2.3** Pilih options:
```
Database name: (biarkan default)

Location: asia-southeast1 (Jakarta) atau Asia Tenggara
          (pilih yang terdekat dengan lokasimu)

Mode: Start in test mode
      (untuk development - allow all access)
```

**2.4** Klik **"Create"**

⏳ Tunggu proses selesai (± 1-2 menit)

### Step 3: Setup Security Rules

**3.1** Setelah database dibuat, pergi ke tab **"Rules"** di Firestore

**3.2** **HAPUS SEMUA kode yang ada**, kemudian copy dan paste kode berikut (untuk DEVELOPMENT):

```rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /complaints/{complaintId} {
      allow read: if true;
      allow create: if true;
      allow update: if true;
      allow delete: if false;
    }
  }
}
```

**⚠️ PENTING - Langkah-langkah:**
1. **Hapus SEMUA kode lama** di editor Rules (select all → delete)
2. Copy kode di atas
3. Paste ke dalam editor Rules
4. Klik **"Publish"** (tombol biru di kanan atas)
5. Tunggu notifikasi ✅ "Rules published"

**Jika masih error "permission-denied", gunakan ini (Test Mode):**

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

**Troubleshooting:**
- Pastikan **NO typo** di kode rules
- Publish harus **berhasil** (lihat notifikasi hijau)
- Jika tetap error: `flutter clean` → `flutter pub get` → jalankan ulang
- Periksa **Firebase Project ID** di `.env` = ID di Firebase Console

**3.3** Klik **"Publish"**

**Status**: ✅ Rules published

### Step 4: Mulai Accept Data

**Firestore akan otomatis membuat collection `complaints` saat data pertama kali dikirim dari aplikasi.**

Atau Anda bisa manual create collection:

**4.1** Di Firestore Console, klik **"Start collection"**

**4.2** Nama collection: `complaints`

**4.3** Klik **"Next"**

**4.4** Untuk document ID: pilih **"Auto-ID"** (atau manual "ADU-20240207-ABC123" sesuai format)

**4.5** Add field pertama (optional, bisa skip):
```
Field: id
Type: String
Value: ADU-20240207-TEST
```

**4.6** Klik **"Save"**

**Status**: ✅ Collection `complaints` sudah ready

---

## 🔗 Koneksi Aplikasi ke Firestore

**Sudah di-setup otomatis!** Aplikasi Flutter sudah terhubung ke Firestore via:

```dart
// File: lib/services/complaint_service.dart

final FirebaseFirestore _firestore = FirebaseFirestore.instance;

// Submit pengaduan → save ke Firestore
await _firestore.collection('complaints').doc(complaint.id).set(
  complaint.toMap(),
);

// Baca pengaduan → dari Firestore real-time
Stream<List<Complaint>> getComplaintsStream() {
  return _firestore
      .collection('complaints')
      .orderBy('submittedDate', descending: true)
      .snapshots()
      ...
}
```

---

## 🧪 Test Database Connection

### Test 1: Dengan Aplikasi

**1.1** Jalankan aplikasi:
```bash
flutter run
```

**1.2** Submit 1 pengaduan dari form:
```
Nama: Test User
NIS: 99999
Kelas: TEST
Tipe: Bullying
Uraian: Test pengaduan untuk validate database
```

**1.3** Klik **"Kirim Pengaduan"**

**1.4** Lihat pesan sukses

**Status**: ✅ Data terkirim

### Test 2: Verifikasi di Firebase Console

**2.1** Buka Firestore Database di Firebase Console

**2.2** Lihat collection **"complaints"**

**2.3** Cari dokumen dengan ID pattern `ADU-YYYYMMDD-XXXXXX`

**2.4** Buka dokumen tersebut

**Expected output**:
```json
{
  "id": "ADU-20240207-ABC123",
  "studentName": "Test User",
  "nis": "99999",
  "className": "TEST",
  "category": "Bullying",
  "description": "Test pengaduan untuk validate database",
  "submittedDate": 2024-02-07T10:45:32.123Z,
  "status": "Menunggu",
  "feedback": null
}
```

**Status**: ✅ Database bekerja!

---

## 📖 Mengerti Data Structure

### Field Penjelasan:

| Field | Type | Penjelasan |
|-------|------|-----------|
| `id` | String | Nomor unik pengaduan (Auto-generated: ADU-YYYYMMDD-XXXXXX) |
| `studentName` | String | Nama lengkap siswa pengaduan |
| `nis` | String | Nomor Induk Siswa |
| `className` | String | Kelas siswa (contoh: XII-A, X RPL 1) |
| `category` | String | Kategori pengaduan: Bullying, Akademik, Fasilitas, Lainnya |
| `description` | String | Deskripsi detail pengaduan (bisa panjang) |
| `submittedDate` | Timestamp | Tanggal & waktu pengaduan disubmit (auto) |
| `status` | String | Status: "Menunggu", "Proses", "Selesai" |
| `feedback` | String | Feedback/jawaban dari admin (kosong saat dibuat) |

---

## 🔄 Workflow Data

### 1. Siswa Submit Pengaduan

```
Aplikasi Flutter
    ↓
complaint_service.addComplaint()
    ↓
Firestore Database
collection('complaints').doc(id).set(data)
    ↓
✅ Data tersimpan di Firestore
```

### 2. Aplikasi Baca Pengaduan

```
Aplikasi Flutter
    ↓
complaint_service.getComplaintsStream()
    ↓
Firestore Database
.collection('complaints').snapshots()
    ↓
✅ Real-time update ke UI
```

### 3. Admin Update Status

```
Admin Dashboard (Flutter)
    ↓
complaint_service.updateComplaint(id, status)
    ↓
Firestore Database
.collection('complaints').doc(id).update(data)
    ↓
✅ Siswa lihat update real-time
```

---

## ⚙️ Firestore Settings

### Indexes (Optional, untuk Performance)

Untuk query yang lebih cepat, bisa add indexes:

**Recommended indexes:**
```
collection: complaints
fields to index:
  1. submittedDate (Descending) - untuk sort tanggal
  2. status (Ascending) - untuk filter status
  3. category (Ascending) - untuk filter category
```

Firebase akan suggest otomatis saat Anda query complexnya.

---

## 🔒 Security untuk Production

Saat ini menggunakan **Test Mode** (allow semua).

**Sebelum production/live:**

Update rules menjadi:

```rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Complaints collection with proper access control
    match /complaints/{complaintId} {
      allow read: if true;
      
      // Only allow create dengan validation
      allow create: if request.resource.data.keys().hasAll([
        'id', 'studentName', 'nis', 'className', 'category',
        'description', 'submittedDate', 'status'
      ]) && 
      request.resource.data.status == 'Menunggu' &&
      request.resource.data.submittedDate == request.time;
      
      // Allow update dari admin untuk mengubah status dan feedback
      allow update: if true;
      
      // Blokir delete dari client
      allow delete: if false;
    }
  }
}
```

---

## 📊 Monitoring Database

### Cek Usage
1. Firebase Console → Firestore Database
2. Tab **"Usage"**
3. Lihat statistik:
   - Jumlah read operations
   - Jumlah write operations
   - Jumlah documents
   - Storage size

### Backup Database (Penting!)
1. Firestore Console → **Backups**
2. Klik **"Create backup"**
3. Backup automatis setiap hari (recommended)

---

## 🐛 Troubleshooting

### Error: "Permission denied" saat submit pengaduan

**Penyebab**: Security rules blokir akses

**Solusi**:
1. Cek Firestore rules
2. Pastikan ada `allow create: if true;` untuk testing
3. Atau pastikan data match field yang di-require

### Error: "Missing or insufficient permissions"

**Penyebab**: Masalah Firebase initialization atau rules

**Solusi**:
```bash
flutter clean
flutter pub get
flutter run
```

### Data tidak muncul di History tab

**Penyebab**: Stream listener belum active atau no data

**Solusi**:
1. Check di Firestore Console apakah data ada
2. Refresh aplikasi
3. Cek internet connection
4. Cek database rules

### Database sangat lambat/slow

**Penyebab**: 
- Terlalu banyak read operations
- Query tidak optimal
- Indexes kurang

**Solusi**:
1. Add indexes (Firebase auto-suggest)
2. Optimize query di complaint_service.dart
3. Cek quota Firebase

---

## 📱 Tips Penggunaan

### Untuk Development:
```
- Gunakan test mode (allow all)
- Sering clear data untuk testing
- Monitor usage di Firebase Console
```

### Untuk Production:
```
- Setup proper security rules
- Enable automatic backups
- Monitor dengan metrics
- Setup alerts untuk quota limit
```

### Scaling:
```
Saat user banyak:
- Optimize queries dengan indexes
- Implement pagination/infinite scroll
- Cache data di local device
- Consider Cloud Functions untuk auth
```

---

## ✅ Checklist Selesai

- [ ] Firestore Database dibuat
- [ ] Location dipilih
- [ ] Mode: test mode
- [ ] Security rules di-publish
- [ ] Collection `complaints` ready
- [ ] Aplikasi bisa submit pengaduan
- [ ] Data muncul di Firestore Console
- [ ] Admin bisa lihat & update status
- [ ] Real-time update berfungsi di siswa
- [ ] Backup enabled (optional)

---

## 🎉 Database Siap!

Sekarang Firestore sudah fully operational untuk menyimpan pengaduan siswa!

**Next Step**: Jalankan aplikasi dan test submit pengaduan 🚀
