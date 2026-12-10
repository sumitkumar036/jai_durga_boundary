# JAIDURGA - Boundary Wall

A React web app for a precast boundary wall business, also published as an Android app on Google Play. Customers can browse boundary wall designs and contact the business with one tap.

[![Google Play](https://img.shields.io/badge/Google%20Play-Download-green?logo=google-play)](https://play.google.com/store/apps/details?id=com.cdtc.jaidurga)
[![Live Website](https://img.shields.io/badge/Live-Website-blue)](https://sumitkumarsingh.online/jai_durga_boundary/)

## Live Links

- **Website:** https://sumitkumarsingh.online/jai_durga_boundary/
- **Android app:** https://play.google.com/store/apps/details?id=com.cdtc.jaidurga

## Screenshots

| Home | Products | Call confirmation |
|------|----------|-------------------|
| ![Home](https://github.com/user-attachments/assets/18ce2fda-8117-42d8-8d9d-f8c773e403d7) | ![Products](https://github.com/user-attachments/assets/af9cd4db-7522-48a2-82f6-57d3c3ceb97a) | ![Call](https://github.com/user-attachments/assets/b5195377-d0e2-4ac0-872c-8eca33498210)


## Features

- Browse boundary wall designs, panels, columns, and specifications
- One-tap calling with a confirmation dialog before the call is placed
- WhatsApp and email contact options
- Responsive layout for mobile, tablet, and desktop
- Packaged as an Android app (v2.0) and published on Google Play

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React (Vite), JavaScript, HTML, Tailwind CSS |
| Theming | Tailwind dark mode, [class-based toggle, saved in localStorage] |
| i18n | [react-i18next ] (English, Hindi) |
| Android wrapper | Android Studio, WebView, [Java/Kotlin] |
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

- In the Android app, `makeCall` is exposed with `@JavascriptInterface`.
- In a normal browser, `window.Android` doesn't exist, so the site falls back to a standard `tel:` link. *(Remove this line if not implemented.)*

## About This Repository

This repository contains the **production build** deployed to GitHub Pages. The source code is private. A walkthrough or code review is available on request.

## Author

**Sumit Kumar**
Software Engineer | React, Python, CI/CD (Jenkins, Docker, SonarQube), Unity/VR

- LinkedIn: https://www.linkedin.com/in/sumitkumar036/
- Email: sumit.raipura@gmail.com
- Portfolio: https://sumitkumarsingh.online/

## Features

- **Enquiry form** for fencing and property purchase requests. Each submission is saved to Google Sheets, and emails go to both the business owner and the customer

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend / email | Google Apps Script (web app), MailApp/GmailApp |
| Data storage | Google Sheets |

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

## License

All rights reserved. The content and designs belong to JAIDURGA. [Change this if you prefer an open license.]
