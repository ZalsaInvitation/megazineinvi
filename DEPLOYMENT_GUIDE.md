# 🚀 Panduan Deployment ke GitHub & Firebase

## ✅ Yang Sudah Selesai

1. ✅ Git repository sudah diinisialisasi
2. ✅ Semua URL jsDelivr sudah diupdate ke: `ZalsaInvitation/megazineinvi`
3. ✅ File `.gitignore` sudah dibuat
4. ✅ Initial commit sudah dibuat
5. ✅ Remote origin sudah ditambahkan: `https://github.com/ZalsaInvitation/megazineinvi.git`
6. ✅ Branch sudah direname ke `main`

---

## 📋 Langkah Selanjutnya

### 1. **Buat Repository di GitHub** (Jika belum ada)

1. Buka browser, masuk ke: https://github.com/new
2. **Repository name**: `megazineinvi`
3. **Description**: `Wedding Invitation Website for Dilan & Milea`
4. **Visibility**: Public (PENTING! Harus public agar jsDelivr bisa akses images)
5. **JANGAN** centang "Add README", "Add .gitignore", atau "Choose license"
6. Klik **Create repository**

---

### 2. **Push ke GitHub**

Jalankan perintah berikut di PowerShell (di folder project):

```powershell
git push -u origin main
```

**Catatan:** 
- Jika diminta login GitHub, masukkan:
  - Username: `ZalsaInvitation`
  - Password: Gunakan **Personal Access Token** (bukan password biasa)
  
- **Cara Membuat Personal Access Token:**
  1. Buka: https://github.com/settings/tokens
  2. Klik **Generate new token** → **Generate new token (classic)**
  3. Note: `megazineinvi deployment`
  4. Expiration: `90 days` atau sesuai kebutuhan
  5. Centang scope: **repo** (full control)
  6. Klik **Generate token**
  7. **COPY TOKEN** yang muncul (hanya tampil sekali!)
  8. Gunakan token ini sebagai password saat push

---

### 3. **Tunggu jsDelivr Indexing**

Setelah push berhasil:

1. **Tunggu 5-10 menit** agar jsDelivr mengindeks file images Anda
2. Cek apakah sudah terindeks dengan buka URL ini di browser:
   ```
   https://cdn.jsdelivr.net/gh/ZalsaInvitation/megazineinvi@main/images/cover.webp
   ```
3. Jika muncul gambar ✅, berarti sudah terindeks
4. Jika error 404 ❌, tunggu beberapa menit lagi

---

### 4. **Deploy ke Firebase Hosting**

Setelah push berhasil, **GitHub Actions** akan otomatis:

1. ✅ Build project Anda
2. ✅ Deploy ke Firebase Hosting
3. ✅ Website live di: `https://megazineinvi.web.app`

**Cara Cek Status Deployment:**

1. Buka repository GitHub: https://github.com/ZalsaInvitation/megazineinvi
2. Klik tab **Actions**
3. Lihat workflow **Deploy to Firebase Hosting on merge**
4. Jika berwarna hijau ✅ = deployment sukses
5. Jika merah ❌ = ada error, cek log untuk troubleshoot

---

## 🔍 Troubleshooting

### ❌ Push Gagal - Authentication Error

**Solusi:**
```powershell
# Gunakan Git Credential Manager atau Personal Access Token
git config --global credential.helper wincred
git push -u origin main
```

Masukkan:
- Username: `ZalsaInvitation`
- Password: **Personal Access Token** (bukan password biasa)

---

### ❌ GitHub Actions Workflow Gagal

**Penyebab:**
- Firebase service account belum di-set

**Solusi:**
1. Buka: https://github.com/ZalsaInvitation/megazineinvi/settings/secrets/actions
2. Klik **New repository secret**
3. Name: `FIREBASE_SERVICE_ACCOUNT_MEGAZINEINVI`
4. Value: (Dapatkan dari Firebase CLI dengan perintah):
   ```powershell
   firebase apps:sdkconfig web
   ```
5. Klik **Add secret**
6. Re-run workflow di tab Actions

---

### ❌ jsDelivr Images Tidak Muncul (404)

**Penyebab:**
1. Repository masih private (harus public)
2. Belum ter-indeks (tunggu 5-10 menit)
3. Path file salah

**Solusi:**
1. Pastikan repository **Public**:
   - Buka: https://github.com/ZalsaInvitation/megazineinvi/settings
   - Scroll ke bawah → Danger Zone
   - Klik **Change visibility** → **Public**

2. Purge jsDelivr cache (force refresh):
   ```
   https://purge.jsdelivr.net/gh/ZalsaInvitation/megazineinvi@main/images/cover.webp
   ```

3. Cek kembali setelah beberapa menit

---

## 🎯 Checklist Final

Sebelum share undangan, pastikan semua ini OK:

- [ ] Repository sudah Public
- [ ] Push ke GitHub berhasil
- [ ] jsDelivr images terload (cek di browser)
- [ ] GitHub Actions workflow berhasil (hijau ✅)
- [ ] Website live di `https://megazineinvi.web.app`
- [ ] Background music berfungsi
- [ ] RSVP form terhubung ke Firebase Realtime Database
- [ ] Countdown timer berjalan
- [ ] Gallery carousel beranimasi
- [ ] Semua foto terload dari jsDelivr (lazy loading)

---

## 📱 Cara Share Undangan

Setelah semua OK, share link ini:

```
https://megazineinvi.web.app?to=NamaTamu
```

**Contoh:**
- `https://megazineinvi.web.app?to=Budi%20Santoso`
- `https://megazineinvi.web.app?to=Keluarga%20Rahmat`

Nama tamu akan muncul di cover page!

---

## 🎉 Selamat!

Website undangan Anda siap digunakan! 🥳

Jika ada pertanyaan atau kendala, hubungi developer atau cek dokumentasi GitHub.

---

**Created by:** ZalsaInvitation  
**Project:** Megazine Wedding Invitation  
**Tech Stack:** HTML, Tailwind CSS, Firebase, jsDelivr CDN, GitHub Actions
