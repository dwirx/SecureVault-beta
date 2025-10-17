# 🌍 Cross-Platform File System Guide - SecureVault+

## Overview

SecureVault+ sekarang mendukung **file management lintas platform**:
- **💻 Desktop** (Windows/Mac/Linux): Pilih dari **system folders** atau vault
- **📱 Mobile** (iOS/Android): Pilih dari **vault** (system access terbatas)

Sistem otomatis detect platform dan menyesuaikan UI/UX-nya.

---

## 🎯 Platform-Specific Features

### **💻 DESKTOP MODE** (Windows/Mac/Linux)

#### ✨ Features Available:
1. **Choose from System Folders**
   - Browse files di **Documents**, **Downloads**, **USB drives**, etc.
   - Native file picker (Windows Explorer, Finder, Nautilus)
   - Load `.key` files dari mana saja
   - Tidak perlu copy ke vault dulu

2. **Choose from Vault**
   - Visual file browser di dalam Obsidian
   - Filter otomatis ke `.key` files
   - Full path display

3. **Export to System**
   - Save key file ke **Downloads** folder
   - Bisa dipindahkan ke USB/external drive
   - Maximum security (outside vault)

4. **Save to Vault**
   - Choose folder location
   - Custom filename
   - Live preview path

#### 💡 Recommended Workflow (Desktop):
```
Best Practice:
1. Generate key file
2. Choose "Export to System"
3. Save to Downloads
4. Move to USB drive or Documents
5. When needed: Choose from System to load
```

---

### **📱 MOBILE MODE** (iOS/Android)

#### ✨ Features Available:
1. **Choose from Vault**
   - Visual file browser
   - Filter to `.key` files
   - Touch-friendly interface

2. **Save to Vault**
   - Folder picker with touch UI
   - Custom filename
   - Live preview

3. **Sync Across Devices**
   - Key files sync dengan Obsidian Sync
   - Available di semua devices
   - Auto-backup jika sync enabled

#### 💡 Recommended Workflow (Mobile):
```
Best Practice:
1. Generate key file on mobile
2. Save to vault folder (e.g., "Keys/")
3. Enable Obsidian Sync
4. Key syncs to desktop automatically
5. Backup from desktop to external drive
```

#### ⚠️ Mobile Limitations:
- No direct system folder access (iOS/Android security)
- Must save to vault first
- Recommend syncing to desktop for external backup

---

## 🔄 Cross-Platform Workflows

### Workflow 1: **Desktop → Mobile**
```
1. Desktop: Generate key file
2. Desktop: Choose "Save to Vault"
3. Desktop: Save to "KeyFiles/" folder
4. Enable Obsidian Sync
5. Mobile: Key file syncs automatically
6. Mobile: Use "Choose from Vault" to load key
```

### Workflow 2: **Mobile → Desktop**
```
1. Mobile: Generate key file
2. Mobile: Save to vault (e.g., "Security/")
3. Enable Obsidian Sync
4. Desktop: Key syncs automatically
5. Desktop: Choose from System or Vault
6. Desktop: Export to USB for backup
```

### Workflow 3: **External Key File (Desktop Only)**
```
1. Have key file on USB drive
2. Desktop: Click "Choose from System"
3. Native file picker opens
4. Navigate to USB drive
5. Select .key file
6. Plugin asks: "Save to vault for easy access?"
   - Yes → Copies to vault, auto-loads next time
   - No → Uses once, must reload next time
```

---

## 🎨 UI/UX Per Platform

### Desktop Interface
```
┌─────────────────────────────────────┐
│ 💻 Desktop Mode:                    │
│ • Choose from system folders        │
│   (Documents, Downloads, USB, etc.) │
│ • Choose from vault (Obsidian)      │
│ • Export to system (max security)   │
└─────────────────────────────────────┘

Key file path:
✅ Current: Security/my-key.key

[💻 Choose from System/Vault]  [🎲 Generate]
```

### Mobile Interface
```
┌─────────────────────────────────────┐
│ 📱 Mobile Mode:                     │
│ • Choose from vault only            │
│   (system access limited)           │
│ • Files saved to vault sync across  │
│ • Backup via cloud separately       │
└─────────────────────────────────────┘

Key file path:
✅ Current: Keys/mobile-key.key

[📱 Choose from Vault]  [🎲 Generate]
```

---

## 📂 File Picker Modals

### 1. **System File Picker (Desktop)**
```
Native OS Dialog:
┌─────────────────────────────────┐
│  Windows Explorer / Finder      │
├─────────────────────────────────┤
│  📁 Documents                   │
│  📁 Downloads                   │
│  💾 USB Drive (E:)              │
│  📁 Desktop                     │
│                                 │
│  my-key.key                     │
│  backup-key.key                 │
│  securevault-2025.key           │
│                                 │
│  [Open]  [Cancel]               │
└─────────────────────────────────┘
```

