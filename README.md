# 📷 Serial Scanner

**The fastest, most private way to scan barcodes, QR codes, and serial numbers — right in your browser.**

No apps to install. No backend. No sign-ups. 100% free & open source.

---

## 🚀 Try It Now (No Install)

**👉 [Click here to open the live scanner »](https://mailashsoni-ops.github.io/serial-scanner/)**

Works on any modern browser — Chrome, Safari, Edge, or Firefox.  
Use it on your phone, tablet, or laptop camera.

[![Live Demo](https://img.shields.io/badge/▶_Open_Live_Scanner-Try_it_Now-success?style=for-the-badge&logo=google-chrome&logoColor=white)](https://mailashsoni-ops.github.io/serial-scanner/)
[![GitHub Pages](https://img.shields.io/badge/Hosted_on-GitHub_Pages-2563eb?style=for-the-badge&logo=github)](https://mailashsoni-ops.github.io/serial-scanner/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

---

## 📖 What Is This?

**Serial Scanner** is a lightweight, mobile-first web app for rapid inventory work, serial-number collection, and barcode scanning. Unlike traditional scanner apps that require a button tap for every scan, this app is **fully hands-free**: point your camera, and it auto-catches the code. A subtle 0.5-second chip confirms the scan without blocking your screen, so you can move to the next item instantly.

**Perfect for:**
- Stock-taking and inventory audits
- Collecting serial numbers from devices
- Digitizing a stack of barcoded documents
- Any situation where you need to scan many codes fast

---

## ✨ Key Features

| Feature | Why It Matters |
|---|---|
| ⚡ **True Auto-Scan** | Point, catch, next. No buttons to tap for each scan. |
| 🚫 **Zero-Popup UI** | A small in-camera chip confirms the scan without interrupting your flow. |
| 🧠 **Smart Duplicate Handling** | Block duplicates, count quantity (e.g., ×5), or allow separate rows. |
| 📊 **Excel-Safe CSV Export** | Long serials, IMEIs, and leading zeros (like `007`) are preserved perfectly. |
| 🖼️ **Batch Photo Scanning** | Drop photos of barcodes into the browser to scan them all at once. |
| 📱 **Mobile-First Design** | Screen Wake Lock, Flashlight/Torch control, and Vibration feedback. |
| 🔒 **100% Private** | Everything runs in your browser. Data stays in `localStorage` — never leaves your device. |
| 🌙 **Dark Mode** | Automatically adapts to your system preferences. |

---

## 📦 Supported Barcode & QR Formats

Leave the scanner on **Auto (all types)** for maximum flexibility, or pick a specific format for faster and more accurate scanning.

| Category | Supported Formats |
| :--- | :--- |
| **1D Barcodes** | Code 128, Code 39, Code 93, Codabar, ITF, EAN-13, EAN-8, UPC-A, UPC-E |
| **2D Codes** | QR Code, Data Matrix, PDF417, Aztec, MaxiCode |

---

## 🛠️ How to Use (For Everyone)

1. **Open the App** → Go to the [Live Demo](https://mailashsoni-ops.github.io/serial-scanner/) on your phone or laptop.
2. **Allow Camera** → Tap **"Start Camera"** and grant permission.
3. **Scan** → Point your camera at a barcode. It will beep, vibrate, and add the code to your list automatically.
4. **Export** → Tap **"Copy All"**, **"CSV"**, or use the native **"Share"** button when you're done.

> **Fallback options:** You can also use a physical USB barcode scanner or type codes manually using the input box.

---

## 🔒 Privacy & Security

- All scanning and data storage happen **entirely in your browser**.
- Scanned codes are saved to `localStorage` and **never sent to any server**.
- No tracking, no analytics, no accounts.

---

## 🧱 Tech Stack & Architecture

This project is intentionally built to be **zero-dependency** and requires **no build step**. It is a single `index.html` file.

- **Frontend:** HTML5, CSS3 (Flexbox/Grid), Vanilla JavaScript
- **Scanning Engine:** [html5-qrcode](https://github.com/mebjas/html5-qrcode) (via CDN)
- **Storage:** Browser `localStorage` (persists even if you close the browser)
- **Hosting:** GitHub Pages

---

## 💻 Run Locally (For Developers)

Because camera access requires a secure context, you **cannot** just double-click `index.html`. You must serve it over `localhost` or `HTTPS`.

```bash
# 1. Clone the repository
git clone https://github.com/mailashsoni-ops/serial-scanner.git
cd serial-scanner

# 2. Serve locally (using Node.js or Python)
npx serve .
# OR
python3 -m http.server 8000
