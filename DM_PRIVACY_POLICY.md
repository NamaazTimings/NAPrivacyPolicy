# Privacy Policy - Daily Manzil

**Effective date:** 11 December 2026
**Last updated:** 11 December 2026

## Overview

Daily Manzil is a fully offline Quran reading and listening application. It is designed to work without an internet connection and does not collect, transmit, or share any personal data.

## Data Collection

**Daily Manzil does not collect any personal data.** Specifically:

- No account or registration is required.
- No personal information (name, email, phone number, location) is collected.
- No analytics, crash reporting, or tracking SDKs are included.
- No cookies or advertising identifiers are used.
- No data is sent to any server or third party.

## Data Stored on Your Device

The app stores the following data locally on your device using Android SharedPreferences:

- **Reading preferences:** chosen language, theme, Arabic script, text sizes, interface size, reading mode, ayah line style, and sukoon visibility.
- **Bookmarks:** ayah bookmarks with color tags, stored as surah:ayah keys.
- **Reading position:** the last surah and ayah you were reading.
- **Audio preferences:** chosen reciter, playback speed, repeat settings.
- **Translation and tafsir choices.**

This data never leaves your device. It is not backed up to any cloud service by the app. Android's own device backup (if enabled by you in your device settings) may include it.

## Audio Content

Recitation audio is delivered through Google Play Asset Delivery. The default reciter (Al-Husary) arrives with the app at install time. Additional reciters (Al-Tunaiji) are downloaded on demand through Google Play's asset delivery system when you choose them. This download is handled entirely by Google Play and is subject to [Google's Privacy Policy](https://policies.google.com/privacy).

## Internet Permission

Daily Manzil does not request the `INTERNET` permission. The app functions entirely offline.

## Permissions Used

| Permission | Purpose |
|---|---|
| `FOREGROUND_SERVICE` | Keeps audio playback running with the screen off. |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Required by Android for media playback services. |
| `POST_NOTIFICATIONS` | Shows playback controls in the notification bar (Android 13+). Optional; playback works without it. |
| `WAKE_LOCK` | Prevents the device from sleeping during audio playback gaps between ayahs. |

## Children's Privacy

Daily Manzil does not collect any data from anyone, including children under 13. The app contains no advertising, in-app purchases, or external links.

## Third-Party Services

Daily Manzil does not integrate any third-party analytics, advertising, or data collection services. The only external interaction is the optional on-demand audio download through Google Play Asset Delivery.

## Changes to This Policy

If this privacy policy is updated, the new version will be published in the app's repository and on Google Play. The "Last updated" date at the top will reflect the change.

## Open Source

Daily Manzil is open source. You can review the complete source code to verify these privacy claims.

## Contact

If you have questions about this privacy policy, you can open an issue on the project's GitHub repository.