### 2. **Vault File Picker (Mobile & Desktop)**
```
Obsidian Built-in:
┌─────────────────────────────────┐
│ 📁 Select File                  │
├─────────────────────────────────┤
│ Showing: .key files             │
│                                 │
│  securevault-key-001.key        │
│  KeyFiles/securevault-key-...   │
│                                 │
│  my-backup.key                  │
│  Security/my-backup.key         │
│                                 │
│  mobile-key.key                 │
│  Keys/mobile-key.key            │
└─────────────────────────────────┘
```

### 3. **Save Location Modal (Desktop)**
```
┌─────────────────────────────────┐
│ 💾 Choose Save Location         │
├─────────────────────────────────┤
│                                 │
│ ┌─────────────────────────────┐ │
│ │ 💻 Export to System         │ │
│ │ Save outside vault          │ │
│ │ ✅ Better security          │ │
│ │ ✅ Easy backup separately   │ │
│ │ ⚠️ Must remember location   │ │
│ └─────────────────────────────┘ │
│                                 │
│ ┌─────────────────────────────┐ │
│ │ 📂 Save to Vault            │ │
│ │ Store inside Obsidian       │ │
│ │ ✅ Always accessible        │ │
│ │ ✅ Syncs with vault         │ │
│ │ ⚠️ Less secure (same loc)   │ │
│ └─────────────────────────────┘ │
│                                 │
│ 💡 Recommendation:              │
│ Export to system, backup to USB │
└─────────────────────────────────┘
```

---

## 🔐 Security Considerations

### Desktop Security Levels
```
MOST SECURE → LEAST SECURE:

1. 💾 USB Drive (external, offline)
   - Not in vault
   - Physical separation
   - Best practice: keep offline

2. 💻 System Folder (Documents, etc.)
   - Outside vault
   - Separated from data
   - Good practice

3. 📂 Vault (separate folder)
   - Inside vault but separate folder
   - Some separation
   - Acceptable for convenience

4. 📂 Vault (same folder as data)
   - Same location as encrypted data
   - Defeats two-factor purpose
   - ❌ NOT RECOMMENDED
```

### Mobile Security Levels
```
MOST SECURE → LEAST SECURE:

1. 📱 Vault + Manual Backup
   - Save to vault
   - Copy key manually to cloud
   - Separate cloud from Obsidian Sync
   - Best practice for mobile

2. 📱 Vault + Obsidian Sync
   - Save to vault
   - Syncs with Obsidian
   - Acceptable with strong vault encryption

3. 📱 Vault Only (no backup)
   - Single point of failure
   - ❌ NOT RECOMMENDED
```

---

## 🧪 Testing Scenarios

### Test 1: Desktop System Picker
```
Platform: Windows/Mac/Linux
Steps:
1. Settings → Enable Key File Support
2. Click "💻 Choose from System/Vault"
3. Native file picker opens
4. Navigate to Documents
5. Select test.key file
6. Dialog: "Save to vault for easy access?"
7. Choose "Yes"
8. Folder picker opens
9. Select "KeyBackups/"
10. Filename: "imported-key"
11. Click Save

Expected:
✅ File copied to vault
✅ Settings shows path
✅ Key validated
```

### Test 2: Desktop Export
```
Platform: Windows/Mac/Linux
Steps:
1. Click "🎲 Generate New Key File"
2. Modal: "Choose Save Location"
3. Click "💻 Export to System"
4. Browser downloads file to Downloads folder
5. Notice shows: "Exported to Downloads!"

Expected:
✅ File in Downloads
✅ Filename: securevault-key-[timestamp].key
✅ 64 hex characters
```

### Test 3: Mobile Vault Picker
```
Platform: iOS/Android
Steps:
1. Settings → Enable Key File Support
2. Click "📱 Choose from Vault"
3. Vault file picker opens (no system option)
4. Shows only .key files
5. Select existing key file
6. Key validated and loaded

Expected:
✅ No system picker option
✅ Vault picker only
✅ Touch-friendly interface
✅ Key loaded successfully
```

### Test 4: Cross-Device Sync
```
Platforms: Desktop + Mobile
Steps:
1. Desktop: Generate key file
2. Desktop: Save to vault "Keys/"
3. Enable Obsidian Sync
4. Wait for sync
5. Mobile: Open plugin settings
6. Mobile: Click "Choose from Vault"
7. See synced key file
8. Select and load

Expected:
✅ Key syncs to mobile
✅ Available in vault picker
✅ Works on mobile
```

---

## 📱 Mobile-Specific Tips

### iOS Best Practices
```
1. Save key files to specific folder (e.g., "Keys/")
2. Use iCloud backup for vault
3. Alternatively: AirDrop key to Mac for external backup
4. Consider using iOS password manager for key content
```

### Android Best Practices
```
1. Save key files to vault
2. Enable Obsidian Sync or use Google Drive
3. Alternatively: Share key via email to yourself
4. Consider using Android password manager
```

