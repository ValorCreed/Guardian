# The Guardian

A private vault for your passwords, cards, notes and documents, on Android.

**[Download the latest version](../../releases/latest)**

This is the official download page of The Guardian. It holds the finished app and its release notes. The source code is not
public.

## What it does

- Keeps passwords, cards, secure notes and documents in one place
- Fills in your logins in other apps and in the browser
- Opens with your fingerprint or face, and locks itself when you leave
- Shows your saved items without a connection
- Checks your passwords and shows what to improve
- Shares chosen items with family, and lets trusted people in if there is an emergency

Some features need a Premium or Family plan.

## Install it

You need Android 7 or newer. Some visual effects need Android 12 or newer.

1. On your phone, open the [latest release](../../releases/latest) and tap `The-Guardian.apk`.
2. Open the file when it has arrived. Android asks whether your browser may install apps. Allow it for this once.
3. Tap **Install**. Afterwards you can take that permission away again in the settings of your phone.

Android may tell you that the app does not come from Google Play. That is correct. Only go on if you downloaded it from this
page.

## Update it

Open **App updates** in The Guardian, or download the new version here and install it over the old one. Do not remove the old
app first. Your vault stays in your account.

## Check the file

You do not have to do this, but you can make sure that your download is exactly the file we published.

GitHub shows a SHA-256 value beside each file of a release. On Windows, compare it with the result of this command:

```powershell
Get-FileHash .\The-Guardian.apk -Algorithm SHA256
```

On macOS use `shasum -a 256 The-Guardian.apk`, and on Linux `sha256sum The-Guardian.apk`.

Every version is signed with the same key. The SHA-256 fingerprint of its certificate is:

```
PASTE THE FINGERPRINT HERE
C3:22:6B:72:9C:EB:AD:69:05:4D:D4:02:73:2D:FF:43:DB:B5:5E:5C:36:C2:E7:71:66:09:66:04:51:17:11:7D
```

Android compares the signature by itself and refuses an update from anyone else.

## Stay safe

- Download The Guardian only from this page or from inside the app.
- We never ask for your master password, a recovery code or a sign-in code, not by email, in a message or on GitHub.

## Help

- **Something does not work:** in the app, open **Settings** and then **Report a bug**.
- **You found a security problem:** please read [SECURITY.md](SECURITY.md) and do not post it in public.

## Legal

The Guardian is free to install and use, but it is not open source. See [LICENSE.txt](LICENSE.txt). The privacy policy and the
terms of service are in the app, under **Settings**.

It contains open-source software by other people, listed with their licenses in
[THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt). Thank you to all of them.

© 2026 Kreed Corporations. All rights reserved.
