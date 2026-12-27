<!--
  HOW TO PUBLISH ON GITHUB (repo: bobbytonev/NBT-EVO-SSH-Unlock-L5-Key):
  1) Upload this README.en.md + README.md + the images/ folder (this is NOT source code).
  2) Upload NBTStudio.exe as a Release:  Releases → Draft a new release → attach the file.
  (No source code is uploaded - only READMEs, screenshots and the .exe in Releases.)
-->
📂 The source code will be published soon.

# 🚗 NBT Studio

**A dark, minimalist toolkit for BMW NBT / NBT EVO head units** — identification,
one-click SSH unlock, an embedded terminal and diagnostics, all in a single `.exe`.

![platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0a0c0f?style=flat-square)
![type](https://img.shields.io/badge/single%20file-.exe-4c8dff?style=flat-square)
![headunit](https://img.shields.io/badge/NBT%20%2F%20NBT%20EVO-any%20year-34d399?style=flat-square)

> Works on **any NBT or NBT EVO, regardless of model year** — it auto-detects the
> generation from the BTLD.

![Overview](images/01_overview.png)

---

## ✨ Features

- **F101 identification** — reads HWEL / CAFD / BTLD / SWFL / SWFK and shows the generation.
- **One-click SSH unlock** — the full seed → security-response → open-SSH flow in one button.
- **Embedded SSH terminal** — right inside the app, no PuTTY or external clients.
- **HSFZ monitor** — live TX/RX frames, the unlock step-log, and a manual UDS sender.
- **Recon** — read-only sweep of processes / mounts on the head unit (nothing is written).
- **One login file** for every car (`nbt_login.txt`) and it **remembers the last IP**.

---

## 📸 Screenshots

### Embedded SSH terminal
![Terminal](images/02_terminal.png)

### HSFZ monitor + unlock log
![HSFZ Monitor](images/03_monitor.png)

### Recon (read-only)
![Recon](images/04_recon.png)

### Settings
![Settings](images/05_settings.png)

---

## ⬇️ Download & install

1. Open **[Releases](https://github.com/bobbytonev/NBT-EVO-SSH-Unlock-L5-Key/releases)** and download `NBTStudio.exe`.
2. Next to the `.exe`, create a file called **`nbt_login.txt`** with:
   ```
   user = root
   password = your_password
   ```
   > One file for all cars — they share the same root login.
   > A bare one-line file also works: that single line is taken as the password (user = `root`).
3. Run **`NBTStudio.exe`**. No installation — it's a single file.

### 🔑 Verify the download (SHA256)

```
SHA256:  FE0D4879DE5E27FBAA12FF0FAB7415F3E83F1D53C1D3AD27A74C1CA860618A82
```

Check after downloading:
```powershell
Get-FileHash .\NBTStudio.exe -Algorithm SHA256
```
The hash must match the one above. Optionally upload the file to
[VirusTotal](https://www.virustotal.com/) for an extra check.

---

## 🧭 Usage

1. Enter the head unit's **IP** (e.g. `192.168.1.63`) — the app remembers the last one.
2. **Connect** — reads F101 and shows the generation + BTLD.
3. **Unlock SSH** (on Overview) — runs the whole unlock flow; progress is shown live.
4. **Terminal** — connects automatically and gives you a root shell on QNX.

---

## 🔒 Security / about the `.exe`

- Compiled with **Nuitka** — real C / machine code, with **no readable Python** inside
  (unlike PyInstaller). The sensitive logic (RSA keys + seed→key) is part of the binary.
- There is no perfect protection — a determined reverse engineer with a debugger can still
  extract keys. But the bar is raised far higher than a plain script.
- **Antivirus false positives**: compiled Python `.exe` files are often flagged by mistake.
  The file is clean — verify the SHA256 / VirusTotal and add an exception if needed.

---

## ⚠️ Disclaimer

This tool is for use **only on your own vehicle**, or one you are explicitly authorized to
work on. You use it **at your own risk** — the author is not responsible for any damage to
the head unit, the vehicle or its data. This is not an official BMW product and is not
affiliated with BMW AG.

---

## 💻 Requirements

- Windows 10 / 11 (64-bit)
- An ENET / HSFZ connection to the head unit (OBD-ENET cable or network)

---

## 📄 License

Free for **personal use**. You may share only the original, unmodified file;
**no modification, resale or commercial use**; no warranty.

---


## 🔜 Coming soon

An upcoming patch will add:

- 🧩 **Feature unlock** (feature enable / coding)
- 🌍 **Region change**
- 🔑 **FSC code generation**



<sub>NBT Studio · concept · built for the NBT / NBT EVO community</sub>
