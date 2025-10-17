# 🔐 Key File Management Guide - SecureVault+

## Overview

Key file support memberikan **two-factor encryption** untuk vault Anda:
- **Factor 1**: Password yang Anda ingat
- **Factor 2**: Key file yang Anda simpan secara fisik

Kombinasi ini memberikan keamanan maksimal - bahkan jika password dicuri, data tetap aman tanpa key file.

---

## 🎯 Features

### ✨ **New File Picker System**
- **📁 Choose Location**: Pilih folder mana saja di vault untuk menyimpan key file
- **💾 Custom Filename**: Tentukan nama file sendiri (auto-add extension `.key`)
- **🔍 Browse Files**: Visual file browser untuk memilih key file yang sudah ada
- **📂 Folder Navigator**: Pilih folder dengan UI yang user-friendly
- **✅ Live Preview**: Lihat full path sebelum save

### 🔑 **Key File Operations**

#### 1. Generate New Key File
**Lokasi**: Settings → Key File Section → "Generate New Key File"

**Steps**:
1. Klik tombol **"🎲 Generate New Key File"**
2. Modal "Save Key File" akan muncul
3. Pilih lokasi save:
   - Default: Vault Root (/)
   - Klik **"📁 Choose Folder"** untuk pilih folder lain
4. Edit nama file (optional):
   - Default: `securevault-key-[timestamp]`
   - Extension `.key` ditambahkan otomatis
5. Preview full path di bagian bawah
6. Klik **"💾 Save Key File"**
7. Key file 256-bit random akan di-generate dan disimpan

**Example**:
```
Choose Location: Projects/Security/
Filename: my-secure-key
Full Path: Projects/Security/my-secure-key.key
```

#### 2. Choose Existing Key File
**Lokasi**: Settings → Key File Section → "Choose Existing Key File"

**Steps**:
1. Klik tombol **"📁 Choose Existing Key File"**
2. File picker modal muncul (filtered to `.key` files)
3. Browse list of all `.key` files di vault
4. Klik file yang ingin digunakan
5. File akan divalidasi (must be 64 hex characters)
6. Jika valid, akan di-set sebagai active key file

**Features**:
- Auto-filter hanya show `.key` files
- Show full path untuk setiap file
- Hover effect untuk better UX
- Validation sebelum accept file

#### 3. View/Copy Key File Content
**Lokasi**: Settings → Key File Section → "View key file content"

**Steps**:
1. Setelah key file di-set, section "Active Key File" muncul
2. Klik **"📋 Copy Key"**
3. Key content akan di-copy ke clipboard
4. Paste ke password manager atau backup location

**Use Cases**:
- Backup key ke tempat aman
- Copy ke device lain
- Store di password manager (LastPass, 1Password, etc.)

---

## 🔒 Using Key Files

### In Password Modal (Unlock)
1. Enter password seperti biasa
2. Jika key file enabled, akan muncul section **"🔑 Key File"**
3. Status indicator shows:
   - ✅ **Green**: Key file loaded
   - ⚠️ **Yellow**: Key file not loaded (will use default)
   - ℹ️ **Gray**: No key file selected
4. Options:
   - **"📁 Choose Key File"**: Browse vault untuk pilih key file
   - **"Use Saved Key"**: Load key file yang tersimpan di settings
5. Click **"🔓 Unlock"** - password + key file akan dikombinasikan

### In Create Folder Modal
1. Enter folder path & password
2. Jika key file enabled, section **"🔑 Key File (Optional)"** muncul
3. Status indicator shows current state
4. Options:
   - **"🎲 Generate & Save"**: Create key file baru dengan file picker
   - **"📁 Choose Existing"**: Gunakan key file yang sudah ada
5. Click **"Create & Encrypt"** - folder akan encrypted dengan password + key

---

## 🛡️ Security Best Practices

### ⚠️ CRITICAL: Backup Key Files!
```
❌ NO BACKUP = PERMANENT DATA LOSS IF FILE LOST!
```

