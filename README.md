# <div align="center">Atom Photo Releases</div>

<div align="center">
<strong>Downloads for Atom Photo, the free, open-source photo and design editor</strong>
</div>

<br />

<div align="center">

![macOS](https://img.shields.io/badge/macOS-Universal-000000?style=for-the-badge&logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-10%2B-0078d4?style=for-the-badge&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-x86__64%20%7C%20Arm64%20%7C%20RISC--V-fcc624?style=for-the-badge&logo=linux&logoColor=black)
![License](https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0-green?style=for-the-badge)

<br />

<a href="https://photo.theatom.lk/download">
<img src="https://img.shields.io/badge/Download%20Free-Pick%20Your%20System-3b63fb?style=for-the-badge&logo=safari&logoColor=white" height="50" />
</a>

<br />
<br />

**[Download page: https://photo.theatom.lk/download](https://photo.theatom.lk/download)**

</div>

<br />

> **"Pro photo editing. Free forever."**
>
> This repository hosts the installers for Atom Photo. The source code lives in
> [zakisheriff/Atom-Photo](https://github.com/zakisheriff/Atom-Photo).  
> No account, no subscription, no trial.

<br />

<div align="center">
<img src="https://raw.githubusercontent.com/zakisheriff/Atom-Photo/main/docs/images/atomphoto-demo.jpg" alt="Atom Photo editing The Great Wave off Kanagawa with type layers, a layer style and Curves" width="100%" />
</div>

---

## ⬇️ Downloads

The easiest way to get Atom Photo is the **[download page](https://photo.theatom.lk/download)**, which picks the right file for your system. Every file is also attached to the **[latest release](https://github.com/zakisheriff/Atom-Photo-Releases/releases/latest)**.

### 🍎 macOS

| Build | File |
| --- | --- |
| Apple silicon and Intel | `atomphoto-<version>-macos-universal.dmg` |

### 🪟 Windows (10 or later)

| Build | Installer | Portable |
| --- | --- | --- |
| 64-bit Intel or AMD | `windows-x64.msi` | `windows-x64-portable.zip` |
| Arm (Snapdragon) | `windows-arm64.msi` | `windows-arm64-portable.zip` |
| 32-bit | `windows-x86.msi` | `windows-x86-portable.zip` |

### 🐧 Linux

| Format | x86_64 | Arm64 | RISC-V |
| --- | :---: | :---: | :---: |
| AppImage (any distro) | ✅ | ✅ | |
| `.deb` (Debian, Ubuntu) | ✅ | ✅ | |
| `.rpm` (Fedora, openSUSE) | ✅ | ✅ | |
| Flatpak | ✅ | | |
| Tarball (`.tar.gz`) | ✅ | ✅ | ✅ |

File names follow `atomphoto-<version>-<platform>.<ext>`.

---

## 🛠️ Installing

<details>
<summary><strong>macOS</strong></summary>

1. Open the `.dmg` and drag **Atom Photo** into **Applications**.
2. On first launch, if macOS says it can't check the app, open **System Settings → Privacy & Security** and choose **Open Anyway**.

</details>

<details>
<summary><strong>Windows</strong></summary>

1. Run the `.msi` installer, or unzip the portable build anywhere and run `atomphoto.exe`.
2. If SmartScreen appears, choose **More info → Run anyway**.

</details>

<details>
<summary><strong>Linux</strong></summary>

```bash
# AppImage
chmod +x atomphoto-*-linux-x86_64.AppImage
./atomphoto-*-linux-x86_64.AppImage

# Debian / Ubuntu
sudo apt install ./atomphoto-*-linux-x86_64.deb

# Fedora / openSUSE
sudo dnf install ./atomphoto-*-linux-x86_64.rpm

# Flatpak
flatpak install --user ./atomphoto-*-linux-x86_64.flatpak
```

</details>

---

## ✨ What You Get

- **Layers, masks and adjustment layers**: every edit stays live and non-destructive.
- **Real PSD and PSB files**: layers, masks, layer styles, type and smart objects, opened and saved faithfully.
- **Type, vectors and brushes**: editable text on the canvas, shapes, paths and painting tools.
- **Smart selection**: Quick Selection, Object Selection and Select Subject, run on your own computer.
- **Fully offline**: no account, no cloud, your files never leave your machine.
- **Built for automation**: a headless `atomphoto-cli` and an MCP server for AI agents.

---

## 🔐 Verifying Downloads

Each release lists a SHA-256 checksum for every file. Check yours before installing:

```bash
shasum -a 256 atomphoto-*      # macOS and Linux
```

```powershell
Get-FileHash .\atomphoto-*.msi -Algorithm SHA256   # Windows
```

---

## 🧭 Links

- 🌐 **Website:** [photo.theatom.lk](https://photo.theatom.lk)
- 💻 **Source code:** [zakisheriff/Atom-Photo](https://github.com/zakisheriff/Atom-Photo)
- 📖 **User guide:** [docs/user](https://github.com/zakisheriff/Atom-Photo/tree/main/docs/user)
- 🐞 **Report a bug:** [Issues](https://github.com/zakisheriff/Atom-Photo/issues)
- 💬 **Questions:** [Discussions](https://github.com/zakisheriff/Atom-Photo/discussions)

---

## 📄 License

Atom Photo is free and open source, licensed under **MIT** or **Apache-2.0**, at your option. See the [source repository](https://github.com/zakisheriff/Atom-Photo) for the full licence texts and attribution.

> **Status:** Atom Photo is in alpha and under active development. Expect rough edges, and please report what you find.

<br />

<div align="center">
<strong>Pro photo editing. Free forever.</strong>
</div>
