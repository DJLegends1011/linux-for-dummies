<p align="center">
  <img src="https://archlinux.org/static/logos/archlinux-logo-dark-scalable.svg" alt="Arch Linux Logo" width="300"/>
</p>

<h1 align="center">Arch Linux For Dummies</h1>

<p align="center">
  <em>A Survival Guide for the Totally Lost</em><br/>
  Based on notes from a real Arch bro • Translated into human language by Claude
</p>

<p align="center">
  <img src="https://img.shields.io/badge/distro-Arch_Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white" alt="Arch Linux"/>
  <img src="https://img.shields.io/badge/desktop-KDE_Plasma-1D99F3?style=for-the-badge&logo=kde&logoColor=white" alt="KDE Plasma"/>
  <img src="https://img.shields.io/badge/skill_level-For_Dummies-E94560?style=for-the-badge" alt="For Dummies"/>
</p>

---

## Table of Contents

1. [Terminal Survival — Bash Basics](#chapter-1-terminal-survival--bash-basics)
2. [Vim — The Editor That Fights Back](#chapter-2-vim--the-editor-that-fights-back)
3. [Pacman — Your Package Best Friend](#chapter-3-pacman--your-package-best-friend)
4. [Getting Your System Set Up](#chapter-4-getting-your-system-set-up)
5. [Enabling Multilib (32-bit Support)](#chapter-5-enabling-multilib-32-bit-support)
6. [Gaming on Arch](#chapter-6-gaming-on-arch)
7. [ZeroTier — LAN Over the Internet](#chapter-7-zerotier--lan-over-the-internet)
8. [Palworld Server Shenanigans](#chapter-8-palworld-server-shenanigans)
9. [Useful Links & Resources](#chapter-9-useful-links--resources)

---

## Chapter 1: Terminal Survival — Bash Basics

The terminal (also called the command line, shell, or "that scary black window") is where you'll be spending a lot of time in Arch Linux. Don't panic. Here are the commands you'll actually use every day.

> **FOR DUMMIES:** Think of the terminal like texting your computer. You type a command, hit Enter, and it does the thing. No clicking needed.

### The Essential Commands

| Command | Full Name | What It Actually Does |
|---------|-----------|----------------------|
| `cd` | Change Directory | Move around your file system, like clicking folders |
| `ls` | List Filesystem | See what's in the current folder |
| `mkdir` | Make Directory | Create a new folder |
| `mv` | Move | Move or rename files/folders |
| `cp` | Copy | Copy files/folders |
| `rm` | Remove | Delete files/folders (careful — no trash can!) |
| `echo` | Echo | Print text to the screen |
| `touch` | Touch | Create an empty file |
| `cat` | Concatenate | Display the contents of a file |
| `less` | Less | View file contents one page at a time (press Q to exit) |

### Common Examples

#### Moving Around

Go to your Documents folder:
```bash
cd ~/Documents
```

> **FOR DUMMIES:** The `~` symbol is a shortcut that means "my home folder" (usually `/home/yourusername`). You'll see it everywhere.

Go to your home folder (these all do the same thing):
```bash
cd ~
cd $HOME
cd /home/$USER
```

#### Looking Around

See what's in your home folder:
```bash
ls $HOME
```

See EVERYTHING including hidden files (files starting with a dot):
```bash
ls -al /
```

> **FOR DUMMIES:** The `-a` flag means "all" (show hidden files) and `-l` means "long" (show details like file size and permissions). You can combine them as `-al`.

#### Creating Folders

Create a new folder in your current location:
```bash
mkdir ./test-dir
```

> **WATCH OUT:** `rm` deletes things PERMANENTLY. There is no Recycle Bin. Double-check before you hit Enter. **Never** run `rm -rf /` or you will literally delete your entire operating system.

---

## Chapter 2: Vim — The Editor That Fights Back

Vim is a text editor that lives in your terminal. It's famous for being confusing to beginners because it has **modes**. Unlike Notepad where you just start typing, Vim makes you switch between different modes to do different things.

> **FOR DUMMIES:** The classic joke: "How do you exit Vim? You don't. You just buy a new computer." But don't worry, we'll teach you how to actually exit.

### The Three Modes

- **View Mode (Normal Mode):** This is where you START when you open Vim. You can't type text here. This mode is for navigating and running commands.
- **Insert Mode:** This is where you actually type text, like a normal person. Press `i` or the `Insert` key to enter this mode.
- **Replace Mode:** Like Insert Mode, but it overwrites existing text instead of pushing it forward. Press `Insert` twice to toggle into this mode.

> **PRO TIP:** Always look at the bottom of the screen. If you see `-- INSERT --`, you're in Insert Mode. If you see `-- REPLACE --`, you're in Replace Mode. If you see nothing, you're in View Mode.

### Key Controls

| Key | What It Does |
|-----|-------------|
| `ESC` | Go back to View Mode from ANY mode. When in doubt, mash ESC. |
| `i` or `Insert` | Enter Insert Mode (start typing text). |
| `Insert` x2 | Toggle between Insert and Replace modes. |

### Vim Commands (Must Be in View Mode!)

All Vim commands start with a colon `:`. You MUST be in View Mode first (press ESC to be safe).

| Command | What It Does |
|---------|-------------|
| `:w` | Save the file (Write) |
| `:wq` | Save and quit (Write + Quit) — the one you'll use most |
| `:q` | Quit (only works if you haven't changed anything) |
| `:q!` | Quit WITHOUT saving — the panic button |
| `:42` | Jump to line 42 (replace with any number) |
| `:syntax on` | Turn on pretty colors (syntax highlighting) |
| `:set number` | Show line numbers |

### The Vim Survival Cheat Sheet

1. Open a file: type `vim filename` in the terminal.
2. Press `i` to start typing.
3. Type your stuff.
4. Press `ESC` when you're done typing.
5. Type `:wq` and press Enter to save and exit.
6. If you messed up and want to bail: press `ESC`, then type `:q!` and press Enter.

---

## Chapter 3: Pacman — Your Package Best Friend

Pacman is Arch Linux's package manager. Think of it like an app store, but in your terminal. You use it to install, update, and remove software. It's called pacman because… well, it eats packages. **Waka waka.**

> **FOR DUMMIES:** Every command here starts with `sudo` which means "do this as administrator." It'll ask for your password. When you type your password, nothing will appear on screen — that's normal! It's still receiving your input, just not showing it. Type it and press Enter.

### Update Everything

This updates your package list AND upgrades all installed packages to their latest versions. **Run this regularly!!**

```bash
sudo pacman -Syu
```

> **FOR DUMMIES:** `-S` means sync, `-y` means refresh package database, `-u` means upgrade. Together: "Sync, refresh, and upgrade everything."

### Search for a Package

Not sure of the exact package name? Search for it:
```bash
sudo pacman -Ss package_name

# Example: find anything related to firefox
sudo pacman -Ss firefox
```

### Install a Package

Install one package:
```bash
sudo pacman -S package_name
```

Install multiple packages at once (space-separated):
```bash
sudo pacman -S package1 package2 package3
```

### Remove a Package

```bash
sudo pacman -R package_name
```

### Check What's Installed

List ALL installed packages:
```bash
sudo pacman -Q
```

Check if a specific package is installed:
```bash
sudo pacman -Q package_name
```

### Check Pacman Logs

See what pacman has been up to (installs, updates, removals):
```bash
less /var/log/pacman.log
```

> **PRO TIP:** Use `less` instead of `cat` for log files. Logs can be HUGE, and `less` lets you scroll through page by page. Press `Q` to exit.

### Clean Up Disk Space

Pacman caches every package it downloads. Over time this eats your storage. Nuke the cache with:
```bash
sudo rm -rf /var/cache/pacman/pkg/*
```

> **WATCH OUT:** This deletes ALL cached packages. If you ever need to roll back a package version, you won't have the cached copy anymore. Only do this if you're sure and need the space.

---

## Chapter 4: Getting Your System Set Up

Fresh Arch install? Here's all the stuff you'll want to set up right away. These are the "why isn't this working" things that trip people up.

### Enable Bluetooth

Bluetooth isn't enabled by default. Turn it on with:
```bash
sudo systemctl enable --now bluetooth
```

> **FOR DUMMIES:** `systemctl` is how you control services (background programs) in Linux. `enable` means "start on boot" and `--now` means "also start it right now." You'll see this pattern a LOT.

### Enable Network Manager

Check if NetworkManager is running:
```bash
sudo systemctl status NetworkManager
```

If it's not running, enable it:
```bash
sudo systemctl enable --now NetworkManager
```

> **WATCH OUT:** The capital N and M in `NetworkManager` matter! Linux is case-sensitive. `networkmanager` will NOT work.

### Set Up a Firewall

1. Install the firewall:
   ```bash
   sudo pacman -S firewalld
   ```

2. Enable it:
   ```bash
   sudo systemctl enable --now firewalld
   ```

3. Manage it from **KDE Settings > WiFi & Internet > Firewall** (nice and clicky, no terminal needed)

### Read/Write Windows NTFS Drives

Need to access a Windows-formatted drive? Install NTFS support:
```bash
sudo pacman -S dosfstools ntfs-3g
```

### File Archiver (ZIP, RAR, 7z)

Install Ark (KDE's archive manager) with all the format plugins:
```bash
sudo pacman -S ark unzip unrar 7zip
```

### Set CPU to Performance Mode

Make your CPU go brrr:
```bash
sudo cpupower frequency-set -g performance
```

> **FOR DUMMIES:** This switches your CPU from power-saving mode to full performance. Good for gaming and heavy workloads. Note: this resets on reboot unless you configure it to persist.

### GPU Management with LACT

LACT lets you control your GPU's fans, power limits, and more:
```bash
sudo pacman -S lact
sudo systemctl enable --now lactd
```

> **PRO TIP:** After enabling LACT, you can launch the LACT GUI app to manage your GPU settings visually. Great for tweaking fan curves and power limits.

---

## Chapter 5: Enabling Multilib (32-bit Support)

Some software (especially games and Wine/Proton) needs 32-bit libraries. Arch doesn't enable these by default. Here's how to turn them on.

1. Open the pacman config file in Vim:
   ```bash
   sudo vim /etc/pacman.conf
   ```

2. Scroll down until you find these lines (they'll have `#` in front of them, which means they're commented out/disabled):
   ```
   #[multilib]
   #Include=/etc/pacman.d/mirrorlist
   ```

3. Press `i` to enter Insert Mode. Remove the `#` from both lines so they look like this:
   ```
   [multilib]
   Include=/etc/pacman.d/mirrorlist
   ```

4. Press `ESC`, then type `:wq` and press Enter to save and quit.

5. Sync the new repository:
   ```bash
   sudo pacman -Syy
   ```

> **FOR DUMMIES:** The double `-yy` forces a full refresh of all package databases, including the new multilib one. Regular `-Sy` only refreshes databases that are out of date.

> **PRO TIP:** You NEED multilib enabled for Steam, Wine, Lutris, and most gaming stuff. Do this early.

---

## Chapter 6: Gaming on Arch

Yes, you can game on Linux. Yes, it actually works pretty well these days. Here are the tools and links you'll need.

### Essential Gaming Links

| Tool | Link | Description |
|------|------|-------------|
| **Proton GE (Custom)** | [GitHub Releases](https://github.com/GloriousEggroll/proton-ge-custom/releases) | Community-patched Proton that fixes games Valve hasn't gotten to yet. Install through Steam or ProtonUp-Qt. |
| **Proton GE RTSP** | [GitHub](https://github.com/SpookySkeletons/proton-ge-rtsp) | Special Proton build that fixes video playback in VRChat. Only needed if you play VRC. |
| **Heroic Games Launcher** | [GitHub Releases](https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher/releases) | Play your Epic Games Store and GOG games on Linux. The Linux alternative to the Epic launcher. |
| **Goldberg Steam Emu** | [GitLab Page](https://mr_goldberg.gitlab.io/goldberg_emulator/) | A Steam LAN emulator for playing games over local network without Steam's servers. |

### Fix Heroic Launcher Gamepad Issues

If your controller doesn't work in Heroic Games, you need to import a registry fix:

1. Download the fix file (run this in terminal):
   ```bash
   curl https://cdn.discordapp.com/attachments/247988601512525824/1451701768843952272/Fix_Heroic_Gamepad_Issue.reg -o ~/Downloads/Fix_Heroic_Gamepad_Issue.reg
   ```

2. Open the **Wine Registry Editor** for your game's prefix

3. Import the downloaded `.reg` file

4. Restart the game — controller should work now!

> **FOR DUMMIES:** A Wine "prefix" is like a fake Windows installation that your game runs inside. Each game can have its own prefix with its own settings and registry.

---

## Chapter 7: ZeroTier — LAN Over the Internet

ZeroTier creates a virtual local network between computers anywhere in the world. It's like being on the same WiFi as your friends, but over the internet. Perfect for LAN-only multiplayer games.

### Setup Steps

1. Install ZeroTier:
   ```bash
   sudo pacman -S zerotier-one
   ```

2. Start it now AND enable it to run on boot:
   ```bash
   sudo systemctl enable --now zerotier-one
   ```

3. Join your network (replace with your network ID):
   ```bash
   sudo zerotier-cli join 363c67c55a36b926
   ```

4. Verify you're connected:
   ```bash
   sudo zerotier-cli status
   ```

> **PRO TIP:** Someone needs to approve your device on the ZeroTier web dashboard ([my.zerotier.com](https://my.zerotier.com)) before you can actually talk to other devices on the network. Bug your friend who owns the network.

---

## Chapter 8: Palworld Server Shenanigans

Need to downgrade Palworld to v0.2.4 for a shared copy multiplayer server? Here's the play.

1. Open the hidden Steam Console from your terminal:
   ```bash
   steam +open steam://open/console
   ```

   > **FOR DUMMIES:** Steam has a hidden console tab! This command opens it. You can run special Steam commands here that aren't available in the normal UI.

2. In the Steam Console tab, download the old Palworld version:
   ```
   download_depot 1623730 1623731 2874546306810319156
   ```

3. The download lands at this ridiculous path:
   ```
   ~/.local/share/Steam/ubuntu12_32/steamapps/content/app_1623730/depot_1623731/
   ```

4. Move and rename the folder wherever you want.

5. Run the game executable:
   ```
   Pal/Binaries/Win64/Palworld-Win64-Shipping.exe
   ```

6. Connect to a server running v0.2.4 and enjoy!

---

## Chapter 9: Useful Links & Resources

Bookmark these. Seriously. The Arch Wiki is your bible now.

### Arch Wiki — The Holy Grail

**[https://wiki.archlinux.org/](https://wiki.archlinux.org/)**

The most comprehensive Linux documentation on the internet. If you have a question about ANYTHING in Arch, check the wiki first. It probably has the answer.

### Specific Wiki Pages Worth Bookmarking

- [Iwd (WiFi management)](https://wiki.archlinux.org/title/Iwd#iwctl)
- [Secure Boot with sbctl](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot#Assisted_process_with_sbctl)
- [Pacman reference](https://wiki.archlinux.org/title/Pacman)

---

<div align="center">

### The Golden Rule

**When in doubt:**

1. Check the Arch Wiki
2. Copy-paste the error into a search engine
3. Ask your Arch bro friend
4. Ask Claude

</div>

---

<p align="center">
  <sub>Made with love by a certified Arch noob and his AI assistant</sub>
</p>
