# 🔗 Cara Update jsDelivr URL

## 📝 Langkah-langkah:

### **1. Dapatkan Info GitHub Anda**

Buka repository GitHub Anda, lihat URL-nya:
```
https://github.com/USERNAME/REPOSITORY-NAME
```

Contoh:
```
https://github.com/johndoe/wedding-invitation
```

Maka:
- **USERNAME** = `johndoe`
- **REPOSITORY-NAME** = `wedding-invitation`

---

### **2. Update URL di index.html**

Buka file `index.html`, lakukan **Find & Replace** (Ctrl+H):

#### **Find (cari):**
```
YOUR_USERNAME/YOUR_REPO
```

#### **Replace (ganti dengan):**
```
johndoe/wedding-invitation
```
(Ganti `johndoe` dan `wedding-invitation` dengan milik Anda!)

Klik **Replace All**

---

### **3. Contoh URL Setelah Diganti**

**Sebelum:**
```html
<img src="https://cdn.jsdelivr.net/gh/YOUR_USERNAME/YOUR_REPO@main/images/cover.webp">
```

**Sesudah:**
```html
<img src="https://cdn.jsdelivr.net/gh/johndoe/wedding-invitation@main/images/cover.webp">
```

---

### **4. Verifikasi jsDelivr URL**

Setelah push ke GitHub, test URL di browser:
```
https://cdn.jsdelivr.net/gh/johndoe/wedding-invitation@main/images/cover.webp
```

Harus muncul gambarnya! ✅

---

## 🎯 Semua URL yang Perlu Diganti:

1. **Cover:** `YOUR_USERNAME/YOUR_REPO@main/images/cover.webp`
2. **Countdown:** `YOUR_USERNAME/YOUR_REPO@main/images/countdown.webp`
3. **Pria:** `YOUR_USERNAME/YOUR_REPO@main/images/pria.webp`
4. **Wanita:** `YOUR_USERNAME/YOUR_REPO@main/images/wanita.webp`
5. **Galeri:**
   - `YOUR_USERNAME/YOUR_REPO@main/images/2.webp`
   - `YOUR_USERNAME/YOUR_REPO@main/images/3.webp`
   - `YOUR_USERNAME/YOUR_REPO@main/images/4.webp`
   - `YOUR_USERNAME/YOUR_REPO@main/images/5.webp`
   - `YOUR_USERNAME/YOUR_REPO@main/images/7.webp`
   - `YOUR_USERNAME/YOUR_REPO@main/images/8.webp`

---

## ⚡ Keuntungan jsDelivr + Lazy Loading:

### **jsDelivr CDN:**
✅ **Fast** - Server di seluruh dunia  
✅ **Free** - Unlimited bandwidth  
✅ **Cached** - Foto di-cache untuk load cepat  
✅ **Reliable** - 99.9% uptime  

### **Lazy Loading:**
✅ **Faster initial load** - Foto cover load duluan  
✅ **Save bandwidth** - Foto baru load saat mau dilihat  
✅ **Better UX** - Halaman terasa lebih cepat  
✅ **SEO friendly** - Google suka lazy loading  

---

## 🧪 Cara Test:

1. **Push ke GitHub** terlebih dahulu:
   ```bash
   git add .
   git commit -m "Add images and update to jsDelivr CDN"
   git push
   ```

2. **Tunggu ~5 menit** (jsDelivr perlu index files baru)

3. **Test URL** di browser:
   ```
   https://cdn.jsdelivr.net/gh/USERNAME/REPO@main/images/cover.webp
   ```

4. **Refresh website** Anda

5. **Buka DevTools** (F12) → tab **Network**
   - Filter: **Img**
   - Lihat foto load dari `cdn.jsdelivr.net` ✅
   - Foto selain cover load saat scroll (lazy) ✅

---

## 🔍 Troubleshooting:

### **Error 404 - File not found:**
- Pastikan file sudah ter-push ke GitHub
- Cek path/nama file benar (case-sensitive!)
- Tunggu 5-10 menit untuk jsDelivr indexing

### **Foto tidak muncul:**
- Cek Console browser (F12) untuk error
- Test URL langsung di browser
- Pastikan `@main` sesuai dengan branch name

### **Lazy loading tidak jalan:**
- Normal! Lazy loading hanya untuk browser modern
- Test dengan scroll halaman pelan-pelan

---

## 📦 File Structure (GitHub):

```
wedding-invitation/          ← Repo name
├── images/
│   ├── cover.webp
│   ├── countdown.webp
│   ├── pria.webp
│   ├── wanita.webp
│   ├── 2.webp
│   ├── 3.webp
│   ├── 4.webp
│   ├── 5.webp
│   ├── 7.webp
│   └── 8.webp
├── audio/
│   └── Bruno Mars - Marry You.mp3
└── index.html
```

---

**Selamat! Undangan Anda sekarang menggunakan CDN global! 🌎✨**
