# 🔗 FormKit - Link Generator Guide

## 📋 Apa itu FormKit?

**FormKit** adalah halaman khusus untuk membuat link undangan personal dengan nama tamu yang bisa langsung dibagikan via WhatsApp atau copy link.

## 🎯 Fitur

✅ **Input Nama Tamu** - Masukkan nama orang yang diundang  
✅ **Generate Link Otomatis** - Link dengan parameter `?to=NamaTamu`  
✅ **Share via WhatsApp** - Template pesan sudah disiapkan  
✅ **Copy Link** - Copy dengan 1 klik  
✅ **Desain Matching** - Sama dengan halaman utama  

## 🌐 URL FormKit

```
https://megazineinvi.web.app/formkit.html
```

## 💡 Cara Menggunakan

### 1. **Buka FormKit**
   - Akses: `https://megazineinvi.web.app/formkit.html`
   - Atau klik tombol "FormKit" di footer halaman utama

### 2. **Masukkan Nama Tamu**
   - Contoh: `Budi Santoso`
   - Contoh: `Keluarga Rahmat`
   - Contoh: `Ibu Siti & Keluarga`

### 3. **Klik "Generate Link"**
   - Link otomatis dibuat: `https://megazineinvi.web.app?to=Budi%20Santoso`

### 4. **Bagikan**
   - **WhatsApp**: Klik tombol hijau, template pesan sudah siap
   - **Copy Link**: Klik tombol copy, paste di chat/email/sms

## 📱 Contoh Hasil Link

**Input:** `Budi Santoso`  
**Output:** `https://megazineinvi.web.app?to=Budi%20Santoso`

Ketika tamu buka link, nama mereka akan muncul di cover page:
```
Kepada Yth. Bapak/Ibu/Saudara/i
Budi Santoso
```

## 📝 Template WhatsApp

Pesan yang otomatis dibuat:

```
✨ *Undangan Pernikahan* ✨

Kepada Yth.
*Budi Santoso*

Kami mengundang Anda untuk hadir di pernikahan kami:

💑 *Dilan & Milea*
📅 Sabtu, 12 September 2027
📍 The Glass House, Bandung

Silakan buka undangan digital Anda:
https://megazineinvi.web.app?to=Budi%20Santoso

Terima kasih! 🙏
```

## 🛠️ Kustomisasi

### Ganti Base URL

Edit file `formkit.html` line ~267:

```javascript
const baseURL = 'https://megazineinvi.web.app';
```

Ganti dengan URL Firebase Hosting Anda.

### Edit Template WhatsApp

Edit file `formkit.html` line ~317:

```javascript
const message = `✨ *Undangan Pernikahan* ✨\n\n...`;
```

Sesuaikan dengan detail acara Anda.

## 🎨 Desain Features

- ✅ Responsive mobile-first
- ✅ Magazine-style editorial design
- ✅ Gold shimmer effects
- ✅ Smooth animations
- ✅ Toast notifications
- ✅ Icon-based UI

## 📂 File Structure

```
megazineinvi/
├── index.html          # Halaman undangan utama
├── formkit.html        # Halaman generator link (BARU!)
├── firebase.json       # Firebase config
└── images/            # Asset images
```

## 🚀 Deployment

FormKit akan otomatis ter-deploy ke Firebase bersama file lainnya:

```bash
git add formkit.html index.html
git commit -m "Add FormKit - invitation link generator"
git push origin main
```

GitHub Actions akan auto-deploy ke Firebase Hosting.

## ✅ Testing

1. Buka: `https://megazineinvi.web.app/formkit.html`
2. Input nama: `Test User`
3. Generate link
4. Test share WhatsApp
5. Test copy link
6. Buka link di tab baru, pastikan nama muncul di cover

## 💡 Tips

- Gunakan FormKit untuk buat banyak link sekaligus
- Save semua link di spreadsheet (Excel/Google Sheets)
- Kolom: Nama | Link | Status Kirim | RSVP
- Track siapa yang sudah dikasih undangan

## 🔗 Integration dengan RSVP

Nama tamu dari URL parameter `?to=` akan otomatis muncul:
1. Di cover page (Tamu Kehormatan)
2. Bisa digunakan untuk auto-fill form RSVP (optional enhancement)

---

**Created by:** ZalsaInvitation  
**Website:** https://megazineinvi.web.app  
**FormKit:** https://megazineinvi.web.app/formkit.html
