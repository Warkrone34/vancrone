# Varkeep Homepage Guide & Feature Overview

> This document is the official user manual describing the home screen, warranty tracking, tools, and security features of Varkeep. Last updated: December 24, 2026.

---

## 1. Overview & Offline-First Architecture

Varkeep is an independent digital inventory and vault that tracks warranty periods, return periods, invoices, and proof of ownership for the items you buy. The current version is free: every feature is available without limits, and there are no ads or in-app purchases.

- **Offline & Local Storage:** Your records, invoices, and photos never leave your device; there is no Varkeep server, user account, or cloud database. There is no Firebase, Crashlytics, advertising, or third-party analytics SDK inside the app (see the Privacy Policy).
- **Encrypted Local Vault:** Your records are stored in an AES-256 encrypted database (SQLCipher). Invoice photos, documents, and videos are kept in the app's private storage on your device.
- **User Responsibility & Backups:** Because your data exists only on your device, you are responsible for regular backups. If your device is lost, reset, or damaged, the developer cannot recover your data. Use **Settings > Data Management > Backup (Export)** to save an encrypted `.vcb` file to a place you choose, optionally protected with a password, and **Restore (Import)** to bring it back on the same or a new phone.

---

## 2. Top App Bar

- **Calendar:** The calendar icon opens a monthly calendar of warranty expiry dates. Tap a day to see the items that expire on it. Repeating documents and subscriptions appear in every period.
- **User Guide & F.A.Q.:** The question-mark icon opens in-app answers about backups, privacy, scanning, reports, and more.
- **Settings:** The gear icon opens the settings screen (described at the end of Section 8).
- **Selection Mode:** Long-press any warranty card to start selecting. The top bar then shows how many items are selected and lets you move them all to the trash at once or cancel.

---

## 3. Registered Products Card

The card at the top of the list shows the total value of your registered items.

- **Totals by Currency:** Amounts are added up separately for each currency (for example ₺, $, €, ¥); currencies are not converted into one another.
- **Breakdown:** Tap the card to expand or collapse the per-currency breakdown.

---

## 4. Search, Sort & Filter

- **Search Bar:** Filters the list as you type, by product name or category. Includes a one-tap clear button.
- **Sort Chips:** **Date Added**, **Expiry Date**, and **Name**. Tap the active chip again to reverse the order.
- **Currency Filter:** Shows **All Products** or only the items registered in one currency.

---

## 5. Warranty Cards

Each card shows the product image or icon, the product name, its category (Electronics, Clothing & Fashion, Home & Living, Automotive, Personal Care, Other), the price, and a countdown badge:

- **Theme colour:** 30 days or more left.
- **Yellow (dark amber in the light theme):** fewer than 30 days left.
- **Red:** fewer than 3 days left. In the last 24 hours, the badge counts down in hours, minutes, and seconds.
- **Dark red:** the warranty has expired.
- **Grey “Receipt” label:** a record without an end date. It shows no countdown.

Tap a card to open the product detail; long-press it to start selection mode. Warranty end dates include any extra warranty period carried over with a QR transfer.

---

## 6. Adding Items (+ Button)

The `+` button in the lower-right corner opens three options:

- **Add Manually:** A form for the product name, icon, price and currency, category, expiry date, and **Return Right** (1–90 days, 14 by default). Leave the end date empty and the record is kept as a receipt: its price counts toward the total value and return reminders still work, but it is left out of warranty counts, the calendar, and expiry reminders. The other fields are optional and sit in the boxes under **Details**. There, the **Receipt** box lets you attach up to 5 photos or PDFs at once (large photos are reduced automatically, PDFs up to 50 MiB), plus a product image and a proof video; you also record where the physical copy is kept. **Serial Entry Mode** keeps the form open after saving so you can enter several items in a row.
- **Add with a sentence:** In the field above the form, write what you know in any order, e.g. *Fridge 24 months $1,200*. Varkeep picks out the name, price, purchase and end dates, return period, and storage place, and fills in the fields as you type. Check them before saving. This field is in beta. You can also tap **Say it** and speak; your voice is turned into text only on your phone, and the feature is off on phones that do not support this.
- **Warranty Capture:** Photograph or choose a receipt, invoice, or warranty document. The text is read on your device and the product name, price, currency, and dates are suggested; values that are not clearly stated are marked "Estimated". Always check the fields against the original before saving. The scanned image is added to the item's documents.
- **Thermal Receipt Restorer:** Makes faded thermal receipts easier to read: it removes shadows and stains and separates faint letter strokes from photo grain before darkening them; it cannot recover text that has vanished completely, and keeps the results in its own archive.

