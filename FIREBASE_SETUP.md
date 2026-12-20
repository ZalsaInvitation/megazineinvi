# 🔥 Setup Firebase Realtime Database untuk RSVP

## 📋 Langkah-langkah Setup Firebase

### 1️⃣ Buat Project Firebase

1. Buka [Firebase Console](https://console.firebase.google.com/)
2. Klik **"Add project"** atau **"Tambah project"**
3. Masukkan nama project (contoh: `wedding-dilan-milea`)
4. Ikuti wizard setup (disable Google Analytics jika tidak perlu)
5. Klik **"Create project"**

### 2️⃣ Setup Realtime Database

1. Di sidebar kiri, klik **"Build"** → **"Realtime Database"**
2. Klik **"Create Database"**
3. Pilih lokasi server (pilih yang terdekat, misal: `asia-southeast1` untuk Singapore)
4. Pilih mode: **"Start in test mode"** (untuk development)
   - Nanti bisa diubah ke production mode
5. Klik **"Enable"**

### 3️⃣ Atur Security Rules (Penting!)

Di tab **"Rules"**, ganti dengan rules ini:

```json
{
  "rules": {
    "rsvp": {
      ".read": true,
      ".write": true,
      "$rsvpId": {
        ".validate": "newData.hasChildren(['name', 'status', 'message', 'guestCount', 'timestamp'])"
      }
    }
  }
}
```

**Penjelasan:**
- `.read: true` - Semua orang bisa baca RSVP (untuk tampil di website)
- `.write: true` - Semua orang bisa kirim RSVP (agar tamu bisa submit)
- `.validate` - Validasi data yang masuk harus punya field yang benar

⚠️ **Untuk production**, gunakan rules yang lebih ketat!

### 4️⃣ Dapatkan Konfigurasi Firebase

1. Klik ⚙️ icon (Settings) di sidebar
2. Klik **"Project settings"**
3. Scroll ke bawah ke bagian **"Your apps"**
4. Klik icon **Web** (</>) untuk register web app
5. Masukkan nama app (contoh: `Wedding Invitation`)
6. **JANGAN** centang "Firebase Hosting" (kecuali mau pakai hosting Firebase)
7. Klik **"Register app"**
8. Copy konfigurasi Firebase yang muncul

### 5️⃣ Update Konfigurasi di index.html

Buka file `index.html`, cari bagian ini (sekitar baris 44-56):

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.firebaseio.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

**GANTI** dengan konfigurasi yang Anda copy dari Firebase Console!

Contoh:
```javascript
const firebaseConfig = {
    apiKey: "AIzaSyAbc123XYZ...",
    authDomain: "wedding-dilan-milea.firebaseapp.com",
    databaseURL: "https://wedding-dilan-milea-default-rtdb.asia-southeast1.firebasedatabase.app",
    projectId: "wedding-dilan-milea",
    storageBucket: "wedding-dilan-milea.appspot.com",
    messagingSenderId: "123456789012",
    appId: "1:123456789012:web:abc123def456"
};
```

### 6️⃣ Test RSVP

1. Jalankan server lokal:
   ```bash
   python -m http.server 8000
   ```

2. Buka browser: `http://localhost:8000`

3. Klik "Buka Undangan"

4. Scroll ke bagian RSVP

5. Isi form dan submit

6. Cek Firebase Console → Realtime Database, data harus muncul!

---

## 🎯 Struktur Data di Firebase

Data RSVP akan tersimpan seperti ini:

```
wedding-dilan-milea-default-rtdb/
└── rsvp/
    ├── -NXa1b2c3d4e5f6g7/
    │   ├── name: "Budi Santoso"
    │   ├── status: "Hadir"
    │   ├── guestCount: 2
    │   ├── message: "Selamat untuk kalian berdua!"
    │   ├── timestamp: 1704067200000
    │   └── createdAt: "2024-01-01T00:00:00.000Z"
    ├── -NXa2b3c4d5e6f7g8/
    │   ├── name: "Siti Aminah"
    │   └── ...
    └── ...
```

---

## 🔒 Security Rules untuk Production

Ketika sudah live, ganti rules dengan yang lebih aman:

```json
{
  "rules": {
    "rsvp": {
      ".read": true,
      ".write": "!data.exists() && newData.exists()",
      "$rsvpId": {
        ".validate": "newData.hasChildren(['name', 'status', 'message', 'guestCount', 'timestamp']) && newData.child('name').isString() && newData.child('status').isString() && newData.child('message').isString() && newData.child('guestCount').isNumber()"
      }
    }
  }
}
```

**Penjelasan:**
- `.write: "!data.exists() && newData.exists()"` - Hanya bisa create baru, tidak bisa edit/delete
- Validasi tipe data (string, number)

---

## 🚀 Deployment

### Option 1: Firebase Hosting (Gratis)

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

### Option 2: Netlify / Vercel

Upload folder `megazine` ke Netlify atau Vercel.

---

## 📊 Monitoring RSVP

**Via Firebase Console:**
1. Buka Firebase Console
2. Klik "Realtime Database"
3. Lihat data realtime masuk

**Via Website:**
Scroll ke bagian "Buku Tamu & Ucapan Selamat" - data akan muncul otomatis!

---

## ❓ Troubleshooting

### RSVP tidak tersimpan
- ✅ Cek Firebase Config sudah benar?
- ✅ Cek Database Rules sudah di-publish?
- ✅ Buka Console Browser (F12), lihat error di tab Console

### Data tidak muncul realtime
- ✅ Refresh halaman
- ✅ Cek koneksi internet
- ✅ Cek Database URL di config

### Error "Permission Denied"
- ✅ Cek Database Rules, pastikan `.read` dan `.write` adalah `true`

---

## 📞 Support

Jika ada kendala, cek dokumentasi:
- [Firebase Realtime Database Docs](https://firebase.google.com/docs/database)
- [Firebase Security Rules](https://firebase.google.com/docs/database/security)

---

**Selamat! RSVP Realtime Anda sudah siap! 🎉**
