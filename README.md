<div align="center">

# Kalami

**Free, unlimited, 100% local AI voice dictation & Notetaker for Windows.**  
*Speak naturally in any app and paste clean text at your cursor — zero cloud uploads, zero quotas, zero subscriptions.*

[![Latest Release](https://img.shields.io/github/v/release/criesallday/Kalami?label=Download&color=eab308&style=for-the-badge)](https://github.com/criesallday/Kalami/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-18181b?style=for-the-badge&logo=windows)](https://github.com/criesallday/Kalami/releases/latest)
[![Offline](https://img.shields.io/badge/100%25%20Local-Offline%20AI-16a34a?style=for-the-badge)](https://github.com/criesallday/Kalami/releases/latest)
[![Support](https://img.shields.io/badge/Support-Ko--fi-ff5e5b?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/criesallday)

**[⬇️ Download Kalami for Windows (.exe)](https://github.com/criesallday/Kalami/releases/latest)** · **[📋 All Releases](https://github.com/criesallday/Kalami/releases)** · **[🇫🇷 Version française](#-version-française)**

</div>

---

## Why Kalami?

Most AI voice dictation apps cap your weekly word count or lock basic features behind monthly subscriptions — and send your voice recordings to cloud servers.

**Kalami** runs **Faster-Whisper directly on your own PC**, giving developers, writers, and everyday users a fast, private, and completely unlimited alternative to Wispr Flow — at **$0 / 0€ / 0 DA forever**.

| Feature | Kalami | Typical Cloud Dictation Apps |
| :--- | :---: | :---: |
| **Price** | **Free forever** | Monthly subscription |
| **Word / Usage Limit** | **Unlimited** | Weekly / monthly quotas |
| **Privacy** | **100% offline on your PC** | Audio uploaded to cloud |
| **Direct Paste in Any App** | ✅ | ✅ |
| **Built-In Voice Notetaker** | ✅ | Paid add-on or missing |
| **GPU & CPU Support** | **NVIDIA CUDA + Intel / AMD CPU** | Cloud-dependent |

---

## Quick Install (Zero Prerequisites)

1. Download **`Kalami.Setup.1.1.0.exe`** from the **[Latest Release](https://github.com/criesallday/Kalami/releases/latest)**.
2. Run the installer — creates Start Menu and Desktop shortcuts automatically.
3. Launch **Kalami** — on first run, Kalami automatically sets up its isolated portable Python 3.12 runtime (**no manual Python install needed**) and guides you through a fast 3-step setup (name, live microphone test, shortcut test).

> Existing users can update in **1 click** directly inside Kalami (**Settings → System → Updates**) while keeping all settings, notes, history, and dictionary data intact.

---

## Key Features

- **100% Local & Private:** Powered by Faster-Whisper on your own machine. Your voice never leaves your computer.
- **Built-In Notetaker (Voice Notes):** Dictate new notes or speak directly into an open note inside Kalami without pasting externally — with categories (*Note, Idea, Meeting, Tasks*), pinning, instant search, auto-save, and Markdown / JSON export.
- **Smooth Floating Dictation Pill:** Ultra-compact 60 FPS voice waveform overlay that stays on top without stealing keyboard focus:
  - Click **`✕`** or press **`Esc`** to cancel — with a **Restore** button to recover what you spoke.
  - **Hover over `Restore`** to pause the countdown timer; move your cursor away to resume.
  - Press **`Esc` a second time** to immediately dismiss the cancelled banner and start a fresh dictation.
- **Universal Hardware Support:** Automatic acceleration on **all NVIDIA GPUs (GTX / RTX via CUDA)** and fast multi-core **CPU mode on any Intel or AMD processor** (no dedicated GPU required).
- **Auto-Learn Dictionary:** Words and proper nouns you fix after pasting are automatically added to your personal dictionary and replacements.
- **Writing Styles & Optional Smart Polish:** Switch between *Coding Prompt, Personal, Work, Email, Notes, Raw*, or custom styles — with optional formatting via local **Ollama** or API (**Gemini / Groq**).
- **Multi-Language Support:**
  - **8 speech languages** with instant hotkey cycling: *Auto, Français, English, العربية (Arabic), Español, Deutsch, Italiano, Português*.
  - **6 UI languages** (auto-detected from Windows): *English, Français, العربية (full RTL), Español, Deutsch, Português*.
- **Studio Themes:** Light mode + 3 dark palettes (*Obsidian, Midnight, Pure Black*) and 5 accent colors.

---

## Default Global Shortcuts

| Action | Shortcut |
| :--- | :--- |
| **Push-to-Talk (Flow Mode)** | Hold `Ctrl + Win`, release to paste |
| **Hands-Free Mode** | `Ctrl + Win + Space` *(or double-tap `Ctrl + Win`)* |
| **Cancel / Dismiss Undo Banner** | `Esc` *(1st press = cancel · 2nd press = dismiss immediately)* |
| **Re-paste Last Dictation** | `Ctrl + Win + Z` *(without overwriting your clipboard)* |
| **Cycle Writing Style** | `Ctrl + Win + S` |
| **Cycle Speech Language (all 8)** | `Ctrl + Win + L` |
| **Cycle Activation Mode** | `Ctrl + Win + M` |
| **Toggle Direct Paste** | `Ctrl + Win + P` |
| **Open Kalami Window** | `Ctrl + Win + O` |

*(Every shortcut can be customized in **Settings → Shortcuts**.)*

---

## System Requirements

- **OS:** Windows 10 / 11 (64-bit)
- **Hardware:** Any Intel or AMD processor (NVIDIA GTX / RTX GPU recommended for near-instant transcription)
- **Prerequisites:** None — portable Python 3.12 and the speech engine are downloaded automatically once on first launch

---

## 🇫🇷 Version française

**Kalami** est une application Windows de **dictée vocale IA et prise de notes (Notetaker) 100 % locale, gratuite et illimitée**, créée pour les développeurs, créateurs et utilisateurs du quotidien.

- **Zéro abonnement, zéro quota, 100 % hors-ligne** : vos audios restent sur votre PC (NVIDIA CUDA ou CPU Intel/AMD).
- **Installation simple en 1 clic** : téléchargez **`Kalami.Setup.1.1.0.exe`** depuis la page **[Releases](https://github.com/criesallday/Kalami/releases/latest)** — aucun prérequis technique.
- **Raccourcis fluides façon Wispr Flow** : maintenez `Ctrl + Win` pour dicter et coller directement, `Ctrl + Win + Espace` pour le mains-libres, `Ctrl + Win + Z` pour recoller votre dernière dictée, `Ctrl + Win + L` pour changer parmi les 8 langues vocales, et `Échap` pour annuler (avec bouton **Rétablir** qui se met en pause au survol, ou un 2e `Échap` pour fermer immédiatement).

---

## Support the Creator

Kalami is completely free and unlimited. If it helps you code or write faster every day, consider starring this repo ⭐ or supporting development on Ko-fi:

- **Ko-fi:** https://ko-fi.com/criesallday

---

*Created by **Aymen**. This public repository hosts official Kalami Windows installers and release notes.*
