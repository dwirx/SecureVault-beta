# 🎉 SecureVault+ v2.0 - New Features Guide

## ✨ What's New

SecureVault+ v2.0 menambahkan **6 fitur baru yang sangat powerful**:

1. ⏱️ **Auto-Lock Timer** - Auto-lock vault setelah idle
2. 📄 **Individual File Encryption** - Encrypt/decrypt file satu per satu
3. 🖱️ **Right-Click Context Menu** - Encrypt/decrypt via klik kanan
4. 📎 **Encrypted Attachments** - Support images, PDFs, videos
5. ⚡ **Quick Unlock** - Temporary unlock tanpa full decrypt
6. 🔐 **Password Change** - Ganti master password dengan aman

---

## 1. ⏱️ Auto-Lock Timer

### Apa Itu?
Vault otomatis terkunci setelah Anda tidak aktif (idle) selama waktu tertentu. Sangat berguna untuk keamanan otomatis!

### Cara Mengaktifkan:
1. **Settings** → **SecureVault+**
2. Scroll ke **"⏱️ Auto-Lock Timer"**
3. Toggle **"Enable auto-lock"** → ON ✅
4. Pilih timeout:
   - 1 minute (paling aman)
   - 5 minutes (recommended)
   - 10 minutes
   - 15 minutes
   - 30 minutes
   - 1 hour

### Fitur:
- ✅ Mendeteksi aktivitas: typing, klik, buka file
- ✅ Reset timer saat ada aktivitas
- ✅ Countdown di status bar: `⏱️ 4m 30s`
- ✅ Lock semua vault sekaligus
- ✅ Notifikasi saat auto-lock terjadi

### Status Bar Info:
```
🔐 1/3 | ⏱️ 4m 30s
```
- `🔐 1/3` = 1 locked, 3 total vaults
- `⏱️ 4m 30s` = Auto-lock dalam 4 menit 30 detik

### Command:
- **Ctrl+P** → `Toggle auto-lock timer`

### Tips:
- Gunakan **5 minutes** untuk balance antara keamanan dan kemudahan
- Timer akan reset setiap kali Anda mengetik atau klik
- Jika ada file yang sedang diedit, save dulu sebelum auto-lock!

---

## 2. 📄 Individual File Encryption

### Apa Itu?
Sekarang bisa encrypt/decrypt **file individual** (tidak harus folder). Perfect untuk file sensitif spesifik!

### Cara Encrypt File:

#### Metode 1: Right-Click (EASIEST!)
1. **Klik kanan file** di file explorer
2. Pilih **"🔒 Encrypt File"**
3. Masukkan password
4. ✅ Done! File terenkripsi

#### Metode 2: Via Command
1. **Ctrl+P** → `Show encrypted files list`
2. Lihat daftar file terenkripsi

### Cara Decrypt File:
1. **Klik kanan encrypted file**
2. Pilih **"🔓 Decrypt File"**
3. Masukkan password
4. ✅ File kembali normal

### Fitur:
- ✅ Encrypt file mana saja di vault
- ✅ Track semua encrypted files
- ✅ Show di status bar: `📄 5` (5 encrypted files)
- ✅ Support text files dan attachments
- ✅ Independent dari folder encryption

### Supported Files:
- Markdown files (`.md`)
- Text files (`.txt`)
- JSON, YAML, etc
- Images, PDFs, Videos (lihat section Attachments)

---

## 3. 🖱️ Right-Click Context Menu

### Apa Itu?
Tambahan menu klik kanan untuk encrypt/decrypt file & folder dengan cepat!

### File Menu Options:

**Untuk File TIDAK Terenkripsi:**
- 🔒 **Encrypt File** - Encrypt file ini
- ℹ️ **Status: 🔓 Not Encrypted**

**Untuk File TERENKRIPSI:**
- 🔓 **Decrypt File** - Decrypt permanen
- ⚡ **Quick Unlock** - Temporary unlock (lihat section Quick Unlock)
- 🔒 **Lock File** (jika quick unlocked)
- ℹ️ **Status: 🔒 Encrypted** atau **⚡ Quick Unlocked**

### Folder Menu Options:

**Untuk Encrypted Folder:**
- 🔓 **Unlock Folder** - Unlock vault
- 🔒 **Lock Folder** - Lock vault
- ℹ️ **Status: 🔒 Locked** atau **🔓 Unlocked**

