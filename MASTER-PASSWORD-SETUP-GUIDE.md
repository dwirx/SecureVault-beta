# Master Password Setup Feature - User Guide

## Overview

The **Master Password Setup** feature provides a streamlined way to configure your encryption password directly from the settings tab, making it easier to get started with SecureVault+ encryption features.

## What's New?

### Before This Feature
- Users had to trigger encryption (folder/file) first
- Password prompt appeared only during encryption action
- No clear indication of password status
- No easy way to reset password

### After This Feature
- ✅ **Setup password proactively** from settings
- ✅ **Clear status indicator** showing if password is configured
- ✅ **Reset password option** with safety warnings
- ✅ **Password strength indicator** during setup
- ✅ **Helpful guidance** on encryption requirements

## Location

**Settings → SecureVault+ → Master Password Setup** (top section)

## Features

### 1. Password Status Display

**When NOT configured:**
```
⚠️ Master password not configured
Set up your master password to enable encryption features like 
folder encryption, file encryption, and encrypted attachments.

[Setup Now] (Blue button)
```

**When configured:**
```
✅ Master password is configured
Your encryption features are ready to use. You can encrypt 
folders, individual files, and attachments.

Reset Master Password (Warning button)
```

### 2. Setup Master Password Modal

Clicking **"Setup Now"** opens a comprehensive setup modal with:

#### Password Requirements Display
- Minimum character length (default: 8)
- Strong password requirements (if enabled):
  - At least one uppercase letter
  - At least one lowercase letter
  - At least one number
  - At least one special character

#### Password Input Fields
1. **Master Password** - Enter your password
2. **Confirm Password** - Re-enter to confirm

#### Real-time Strength Indicator
Visual bar showing password strength:
- 🔴 **Weak** (33% - Red)
- 🟡 **Medium** (66% - Orange)
- 🟢 **Strong** (100% - Green)

#### Feedback Messages
- Instant feedback on password quality
- Suggestions for improvement
- Clear error messages for validation failures

### 3. Password Reset Feature

**Access:** Click "Reset Password" button (when password is configured)

**Safety Warnings:**
```
⚠️ WARNING: This action cannot be undone!

Resetting your master password will:
• Clear your current master password
• Disable all encryption features
• ⚠️ NOT decrypt your existing encrypted content

You will lose access to all currently encrypted files 
and folders unless you remember the old password!
```

**Buttons:**
- **Cancel** - Abort reset operation
- **Reset Password** - Confirm reset (red button)

## Usage Workflows

### Workflow 1: Initial Setup (New User)

1. **Open Settings**
   - Go to Settings → SecureVault+
   
2. **Locate Master Password Setup**
   - First section at the top
   - Shows "⚠️ Master password not configured"

3. **Click "Setup Now"**
   - Modal opens with password requirements

4. **Enter Password**
   - Type your desired master password
   - Watch strength indicator update in real-time

5. **Confirm Password**
   - Re-enter the same password

6. **Review Strength**
   - Ensure password meets requirements
   - Green indicator = Strong password

7. **Click "Setup Password"**
   - Password is saved securely
   - Settings page refreshes
   - Status changes to "✅ Master password is configured"

8. **Start Encrypting**
   - All encryption features now available
   - Right-click files/folders to encrypt
   - Use command palette encryption commands

### Workflow 2: Reset Password (Existing User)

1. **Open Settings**
   - Navigate to Settings → SecureVault+

2. **Locate Reset Option**
   - Under "Master Password Setup"
   - Click "Reset Master Password" button

3. **Read Warning Carefully**
   - ⚠️ Existing encrypted content will NOT be decrypted
   - You will lose access unless you remember old password

4. **Confirm Reset**
   - Click "Reset Password" (red button)
   - Or click "Cancel" to abort

5. **Setup New Password**
   - Status changes to "⚠️ Master password not configured"
   - Click "Setup Now" to create new password
   - Follow setup workflow (above)

### Workflow 3: Check Password Status

**Quick Check:**
- Open Settings → SecureVault+
- Look at "Master Password Setup" section
- ✅ Green = Configured and ready
- ⚠️ Orange = Not configured

## Integration with Other Features

### Key File (Two-Factor Encryption)
If key file is enabled but not configured:
- Setup modal shows error: "Key file is required but not configured"
- Must configure key file first in settings
- Then setup master password

### Password Security Settings
Setup modal respects your security settings:
- **Minimum password length** (Settings → Password Security)
- **Require strong passwords** toggle (Settings → Password Security)

### Encryption Features
Once master password is set, all features become available:
- ✅ Folder encryption/decryption
- ✅ Individual file encryption
- ✅ Encrypted attachments (images, PDFs, videos, audio)
- ✅ Auto-lock timer
- ✅ Quick unlock
- ✅ Password change feature

## Error Handling

### Common Errors & Solutions

**Error:** "❌ Please enter a password"
- **Cause:** Password field is empty
- **Solution:** Enter a password in the "Master Password" field

**Error:** "❌ Passwords do not match"
- **Cause:** Password and confirm password don't match
- **Solution:** Re-enter the same password in both fields

**Error:** "❌ Password must be at least X characters"
- **Cause:** Password is too short
- **Solution:** Enter a longer password (minimum length set in Password Security settings)

