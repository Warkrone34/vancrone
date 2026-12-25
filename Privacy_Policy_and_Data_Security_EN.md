# Privacy Policy & Data Security

> This document is the comprehensive English policy governing the data processing principles, security measures, and privacy standards of the Varkeep application. Last updated: December 25, 2026.

**Version note:** Varkeep was formerly named Vancrone. This document describes version 1.2.0 and later. Version 1.1.7 and earlier have the internet permission and contain Google Firebase Crashlytics: when an error occurs, the stack trace, device model, Android and app version, a random installation identifier, and the time of the error are collected automatically to fix errors and sent to Google (Google Ireland Limited / Google LLC), which also has servers abroad; they are kept for 90 days and do not include your records. In those versions you can turn this off in Settings > About with the crash reports switch; updating to 1.2.0 ends this collection completely.

## 1. Introduction

This Privacy Policy explains how information is handled in connection with the Varkeep Android application. We founded this policy on a single fundamental truth: We, the Developer, do not see, collect, or store your personal inventory, receipts, invoices, or photos. This policy explains what that means in practice and describes the limited technical data collected through the Google services integrated into the app, as well as the information you choose to send through the feedback form.

Data Controller: Varkeep is developed and published by Ömer Faruk SAĞLAM, an independent sole developer (the "Developer"), who is the data controller. You can contact the Developer at vancrone.app@gmail.com; verified publisher details are displayed on Varkeep's Google Play store page. Because your warranty records, invoices, and photos remain exclusively in your device's local offline storage, the Developer never receives this content and does NOT act as a data controller for it. The Developer is the data controller strictly and exclusively for the limited data described in Section 7: messages you send by feedback email.

## 2. Our Philosophy: Offline-First by Design

Varkeep is built upon an "offline-first" architecture. There is no centralized Varkeep server that stores, indexes, or accesses the product data, prices, dates, notes, invoice photos, or proof videos that you enter into the Application. This is not merely a policy promise; it is a conscious architectural choice ("privacy by design").

## 3. Data We Do Not Collect

We do NOT collect, transmit, view, sell, rent, or access:

- Your product inventory and warranty records (names, prices, dates, return periods, service records, notes);
- Your document and expiry records (for example vehicle inspection, passport, contract, or maintenance dates) and their attachments;
- Your invoice and receipt scans or vault proof videos;
- Summaries of total value, categories, and expiry dates calculated on your device by the Application.

This data is created exclusively by you and resides on your device until you independently decide to export or share it.

## 4. Data Stored Locally on Your Device

Your records (product names, prices, dates, return periods, service records, document and expiry records, and notes on where physical documents are kept) are stored in a local on-device database encrypted with AES-256 via SQLCipher. The database key is generated on your device and stored in EncryptedSharedPreferences, protected by a key held in the Android Keystore (hardware-backed on devices that support it). Invoice photos, product images, and proof videos are stored in the app's private storage area, which Android isolates from other apps and protects with the device's own storage encryption; Varkeep does not apply an additional encryption layer to these media files. On a rooted device, other apps may be able to bypass these protections. The Documents section does not ask for ID numbers, health information, or other sensitive data, and we advise against entering them. If you do, they stay only on your device.

App Lock and Calendar: If you turn on the app lock in Settings, Android performs the check. Varkeep never sees or stores your fingerprint, face, or screen lock; it only learns whether the check succeeded. "Add to calendar" opens the calendar app on your phone with the record's name and end date; Varkeep cannot read your calendar. If you save the event, it is handled under the rules of the calendar app you chose and may be copied to the cloud if that calendar is synced.

Camera and Microphone: The camera is used only when you start a photo, document scan, QR scan, or proof video; the microphone only while you record a proof video or tap "Say it" in the "What did you buy?" field. Voice input uses Android's on-device speech recognizer: Varkeep does not record or keep your voice and receives only the resulting text. If your phone has no on-device recognition (versions before Android 12 and some models), Varkeep does not fall back to an online recognizer and keeps voice input off. If a language needs an offline speech pack, Android itself downloads it. The microphone button on your keyboard belongs to your keyboard app and follows that app's privacy rules.

## 5. Encrypted Manual Backup via Storage Access Framework (SAF)

Varkeep does NOT connect to Google Drive API and operates NO cloud backup servers. Instead, Varkeep provides a local backup utility leveraging Android's Storage Access Framework (SAF):

- Manual Encrypted Export: When you start a backup in Settings, your database, warranty media (invoice photos, product images, proof videos), and images saved with the Thermal Receipt Restorer are archived and encrypted into a single backup file (.vcb) using AES-256-GCM.
- Optional Backup Password: If you set a backup password, the encryption key is derived from that password (PBKDF2-HMAC-SHA256, 600,000 iterations) and the file cannot be opened without it. The Developer cannot recover a forgotten password. If you do not set a password, the file is encrypted with a key built into the app: you can still restore it on any device, but anyone who obtains both the file and the Varkeep app can open it. We recommend setting a password, especially if you keep the backup in a shared location or cloud storage.
- Complete User Control: This file is written strictly to the location chosen by you via Android’s SAF file picker (such as internal memory, SD card, USB drive, or PC).
- Zero Server Access: This backup file is never transmitted to the Developer or any external cloud servers by Varkeep. The preservation, off-device transfer, and security of this backup archive rests entirely and exclusively with the user.

## 6. Third-Party Services Utilized by Varkeep

Varkeep does not request Android's internet permission, so the app itself cannot send or receive data over a network. Of the Google components below, the features provided by Google Play services run separately from Varkeep, in Google's own process.

