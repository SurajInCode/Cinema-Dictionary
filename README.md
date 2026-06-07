# Cinema Dictionary 🎬📖

A lightweight, fast, and non-intrusive popup dictionary designed specifically for looking up words while watching movies or series. Triggered by a simple keyboard shortcut, the app translates English words to Hindi, provides examples, and auto-closes so you can get right back to your movie.

## Features
- **Quick Translations:** Translates English to Hindi instantly.
- **Smart Detection:** Identifies names and common slang.
- **Example Sentences:** Shows contextual examples in both English and Hindi.
- **Non-Intrusive:** Transparent UI that stays on top and auto-closes after 3 seconds.
- **Pronunciation & Copy:** Listen to the word or copy the translation to your clipboard.
- **History:** Keeps track of your recent translations (saved locally).

## Requirements
Make sure you have Python 3 installed, along with `tkinter`. 
On Ubuntu/Debian, you may need to install tkinter via system packages:
```bash
sudo apt install python3-tk
```

Install the required Python packages:
```bash
pip install -r requirements.txt
```

## Usage & Setup (Linux)
It is recommended to use your Desktop Environment's custom keyboard shortcuts to trigger the script (e.g., `Ctrl + M`) to avoid running a background listener.

1. Open your system's **Keyboard Shortcuts** settings.
2. Add a new custom shortcut.
3. Name it "Cinema Dictionary".
4. Set the command to: `/bin/bash /path/to/Cinema-Dictionary/dict.sh` (make sure to update the path in `dict.sh` first!).
5. Assign the shortcut `Ctrl + M`.

Press `Ctrl + M`, type your word, press `Enter`, and get back to your movie!