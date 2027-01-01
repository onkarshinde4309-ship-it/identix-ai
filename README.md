# IdentiX AI

**AI-powered document screening and tamper detection — presented at Smart India Hackathon.**

IdentiX AI helps identify potentially edited or fake documents. It screens certificates and college ID cards, checks them for signs of tampering, and produces a clear Low / Medium / High risk report with reasons.

> IdentiX AI is a document screening assistant. It is not an official government verification system and does not verify Aadhaar, PAN, or any government record.

## Features

- **Real-app experience** — Dashboard, Verify, History, Reports, and Settings
- **Document types** — Certificate and College ID, with built-in clean and edited test documents
- **Upload your own document** for screening
- **On-device checks** — image quality, tamper heatmap, seal/signature presence, and photo-region detection
- **OCR + QR matching** — text read from the document is compared with the data encoded in its QR code; a mismatch is a strong tamper signal
- **Risk report** — Low / Medium / High score with clear reasons, downloadable as a printable report
- **Privacy-first** — documents are processed in the browser and are not uploaded to a server
- **Marathi / English** interface toggle

## How it works

1. Choose a document type (Certificate or College ID) or upload a document.
2. IdentiX AI runs quality, OCR, QR-match, and tamper checks on the device.
3. You receive a risk score with reasons and can save or download the report.

## Tech stack

- HTML, CSS, JavaScript
- Browser-based OCR and QR decoding
- Canvas-based image analysis for tamper detection

## Run locally

Open `index.html` in any modern browser. No build step or server is required.

## Author

**Omkar Shinde** — Diploma in Artificial Intelligence and Machine Learning, Shree Santkrupa Institute of Engineering and Technology, Ghogoan.

- Portfolio: https://omkarshindee-portfolio.vercel.app
- GitHub: https://github.com/onkarshinde4309-ship-it
- LinkedIn: https://www.linkedin.com/in/omkarshinde4309
