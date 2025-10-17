# SecureVault+ untuk Obsidian

🔐 **Enkripsi AES-256 untuk folder Obsidian - Satu password, vault aman di mana pun.**

## ✨ Fitur

### Fitur Inti
- 🔒 **Enkripsi AES-256**: Folder dan file terenkripsi dengan standar militer
- 📱 **Cross-Platform**: Works on Windows, macOS, Linux, Android, iOS
- 🔄 **Sync-Safe**: Tetap aman meski di-sync via iCloud, Dropbox, atau Obsidian Sync
- 🚀 **Easy to Use**: UI sederhana, tidak ribet

### Fitur Lanjutan
- ⏰ **Auto-Lock**: Otomatis mengunci setelah timeout (default 5 menit)
- 👁️ **Stealth Mode**: Sembunyikan folder terenkripsi dari file explorer
- 💾 **Auto Backup**: Backup otomatis folder terenkripsi
- 🎯 **Granular Encryption**: Enkripsi folder lengkap atau file tertentu saja
- 📊 **Status Bar**: Lihat jumlah folder terkunci/terbuka di status bar
- 🔐 **Master Password Setup**: Setup password proaktif langsung dari settings
- 📁 **Individual File Encryption**: Enkripsi file individual tanpa folder
- 🖱️ **Right-Click Menu**: Enkripsi/dekripsi langsung dari context menu
- 📎 **Encrypted Attachments**: Support enkripsi gambar, PDF, video, audio
- ⚡ **Quick Unlock**: Buka file sementara tanpa unlock permanen
- 🔑 **Password Change**: Ganti password dengan re-enkripsi otomatis

## 🚀 Cara Install

### Manual Installation
1. Download `main.js`, `manifest.json`, dan `styles.css`
2. Copy ke folder: `<VaultFolder>/.obsidian/plugins/securevault-plus/`
3. Restart Obsidian
4. Enable plugin di **Settings → Community plugins**

## 📖 Cara Menggunakan

### Membuat Folder Terenkripsi
1. Buka Command Palette (Ctrl/Cmd + P)
2. Ketik "SecureVault: Create encrypted folder"
3. Masukkan path folder (contoh: `Private/Secrets`)
4. Buat password (minimal 6 karakter)
5. Konfirmasi password

### Unlock Folder
- **Unlock semua**: Command Palette → "SecureVault: Unlock all encrypted folders"
- **Quick access**: Klik icon 🔐 di ribbon

### Lock Folder
- Command Palette → "SecureVault: Lock all encrypted folders"
- Atau tunggu auto-lock setelah timeout

### Enkripsi Folder Yang Sudah Ada
1. Buka file di folder yang ingin dienkripsi
2. Command Palette → "SecureVault: Encrypt current folder"
3. Masukkan password

## ⚙️ Settings

**Settings → SecureVault+**

- **Auto-lock timeout**: Waktu tunggu sebelum auto-lock (menit)
- **Stealth mode**: Sembunyikan folder terenkripsi saat locked
- **Enable biometric**: Gunakan fingerprint/Face ID di mobile
- **Auto backup**: Aktifkan backup otomatis
- **Backup interval**: Interval backup (jam)

## 🔒 Keamanan

### Format Enkripsi
```
---SECUREVAULT---
metadata: AES-256-GCM
salt: <random base64>
iv: <random base64>
content: <encrypted data>
---END---
```

### Keamanan Teknis
- **AES-256 encryption**: Standar enkripsi militer
- **PBKDF2 key derivation**: 10,000 iterations
- **Random salt & IV**: Setiap file unik
- **Client-side only**: Tidak ada data dikirim ke server
- **No password storage**: Password tidak disimpan, hanya hash

## 🎨 UI Commands

- `SecureVault: Create encrypted folder`
- `SecureVault: Unlock all encrypted folders`
- `SecureVault: Lock all encrypted folders`
- `SecureVault: Encrypt current folder`

## 🛠️ Development

```bash
npm install     # Install dependencies
npm run dev     # Development mode (watch)
npm run build   # Build production
```

## 📝 Roadmap

- [x] ~~Multi-password access~~ **DONE** (Master Password Setup)
- [x] ~~Access log~~ **DONE**
- [x] ~~Attachment encryption~~ **DONE** (Images, PDFs, Videos, Audio)
- [x] ~~Individual file encryption~~ **DONE**
- [x] ~~Right-click context menu~~ **DONE**
- [x] ~~Auto-lock timer~~ **DONE**
- [x] ~~Quick unlock feature~~ **DONE**
- [x] ~~Password change feature~~ **DONE**
- [ ] Restore backup functionality
- [ ] Mobile biometric integration
- [ ] Encrypted search
- [ ] Folder sharing

## 📚 Documentation

- **[Master Password Setup Guide](MASTER-PASSWORD-SETUP-GUIDE.md)** - Setup password proaktif
- **[New Features Guide](NEW-FEATURES-GUIDE.md)** - Panduan fitur terbaru
- **[Refactoring Report](REFACTORING-REPORT.md)** - Detail teknis refactoring
- **[Complete Summary](COMPLETE-SUMMARY.md)** - Ringkasan lengkap project

## ⚠️ Disclaimer

**PENTING**: 
- Jangan lupa password! Tidak ada recovery
- Backup file terenkripsi secara teratur
- Test dulu dengan data tidak penting

## 📄 License

MIT License

---

**⭐ Made with ❤️ for Obsidian Community**
