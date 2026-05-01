# Excel VBA Menu Engine

A keyboard-driven menu engine for Excel VBA using real-time input (GetAsyncKeyState).  
Enables game-like UI on worksheets.

---

## 🎮 Concept

選ぶだけで  
流れが変わる

---

## ✨ Features

- Keyboard input (← → X Z)
- Real-time control using GetAsyncKeyState
- Stable input handling (no long-press glitches)
- Menu hierarchy (sub-menus)
- Works directly on Excel worksheets

---

## ▶️ Demo

https://youtu.be/x2gZXT-Zl2E

---

## 🚀 How to Use

1. Open `MenuEngine.xlsm`
2. Enable macros
3. Run:

``` vb
 StartMenu
```

🧩 Structure
Sheet1 → Menu display
UserForm1 → Hidden input focus
Module1 → Core engine

⚙️ Requirements
Excel (VBA enabled)
Windows environment

📝 Notes
Uses Win32 API (GetAsyncKeyState, Sleep, GetTickCount)
Supports both 32bit and 64bit VBA

📌 Future Ideas
Script integration
RPG command system
Event-driven expansion


