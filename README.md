# JAIDURGA - Boundary Wall

A React web app for a precast boundary wall business, also published as an Android app on Google Play. Customers can browse boundary wall designs, send enquiries, and contact the business with one tap.

[![Google Play](https://img.shields.io/badge/Google%20Play-Download-green?logo=google-play)](https://play.google.com/store/apps/details?id=com.cdtc.jaidurga)
[![Live Website](https://img.shields.io/badge/Live-Website-blue)](https://sumitkumarsingh.online/jai_durga_boundary/)

## Live Links

- **Website:** https://sumitkumarsingh.online/jai_durga_boundary/
- **Android app:** https://play.google.com/store/apps/details?id=com.cdtc.jaidurga

## Screenshots

| Home | Products | Call confirmation |
|------|----------|-------------------|
| ![Home](https://github.com/user-attachments/assets/18ce2fda-8117-42d8-8d9d-f8c773e403d7) | ![Products](https://github.com/user-attachments/assets/af9cd4db-7522-48a2-82f6-57d3c3ceb97a) | ![Call](https://github.com/user-attachments/assets/b5195377-d0e2-4ac0-872c-8eca33498210) |

## Features

- Browse boundary wall designs, panels, columns, and specifications
- **Enquiry form** for fencing and property purchase requests. Each submission is saved to Google Sheets, and emails go to both the business owner and the customer
- **Smart call button:** tapping a phone number asks for confirmation first, then places the call
- WhatsApp and email contact options
- **Light and dark theme** with a toggle
- **Bilingual interface** (English and Hindi) with a language switcher
- Responsive layout for mobile, tablet, and desktop
- Packaged as an Android app (v2.0) and published on Google Play

## App Flow
![JAIDURGA app flow: Android app and browser lead to the React web app, which offers a call button, an enquiry form, and theme and language options. Calls use a native bridge or tel link, and enquiries go through Google Apps Script to Google Sheets and email.](https://github.com/user-attachments/assets/69d2bce5-00bd-4b4d-9024-6e2d38633593)



## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React (Vite), JavaScript, HTML, Tailwind CSS |
| Theming | Tailwind dark mode |
| i18n | react-i18next (English, Hindi) |
| Backend / email | Google Apps Script (web app), MailApp/GmailApp |
| Data storage | Google Sheets |
| Android wrapper | Android Studio, WebView, Java |
| Hosting | GitHub Pages with a custom domain |
| Distribution | Google Play Console |

## How the Native Call Feature Works

The React app runs inside an Android WebView and talks to native code through a JavaScript bridge.

```
React button click
      |
window.Android.makeCall(number)      (JavaScript interface)
      |
Android shows a confirmation dialog
      |
User taps "Yes"
      |
CALL_PHONE permission check (runtime)
      |
Call is placed directly (ACTION_CALL)
```

- **Android app:** places the call directly through the native bridge (`window.Android.makeCall`).
- **Desktop/browser:** `window.Android` doesn't exist, so the site falls back to a `tel:` link and the operating system lets the user choose the calling app.

## How Enquiries Work

```
Customer submits form (React)
      |
POST to Apps Script web app
      |
Validate input -> save row to Google Sheets
      |
Email owner (new enquiry) + email customer (confirmation)
```

## About This Repository

This repository contains the **production build** deployed to GitHub Pages. The source code is private. A walkthrough or code review is available on request.

## Author

**Sumit Kumar**<br>
Lead Engineer | React, Python, CI/CD (Jenkins, Docker, SonarQube)

- LinkedIn: https://www.linkedin.com/in/sumitkumar036/
- Email: sumit.raipura@gmail.com
- Portfolio: https://sumitkumarsingh.online/

## License

All rights reserved. The content and designs belong to JAIDURGA.