A scroll-to-top button appears when you scroll down the list.

---

## 7. Product Detail

- **Invoices & Documents:** All attached photos and PDFs; tap one to view it in full size or open the PDF.
- **Possible Return Active:** Shows the days left in the return period you entered. Return conditions vary by country and category.
- **Proof Video:** Play or download the timestamped proof video.
- **Add to calendar:** Sends the end date to your phone's calendar app as a ready-made event. It is also on the document edit page.
- **Service History:** Add service records with a title, description, and cost.
- **Options menu:** **Edit**, **Share / Sale Ad** (copies a ready-made sale text), **Create PDF Certificate**, **Share Proof Video**, **Send by QR** (to another phone), **Where is the Physical Copy?**, and **Delete** (moves the item to the trash).

---

## 8. Bottom Navigation Bar

- **Warranties (Home):** Your inventory list and the Registered Products card.
- **Documents:** Track documents and dates that expire, such as a vehicle inspection, passport, contract, or maintenance. Each record has a title, category, optional short label, expiry date, reminder lead time, note, and up to 5 photos or PDFs. Monthly and quarterly records such as subscriptions renew by themselves. Press and hold a record to select several documents and delete them together.
- **Analytics:** Total Product Value, Approaching Expirations, number of items, Avg. Warranty Life, Most Valuable Item, Category Distribution, and Monthly Entries for the last 6 months. Receipts are counted separately from warranties. All calculations run on your device.
- **Tools:**
  - **Receive by QR:** Scan the QR code shown on the sending phone to add the item. The QR code carries the product name, price, currency, dates, extra warranty period, and category in readable form; photos and documents are not transferred. The code is valid for 10 minutes; it is not signed and does not prove who sent it. Only add codes shown by someone you know.
  - **Thermal Receipt Restorer**
  - **Share your item list:** Shares all your items as a PDF or an Excel (CSV) file.
  - **Item Video** explains the proof video feature; **App colour** applies the colour you tap right away.
  - **Duration & Date Calculator:** Adds 14 days, 6 months, or 1, 2, 3, 5, or 10 years to a start date and shows the end date and days remaining; you can save the result as a new warranty or document.
- **Settings (gear icon at the top right):**
  - **General:** Theme (system, light, dark), Theme Accent, Animated Background, Language, Notifications, and Reminder settings.
  - **Data Management:** App lock (fingerprint, face, or screen lock), Backup (Export), Restore (Import), Trash Bin (restore or permanently delete items), and Clear All Data (asks for confirmation twice).
  - **About:** Report a Bug & Feedback, Legal Terms & Privacy, and Version.

---

## 9. Notifications & Home Screen Widget

- **Reminders:** With notification permission, Varkeep reminds you 30, 7, 3, and 1 day before a warranty ends and on the last day, 2 days before a return period ends, and periodically to back up your data. Tips and seasonal messages arrive at most twice a week. Some phones stop apps that are not opened for a long time; **Settings > Reminder settings** shows what is blocked and takes you to the right screen.
- **Document reminders:** For records in Documents, Varkeep notifies you at the lead time you choose, 7 days and 1 day before, and on the expiry day.
- **Widgets:** Add any of three widgets to your home screen: **Vault Summary** (how many items are safe, expiring soon, or expired), **Upcoming Expiries** (the records that expire soonest; tap a row to open it), and **Quick Actions** (scan a receipt, add a warranty, add a document). They follow the colour you chose in the app.

---

## 10. Security Notes

- **Rooted devices:** If signs of root access are detected, Varkeep shows a warning; you can continue at your own risk or exit.
- **App lock:** When it is on, Varkeep asks for confirmation each time it starts and after more than a minute in the background. Android performs the check. Home screen widgets are not locked.
- **Lost encryption key:** If the phone's encryption key becomes unavailable, Varkeep keeps the unreadable records in a separate folder and offers to restore from a backup or start with an empty vault.

---

## 11. Support & Feedback

- Open **Settings > About > Report a Bug & Feedback** to send a bug report or suggestion (up to two per day). Your email app opens with your message and basic device and app version information ready; you send it to the developer from there.
- You can also reach the developer through the verified Google Play Store listing.
- *To protect against spam crawlers and automated bots, email addresses are intentionally not published in plain text in this guide.*