**Error:** "❌ Password does not meet strength requirements"
- **Cause:** Password is weak and strong passwords are required
- **Solution:** Add uppercase, lowercase, numbers, and special characters

**Error:** "❌ Key file is required but not configured"
- **Cause:** Key file is enabled but path not set
- **Solution:** Configure key file path in "Key File (Two-Factor Encryption)" section first

**Error:** "❌ Failed to set master password"
- **Cause:** Internal error saving password
- **Solution:** Check console (Ctrl+Shift+I) for details, try again

## Security Considerations

### Password Storage
- Master password is **never stored in plain text**
- Only a secure hash is saved
- Combined with key file (if enabled) for two-factor encryption

### Password Strength
- Use strong, unique passwords
- Avoid common words or patterns
- Mix character types (uppercase, lowercase, numbers, symbols)
- Minimum 12+ characters recommended

### Key File Protection
- If using key file, store it securely
- Consider external storage (not in vault) for maximum security
- Never share your key file publicly

### Reset Implications
⚠️ **CRITICAL:** Resetting password does NOT decrypt existing content!
- You will lose access to encrypted files
- Keep a backup of your old password
- Use "Change Password" feature instead if you know old password

## Best Practices

### 1. Setup Before Encrypting
- ✅ Setup master password **before** encrypting any content
- Easier workflow than being prompted mid-encryption
- Review password strength before committing

### 2. Test Your Password
- After setup, test encryption with a dummy file
- Verify you can decrypt with your password
- Ensure key file (if used) is accessible

### 3. Backup Your Password
- Store password securely (password manager recommended)
- Store key file backup externally (if used)
- Never commit passwords to version control

### 4. Use Strong Passwords
- Enable "Require strong passwords" in settings
- Aim for "Strong" (green) strength indicator
- Avoid personal information

### 5. Regular Password Changes
- Use "Password Change" feature (not reset)
- Change password periodically
- Update key file if needed

## Troubleshooting

### Issue: Setup button doesn't work
**Solution:**
- Check browser console (Ctrl+Shift+I)
- Ensure plugin is properly loaded
- Reload Obsidian (Ctrl+R / Cmd+R)

### Issue: Strength indicator not updating
**Solution:**
- Try typing in password field again
- Close and reopen modal
- Check for JavaScript errors in console

### Issue: Can't reset password
**Solution:**
- Ensure you're clicking "Reset Password" (not cancel)
- Check for error messages in console
- Try disabling and re-enabling plugin

### Issue: Password setup successful but encryption fails
**Solution:**
- Check if key file is properly configured (if enabled)
- Verify key file is valid (Settings → Key File)
- Test with simple folder encryption first

## FAQ

**Q: Can I setup password without encrypting anything?**
A: Yes! That's the main benefit of this feature. Setup proactively.

**Q: What happens if I forget my password?**
A: There is **NO password recovery**. You will lose access to encrypted content. Always backup your password!

**Q: Can I change my password later?**
A: Yes, use the "Password Change" feature in settings (requires old password).

**Q: What's the difference between "Reset" and "Change" password?**
A: 
- **Change** = Re-encrypts content with new password (safe)
- **Reset** = Clears password, does NOT decrypt content (dangerous)

**Q: Do I need to setup password on each device?**
A: No, the password hash syncs with your vault. You just need to enter it once per session (or use auto-lock settings).

**Q: Can I skip password setup?**
A: Yes, encryption features will simply be disabled until you set it up.

**Q: How do I know if my password is strong enough?**
A: Watch the strength indicator:
- Red (Weak) = Not recommended
- Orange (Medium) = Acceptable
- Green (Strong) = Recommended

**Q: Is my password sent to any server?**
A: No! All encryption happens locally. Your password never leaves your device.

## Related Features

- **Password Change Feature** - Change password while re-encrypting content
- **Key File Support** - Two-factor encryption with external file
- **Auto-Lock Timer** - Automatic locking after idle period
- **Password Security Settings** - Configure password requirements

## Technical Details

### Implementation
- Uses `MasterPasswordManager` class
- Integrates with `CryptoService` for secure hashing
- Password strength calculated with `validatePasswordStrength()`
- Real-time validation and feedback

### Files Modified
- `src/setup-master-password-modal.ts` (NEW)
- `src/settings-tab.ts` (MODIFIED)
- `src/master-password-manager.ts` (USED)

### Methods Used
- `MasterPasswordManager.isPasswordSet()` - Check if password configured
- `MasterPasswordManager.setMasterPassword()` - Save new password
- `MasterPasswordManager.clearMasterPassword()` - Reset password
- `validatePasswordStrength()` - Validate and provide feedback

## Conclusion

The Master Password Setup feature makes SecureVault+ more user-friendly by allowing proactive password configuration. Users can now setup encryption before needing it, see clear status indicators, and manage their password with confidence.

**Key Benefits:**
- ✅ Easier onboarding for new users
- ✅ Clear visibility of encryption status
- ✅ Proactive password management
- ✅ Better UX with guided setup
- ✅ Safety features with reset warnings

---

**Last Updated:** January 2025  
**Plugin Version:** 1.0.0  
**Feature Status:** ✅ Complete and Tested
