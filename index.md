# Privacy Policy — Azis

**Last updated: 27 July 2026**

Azis is a personal-finance app for iPhone. It has no account, no sign-in and no server of its own.

## What Azis collects

Nothing. There is no analytics, no advertising, no tracking, no crash reporting SDK and no
identifier of any kind is generated or transmitted.

## Where your data lives

Everything you enter — accounts, categories, transactions, budgets, notes, tags and receipt
photos — is stored **only on your iPhone**, in the app's own database inside a shared container
used by Azis and its widgets. It is included in your iPhone's own backup, encrypted with the
device. Deleting the app deletes the data with it. Settings → Backup & reset erases it on demand.

Azis does not use iCloud sync in this version, so your data does not leave the device that way
either.

## The one thing that can leave your device, and only if you ask for it

Azis can suggest an icon for a category you create. By default this runs on the iPhone itself,
using Apple's on-device model — nothing is sent anywhere.

If you choose to enter **your own Google Gemini API key** in Settings → Intelligence, then, each
time you ask for an icon suggestion, the **name of that category** (for example "Groceries") is
sent to Google's Gemini API to obtain a symbol name. That is the entire payload: no amounts, no
transactions, no account names, no personal details, and no identifier for you or your device.
The request is made directly from your iPhone to Google over HTTPS; Azis operates no server and
receives no copy. Your use of Gemini is then also subject to
[Google's privacy policy](https://policies.google.com/privacy).

Your API key is stored in the iOS Keychain on your device and is never transmitted anywhere except
to Google as the authentication header of those requests. Clearing the key in Settings removes it.
If you never enter a key, Azis makes no network requests at all.

## Camera and photo library

Azis asks for camera or photo access only when you attach a receipt to a transaction. The image is
downscaled and stored on your device with that transaction. It is never uploaded.

## Face ID

If you turn on app lock, Face ID or your passcode is checked by iOS. Azis is told only whether the
check succeeded; it never receives biometric data.

## Files you import

When you import a bank statement, the file is read on your iPhone and turned into transactions
there. The file itself is not stored by Azis and is not sent anywhere.

## Children

Azis is not directed at children and collects no data from anyone.

## Changes

Any change to this policy will be published on this page with a new date.

## Contact

Questions about privacy in Azis: **smile0mur@mail.ru**
