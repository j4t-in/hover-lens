# hover-lens
Local Windows desktop utility that lets you circle any word, file, button, or image on screen for an instant offline explanation using Ollama (gemma3:4b).
Hover Lens is a simple Windows desktop app that helps you understand anything on your screen by circling it.

Instead of switching tabs or searching manually, you circle a word, button, file, folder, or image, and a small floating bubble pops up next to it with a short, plain-language explanation powered by a local AI model on your PC.

---

## How It Works

1. **Circle an item:** Press `Ctrl+Shift+Space` (or click the blue tray icon) to open the transparent drawing overlay, then hold Left-Click and draw a circle around whatever you want explained. Because the overlay sits on top, text and files underneath are not selected or dragged.
2. **Understand what is underneath:** Hover Lens checks what you circled in order:
   - **UI Automation** — reads words, paragraphs, buttons, and labels in apps like browsers, editors, and PDFs.
   - **File Explorer & Desktop** — detects files and folders to show what they are, their size, date, and a short preview (or loads image files directly).
   - **Vision Fallback** — for photos, icons, charts, or images (such as in WhatsApp or Photos), captures the circled area in memory with a small crosshair and asks the local vision model to describe it or read visible text.
3. **Show the explanation:** A rounded, frosted bubble appears near your cursor without stealing focus and streams a short 2–4 sentence answer. It stays visible until you press `Esc` (or start a new circle).

---

## Main Features

- **Runs locally on your PC:** Uses a local Ollama model (`gemma3:4b`) so no cloud service is needed.
- **Skip sensitive items:** Automatically ignores password fields and listed password-manager apps.
- **In-memory image handling:** Screen crops are kept only in memory and are not saved as image files.
- **Non-intrusive floating bubble:** Click-through, follows your Windows light or dark theme, keeps a steady width while streaming, and stays visible in screen recordings.
- **System tray icon:** Shows active/paused status and lets you open Draw Mode, adjust circle sensitivity, switch the direct drag button (Left or Right), or quit.

---

## Controls

- **`Ctrl+Shift+Space`** (or single-click the tray icon): Open the drawing overlay and circle with Left-Click.
- **`Esc`**: Close the explanation bubble and highlight.
- **`Ctrl+Alt+H`** (or double-click the tray icon): Pause or resume Hover Lens.
- **`Ctrl+C`** (in PowerShell) or **Quit Hover Lens** (in tray menu): Close the app cleanly.

---

## Project Structure

- `main.py` — Starts the app and connects shortcuts, overlays, context detection, and the explanation bubble.
- `config.toml` — Stores gesture, model, bubble, and app-blocklist settings.
- `src/gesture/` — Detects circular mouse gestures.
- `src/context/` — Reads what is under the cursor (UI Automation, File Explorer/Desktop, optional OCR, and Vision fallback).
- `src/llm/` — Connects to local Ollama, builds prompts, and streams answers.
- `src/ui/` — Draws the explanation bubble, selection highlight, drawing overlay, and system tray icon.
- `tests/` — Unit tests verifying gesture math, bubble logic, context extraction, prompts, and vision routing.
