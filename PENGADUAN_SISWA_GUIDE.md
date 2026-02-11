# 📋 Panduan Fitur Pengaduan Siswa

## 🎯 Overview Fitur

Aplikasi memiliki fitur lengkap untuk pengaduan siswa:

### Untuk Siswa:
- ✅ Submit pengaduan (tanpa perlu login)
- ✅ Lihat riwayat pengaduan yang telah disubmit
- ✅ Track status pengaduan (Menunggu/Proses/Selesai)
- ✅ Baca feedback dari admin

### Untuk Admin:
- ✅ Login dengan email & password
- ✅ Lihat semua pengaduan masuk
- ✅ Filter & sort pengaduan
- ✅ Ubah status pengaduan
- ✅ Berikan feedback ke siswa

---

## 📱 User Flow Pengaduan Siswa

### 1️⃣ Siswa Membuka Aplikasi

```
Home Page
├── Login Admin (untuk admin saja)
└── Form Pengaduan (untuk semua siswa)
```

### 2️⃣ Siswa Klik "Form Pengaduan"

Akan melihat 2 Tab:
- **Tab 1: Form Pengaduan** (untuk submit baru)
- **Tab 2: Riwayat Pengaduan** (untuk lihat history)

### 3️⃣ Siswa Isi Form Pengaduan

**Fields yang harus diisi:**

1. **Nama Siswa** (Required)
   - Text field untuk input nama lengkap
   - Contoh: "Andi Wijaya"

2. **NIS** (Required) - Nomor Induk Siswa
   - Numeric field
   - Contoh: "12345"

3. **Kelas** (Required)
   - Text field
   - Contoh: "XII-A" atau "X RPL 1"

4. **Tipe Pengaduan** (Required) - Dropdown
   - Bullying (perundungan)
   - Akademik (masalah belajar)
   - Fasilitas (keluhan fasilitas)
   - Lainnya (masalah lain)
   - **Catatan**: Dropdown hanya aktif setelah 3 field pertama diisi

5. **Uraian Pengaduan** (Required)
   - Text area (5 baris)
   - Penjelasan detail tentang pengaduan
   - **Catatan**: Text field hanya aktif setelah semua field di atas diisi

### 4️⃣ Submit Pengaduan

- Klik tombol **"Kirim Pengaduan"**
- Sistem akan:
  ```
  1. Generate nomor pengaduan otomatis (ADU-20240207-ABC123)
  2. Simpan ke Firestore
  3. Tampilkan pesan sukses
  4. Clear form untuk pengaduan baru
  ```

### 5️⃣ Siswa Bisa Lihat Riwayat

Di Tab **"Riwayat Pengaduan"**:
- Lihat semua pengaduan yang sudah disubmit
- Bisa search berdasarkan:
  - Nama siswa
  - NIS
  - Kategori
  - Kelas
- Lihat status pengaduan (warna beda):
  - 🔴 **Menunggu** (red)
  - 🟡 **Proses** (yellow)
  - 🟢 **Selesai** (green)
- Lihat feedback dari admin (jika ada)

---

## 🔐 Authentication

### Pengaduan Siswa:
- **Tidak perlu login** - Siswa bisa langsung submit
- Identification menggunakan: **Nama + NIS + Kelas**
- Tidak ada akun siswa individual

### Admin:
- **Wajib login** dengan Email & Password
- Login via Firebase Authentication
- Session akan tersimpan

---

## 📊 Data Structure (Firestore)

```
complaints/
  └── {complaintId}
      ├── id: string              (ADU-20240207-ABC123)
      ├── studentName: string     (Nama siswa)
      ├── nis: string             (Nomor induk siswa)
      ├── className: string       (Kelas)
      ├── category: string        (Bullying/Akademik/Fasilitas/Lainnya)
      ├── description: string     (Uraian pengaduan)
      ├── submittedDate: timestamp (Waktu submit)
      ├── status: string          (Menunggu/Proses/Selesai)
      └── feedback: string        (Jawaban dari admin, optional)
```

---

## 🧑‍💼 Admin Dashboard - Manage Pengaduan

### Admin dapat:

#### 1. Login
```
Email: admin@example.com
Password: (password yang dibuat di Firebase)
```

#### 2. Lihat Pengaduan
**Tab 1: Menunggu Ditangani**
- Hanya menampilkan pengaduan dengan status "Menunggu"
- Real-time update

**Tab 2: Semua Pengaduan**
- Tampilkan semua pengaduan
- Dengan filter & search options

#### 3. Filter Pengaduan
Tersedia options:
- **Status**: Semua, Menunggu, Proses, Selesai
- **Kategori**: Semua, Bullying, Akademik, Fasilitas, Lainnya
- **Tanggal**: Filter by date atau month
- **Sort**: Terbaru atau Terlama

#### 4. Lihat Detail & Ubah Status
- Klik pengaduan untuk lihat detail
- Ubah status dari Menunggu → Proses → Selesai
- Berikan feedback/jawaban ke siswa

#### 5. Search
- Cari berdasarkan nama siswa
- Cari berdasarkan NIS
- Real-time search

---

## 🎓 Workflow Lengkap (Contoh Kasus)

### Skenario: Siswa Ada Masalah Bullying

**Hari 1 - Siswa:**
```
1. Buka aplikasi
2. Klik "Form Pengaduan"
3. Isi form:
   - Nama: Budi Hartanto
   - NIS: 22001
   - Kelas: X RPL 1
   - Tipe: Bullying
   - Uraian: Ada teman yang sering bully saya di kelas...
4. Klik "Kirim Pengaduan"
5. Sistem generate: ADU-20240207-XYZ123
6. Pengaduan masuk Firestore dengan status "Menunggu"
```

