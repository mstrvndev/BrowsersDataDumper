# BrowsersDataDumper

<p align="center">
  <img src="https://img.shields.io/badge/Language-Go%20%7C%20Python%20%7C%20C%2B%2B-blue.svg">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg">
  <img src="https://img.shields.io/badge/License-MIT-green.svg">
  <img src="https://img.shields.io/badge/Security-Checked-green.svg">
</p>

## Overview
**BrowsersDataDumper** is a robust and flexible command-line tool built to extract, decrypt, and parse sensitive data strictly for auditing, security research, and data recovery purposes. By combining high-speed native OS APIs using Go, C++, and Python, this suite can securely retrieve data like saved credentials, browsing history, cookies, and bookmarks from a wide array of popular web browsers.

> **Disclaimer:** This project is provided for educational and authorized auditing purposes **only**. The developers and contributors take zero responsibility for the misuse of this tool. Please ensure you have explicit permission before using it on any system.

## Supported Browsers
| Browser Type | Browsers |
| ------------ | ------------- |
| Chromium-based | Google Chrome, Microsoft Edge, Chromium, Brave, Opera, Vivaldi, Yandex, 360 Speed |
| Firefox/Gecko-based | Mozilla Firefox, Waterfox, Pale Moon, SeaMonkey |
| Webkit-based | Safari, Cyberfox |
| macOS Specific | Safari |

## Supported Data Extraction
- **Passwords** (URLs, Usernames, Decrypted Passwords)
- **Bookmarks** (Title, URL, Insertion Date)
- **Cookies** (Name, Value, Domain, Path, Expiry)
- **History** (URLs, Title, Visit Count, Last Visit)
- **Credit Cards** (Cardholder, Expiration, Decrypted Card Numbers) *Note: Not all browsers support this.*
- **Downloads** (Target path, URL, Size)
- **Local Storage**
- **Extensions**

## Quick Start
The project utilizes a hybrid architecture for reliable extraction and parsing fallback:
- **Go Mod:** Handles broad schema parsing globally (JSON outputs).
- **Python Script (`main.py`):** An orchestrator tool managing local profile discovery and SQLite connections on Windows environments.
- **C++ Component (`chromelevator`):** Responsible for executing precise and elevated memory decryption logic (e.g., CryptUnprotectData on standard OS).

### Prerequisites
- **Python 3.8+**
- **Go 1.16+**
- **MSVC (for elevated binary compilation via chromelevator)**

### How to Run (Orchestrator)
1. Ensure dependencies and compilers are setup in `$PATH`.
2. Run the Python Main Script:
   ```bash
   python main.py
   ```
3. Look into the `/output` folder for successfully decrypted and categorized JSON outputs organized by Browser and Profile.

## Contributing
Pull requests are welcome! All development should ensure that NO PII, hardcoded API keys, or security tokens are pushed to public branches. We take data leak prevention seriously.

## License
Copyright (c) 2026 mstrvndev. All rights reserved.
Released under the MIT License. Use strictly at your own peril and ethical liability.