**Untuk Folder Biasa:**
- 🔒 **Create Encrypted Vault Here** - Encrypt folder ini

### Cara Pakai:
1. **Klik kanan** file/folder apa saja
2. Lihat menu SecureVault+ di bawah
3. Klik option yang diinginkan
4. ✅ Done!

### Tips:
- Fastest way untuk encrypt/decrypt!
- Status indicator menunjukkan state file
- Menu options berbeda tergantung state file

---

## 4. 📎 Encrypted Attachments

### Apa Itu?
Support encryption untuk **binary files**: images, PDFs, videos, audio!

### Supported Types:

**Images:**
- PNG, JPG, JPEG, GIF, WebP

**Documents:**
- PDF

**Videos:**
- MP4, WebM

**Audio:**
- MP3, WAV, OGG

### Cara Mengaktifkan:
1. **Settings** → **SecureVault+**
2. Scroll ke **"📎 Encrypted Attachments"**
3. Toggle **"Enable attachment encryption"** → ON ✅

### Cara Encrypt Attachment:
1. **Klik kanan image/PDF/video**
2. Pilih **"🔒 Encrypt File"**
3. Masukkan password
4. ✅ File terenkripsi!

### Technical Details:
- Binary files dikonversi ke Base64
- Encrypted dengan AES-256-GCM (sama seperti text)
- Original extension dipreserve
- File size akan sedikit lebih besar (overhead ~33%)

### Use Cases:
- 📷 **Private photos** - Foto sensitif
- 📄 **Confidential PDFs** - Dokumen rahasia
- 🎥 **Personal videos** - Video pribadi
- 🔊 **Voice memos** - Rekaman suara

### Tips:
- Attachment encryption bisa di-disable jika tidak perlu
- File tetap bisa dibuka setelah decrypt
- Support all file types di list

---

## 5. ⚡ Quick Unlock

### Apa Itu?
**Temporary unlock** individual encrypted file tanpa full decryption! File tetap encrypted di disk, tapi bisa dibaca sementara.

### Cara Pakai:
1. **Klik kanan encrypted file**
2. Pilih **"⚡ Quick Unlock"**
3. Masukkan password
4. ✅ File unlocked sementara!

### Fitur:
- ✅ File tetap encrypted di disk
- ✅ Content decrypt di memory only
- ✅ Auto-lock setelah timeout
- ✅ Track quick-unlocked files
- ✅ Lock manual kapan saja

### Timeout Setting:
1. **Settings** → **"⚡ Quick Unlock"**
2. Pilih timeout:
   - 1 minute
   - 5 minutes (recommended)
   - 10 minutes
   - 15 minutes
   - 30 minutes

### Manual Lock:
- **Klik kanan file** → **"🔒 Lock File"**

### Status Indicator:
Settings menunjukkan currently quick-unlocked files:
```
⚡ Currently quick-unlocked files: 2
  • Private Notes.md
  • Secret Document.pdf
```

### Use Cases:
- 📝 **Quick read** - Baca file sebentar tanpa full decrypt
- 🔍 **Search content** - Cari info di encrypted file
- ✏️ **Quick edit** - Edit sebentar lalu auto-lock
- 🔒 **Extra security** - Jaga file tetap encrypted

### Tips:
- Perfect untuk file yang jarang dibuka
- Lebih aman daripada full decrypt
- Auto-lock mencegah lupa lock manual
- Gunakan timeout pendek untuk security maksimal

---

## 6. 🔐 Password Change

### Apa Itu?
Ganti master password dengan aman! **Re-encrypt** semua encrypted content dengan password baru.

### Cara Pakai:
1. **Settings** → **SecureVault+**
2. Scroll ke **"🔐 Password Management"**
3. Klik **"🔐 Change Password"**
4. Masukkan:
   - Current password
   - New password
   - Confirm new password
5. Klik **"🔐 Change Password"**
6. Konfirmasi warning
7. ✅ Wait for re-encryption (progress bar)

### Features:
- ✅ Verify current password
- ✅ Password strength indicator
- ✅ Require strong password (optional)
- ✅ Progress bar during re-encryption
- ✅ Re-encrypt ALL folders & files
- ✅ Works with key file