**Hari 1 - Admin:**
```
1. Login ke Admin Dashboard
2. Lihat pengaduan baru di Tab "Menunggu Ditangani"
3. Klik untuk lihat detail pengaduan dari Budi
4. Ubah status: Menunggu → Proses
5. Catat untuk follow up dengan siswa
```

**Hari 3 - Admin:**
```
1. Sudah melakukan investigasi
2. Login ke Admin Dashboard
3. Cari pengaduan dari Budi (ADU-20240207-XYZ123)
4. Ubah status: Proses → Selesai
5. Berikan feedback: "Sudah dihandle, teman Anda sudah dipanggil..."
```

**Hari 3 - Siswa:**
```
1. Buka aplikasi, Tab "Riwayat Pengaduan"
2. Lihat pengaduan dengan status "Selesai" (warna hijau)
3. Baca feedback dari admin
4. Masalah terselesaikan ✅
```

---

## 🔄 Status Pengaduan

### Status Flow:

```
Menunggu
  ↓ (Admin mulai handle)
Proses
  ↓ (Admin selesai handle)
Selesai
```

### Warna Status:
- 🔴 **Merah** = Menunggu (ada pengaduan baru)
- 🟡 **Kuning** = Proses (sedang ditangani)
- 🟢 **Hijau** = Selesai (selesai ditangani)

---

## 📱 UI/UX Details

### Complaint Form Tab

```
┌─────────────────────────────────────┐
│ Form Pengaduan | Riwayat Pengaduan  │
├─────────────────────────────────────┤
│                                     │
│  [Nama Siswa        ]               │
│                                     │
│  [NIS               ]               │
│                                     │
│  [Kelas             ]               │
│                                     │
│  [Tipe Pengaduan    ▼ ] (disabled)  │
│                                     │
│  [Uraian Pengaduan                 │
│   ······················ ] (des)   │
│                                     │
│  [ Kirim Pengaduan ]                │
│                                     │
└─────────────────────────────────────┘
```

### Riwayat Pengaduan Tab

```
┌──────────────────────────┐
│ 🔍 Cari pengaduan...     │
├──────────────────────────┤
│ Andi Wijaya              │
│ NIS: 12345, Kelas: XII-A│
│ Kategori: Bullying       │
│ Status: ✅ Selesai       │
│ Diajukan: 2024-02-07     │
│ Feedback Admin: ...      │
├──────────────────────────┤
│ Budi Hartanto            │
│ NIS: 22001, Kelas: X-1   │
│ Kategori: Akademik       │
│ Status: ⏳ Menunggu      │
└──────────────────────────┘
```

---

## ⚡ Real-time Features

```
🔄 Real-time updates:
- Ketika admin ubah status → siswa lihat langsung
- Ketika admin beri feedback → siswa lihat langsung
- Tidak perlu refresh/logout-login
```

Teknologi: **Firestore Stream/Snapshot listeners**

---

## 🔒 Security & Privacy

### Current Setup (Testing):
- Test mode pada Firestore (allow all)
- Bisa diubah saat production

### Recommended (Production):
- Firestore rules berdasarkan user auth
- Encrypt sensitive data
- Rate limiting untuk submit pengaduan

---

## 📈 Analytics (Optional Future)

Bisa ditambahkan:
- Statistik pengaduan per bulan
- Grafik kategori pengaduan terbanyak
- Response time average admin
- Dashboard analytics untuk admin

---

## 🐛 Known Limitations

### Current Version:
- Siswa tidak perlu login (berbasis NIS)
- Tidak ada notifikasi push (bisa ditambah)
- Tidak ada attachment/file upload (bisa ditambah)
- Tidak ada rating/feedback dari siswa ke admin (bisa ditambah)

### Bisa Ditambah di Versi Berikutnya:
- ✅ Siswa login dengan NIS/email
- ✅ File upload untuk supporting docs
- ✅ Push notifications
- ✅ Rating sistem
- ✅ Admin reply email ke siswa
- ✅ Print/export pengaduan

---

## 🎯 Testing Checklist

**Test Login & Navigation:**
- [ ] Buka Home Page
- [ ] Click "Form Pengaduan"
- [ ] Lihat 2 tab: Form Pengaduan & Riwayat

**Test Form Submission:**
- [ ] Isi form lengkap
- [ ] Click "Kirim Pengaduan"
- [ ] Lihat pesan sukses
- [ ] Form clear otomatis

**Test History Tab:**
- [ ] Click Riwayat Pengaduan tab
- [ ] Lihat pengaduan yang baru disubmit
- [ ] Try search/filter
- [ ] Lihat status dengan warna tepat

**Test Admin Features:**
- [ ] Login dengan admin account
- [ ] Lihat pengaduan yang baru
- [ ] Click detail pengaduan
- [ ] Ubah status
- [ ] Beri feedback
- [ ] Back ke siswa, lihat update real-time

**Test Real-time Updates:**
- [ ] 2 device/browser: satu siswa, satu admin
- [ ] Admin ubah status
- [ ] Siswa lihat update otomatis (tanpa refresh)

---

## 📞 Support & Next Steps

Untuk customize atau add features:
1. Hubungi developer
2. Jelaskan requirement baru
3. Integrate ke existing code
4. Test dan deploy

---

**Status**: ✅ Production Ready untuk launching!
