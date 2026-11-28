# World‑Of‑Tanks‑Blitz‑Trainer
**Author:** *IntersectScholar*

> **⚠️ Windows‑only** – Designed exclusively for Windows 10 & Windows 11. Attempting to run on other OSes will result in immediate failure.

---

## 🎮 What is this?

A lightweight, **real‑time memory‑modifier** for *World of Tanks Blitz* (PC).
Inject the trainer while the game is running and instantly toggle a collection of battle‑tested cheats:

| Feature | Description |
|---------|-------------|
| **Unlimited Ammo** | Never run out of shells – every shot fires. |
| **Instant Reload** | Reload time shrinks to 0 ms. |
| **Max XP Gain** | Multiply experience points per battle. |
| **Free Coins** | Add a configurable amount of in‑game currency. |
| **God‑Mode** | Invincibility for tanks (damage = 0). |
| **Speed Boost** | Accelerate movement without altering physics. |
| **Custom HUD Overlay** | On‑screen panel shows active toggles and current values. |

All toggles are **hot‑key bound** and can be switched on/off without leaving the match.

---

## 📦 Download & Install

<div align="center">
  <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Package-blue?style=for-the-badge&logo=windows" alt="Download"></a>
  <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Run‑Installer-green?style=for-the-badge&logo=windows" alt="Run Installer"></a>
</div>

1. Click the **Download** button above.
2. Extract the ZIP to a folder of your choice.
3. Run `WOTB_Trainer.exe` **as Administrator** (required for memory access).
4. Launch *World of Tanks Blitz* **after** the trainer starts.

> **Tip:** Keep the trainer window open; closing it will instantly revert all modifications.

---

## 🛠️ How to Use

| Hotkey | Action |
|--------|--------|
| **F1** | Toggle Unlimited Ammo |
| **F2** | Toggle Instant Reload |
| **F3** | Toggle Max XP Gain |
| **F4** | Add/Remove Coins (prompt appears) |
| **F5** | Toggle God‑Mode |
| **F6** | Toggle Speed Boost |
| **F7** | Show/Hide HUD overlay |
| **Ctrl + Shift + Q** | Gracefully unload the trainer |

The HUD overlay (default top‑right) displays the current state of each cheat and the exact numeric value for coins/xp when modified.

---

## 🧩 Technical Details

- **Language:** C# (.NET 6)
- **Memory Access:** `ReadProcessMemory` / `WriteProcessMemory` via P/Invoke.
- **Injection Method:** Simple DLL‑less process attach (no permanent modifications to the game files).
- **Safety:** All writes are *atomic* and restored on trainer exit. No permanent save‑game tampering.

---

## ⚙️ Compatibility

| OS | Supported? |
|----|------------|
| Windows 10 (1903+) | ✅ |
| Windows 11 | ✅ |
| Windows 7/8 | ❌ (unsupported) |
| macOS / Linux | ❌ (unsupported) |

> The trainer reads the **32‑bit** process memory layout of the current WOTB client. Future client updates may require a small patch—check the **Releases** page for the latest version.

---

## 📜 License & Disclaimer

- This project is released under the **MIT License** – see `LICENSE` for details.
- **Use at your own risk.** The author assumes no responsibility for bans, account suspensions, or any loss resulting from the use of this trainer.
- The trainer is provided **as‑is**, without warranty of any kind.

---

## 🙏 Contributing & Support

- **Issues:** Open a GitHub Issue if you encounter crashes, memory mismatches, or want new cheat toggles.
- **Pull Requests:** Contributions are welcome—especially updated offsets for new client versions.
- **Contact:** For urgent bugs, drop a message to the repository’s **Discussions** tab.

---

## 🚀 Quick Start Checklist

- [ ] Run Windows 10/11 (64‑bit)
- [ ] Install the latest Visual C++ Redistributable (included in the installer)
- [ ] Launch the trainer **as Administrator**
- [ ] Start *World of Tanks Blitz* **after** the trainer is running
- [ ] Press hotkeys to enable desired cheats

Enjoy dominating the battlefield! 🎖️

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```