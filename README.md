<p align="center">
  <img src="https://raw.githubusercontent.com/fardinbarashi/psGuiFilePasswordEncryptDecrypt/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/passwordlogo2.png" alt="FilePasswordEncryptDecrypt" width="300">
</p>

<h3 align="center">Encrypt a password to a file and decrypt it again, without third-party tools</h3>

<p align="center">
  <img src="https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?logo=powershell&logoColor=white" alt="PowerShell 5.1+">
  <img src="https://img.shields.io/badge/platform-Windows-0078D4?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/GUI-WPF-2EA44F" alt="WPF">
</p>

FilePasswordEncryptDecrypt is a PowerShell GUI that encrypts passwords and saves them to a file. Encryption uses the current user context, so only the user who encrypted the password can decrypt it, and only on the same machine.

![FilePasswordEncryptDecrypt](https://raw.githubusercontent.com/fardinbarashi/psGuiFilePasswordEncryptDecrypt/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/1.jpg)

---

## Features

| Feature | What you get |
|---|---|
| **Encrypt** | Encrypt a password and save it to a file |
| **Decrypt** | Decrypt a password by selecting the encrypted file |
| **File browser** | Built-in browser for choosing where to save |

---

## Requirements

| Component | Requirement |
|---|---|
| **PowerShell** | Windows PowerShell 5.1 or later |

---

## Quick start

**1. Start the tool**

```powershell
.\FilePasswordEncryptDecrypt.ps1
```

**2. Encrypt a password**

Enter the password, choose a file path or click **Browse...**, then click **Encrypt and save**. The password is saved encrypted, for example to `C:\Temp\Password.txt`.

**3. Decrypt a password**

Go to **Decrypt > Select file to decrypt...** and select the file. The password is shown in the result area.

---

## Security

Encrypted passwords can only be decrypted by the same user on the same machine they were encrypted on.

---

<p align="center">
  Made by <a href="https://www.linkedin.com/in/fardin-barashi-a56310a2/">Fardin Barashi</a> · <a href="LICENSE">License</a>
</p>