**Recommended Backup Strategy**:
1. **Primary**: Keep in vault (convenient access)
2. **Backup 1**: External USB drive (offline backup)
3. **Backup 2**: Password manager (encrypted cloud)
4. **Backup 3**: Printed copy in safe (ultimate backup)

### 📍 Where to Store Key Files

#### ✅ **GOOD Locations**:
- **Separate folder**: `KeyFiles/`, `Security/Keys/`
- **Hidden folder**: `.keys/` (dot prefix hides in some explorers)
- **Non-synced folder**: Outside cloud sync path

#### ❌ **BAD Locations**:
- Same folder as encrypted data (defeats purpose)
- Public/shared folders (security risk)
- Desktop/Downloads (easy to delete accidentally)

### 🔐 Key File Format
```
Format: 64 hexadecimal characters (256 bits)
Example: a1b2c3d4e5f6... (32 bytes)
```

**Validation**:
- Must be exactly 64 characters
- Only hex chars allowed (0-9, a-f)
- Case-insensitive
- Whitespace trimmed automatically

---

## 🎨 UI/UX Improvements

### Settings Tab
```
┌─────────────────────────────────────┐
│ 🔐 Key File (Two-Factor Encryption) │
├─────────────────────────────────────┤
│ [ ] Enable key file support         │
│                                     │
│ Key file path:                      │
│ ✅ Current: Security/my-key.key     │
│                                     │
│ [📁 Choose Existing] [🎲 Generate]  │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ 🔑 Active Key File:             │ │
│ │ Security/my-key.key             │ │
│ │ ⚠️ Keep safe! Make backups!     │ │
│ └─────────────────────────────────┘ │
│                                     │
│ View key file content:              │
│ [📋 Copy Key]                       │
│                                     │
│ Clear key file:                     │
│ [Clear] ⚠️ Warning message          │
└─────────────────────────────────────┘
```

### File Picker Modal
```
┌─────────────────────────────────┐
│ 📁 Select File                  │
├─────────────────────────────────┤
│ Showing: .key files             │
│                                 │
│ ┌─────────────────────────────┐ │
│ │  securevault-key-1234.key   │ │ <- Hover: highlight
│ │  Projects/Security/keys/... │ │
│ │                             │ │
│ │  my-backup-key.key          │ │
│ │  KeyFiles/my-backup-key.... │ │
│ │                             │ │
│ │  test-key.key               │ │
│ │  test-key.key               │ │
│ └─────────────────────────────┘ │
└─────────────────────────────────┘
```

### Save Modal
```
┌─────────────────────────────────┐
│ 💾 Save Key File                │
├─────────────────────────────────┤
│ Save Location:                  │
│ ┌─────────────────────────────┐ │
│ │ Projects/Security/          │ │
│ └─────────────────────────────┘ │
│ [📁 Choose Folder]              │
│                                 │
│ File Name:                      │
│ [my-secure-key____________]     │
│ Extension: .key                 │
│                                 │
│ Save as: Projects/Security/     │
│          my-secure-key.key      │
│                                 │
│ [💾 Save Key File]              │
└─────────────────────────────────┘
```

### Password Modal with Key File
```
┌─────────────────────────────────┐
│ 🔐 Enter Master Password        │
├─────────────────────────────────┤
│ Password:                       │
│ [••••••••••••]                  │
│                                 │
│ Password Strength:              │
│ ████████████░░░░ Strong (80%)   │
│                                 │
│ 🔑 Key File:                    │
│ Current: Security/my-key.key    │
│                                 │
│ ┌─────────────────────────────┐ │
│ │ ✅ Key file loaded          │ │
│ └─────────────────────────────┘ │
│                                 │
│ [📁 Choose Key File]            │
│ [Use Saved Key]                 │
│                                 │
│ [🔓 Unlock]                     │
└─────────────────────────────────┘
```

---

## 🧪 Testing Workflow

### Test 1: Generate Key File
```
1. Settings → Enable Key File Support
2. Click "Generate New Key File"
3. Choose folder: "TestKeys/"
4. Filename: "test-key-001"
5. Preview: "TestKeys/test-key-001.key"
6. Click Save
7. ✅ Verify file created in vault
8. ✅ Verify settings shows active key
```

