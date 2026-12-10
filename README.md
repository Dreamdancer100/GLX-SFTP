🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX SFTP

### Your server tool for every day.

*Files, terminal and your whole server list in one window: SFTP, SSH, FTP and FTPS with two panes side by side.* ⚡

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6) ![License](https://img.shields.io/badge/License-Trial_14_days-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-sftp-windows/)

---

## 📖 About GLX SFTP

### Your server tool for every day

GLX SFTP is made for everyone who looks after websites, home servers, Proxmox, Raspberry Pi or rented virtual servers. You connect via SFTP and SSH, see exactly what you need on the left and right, and keep all servers neatly in folders on the left. No more jumping between PuTTY, WinSCP and FileZilla.

### Two panes, freely selectable

Every connection opens in its own tab. Inside, two panes side by side show either the files on your PC, the files on the server or the SSH terminal. You switch with one click right above the pane, another click swaps left and right.

So you work like with a classic FTP program (PC left, server right) or like with MobaXterm (server files and terminal). Move the divider with the mouse, and GLX SFTP remembers your choice for the next connections.

### Simply drag files across

Drag files and whole folders from the PC pane to the server pane and back, straight into a subfolder if you like. You can also drag files in from Windows Explorer. Uploads go to a temporary name first, so there is never a half file on the server.

A bar shows every transfer with progress, speed and remaining time, and each one can be cancelled. If a file already exists, you decide: overwrite or skip.

### Edit files right on the server

A double-click opens a file from the server in your usual program, for example a configuration, a script or an HTML page. After saving, GLX SFTP asks whether the change should go to the server. Plus new folders, rename, delete, change permissions (also as a number such as 644) and show or hide hidden files.

### Terminal with its own designs

The SSH terminal works as usual, also with programs such as nano, htop or mc. Selected text goes straight to the clipboard, a right-click pastes. Choose from 12 colour designs, font, font size and cursor. Every server can get its own design, so you see at once which machine you are working on.

### SFTP, SSH, FTP and FTPS

Besides SFTP and SSH, GLX SFTP also handles FTP and FTPS, explicit and implicit on port 990, for example for web space without SSH access. Sign in with password or key (PuTTY .ppk and OpenSSH).

### Take over all servers in a few clicks

You do not have to type anything. GLX SFTP finds the saved servers from PuTTY, KiTTY, MobaXterm, WinSCP, FileZilla, Cyberduck and the OpenSSH config file. Tick what you want to take over, and the folders from the old program are kept. Exported files from another PC can be loaded too.

The other way round, GLX SFTP also saves your server list for these programs, for example for a colleague who still uses PuTTY or FileZilla. Passwords are never passed on.

### Favourites, folders and your own icons

Your servers are listed on the left, sorted in folders and any number of subfolders, reordered by dragging. A search finds every server instantly, a double-click connects.

Every server and folder can get its own icon. More than 300 icons in categories are included, and you add your own pictures (PNG, SVG, ICO, JPG and more) in your own libraries. You can even give the buttons in the toolbar your own icons.

### Secure from the start

Passwords are stored encrypted, only your Windows user account can read them. On the first connection GLX SFTP shows the server's fingerprint and remembers it. If the server reports differently later, it does not connect. The same applies to certificates with FTPS.

### Pleasant to use

12 program designs from light to dark, German and English, detailed help in the program with search and tooltips on every button. The window adapts to any size, and the buttons move closer together when it gets smaller. GLX SFTP runs only once, every further connection opens as a tab.

### Try it for 14 days

You can try GLX SFTP free for 14 days with all features. After that your favourites, icons and settings are kept, and connecting and transferring need the full version. Updates come right in the program.

---

## 📸 Overview & Screenshots

### 1️⃣ Start page with favorites and recent connections

<p align="center"><img src="screenshots/01.png" alt="Start page with favorites and recent connections" width="850"></p>

### 2️⃣ Terminal designs

<p align="center"><img src="screenshots/02.png" alt="Terminal designs" width="850"></p>

### 3️⃣ Symbol library for your favorites

<p align="center"><img src="screenshots/03.png" alt="Symbol library for your favorites" width="850"></p>

### 4️⃣ Built-in help

<p align="center"><img src="screenshots/04.png" alt="Built-in help" width="850"></p>

---

## ✨ Features

- 🚀 **Two panes, freely chosen:** Each pane shows PC files, server files or the SSH terminal. Work like a classic FTP program or like MobaXterm.
- 🧩 **Drag and drop transfers:** Move files and folders between PC and server or from Windows Explorer, with progress, speed, time left and cancel.
- ⚙️ **Safe uploads:** Files are uploaded under a temporary name first, so a half file never lands on the server.
- 🔒 **Edit files on the server:** Double-click opens a server file in your usual program; after saving, GLX SFTP asks whether to upload the change.
- 📂 **SSH terminal with designs:** Works with nano, htop and mc, copy on select, paste with right-click, 12 colour designs, font and cursor per server.
- ⚡ **SFTP, SSH, FTP and FTPS:** Explicit and implicit FTPS, login with password or key (PuTTY .ppk and OpenSSH).
- 🎨 **Import your servers:** Takes over saved servers from PuTTY, KiTTY, MobaXterm, WinSCP, FileZilla, Cyberduck and OpenSSH config, folders included. Export works too.
- 🌍 **Favourites with own icons:** Servers in folders and subfolders, search, drag to sort, 300+ icons plus your own libraries.
- 🛠️ **Secure from the start:** Passwords encrypted for your Windows account, host fingerprint and FTPS certificates are checked on every connection.
- 📊 **12 designs, two languages:** German and English, help with search, tooltips on every button, tabs instead of extra windows.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

As of GLX SFTP **0.1.7** (08.12.2026).

### 🔌 4 protocols and 3 ways to log in

| Protocol | Default port | Used for |
|---|---|---|
| **SFTP (SSH)** | 22 | files and SSH terminal in one connection |
| **FTP** (unencrypted) | 21 | simple web space without SSH |
| **FTPS** (TLS, explicit) | 21 | web space, encrypted |
| **FTPS implicit** | 990 | older FTPS servers |

- 🔑 **Log in with:** password, the server's keyboard prompt (keyboard-interactive) or a key file with passphrase. Keys: **PuTTY (.ppk)** and **OpenSSH** (for example id_rsa, id_ed25519).
- 🛡️ **Fingerprint:** on the first connection GLX SFTP remembers the server's fingerprint, for FTPS the certificate. If the server answers differently later, it does not connect.
- 🔒 **Passwords** are stored encrypted by Windows. Leave the field empty and GLX SFTP asks when connecting.

Every connection has: name, folder in the favorites, protocol, server, port, user, login, start folder on the server, its own terminal design, its own icon and a note.

### 📥 Import servers from 7 programs

| Program | Where GLX SFTP reads from |
|---|---|
| **PuTTY** | Windows registry or exported .reg file |
| **KiTTY** | Windows registry or exported .reg file |
| **MobaXterm** | MobaXterm.ini or exported .mxtsessions file |
| **WinSCP** | Windows registry or WinSCP.ini |
| **FileZilla** | Site Manager (sitemanager.xml) |
| **Cyberduck** | bookmarks folder (.duck files) |
| **OpenSSH** | `config` file in the .ssh folder |

Tick what you want to import; the folders from the old program are kept.

### 📤 Export servers in 7 formats

GLX SFTP (.json) · PuTTY / KiTTY (.reg) · MobaXterm (.mxtsessions) · WinSCP (.ini) · FileZilla (.xml) · Cyberduck (.duck) · OpenSSH (config). Passwords are never passed on.

### 🪟 Two panes, three views

Every connection opens in its own tab. Each of the two panes shows one of:

| View | Content |
|---|---|
| 💻 **PC** | files on your computer, with "This PC" and all drives |
| 🖧 **Server** | files on the server |
| ⌨️ **Terminal** | SSH terminal (SFTP only) |

"Swap left and right" switches the sides; drag the divider with the mouse.

### 📁 Files

- **Transfer:** upload, upload folder, download, drag between the panes and from Windows Explorer, straight into a subfolder if you like
- **Safe upload:** first under a temporary name, so there is never half a file on the server
- **Transfer bar:** progress, speed, time left, every transfer can be cancelled on its own
- **File already exists?** Overwrite, put a new file with a number next to it, or ask every time
- **Manage:** new folder, rename, delete (to the recycle bin on the PC), reload, show hidden files (for example .htaccess)
- **Change permissions:** owner, group, others each with read, write, execute, also as a number like 644
- **Edit on the server:** double-click opens the file in your program; after saving, GLX SFTP asks whether the change should go to the server

### ⌨️ Terminal

- **12 terminal designs:** GLX Neon · Classic · Solarized dark · Solarized light · Monokai · Dracula · Nord · Gruvbox · One Dark · Matrix · Amber · Paper
- **9 fonts:** Cascadia Mono · Consolas · Lucida Console · Courier New · JetBrains Mono · Fira Code · Source Code Pro · Menlo · SF Mono
- **3 cursors:** block, bar, underline, blinking or steady
- Works with full-screen programs such as nano, htop or mc. Selected text goes straight to the clipboard, right-click pastes.
- Every server can get its own terminal design.

### 🖼️ Icons

- **More than 300 icons** in 9 categories: Computer · Colors · Company · Internet · Menu · Folders · Security · Systems · Tools
- Own libraries with your own images: PNG, SVG, ICO, JPG, GIF, WEBP, BMP. Whole folders can be imported, subfolders become categories.
- Every server, every favorites folder and every button in the top bar can get its own icon.

### ⚙️ Settings (7 pages)

| Page | What you set |
|---|---|
| **Design** | 12 program designs: GLX Neon · Dark · Light · Black · Ocean · Forest · Sunset · Ruby · Sand · Lavender · Silbermuschel · High contrast |
| **Language** | German or English |
| **Terminal** | design, font, font size (10 to 24 pt), cursor, blinking |
| **Files** | download folder (default: Downloads) or choose every time, open the folder afterwards, show hidden files, double-click on a file (open and edit, or download), what happens with existing files |
| **Menu icons** | own icon for every button at the top, "All to default" |
| **License** | enter GLX token, status, valid until |
| **Updates** | check on start, digitally signed updates, going back to an older version through the setup |

### 📖 Built-in help

12 topics with search: First steps · Favorites and folders · Setting up a connection · Files · Two panes: PC, server, terminal · FTP and FTPS · Importing and exporting servers · Editing files · Terminal and designs · Own icons · Keyboard shortcuts · License and updates.

### 🤝 Working together

**GLX Note** is laid out exactly like GLX SFTP and has the same 12 program designs. There is a separate Mac version, **GLX SFTP macOS**.
<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- Windows 10 or Windows 11 (64-bit)
- Microsoft Edge WebView2 (included in current Windows versions)

---

## 🧪 Trial & License

Free with all features for 14 days. After that your favourites, icons and settings are kept; connecting and transferring needs the full version from [glx-tools.de](https://glx-tools.de).

---

## 🔐 Privacy

Passwords are stored encrypted and can only be read by your Windows account. Exports for other programs never contain passwords.

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-sftp-windows/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX SFTP belongs to these GLX program groups:

**GLX SFTP** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-sftp&type=repositories)
- [GLX SFTP macOS](https://github.com/Dreamdancer100/GLX-SFTP-macOS) – SFTP, SSH, FTP and FTPS client for macOS

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
