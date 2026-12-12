# 📷 Serial Scanner — Free Online Barcode & QR Code Scanner (No App Needed)

**Scan barcodes and QR codes with your phone or laptop camera — right in the browser. No download, no sign-up, no install.**

Serial Scanner is a free, open-source web app that turns your camera into a fast barcode scanner. Pick a scan type, point at a code, and it is saved to a list instantly. Copy the list or download it as a CSV file when you're done.

👉 **Try it now:** `https://<your-username>.github.io/serial-scanner/`

---

## 🤔 What is this?

Have you ever needed to **collect serial numbers, product barcodes, or QR codes** and there was no scanner around?

This is a tiny website that solves exactly that:

- Open it on your phone or laptop
- Allow camera access
- Point the camera at any barcode or QR code
- The code is **saved to a list automatically**

No app to install. No account to create. No data sent to any server. It works on any modern browser.

---

## ✨ Main Features

| Feature | What it means for you |
|---|---|
| 📸 **Live camera scanning** | Point at a code — it catches it on its own. Nothing to tap. |
| 🎯 **Pick your scan type** | QR code, barcode, EAN, UPC, Data Matrix, Code 128… choose one or leave it on **All types**. |
| ⚡ **Instant feedback** | A small green chip appears for 0.5 seconds — no popup blocking your next scan. |
| 🚫 **No duplicates** | If you scan the same code twice, it is flagged with a yellow chip and **not** added again. |
| 💾 **Saves your list** | Close the page and reopen — your scanned items are still there. |
| 📋 **Copy all codes** | One tap copies the whole list as text. |
| ⬇️ **Download as CSV** | Get a spreadsheet-ready file that opens in Excel, Google Sheets, or Numbers. |
| 🔦 **Flashlight button** | Turn on the phone torch for scanning in dim light. |
| 🖼️ **Scan from a photo** | Already have a picture of a barcode? Upload it instead of using the camera. |
| 🌙 **Dark mode** | Follows your phone's light/dark setting automatically. |

---

## 🎯 Supported Barcode & QR Types

Choose a specific type from the dropdown for **faster, more accurate scanning** — or leave it on **All types (auto)** to scan anything.

**1D Barcodes (straight lines)**
- Code 128
- Code 39
- Code 93
- EAN-13
- EAN-8
- UPC-A
- UPC-E
- ITF

**2D Codes (squares)**
- QR Code
- Data Matrix
- Aztec
- PDF417

---

## 🚀 How to Use (3 steps)

1. **Open the app** in your browser (Chrome, Safari, Edge, Firefox).
2. **Pick a scan type** from the dropdown — the camera opens by itself.
3. **Point the camera at a code.** It is added to the list instantly. Keep going for the next one.

When you're done:
- Tap **📋 Copy** to copy everything as text
- Tap **⬇️ CSV** to download a spreadsheet file

That's it. No login, no setup.

---

## 💻 Run It Yourself (Optional)

Most people just use the live demo. But if you want to host your own copy, it takes about 2 minutes.

### Option 1 — Use the live GitHub Pages version
Just open the link above. Done.

### Option 2 — Run it on your computer

```bash
# 1. Download the repo
git clone https://github.com/<your-username>/serial-scanner.git
cd serial-scanner

# 2. Start a local web server (camera needs this)
npx serve .
# OR
python3 -m http.server 8000