### Mobile Backup Strategy
```
Since mobile can't access system folders:

Option 1: Cloud Backup
- Save key to vault
- Use separate cloud service (not Obsidian Sync)
- Upload key manually to Dropbox/Drive

Option 2: Desktop Hybrid
- Generate on mobile
- Sync to desktop via Obsidian Sync
- Export from desktop to USB

Option 3: Password Manager
- Copy key content (64 hex chars)
- Save to LastPass/1Password/Bitwarden
- Accessible from all devices
```

---

## 🚨 Troubleshooting

### Desktop Issues

**Problem: "Choose from System" doesn't work**
```
Cause: Browser security restrictions
Solution:
1. Check if file picker dialog blocked by browser
2. Allow popups for Obsidian
3. Try choosing from vault instead
```

**Problem: "Can't find file in system picker"**
```
Solution:
1. Navigate to correct folder
2. Check file extension (.key)
3. Show hidden files if in hidden folder
```

### Mobile Issues

**Problem: "No system picker option"**
```
This is normal!
Mobile platforms don't allow direct file system access.
Use "Choose from Vault" instead.
```

**Problem: "Key file not syncing"**
```
Solution:
1. Check Obsidian Sync enabled
2. Check sync includes all file types
3. Manually sync (pull down to refresh)
4. Check sync status in settings
```

---

## 🔧 Technical Implementation

### Platform Detection
```typescript
import { Platform } from 'obsidian';

if (Platform.isDesktop) {
  // Windows/Mac/Linux features
  - System file picker
  - Export to Downloads
  - Choose save location dialog
}

if (Platform.isMobile) {
  // iOS/Android features
  - Vault-only picker
  - Touch-friendly UI
  - Sync-aware messages
}

if (Platform.isIosApp) {
  // iOS-specific
}

if (Platform.isAndroidApp) {
  // Android-specific
}
```

### File Picker Flow
```typescript
class FileSystemPicker {
  async pickKeyFile() {
    if (Platform.isDesktop) {
      return this.pickFromSystem();  // Native <input>
    } else {
      return this.pickFromVault();   // FilePickerModal
    }
  }
  
  async saveKeyFile(content, name) {
    if (Platform.isDesktop) {
      // Show choice: System export or Vault save
      return this.saveToSystemOrVault();
    } else {
      // Mobile: Vault only
      return this.saveToVault();
    }
  }
}
```

### Native File Input (Desktop)
```typescript
private async pickFromSystem() {
  const input = document.createElement('input');
  input.type = 'file';
  input.accept = '.key,.txt';
  
  input.addEventListener('change', async (e) => {
    const file = e.target.files[0];
    const content = await file.text();
    return { content, name: file.name };
  });
  
  input.click();  // Opens native OS file picker
}
```

### Export to Downloads (Desktop)
```typescript
private async exportToSystem(content, name) {
  const blob = new Blob([content], { type: 'text/plain' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `${name}.key`;
  a.click();  // Triggers download
}
```

---

## 📊 Feature Comparison

| Feature | Desktop | Mobile |
|---------|---------|--------|
| System File Picker | ✅ Yes | ❌ No |
| Vault File Picker | ✅ Yes | ✅ Yes |
| Export to System | ✅ Yes | ❌ No |
| Save to Vault | ✅ Yes | ✅ Yes |
| Choose Location | ✅ Yes | ✅ Yes |
| Native OS Dialog | ✅ Yes | ❌ No |
| Touch Optimized | ➖ N/A | ✅ Yes |
| Sync Support | ✅ Yes | ✅ Yes |

---

## 🎓 Best Practices Summary

### Desktop Users
✅ Generate key file → Export to system → Save to USB  
✅ Keep primary copy outside vault  
✅ Use vault copy for convenience  
✅ Regular backups to multiple locations  

### Mobile Users
✅ Generate key file → Save to vault  
✅ Enable Obsidian Sync  
✅ Sync to desktop → Export to USB  
✅ Alternative: Copy to password manager  

### Cross-Platform Users
✅ Use vault for convenience  
✅ Use system export for security  
✅ Leverage sync for availability  
✅ Multiple backup strategies  

---

## 📞 Platform-Specific Support

### Windows
- File picker: Windows Explorer
- Downloads: `C:\Users\[User]\Downloads`
- Alternative: OneDrive, Dropbox folders

### macOS
- File picker: Finder
- Downloads: `/Users/[User]/Downloads`
- Alternative: iCloud Drive

### Linux
- File picker: Nautilus/Dolphin/Thunar (depends on DE)
- Downloads: `~/Downloads`
- Alternative: Nextcloud, rsync

### iOS
- No system picker (sandboxed)
- Use vault + iCloud backup
- Alternative: AirDrop to Mac

### Android
- No system picker (scoped storage)
- Use vault + Drive backup
- Alternative: Share via email/Drive

---

**Version**: 1.5.0  
**Last Updated**: October 2025  
**Feature**: Cross-Platform File System Support
