# 🌙 LumaTV OS

<p align="center">
  <strong>A modern, lightweight HTPC operating system built for the living room.</strong>
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Linux-blue?style=for-the-badge" />
  <img alt="Base" src="https://img.shields.io/badge/base-Lubuntu-1793D1?style=for-the-badge" />
  <img alt="Desktop" src="https://img.shields.io/badge/desktop-LXQt-lightgrey?style=for-the-badge" />
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" />
  <img alt="Status" src="https://img.shields.io/badge/status-Active-success?style=for-the-badge" />
</p>


## ✨ What is LumaTV OS?

**LumaTV OS** is a clean, TV-first Linux operating system designed specifically for **Home Theater PCs (HTPCs)**. It strips away unnecessary desktop clutter and replaces it with a fast, minimal, couch-friendly experience that works great on **older or low-power hardware**.

Whether you’re repurposing an old PC or building a dedicated media box, LumaTV OS focuses on what matters most: **speed, simplicity, and stability**.

## 🎯 Goals

* 📺 Feel like a real TV OS, not a desktop on a TV
* ⚡ Boot fast and stay responsive on aging hardware
* 🧠 Stay simple and predictable
* 🛠️ Be easy to modify, fork, or extend
* 🔓 Remain fully open source


## 🚀 Features

* **TV-optimized UI** – Designed for remotes, keyboards, and controllers
* **Lightweight footprint** – Minimal background services
* **Linux freedom** – No vendor lock-in
* **HTPC-ready** – Perfect for media playback and streaming
* **Custom branding** – Fully rebranded as LumaTV OS
* **Modular design** – Add only what you need


## 🧱 Technical Overview

| Component    | Details                              |
| ------------ | ------------------------------------ |
| Base         | Lubuntu (Ubuntu-based)               |
| Desktop      | LXQt (customized)                    |
| Architecture | x86_64                               |
| Target       | HTPCs, media PCs, living-room setups |
| Build Tool   | Cubic                                |


## 📂 Repository Layout

```
LumaTV-OS/
├── branding/    # Logos, names, OS identity assets
├── configs/     # System & desktop configuration
├── scripts/     # Setup and build scripts
├── packages/    # Extra packages and dependencies
├── cubic/       # Cubic ISO project files
├── docs/        # Documentation
└── README.md
```


## 🛠️ Building the ISO

LumaTV OS is built using **Cubic (Custom Ubuntu ISO Creator)**.

### Requirements

* Ubuntu or Ubuntu-based Linux distro
* Cubic installed
* ~20 GB free disk space

### Quick Start

```bash
sudo apt install cubic
git clone https://github.com/yourusername/LumaTV-OS.git
```

1. Launch **Cubic**
2. Select the `cubic/` directory as the project folder
3. Customize, build, and export the ISO


## 🎨 Branding & Identity

LumaTV OS is **fully original** and does not include third-party launcher branding.

All branding assets are located in:

```
branding/
```

Feel free to remix or replace them for forks or custom builds.


## 🗺️ Roadmap

* [ ] Improved remote-control navigation
* [ ] Optional media-center integrations
* [ ] Faster boot optimizations
* [ ] Dedicated settings UI
* [ ] Installer polish


## 🤝 Contributing

Contributions, ideas, and feedback are welcome.

1. Fork the repo
2. Create a feature branch
3. Commit your changes
4. Open a pull request

If you’re not sure where to start, open an issue.


## 📜 Licensing

* **Custom scripts & configs:** MIT License
* **Upstream components:** Original licenses (Ubuntu / Lubuntu)

Check individual files for license headers where applicable.


## ⚠️ Disclaimer

LumaTV OS is an independent open-source project.

It is **not affiliated with Canonical, Ubuntu, or Lubuntu**.

Provided as-is, without warranty.


<p align="center">
  <em>Turn old PCs into clean, modern media machines.</em>
</p>

⭐ If you like the project, consider starring the repository