### Test 2: Choose Existing Key File
```
1. Create `.key` file manually in vault
2. Settings → Click "Choose Existing Key File"
3. File picker shows all .key files
4. Click on your test file
5. ✅ Verify file validated
6. ✅ Verify settings updated
```

### Test 3: Use Key File for Encryption
```
1. Create Encrypted Folder
2. Section "Key File (Optional)" appears
3. Click "Generate & Save"
4. Choose location & name
5. Save key file
6. Status: "✅ Key file loaded"
7. Enter password & create folder
8. ✅ Verify encryption works
```

### Test 4: Unlock with Key File
```
1. Lock encrypted folder (from Test 3)
2. Try unlock WITHOUT key file → ❌ Should fail
3. Try unlock with WRONG key file → ❌ Should fail
4. Try unlock with CORRECT key file → ✅ Should succeed
```

### Test 5: Copy Key Backup
```
1. Settings → Active Key File section
2. Click "Copy Key"
3. Paste to text editor
4. ✅ Verify 64 hex characters
5. Save to password manager
```

---

## 🚨 Troubleshooting

### Problem: "Key file not found"
**Solution**: 
- Check file path in settings
- File might be deleted/moved
- Use "Choose Existing Key File" to re-select

### Problem: "Invalid key file format"
**Solution**:
- Key file must be 64 hex characters
- Don't edit key file manually
- Re-generate if corrupted

### Problem: "Unlock fails even with correct password"
**Solution**:
- Folder might be encrypted with key file
- Try "Choose Key File" and select key used during encryption
- Check if key file was enabled during encryption

### Problem: "Can't find key file in picker"
**Solution**:
- File picker filters to `.key` extension
- Rename file to end with `.key`
- Check file is in vault (not external)

---

## 📊 Technical Details

### File Picker Implementation
```typescript
// src/file-picker-modal.ts

FilePickerModal:
  - Filter files by extension
  - Show full path + filename
  - Hover effects for UX
  - Click to select

FileSaveModal:
  - Choose save location (folder picker)
  - Custom filename input
  - Live preview of full path
  - Validation before save

FolderPickerModal:
  - Recursive folder listing
  - "Vault Root" option
  - Visual folder icons
  - Full path display
```

### Key File Workflow
```
Generate:
  1. generateKeyFile() → 256-bit random hex
  2. FileSaveModal → user chooses location
  3. vault.create(path, content)
  4. settings.keyFilePath = path
  5. saveSettings()

Choose:
  1. FilePickerModal → filter .key files
  2. User selects file
  3. vault.read(file)
  4. validateKeyFile(content)
  5. settings.keyFilePath = path
  6. saveSettings()

Use:
  1. PasswordModal → user enters password
  2. If keyFile enabled → show picker
  3. User chooses key
  4. combinePasswordAndKeyFile(password, key)
  5. finalPassword → encryption/decryption
```

### Validation Rules
```typescript
validateKeyFile(content: string): boolean {
  const trimmed = content.trim();
  return /^[a-fA-F0-9]{64}$/.test(trimmed);
}

// Must be:
// - Exactly 64 characters
// - Only hexadecimal (0-9, a-f, A-F)
// - No spaces/special chars
```

---

## 🎓 Best Practices Summary

✅ **DO**:
- Backup key files to multiple locations
- Use descriptive filenames (`project-name-key.key`)
- Store in separate folder from encrypted data
- Test unlock with key file before storing important data
- Copy key to password manager
- Keep printed backup in safe

❌ **DON'T**:
- Store key in same folder as encrypted data
- Share key file publicly
- Edit key file manually
- Rely on single copy
- Use key file without backups
- Forget to test unlock process

---

## 📞 Support

If you encounter issues:
1. Check this guide's troubleshooting section
2. Verify key file format (64 hex chars)
3. Test with new key file + folder
4. Check Obsidian console for errors (Ctrl+Shift+I)
5. Open issue on GitHub with details

---

**Version**: 1.5.0  
**Last Updated**: October 2025  
**Feature**: Enhanced File Picker System for Key Files
