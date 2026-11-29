<p align="center"><img src="https://github.com/jamil101/Aegiron/blob/main/images/logo.png" alt="Aegiron logo" width="128"></p>

# Aegiron

**A local-first, encrypted password manager for Windows, built with Python and Tkinter.**

![Version](https://img.shields.io/badge/version-1.8.0-6b3fd4)
![Platform](https://img.shields.io/badge/platform-Windows-0078d4)
![Python](https://img.shields.io/badge/python-3.12-3776ab)
![Encryption](https://img.shields.io/badge/encryption-XChaCha20--Poly1305-2e7d32)

Your passwords stay in an encrypted file on your own computer. No account is needed.

> ⚠️ **Note:** Aegiron has not had an independent security audit. Keep backups and use it at your own risk.

---

## ✨ Features

### 🗂️ Organise
- Passwords, secure notes, bank cards, Wi-Fi and server entries
- Favourites, tags, colourful entries and templates
- File attachments, password history and trash
- Powerful search (`tag:work`, `is:fav`, `has:totp`) and quick search with `Ctrl+K`

### 🛡️ Protect
- Unlock with **fingerprint** through Windows Hello
- Recovery key to reset a forgotten master password
- Auto-lock, clipboard clearing and wrong-password lockout
- Delete one vault or all app data, with password and typed confirmation
- Password generator and passphrase generator
- Password health report: weak, reused, old and breached passwords
- Two-factor (TOTP) codes, QR code reading and backup codes

### 🔄 Move and share
- Import from Chrome, Edge, Firefox, LastPass, KeePass, KeePassXC and Bitwarden
- Export as CSV, Bitwarden JSON or an encrypted file
- Encrypted sharing with other people
- Encrypted vault sync and automatic backups

### 🎨 Interface
- Light, dark and automatic themes with accent colours
- Tray icon near the clock and a shortcut key to open Aegiron (`Ctrl+Alt+A`)
- Windows 11 style sidebar and a card-style settings page
- Smooth scrolling with an adjustable speed
- Command-line interface

---

## 📥 Install on Windows

1. Open the [**Releases**](../../releases) page.
2. Download one of these files:

| File | Use it when |
|---|---|
| `Aegiron-1.8.0-Setup.exe` | You want a normal installation |
| `Aegiron-1.8.0-portable.zip` | You want to run it without installing |

3. Run the installer, or extract the zip and open `Aegiron.exe`.

---

## 🚀 Quick start

1. Create a vault with a master password of **at least 12 characters**.
2. Create a **recovery key** and keep it on paper, away from the vault.
3. Add your first entry or import your existing passwords.

### 👆 Fingerprint unlock

1. In Windows, open **Settings → Accounts → Sign-in options** and set up Windows Hello.
2. In Aegiron, open **Settings → Security**.
3. Turn on **Unlock with fingerprint** and confirm the Windows prompts.

Windows may also accept your face or PIN. The master password is requested again every 14 days.

---

## 🔒 Security design

| Part | Method |
|---|---|
| Key derivation | Argon2id (256 MiB, 4 passes) |
| Encryption | XChaCha20-Poly1305 |
| Sharing | X25519 sealed boxes |
| Fingerprint unlock | Windows Hello signature protects a copy of the vault key |
| Breach check | Only the first 5 characters of a password's SHA-1 hash are sent |

**Important**
- A forgotten master password cannot be reset without a recovery key.
- CSV and Bitwarden exports are **not encrypted**. Delete them after use.
- Anyone who knows your Windows PIN and can use your account may pass Windows Hello.
- Never upload your vault (`.pvv`), recovery key or `hello.json` to GitHub.

More details are in [SECURITY.md](packaging/windows/extras/SECURITY.md).

---

## 🧑‍💻 Run from source

Requires Python 3.12 with Tkinter. Replace the address below with your repository address.

```bash
git clone https://github.com/YOUR-USERNAME/aegiron.git
cd aegiron
pip install -r requirements.txt
python run.py
```

### Command line

```bash
python -m pyvault.cli --help
```

### Run the tests

```bash
python -m unittest discover -s tests -t .
```

On Linux the tests need a display, for example `xvfb-run`.

### Build the Windows packages

You need MinGW-w64, NSIS, a relocatable 64-bit Windows Python 3.12 with Tkinter, and the Windows wheels. Run the download command on Windows, otherwise the fingerprint packages are skipped.

```bash
pip download --only-binary=:all: --platform win_amd64 --python-version 3.12 -r requirements.txt -d wheels
python packaging/windows/build.py --runtime PATH_TO_PYTHON --wheels wheels --out dist
```

---

## 📁 Project structure

```text
aegiron/
├── pyvault/            # Application code
│   ├── core/           # Encryption, storage, import, sync
│   └── ui/             # Tkinter screens
├── packaging/windows/  # Installer and launcher
├── tests/              # Automated tests
├── requirements.txt
└── run.py
```

Vaults, backups and settings are stored in `%USERPROFILE%\.pyvault`.

---

## 🤝 Contributing

Bug reports and suggestions are welcome through [Issues](../../issues). Please never include real passwords, vault files or recovery keys.
