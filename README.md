# Rasd – Barcode Product Follow-up App

**Rasd (رَصْد)** is an Arabic app for registering products by barcode and following up on the tasks around them, such as purchase requests, returns and expiry dates. It works offline and runs on web and mobile.

> Used by a client. Source code is private. Demo and code walkthrough available on request.

<!-- Add your screenshots to an "images" folder, then delete this line and the closing line below.
## Screenshots

| Products | Follow-ups | Reports |
|---|---|---|
| ![Products](images/products.png) | ![Follow-ups](images/tasks.png) | ![Reports](images/reports.png) |
-->

## What it does

- **Products:** register items by scanning or typing a barcode, with duplicate prevention
- **Follow-ups:** purchase requests, returns, date checks, availability and custom types, with priority, due date and reminders
- **Excel and CSV import:** automatic column matching and a review step that shows new, existing and rejected rows before saving
- **Reports:** filter by date, type and status, then export to XLSX, CSV or PDF
- **Product lookup:** optional name and brand suggestions from Open Food Facts
- **Backup:** JSON export, plus Google Drive backup in the mobile app
- **App lock:** fingerprint or phone passcode in the mobile app

## Architecture

```mermaid
flowchart TD
    W[Web app: HTML, CSS, JavaScript] --> L[(Browser storage)]
    M[Expo mobile app] --> V[WebView with the same interface]
    V <-->|Bridge| N[Native features: camera, notifications, sharing]
    N --> S[(SQLite)]
    M -.->|Optional| G[Google Drive backup]
    W -.->|Optional| O[Open Food Facts]
    V -.->|Optional| O
```

## Engineering decisions

- **One interface for web and mobile:** the mobile app reuses the web interface inside a WebView and adds native features through a bridge, so features are built once.
- **Offline first:** data is stored on the device, and an internet connection is needed only for product lookup and backup.
- **Careful barcode handling:** equivalent UPC-A and EAN-13 codes are treated as one product, leading zeros removed by Excel are restored, and barcodes in scientific notation are rejected.
- **Limited permissions:** the app can access only the Google Drive files it created, and its sign-in token is kept in the phone's secure storage.

## How I built it

I built Rasd independently, using Claude as an AI development tool. The main user flows were checked with automated browser tests written in Python.

## Built with

JavaScript · HTML · CSS · Expo (React Native) · SQLite · Google Drive API · Open Food Facts API · Python (tests)

## Contact

**Ahmed Qaid** · [LinkedIn](https://www.linkedin.com/in/ahmedhamood) · a.h.a.qaid@gmail.com

© 2026 Ahmed Qaid. All rights reserved.