### Password Requirements:
- Minimum 8 characters (default)
- Strong password requirements (jika enabled):
  - Uppercase letters
  - Lowercase letters
  - Numbers
  - Special characters

### Warning! ⚠️
- **Backup vault before changing password!**
- Re-encryption may take time (depends on data amount)
- Need current password to proceed
- Cannot undo once started

### What Gets Re-Encrypted:
- ✅ All encrypted folders
- ✅ All encrypted files
- ✅ All encrypted attachments
- ✅ Folder salts & IVs regenerated

### Progress Indicator:
```
Re-encrypting folder 2/5: Personal/Secrets
████████░░░░░░░░ 40%
```

### Use Cases:
- 🔒 **Security update** - Periodic password change
- 🚨 **Compromise suspected** - Change immediately
- 👥 **Shared access removal** - Change after sharing
- 🔐 **Stronger password** - Upgrade to better password

### Tips:
- Change password every 3-6 months
- Use password manager untuk password yang kuat
- Keep backup before changing
- Test new password setelah change

---

## 📊 Status Bar Legend

```
🔐 1/3 | 📄 5 | ⏱️ 4m 30s
```

- `🔐 1/3` = 1 locked / 3 total vaults
- `📄 5` = 5 encrypted individual files
- `⏱️ 4m 30s` = Auto-lock countdown

**Click status bar** → Open Quick Menu!

---

## 🎮 Command Palette

New commands available via **Ctrl+P**:

- `Toggle auto-lock timer` - Enable/disable auto-lock
- `Show encrypted files list` - List all encrypted files
- `Open SecureVault+ menu` - Quick menu
- `Create encrypted folder` - New vault
- `Unlock all encrypted folders` - Unlock all
- `Lock all encrypted folders` - Lock all

---

## 🔧 Settings Overview

### ⏱️ Auto-Lock Timer
- Enable auto-lock toggle
- Timeout dropdown (1min - 1hour)
- Current timer display

### 📎 Encrypted Attachments
- Enable attachment encryption
- Supported file types list

### ⚡ Quick Unlock
- Timeout dropdown (1min - 30min)
- Currently unlocked files list

### 🔐 Password Management
- Change password button
- Important warnings

---

## 💡 Pro Tips

### Security Best Practices:
1. ✅ Enable auto-lock (5-10 minutes)
2. ✅ Use strong passwords
3. ✅ Enable key file (two-factor)
4. ✅ Change password periodically
5. ✅ Backup encrypted files
6. ✅ Use quick unlock untuk temporary access

### Performance Tips:
1. Encrypt folders, bukan 100+ individual files
2. Disable attachment encryption jika tidak perlu
3. Use quick unlock untuk frequent access files
4. Lock vaults saat tidak digunakan

### Workflow Recommendations:

**For Maximum Security:**
- Auto-lock: 1-5 minutes
- Quick unlock: 1-5 minutes
- Strong password required: ON
- Key file: Enabled

**For Convenience:**
- Auto-lock: 15-30 minutes
- Quick unlock: 10-15 minutes
- Strong password required: OFF (use strong anyway!)
- Key file: Optional

---

## 🐛 Troubleshooting

### Auto-Lock Not Working?
- Check if enabled in settings
- Check if any vaults are unlocked
- Timer resets on activity

### Can't Encrypt File?
- Check if master password set
- Check if attachment encryption enabled (for binary files)
- Check file permissions

### Quick Unlock Failed?
- Verify password correct
- Check if file actually encrypted
- Try full decrypt instead

### Password Change Failed?
- Verify current password correct
- Check if any folders are locked
- Ensure enough disk space

### Context Menu Not Showing?
- Restart Obsidian
- Check if plugin enabled
- Right-click on vault files only

---

## 📚 Additional Resources

- **Main README.md** - Installation & basic usage
- **CROSS-PLATFORM-GUIDE.md** - Desktop/Mobile sync
- **KEY-FILE-STATUS-GUIDE.md** - Key file management

---

## 🎉 Happy Encrypting!

Sekarang SecureVault+ lebih powerful dengan 6 fitur baru! Explore dan temukan workflow yang paling cocok untuk Anda.

**Remember:** Backup your vault regularly and keep your password safe! 🔒✨
