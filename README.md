<div align="center">

# 📷 Auto Serial Scanner

**The fastest, most private way to scan barcodes, QR codes, and serial numbers right from your browser.** 
No apps to install. No backend. No sign-ups. 100% Free & Open Source.

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Try_it_Now-success?style=for-the-badge)](https://mailashsoni-ops.github.io/serial-scanner/)
[![GitHub Pages](https://img.shields.io/badge/Hosted_on-GitHub_Pages-2563eb?style=for-the-badge&logo=github)](https://mailashsoni-ops.github.io/serial-scanner/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Made with Vanilla JS](https://img.shields.io/badge/Made_with-Vanilla_JS-f7df1e?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

</div>

---

## 🎯 What is this?

**Auto Serial Scanner** is a lightweight, mobile-first web application designed for rapid inventory, serial number collection, and barcode scanning. 

Unlike other scanner apps that require you to press a button for every single scan, this app is **fully hands-free**. Just point your camera, and it auto-catches the code. It gives you a brief 0.5-second visual confirmation without blocking your screen with popups, so you can keep moving to the next item instantly.

---

## ✨ Key Features

- ⚡ **True Auto-Scan:** Point, catch, next. No buttons to tap for each scan.
- 🚫 **Zero-Popup UI:** A subtle 0.5-second in-camera chip confirms the scan without interrupting your flow.
- 🎯 **Smart Duplicate Handling:** Choose to Block duplicates, Count quantity (e.g., ×5), or Allow separate rows.
- 📊 **Excel-Safe CSV Export:** Long serials, IMEIs, and leading zeros (like `007`) are preserved perfectly in Excel.
- 📦 **Batch Photo Scanning:** Already have photos of barcodes? Drop them into the browser to scan them all at once.
- 📱 **Mobile-First Design:** Includes native features like Screen Wake Lock (screen stays on), Flashlight/Torch control, and Vibration feedback.
- 🔒 **100% Private:** Everything runs in your browser. Your scanned data is stored in `localStorage` and never leaves your device.
- 🌙 **Dark Mode:** Automatically adapts to your system preferences.

---

## 📸 Supported Barcode & QR Formats

You can leave the scanner on **Auto (all types)** or select a specific format in the settings for faster and more accurate scanning.

| Category | Supported Formats |
| :--- | :--- |
| **1D Barcodes** | Code 128, Code 39, Code 93, Codabar, ITF, EAN-13, EAN-8, UPC-A, UPC-E |
| **2D Codes** | QR Code, Data Matrix, PDF417, Aztec, MaxiCode |

---

## 🚀 How to Use (For Everyone)

1. **Open the App:** Go to the [Live Demo](https://mailashsoni-ops.github.io/serial-scanner/) on your phone or laptop.
2. **Allow Camera:** Tap **"Start Camera"** and grant permission.
3. **Scan:** Point your camera at a barcode. It will beep, vibrate, and add the code to your list automatically.
4. **Export:** Tap **"Copy All"**, **"CSV"**, or use the native **"Share"** button when you are done.

*(Note: You can also use a physical USB barcode scanner or type codes manually using the input box).*

---

## 🛠️ Tech Stack & Architecture

This project is intentionally built to be **zero-dependency** and requires **no build step**. It is a single `index.html` file.

- **Frontend:** HTML5, CSS3 (Flexbox/Grid), Vanilla JavaScript
- **Scanning Engine:** [html5-qrcode](https://github.com/mebjas/html5-qrcode) (via CDN)
- **Storage:** Browser `localStorage` (persists even if you close the browser)
- **Hosting:** GitHub Pages

---

## 💻 Run Locally (For Developers)

Because camera access requires a secure context, you cannot just double-click `index.html`. You must serve it over `localhost` or `HTTPS`.

```bash
# Clone the repository
git clone https://github.com/mailashsoni-ops/serial-scanner.git
cd serial-scanner

# Serve locally (using Node.js or Python)
npx serve .
# OR
python3 -m http.server 8000
