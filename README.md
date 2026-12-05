<div align="center">

<!-- Put your logo at docs/logo.png and uncomment the line below
<img src="docs/logo.png" width="120" alt="Spectra Cursor logo">
-->

# ✨ Spectra Cursor

**The modern cursor manager and editor for Windows 11.**
Swap your whole mouse pointer set in one click, with animated high‑resolution packs, trails, click effects and sounds.

![Platform](https://img.shields.io/badge/platform-Windows%2011%20(64--bit)-0078D4?logo=windows&logoColor=white)
![Built with](https://img.shields.io/badge/built%20with-Rust-DEA584?logo=rust&logoColor=white)
![Version](https://img.shields.io/badge/version-1.0.0-8B7CF6)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20PT--BR-3DDC97)
![License](https://img.shields.io/badge/license-All%20rights%20reserved-lightgrey)

**🇺🇸 English** · [🇧🇷 Português (BR)](README.pt-BR.md)

</div>

---

<!-- Add screenshots to docs/screenshots and uncomment
<p align="center">
  <img src="docs/screenshots/packs.png" width="800" alt="Packs tab">
</p>
-->

## 🌟 What is Spectra Cursor?

Spectra Cursor is a fast, native desktop app that makes customizing your Windows pointer a pleasure. Think of the classic Stardock **CursorFX**, rebuilt from scratch in **Rust** with a clean dark interface, a much lighter footprint and a lot of extra tricks.

Pick a pack, click **Apply**, and all **17 Windows pointer states** (normal select, busy, text, resize, link, and so on) change at once. No registry fiddling, no per‑cursor setup.

---

## 🎨 High‑resolution animated packs

- **53 ready‑made packs ship inside the app**, all animated: Neon, Cyberpunk, Steampunk, Grim Reaper, Flame, Comet, Arctic Ice and many more.
- Packs are rendered in **high resolution, up to 256 × 256 px** (the maximum the Windows cursor system accepts) with smooth, fully animated `.ani` frames.
- Every pack covers **all 17 pointer roles**: arrow, help, working in background, busy, precision, text, handwriting, unavailable, 4 resize directions, move, alternate select, link, location and person.
- Cards show a live preview, a style tag (Neon, Dark, Pastel, Cold, Warm…) and animate on hover.
- Packs you delete never come back by themselves, and one button reinstalls the bundled ones whenever you want.

---

## 🚀 Features

### 📦 Packs
- **Import almost anything:** `.zip` packs (with `.cur` / `.ani` / `.reg` / `.inf`), whole **folders containing several packs**, **`.CurXPTheme`** and native **`.CursorFX`** files (read directly, no external converter).
- **Drag & drop** files or folders straight onto the window.
- **Smart import:** only adds what isn't in your library yet, so there are no duplicates.
- **Tidy names:** pack names are automatically formatted (`ceifador-sombrio` becomes *Ceifador Sombrio*), in the app and in backups.
- 🔎 **Instant search** by name or style, ignoring accents and capitals ("lamina" finds "Lâmina").
- ⭐ **Favorites**, plus sorting by *Name, Style, Recently added, Oldest, Modified* and *Favorites*.
- **Large, centered previews** of every pointer in the pack, animated in a loop.

### ✏️ Editor
- **Replace any single pointer** with a PNG, ICO or BMP image (converted to `.cur` for you).
- **Hotspot editor:** choose exactly where the click happens.
- **Animation speed** control for `.ani` cursors, without re‑encoding the images.
- **Save as new pack:** edited a bundled pack? Save your version under a new name and the original stays untouched. Or hit **Discard changes** to go back to how it was.
- **Manual tab:** build your own pack by assigning each of the 17 roles, then save it to the library.

### 🎛️ Adjustments (always non‑destructive)
- **Size up to the maximum Windows allows** (cursors are limited to 256 × 256 px, shadow and glow included). The app calculates that limit for each pack and shows it to you.
- **Drop shadow:** offset, blur, opacity and color.
- **Glow / halo:** radius, strength and color.
- **Hue, saturation and brightness** sliders.
- **Live on your real mouse:** every change is applied to the actual pointer while you drag the sliders. Adjustments always start from the original pack, so you can redo them freely.

### 💫 Effects overlay
- **22 trail styles**, up to **2 at the same time**: Simple, Rainbow, Comet, Fire, Neon, Helix, Laser, Gradient, Smoke, Lightning, Sparks, Stars, Bubbles, Pixels, Echo, Ghost, Web, Wave, Petals, Orbit, Ice and Rope.
- **12 click effects**, configurable **per mouse button** (left and right, up to 2 each): Ripple, Shockwave, Flash, Burst, Black Hole, Strike, Crack, Droplet, Fireworks, Radar, Stamp and Charge.
- Pulsing **aura**, particles and electric arcs around the pointer.
- Fine‑tune trail duration, thickness, color and opacity.
- **Ready‑made effect themes** you can enable in one click.

### 🔊 Click sounds
- **14 built‑in sounds**, or your own **`.wav`, `.mp3` and `.mid`** files.
- Separate sound for the left and right buttons, plus a volume control.
- **Automatic mode:** the sound follows the click effect you picked.

### 💾 Backup & restore
- Save **all your packs, your manual cursors and your settings** into a single `.zip`.
- Reformatting your PC? Install the app, drop the `.zip` on the window and everything returns, **including the active cursor**.

### ⚙️ System integration
- Lives in the **system tray**, with the option to minimize to tray on close.
- **Quick switch from the tray:** right‑click the icon to apply any of your favorite packs, or pick from the full list, even with the window closed. Left‑click opens the app.
- **Start with Windows**, silently in the tray.
- **Single instance**: opening it again just brings the existing window forward.
- One click to **restore the default Windows cursors**.
- **Pointer size diagnostics** to explain why a cursor isn't getting larger.
- 🌍 **Automatic language:** Portuguese on Portuguese‑speaking systems, English everywhere else.

### 🔒 Private by design
Everything runs locally. Your cursors are only read, converted and applied on your own PC, and **nothing is uploaded to any server**.

---

## 📥 Installation

1. Go to the [**Releases**](../../releases) page.
2. Download **`SpectraCursor_Setup_1.0.0.exe`**.
3. Run the installer (Desktop and Start Menu shortcuts are created). It is a single, complete package of about 458 MB, because it includes all 53 high‑resolution packs.
4. Open **Spectra Cursor**, pick a pack and hit **Apply this pack**.

**Requirements:** Windows 11 (64‑bit).

---

## 🧭 Quick tour

| Tab | What it does |
| --- | --- |
| **Packs** | Browse, import, favorite, edit and apply cursor packs |
| **Manual** | Build a custom set by choosing each pointer yourself |
| **Adjustments** | Size, shadow, glow, hue, saturation and brightness |
| **Effects** | Trails, click effects, aura and particles |
| **Sounds** | Click sounds for each mouse button |
| **General** | Tray, autostart, backup & restore, diagnostics |
| **About** | Credits, licenses and support |

---

## ❤️ Support the project

If Spectra Cursor makes your desktop prettier, consider supporting its development:

- **PayPal:** `spectra.sergiotech@gmail.com`

Thank you! ☕

---

## 📄 License

Copyright © 2026 **Sergio Crivelin (Sergio Tech)**. All rights reserved.

Spectra Cursor is **closed‑source software**, distributed only as a ready‑to‑use installer. Cursors and themes you import, edit or create remain the property of their authors. The open‑source components used by the app are credited on its **About** screen.

The `.CursorFX` / `.CurXPTheme` reading was implemented independently, with reference to the [Metamorphosis](https://github.com/SystemRage/Metamorphosis) project. No code from it is distributed.

---

<div align="center">

Made with 💜 by **Sergio Tech**

</div>
