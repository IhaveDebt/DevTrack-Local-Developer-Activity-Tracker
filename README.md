"""
# DevTrack — Local Developer Activity Tracker

DevTrack is a lightweight Python tool that tracks your daily coding activity
based on files you modify in a folder.

It helps you understand:
- How much you code daily
- Which file types you work on most
- Your productivity trends over time

---

## 📦 Features
- Tracks file changes in a selected directory
- Logs activity timestamps
- Counts file types (.py, .js, etc.)
- Saves data locally in JSON
- Simple CLI interface

---

## 🛠 Requirements
- Python 3.x
- No external libraries required

---

## ▶️ How to Use

1. Run the script:
   python devtrack.py

2. Enter the directory you want to track

3. Leave it running while you work

4. Stop with CTRL + C

---

## 📁 Output
Creates a file:
- devtrack_log.json

Example log:
{
  "timestamp": "2026-03-29 14:00:00",
  "file": "app.py",
  "type": ".py"
}

---

## 💡 Future Improvements
- Add GUI dashboard
- Weekly reports
- GitHub integration
- Code time estimation

---

## 👨‍💻 Author
YourNameHere
"""

import os
import time
import json
from datetime import datetime

LOG_FILE = "devtrack_log.json"

def load_logs():
    if os.path.exists(LOG_FILE):
        with open(LOG_FILE, "r") as f:
            return json.load(f)
    return []

def save_logs(logs):
    with open(LOG_FILE, "w") as f:
        json.dump(logs, f, indent=4)

def scan_files(directory):
    file_data = {}
    for root, _, files in os.walk(directory):
        for file in files:
            path = os.path.join(root, file)
            try:
                file_data[path] = os.path.getmtime(path)
            except:
                pass
    return file_data

def track_changes(directory):
    print(f"\n📡 Tracking changes in: {directory}")
    print("Press CTRL + C to stop...\n")

    previous_state = scan_files(directory)
    logs = load_logs()

    try:
        while True:
            time.sleep(2)
            current_state = scan_files(directory)

            for path, mtime in current_state.items():
                if path not in previous_state or previous_state[path] != mtime:
                    entry = {
                        "timestamp": str(datetime.now()),
                        "file": os.path.basename(path),
                        "type": os.path.splitext(path)[1]
                    }
                    logs.append(entry)
                    print(f"📝 Updated: {entry['file']}")

            previous_state = current_state
            save_logs(logs)

    except KeyboardInterrupt:
        print("\n\n🛑 Tracking stopped. Data saved.")

def main():
    print("🚀 DevTrack — Developer Activity Tracker\n")
    directory = input("Enter directory to track: ").strip()

    if not os.path.isdir(directory):
        print("❌ Invalid directory.")
        return

    track_changes(directory)

if __name__ == "__main__":
    main()
