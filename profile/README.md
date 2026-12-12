<!-- Organization-wide README: shown on https://github.com/REG-Linux -->

<p align="center">
  <img src="https://reglinux.org/assets/banner-dark.png" alt="REG Linux Banner" width="100%" />
</p>

<h1 align="center">🎮🐧 REG Linux</h1>
<p align="center"><b>Immutable Linux for Retro Gaming — Lightweight. Fast. Open.</b></p>

<p align="center">
  <a href="https://reglinux.org">
    <img src="https://img.shields.io/badge/Website-reglinux.org-1D70F7?style=for-the-badge&logo=firefox-browser&logoColor=white" />
  </a>
  <a href="https://wiki.reglinux.org">
    <img src="https://img.shields.io/badge/Wiki-wiki.reglinux.org-grey?style=for-the-badge&logo=bookstack&logoColor=white" />
  </a>
  <a href="https://github.com/REG-Linux/REG-Linux">
    <img src="https://img.shields.io/github/stars/REG-Linux/REG-Linux?style=for-the-badge&logo=github&color=yellow" />
  </a>
</p>

---

## 🐧 What is REG Linux?

**REG Linux** (Retro Emulation Gaming Linux) is a next-generation **immutable operating system** built for **retro gaming**, **handheld consoles**, **single-board computers**, and **mini PCs**.

It’s a lightweight, open, and reproducible Linux platform made to deliver the best **retro experience** on a wide variety of hardware — from low-power ARM devices to modern x86 systems.

---

## ⚡ Key Features

- 🧱 **Immutable base system** — stable, safe, and update-friendly  
- 🕹️ **Retro-first environment** — optimized emulators, auto controller detection, instant resume  
- 🧩 **Lightweight & fast** — minimal footprint, tuned build pipelines  
- 🔧 **Modular user space** — `/userdata` for saves, settings, and packages  
- 🧠 **Multi-architecture support** — ARM (32/64), RISC-V 64, and x86_64  
- 🧰 **Open build system** — public Buildroot tree, reproducible images  

---

## 🧭 Supported Platforms

REG Linux runs on a wide variety of open devices:

- **Single Board Computers:** Raspberry Pi 4, Orange Pi 5, Radxa Zero 3, NanoPi R6S, and more  
- **Handhelds:** Anbernic RG35XX / RG40XX, Miyoo A30, Retroid Flip 2, Powkiddy X55 …  
- **Mini PCs & Desktops:** x86_64, AMD, and Intel-based systems  

🖱️ See ready-to-flash images and supported targets at  
👉 [**reglinux.org/download**](https://reglinux.org/download)

---

## 🧩 Public Projects

| Repository | Description |
|-------------|-------------|
| [**REG-Linux**](https://github.com/REG-Linux/REG-Linux) | The OS: build system, board support, package recipes, overlays and scripts (GPL-2.0-or-later) |
| [**REG-Station-binaries**](https://github.com/REG-Linux/REG-Station-binaries) | Releases of REG-Station, the REG-Linux frontend |
| [**regmsg-binaries**](https://github.com/REG-Linux/regmsg-binaries) | Releases of regmsg, the REG-Linux system daemon |

---

## 🧑‍💻 Contribute

You can help improve REG Linux by porting devices, optimizing performance, or writing docs.

```bash
git clone https://github.com/REG-Linux/REG-Linux.git
cd REG-Linux
make h700-build
```

📖 Documentation: [**wiki.reglinux.org**](https://wiki.reglinux.org)

---

## 💬 Community

- 🌐 Website → [**reglinux.org**](https://reglinux.org)  
- 📘 Wiki → [**wiki.reglinux.org**](https://wiki.reglinux.org)  
- 🐛 GitHub Issues → per-repository issue trackers  
- 💬 Discord → *coming soon*  

---

## 📜 License

REG Linux is built from open-source software. REG-Station and regmsg are proprietary freeware.

| Part | License |
|------|---------|
| The OS and build tree: board support, recipes, configurations, overlays, scripts | GPL-2.0-or-later. Patches follow the license of the software they patch |
| Everything it builds: kernel, emulators, libraries… | Each package's own open-source license (`make legal-info`) |
| **REG-Station** (frontend) and **regmsg** (system daemon) | Proprietary freeware: free of charge, shipped in every image, binaries published on GitHub. Their open-source parts and notices ship in every image |
| Some firmware and GPU drivers | Vendor binaries under their own licenses |

You may customise your own system. REG-Station and regmsg may not be redistributed modified or outside REG-Linux.
Details: [REG-Station](https://github.com/REG-Linux/REG-Station-binaries/blob/main/LICENSE.md) · [regmsg](https://github.com/REG-Linux/regmsg-binaries/blob/main/LICENSE.md)

---

<p align="center">
  <img src="https://reglinux.org/assets/footer-dark.svg" alt="REG Linux footer" width="260" />
</p>
<p align="center">
  <sub>🐧 REG Linux — Fast. Minimal. Immutable. Made for Retro Gaming.</sub>
</p>