- Third-Party Crash Reporting / Analytics (NONE as of v1.2.0): Starting with v1.2.0, Google Firebase Crashlytics and the google-services plugin have been completely removed from the app. The app contains no third-party crash-reporting, analytics, or advertising SDKs.
- Google ML Kit and Google Play Services — On-Device Receipt Scanning (OCR), Document and QR Scanner: The text recognition model for English, German, Spanish, and Turkish is built into the app and runs on your phone. The document scanner, the QR scanner, and the recognition model downloaded only if you choose Chinese or Japanese are provided by Google Play services. Your images and text are processed on your phone and are not uploaded to Google servers. Google Play services may send Google limited device and diagnostic information about the use of these features (such as device model, device or installation identifiers, and performance and error metrics) under Google's own Privacy Policy; it does not include your images or text and does not reach the Developer.
- Ads and purchases (NONE): Varkeep shows no ads, contains no advertising SDK, offers no in-app purchases, and does not connect to Google Play Billing.
- Google Play Review Window: After you have used the App for a while, Google Play's own review window may appear. Your rating and comment go directly to Google Play; Varkeep does not learn what you did in the window.

## 7. No Server-Side Infrastructure; Feedback Form

Varkeep operates no servers of its own. The Developer maintains no cloud backend, no user accounts, and no remote database for your records. Apart from the Google services described in Section 6, data leaves your device only when you initiate it:

- Feedback: When you tap Send in Settings > "Report a Bug & Feedback", the app itself transmits nothing; it opens your own email app with a prepared email to vancrone.app@gmail.com containing your message, your device manufacturer and model, Android version, and app version. You can review and edit it before sending; it reaches the Developer's Gmail (Google) mailbox, together with your email address, only if you send it from your own email account. This information is used only to reply to you and to fix the reported problem, and is kept only as long as needed for that purpose. Please do not include sensitive personal data in feedback messages.
- Export and Sharing: PDF/CSV reports, backups, and files you share go only to the destination you choose.
- Send by QR: The code carries the product name, price, currency, dates, extra warranty period, and category, and is created only when you open that screen. Anyone who sees the code can read it, so it is valid for 10 minutes and screenshots are blocked while it is shown.

## 8. Security Measures

Beyond AES-256 local database encryption, Varkeep uses parameterized database queries to prevent SQL injection, decodes and downscales images on the device before passing them to the local OCR engine, verifies backup integrity (authenticated AES-GCM encryption and SHA-256 checksums of the archived files) before restoring, and warns you if signs of root access are detected. However, no software security system is impenetrable, and you remain responsible for maintaining your physical device's security.

## 9. Data Retention and User Control

Because your data is stored locally, complete direct control belongs to you:

- In-App "Clear All Data": Permanently and irreversibly deletes all warranty, service, document, and expiry records in your local encrypted database together with their attached invoice photos, product images, and proof videos. It also deletes images saved with the Thermal Receipt Restorer, as well as media files and temporary camera captures left in the app's private storage without a linked record.
- Uninstalling the Application: Triggers Android’s operating system to permanently wipe all private application storage directories.
- The Developer maintains no off-device copies of your records and cannot recover deleted records. Backup files you exported remain wherever you saved them until you delete them.
- Feedback messages are retained only for the period described in Section 7.

## 10. Children's Privacy

Varkeep is not directed to children under the age of 13, and the Developer does not knowingly collect personal data from children.

## 11. User Choices and Privacy Controls

- Ads and Advertising ID: The current version shows no ads and does not collect your Advertising ID.
- Crash Reports (v1.2.0): Because Firebase Crashlytics has been removed, no in-app crash-reporting toggle is needed. Any OS-level Android Vitals diagnostics are governed solely by your Android and Google Play settings.
- Backup: You may export or restore an encrypted manual backup (.vcb) at any time via Settings using the Storage Access Framework (SAF), and protect it with a backup password.
- Data Deletion: You can wipe all data at any time via Settings > "Clear All Data".

## 12. International Data Transfers

The app itself transfers no data abroad. If you email us, your message is stored in the Developer's Gmail mailbox, on Google infrastructure whose servers may be outside your country, including in the United States; the level of protection there may not be equivalent to that in your own country. This is limited to occasional correspondence that you start and to what you write. If you do not want this, do not send an email: every feature of the app works without contacting us. Data processed by Google Play and Google Play services is subject to Google's own terms.

## 13. Your Privacy Rights

Under applicable data protection laws (GDPR, CCPA, KVKK, APPI), you possess rights regarding your data, such as access, correction, deletion, and objection. Because your inventory and receipts never reach the Developer, you can exercise these rights for that content directly on your device. For feedback messages, contact vancrone.app@gmail.com.

## 14. Region-Specific Disclosures

- EEA, UK, and Switzerland: The legal basis for processing the feedback you send is legitimate interest (GDPR Art. 6(1)(f)). You have the right to object to processing based on legitimate interests and to lodge a complaint with your local supervisory authority.
- United States: The Developer does not sell or share personal information within the meaning of the California Consumer Privacy Act (CCPA).
- Japan: Personal data is handled in accordance with the Act on the Protection of Personal Information (APPI).
- Turkey: Requests under KVKK Article 11 can be sent to vancrone.app@gmail.com and are concluded free of charge within 30 days at the latest; details are in the KVKK Privacy Notice.

Please note that Varkeep is maintained by an independent sole developer; general support emails are reviewed in good faith within reasonable timeframes based on active development availability.
