# Aegiron 1.1.0

**A local-first encrypted password manager for Windows, built with Python and Tkinter.**

Aegiron is a desktop password manager designed to help users securely store and manage their passwords locally. It provides encrypted vault storage, password generation, two-factor authentication, password health checks, and backup functionality.

## Features

- **Encrypted Vault:** Protects vault data using Argon2id and XChaCha20-Poly1305.
- **Recovery Key:** Provides a recovery mechanism for resetting a forgotten master password.
- **Password Generator:** Generate strong and secure passwords.
- **Two-Factor Authentication:** Generate 2FA codes.
- **QR Code Reader:** Read QR codes for supported authentication setup.
- **Password Health:** Identify weak and potentially compromised passwords.
- **Breach Checks:** Check passwords against known data breaches.
- **Backup and Restore:** Create backups of vault data.
- **Import and Export:** Import and export password data.
- **Sync:** Includes synchronization functionality.
- **Themes:** Choose between Dark, Light, and Auto themes.

## Security

Aegiron uses modern cryptographic technologies to protect stored password data.

| Component | Technology |
|---|---|
| Key Derivation | Argon2id |
| Authenticated Encryption | XChaCha20-Poly1305 |
| Key Derivation Memory | 256 MiB |
| Master Password Requirement | Minimum 12 characters |

Additional security features:

- Recovery key support.
- Improved synchronization safety.
- Vault file validation and checks.
- Stronger key protection in version 1.1.0.

**Important:** Always keep a secure backup of your vault and recovery key.

## Screenshots


### 1. Aegiron Access Point
![Aegiron Access Point](images/aegrion_access_point.png)

### 2. Dashboard
![Aegiron Dashboard](images/dashboard.png)

### 3. Password Generator
![Aegiron Password Generator](images/generator.png)

### 4. Settings
![Aegiron Settings](images/settings.png)

## Downloads

Download Aegiron 1.1.0 from the [GitHub Releases](https://github.com/jamil101/Aegiron/releases) page.

| File | Description |
|---|---|
| `Aegiron-1.1.0-Setup.exe` | Windows installer. No administrator rights needed. |
| `Aegiron-1.1.0-portable.zip` | Portable version. Extract the ZIP and run `Aegiron.exe`. |

## Installation

### Option 1: Windows Installer

1. Download `Aegiron-1.1.0-Setup.exe` from GitHub Releases.
2. Run the installer.
3. Follow the installation instructions.
4. Launch Aegiron.

### Option 2: Portable Version

1. Download `Aegiron-1.1.0-portable.zip`.
2. Extract the ZIP file.
3. Open the extracted folder.
4. Run `Aegiron.exe`.

## Master Password and Recovery

- Your master password must contain at least 12 characters.
- Keep your recovery key somewhere safe.
- Never share your master password or recovery key.
- Back up your `.pyvault` folder before upgrading.

**Warning:** Vaults upgraded to version 1.1.0 cannot be opened by PyVault 0.10.x.

## Technology Stack

- **Programming Language:** Python
- **GUI Framework:** Tkinter
- **Key Derivation:** Argon2id
- **Encryption:** XChaCha20-Poly1305
- **Platform:** Windows

## Development

The repository includes:

- Python source code.
- Automated tests.
- Windows build scripts.

### Clone the Repository

```bash
git clone https://github.com/jamil101/Aegiron.git
cd Aegiron
```

### Install Dependencies

Install the required dependencies using the dependency file included in the repository.

### Run the Application

Run the application's main Python entry-point file.

*Note: Refer to the project source code for the exact entry-point filename and dependency installation instructions.*

## Important Security Notes

- Always back up your `.pyvault` folder before upgrading.
- Keep your recovery key in a secure location.
- Never share your master password or recovery key.
- The Windows executable is unsigned, so Microsoft SmartScreen may display a warning.
- Test the backup and recovery process before storing important passwords.
- Keep the application updated to receive security improvements.

## What's New in Version 1.1.0?

- Added recovery key support for forgotten master passwords.
- Increased Argon2id memory cost from 64 MiB to 256 MiB.
- Enforced a minimum 12-character master password.
- Improved synchronization safety.
- Added additional vault file checks.

## License

Aegiron is licensed under the **Apache License 2.0**.

You are free to use, modify, and distribute this software under the terms and conditions of the license.

See the [LICENSE](LICENSE) file for the complete license text.

Copyright © 2026 Aegiron Contributors.

---

**Aegiron — Your passwords, protected locally.**
