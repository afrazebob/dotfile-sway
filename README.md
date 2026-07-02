# 🌌 afrazebob's dotfiles

My personal sway dotfile, it's new but I want to improve him. 

---

## 💻 The Ecosystem

*   **WM:** Sway (Wayland Native)
*   **Distro:** Debian 13 (Trixie)
*   **Terminal Emulator:** Kitty

---

## 🛠️ Cataloged Applications

| Category | Application | Purpose / Usage |
| :--- | :--- | :--- |
| **Core Editor** | Doom Emacs (with NvChad/LazyVim for support) | Software development, and Org-mode task management. |
| **Application Launcher** | Tofi | Dynamic, ultra-fast menu selector built natively for Wayland. |
| **File Manager** | Yazi (Rust-based) | Blazing fast terminal file navigation with native image previews inside Kitty. |
| **Audio & Media Players** | MPV & IMV-Wayland | Lightweight, borderless media viewers triggered directly via Yazi. |
| **Document/PDF Reader** | Zathura (with MuPDF backend) | Minimalist PDF reader featuring Vim-like keybindings and smart dark mode color inversion. |
| **Music Streaming** | NCSpot | Ncurses Spotify client written in Rust, light on resources. |
| **System Monitor** | Btop++ | C++ terminal resource monitor with an elegant, responsive UI. |
| **Network & Audio CLI** | Nmtui & Pulsermixer | Straightforward terminal interfaces for managing Wi-Fi connections and sound channels. |
| **Color Palette Generator** | Pywal | Dynamically generates system-wide color schemes based on the current wallpaper. |

---

## 📂 Repository Structure

The files in this repository mirror the exact structure of where they should be restored inside in the `$HOME` directory:

```text
~/dotfiles/
├── sway/.config/sway/          # Modular WM configuration (Binds, Gaps, Window Rules)
├── yazi/.config/yazi/          # Media association rules (Enter -> imv/mpv/zathura)
├── doom/.config/doom/          # Doom Emacs user configuration (config.el, init.el)
├── zathura/.config/zathura/    # Visual tweaks and custom dark color profiles for PDFs
└── tofi/.config/tofi/          # Aesthetic themes and fonts for the launcher menu
