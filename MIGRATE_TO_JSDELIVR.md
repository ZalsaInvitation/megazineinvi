# 🔄 Migrasi ke jsDelivr CDN (Opsional)

## ⚠️ PENTING: Lakukan SETELAH Push ke GitHub!

Saat ini website menggunakan **local images** (dari folder `images/`). Ini sudah berfungsi dengan baik untuk:
- ✅ Development lokal
- ✅ Firebase Hosting (karena semua file di-deploy)

**jsDelivr CDN** adalah opsional dan memberikan keuntungan:
- ⚡ Loading lebih cepat (global CDN)
- 🌍 Bandwidth unlimited
- 💰 Gratis selamanya

---

## 📋 Kapan Migrasi ke jsDelivr?

Lakukan migrasi **HANYA JIKA**:
1. ✅ Repository sudah di-push ke GitHub
2. ✅ Repository visibility = **Public**
3. ✅ Website sudah live di Firebase Hosting
4. ✅ Semua foto sudah terload dengan baik

---

## 🚀 Cara Migrasi ke jsDelivr

### **Step 1: Pastikan Push ke GitHub Berhasil**

```powershell
git status
git log --oneline
```

Pastikan latest commit sudah di-push.

### **Step 2: Tunggu jsDelivr Indexing (5-10 menit)**

Cek apakah jsDelivr sudah bisa akses file Anda:

```
https://cdn.jsdelivr.net/gh/ZalsaInvitation/megazineinvi@main/images/cover.webp
```

Buka URL di atas di browser:
- ✅ Jika foto muncul = Siap migrasi
- ❌ Jika 404 error = Tunggu beberapa menit lagi

### **Step 3: Update index.html**

Ganti semua path images dari `images/` ke jsDelivr URL.

#### **A. Cover Image (Line ~400)**

**Dari:**
```html
<img src="images/cover.webp" alt="Dilan & Milea" ...>
```

**Ke:**
```html
<img src="https://cdn.jsdelivr.net/gh/ZalsaInvitation/megazineinvi@main/images/cover.webp" alt="Dilan & Milea" ...>
```

#### **B. Countdown Image (Line ~500)**

**Dari:**
```html
<img src="images/countdown.webp" alt="Save The Date Portrait" loading="lazy" ...>
```

**Ke:**
```html
<img src="https://cdn.jsdelivr.net/gh/ZalsaInvitation/megazineinvi@main/images/countdown.webp" alt="Save The Date Portrait" loading="lazy" ...>
```

#### **C. Mempelai Pria (Line ~600)**

**Dari:**
```html
<img src="images/pria.webp" alt="Dilan Ramadhan" loading="lazy" ...>
```

**Ke:**
```html
<img src="https://cdn.jsdelivr.net/gh/ZalsaInvitation/megazineinvi@main/images/pria.webp" alt="Dilan Ramadhan" loading="lazy" ...>
```

#### **D. Mempelai Wanita (Line ~700)**

**Dari:**
```html
<img src="images/wanita.webp" alt="Milea Adnan Hussain" loading="lazy" ...>
```

**Ke:**
```html
<img src="https://cdn.jsdelivr.net/gh/ZalsaInvitation/megazineinvi@main/images/wanita.webp" alt="Milea Adnan Hussain" loading="lazy" ...>
```

#### **E. Gallery Data (JavaScript, Line ~1300)**

**Dari:**
```javascript
const galleryData = [
    { src: 'images/2.webp', caption: 'Moment Bahagia Bersama', category: 'Prewedding' },
    { src: 'images/3.webp', caption: 'Kenangan Indah', category: 'Moments' },
    { src: 'images/4.webp', caption: 'Perjalanan Cinta', category: 'Prewedding' },
    { src: 'images/5.webp', caption: 'Senyum Bahagia', category: 'Moments' },
    { src: 'images/7.webp', caption: 'Janji Suci', category: 'Prewedding' },
    { src: 'images/8.webp', caption: 'Harmoni Cinta', category: 'Moments' }
];
```

**Ke:**
```javascript
const galleryData = [
    { src: 'https://cdn.jsdelivr.net/gh/ZalsaInvitation/megazineinvi@main/images/2.webp', caption: 'Moment Bahagia Bersama', category: 'Prewedding' },
    { src: 'https://cdn.jsdelivr.net/gh/ZalsaInvitation/megazineinvi@main/images/3.webp', caption: 'Kenangan Indah', category: 'Moments' },
    { src: 'https://cdn.jsdelivr.net/gh/ZalsaInvitation/megazineinvi@main/images/4.webp', caption: 'Perjalanan Cinta', category: 'Prewedding' },
    { src: 'https://cdn.jsdelivr.net/gh/ZalsaInvitation/megazineinvi@main/images/5.webp', caption: 'Senyum Bahagia', category: 'Moments' },
    { src: 'https://cdn.jsdelivr.net/gh/ZalsaInvitation/megazineinvi@main/images/7.webp', caption: 'Janji Suci', category: 'Prewedding' },
    { src: 'https://cdn.jsdelivr.net/gh/ZalsaInvitation/megazineinvi@main/images/8.webp', caption: 'Harmoni Cinta', category: 'Moments' }
];
```

### **Step 4: Commit & Push Update**

```powershell
git add index.html
git commit -m "Migrate images to jsDelivr CDN"
git push origin main
```

### **Step 5: Verifikasi**

1. Tunggu GitHub Actions selesai deploy
2. Buka: `https://megazineinvi.web.app`
3. Pastikan semua foto terload dari jsDelivr
4. Cek di Network tab DevTools (F12) → filter "jsdelivr"

---

## 🔄 Cara Revert (Kembali ke Local)

Jika ada masalah dengan jsDelivr, kembalikan ke local path:

```powershell
# Revert commit terakhir
git revert HEAD

# Atau edit manual index.html (ganti jsDelivr URL ke images/)
git add index.html
git commit -m "Revert to local images"
git push origin main
```

---

## 🆚 Perbandingan Local vs jsDelivr

| Fitur | Local Path (`images/`) | jsDelivr CDN |
|-------|------------------------|--------------|
| **Loading Speed** | ⚡ Cepat (Firebase CDN) | ⚡⚡ Sangat Cepat (Global CDN) |
| **Setup** | ✅ Mudah | ⚠️ Butuh GitHub Public Repo |
| **Bandwidth** | 🟡 Limited (Firebase free tier) | 🟢 Unlimited & Gratis |
| **Maintenance** | ✅ Simpel | 🟡 Update = commit + push |
| **Offline Dev** | ✅ Works | ❌ Butuh internet |
| **Recommendation** | ✅ **Default** (Firebase sudah cukup) | ⚡ Advanced (untuk optimize) |

---

## 💡 Kesimpulan

**Untuk kebanyakan kasus, local path (`images/`) sudah cukup!**

Firebase Hosting sudah menggunakan CDN sendiri yang cepat. jsDelivr hanya memberikan sedikit improvement dan lebih cocok untuk:
- 🌍 Traffic global yang tinggi
- 💾 Website static yang tidak sering update
- 🎓 Learning purpose / portfolio showcase

**Rekomendasi:** 
- ✅ Gunakan **local path** untuk development & production
- ⚡ Migrasi ke jsDelivr hanya jika perlu optimize lebih lanjut

---

**Current Status:** ✅ Website menggunakan local images (Firebase Hosting CDN)  
**Next Step:** Push ke GitHub → Deploy → Test → (Opsional) Migrasi ke jsDelivr
