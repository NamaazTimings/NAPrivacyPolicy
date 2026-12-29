# Privacy Policy for Namaaz Awqaat

**Last updated: 2026-12-26**

Namaaz Awqaat ("the app") shows prayer times, the Qibla direction, prayer alerts and the Hijri date. This policy explains what the app does with information. It is written from how the app actually works.

## In short
* The app has **no accounts, no ads, no analytics and no crash-reporting tools**.
* Your **location stays on your phone**. It is used only to work out prayer times and the Qibla. The app asks for it once after the first-run guide, and again only when you tap the location button. You can say no and choose a city instead.
* The app uses **Google's Firebase** for announcements (you can turn them off) and a small silent update of Hijri-calendar corrections.
* We do **not sell** your information and do not share it for advertising.

## Who is responsible
Contact: **SadaqahJaariyah.App@gmail.com**

## What the app uses, and why

### Approximate location
* **When:** only after you grant the location permission. On a new install the app asks once, right after the first-run guide, and reads your location then. If it finds none, it tries again when you next open the app, until it has found your place or you have chosen a city. After that it reads your location only when you tap the location button. It never reads it in the background.
* **What for:** to calculate prayer times, the Qibla direction and the time zone for the place you are in.
* **Where it goes:** the coordinates and the place name are **saved on your phone** so the app can show your times next time. They are **not sent to the developer** and not to any server run by the developer.
* **Place name:** to show a readable place name the app asks **Android's built-in geocoder** (the same one other apps use). Depending on your phone, that system service may send the coordinates to its provider (usually Google) to get the name. This is done by the Android system, not by us, and we never receive it.
* **Name in your language:** if that name comes back only in English, the app looks up its Urdu, Telugu and Hindi spelling on **Wikidata** (wikidata.org, run by the Wikimedia Foundation). It sends the English place name, never your coordinates. Like any website, Wikidata sees your IP address.
* You can stop at any time by choosing a city from the city search instead, or by turning off location permission in Android settings. The city search works on your phone; what you type is not sent anywhere.

### Settings stored on your phone
Language, city or saved place, Asr and calculation method, alert switches and sound, theme, font, text size, app-icon style, animations on or off, Hijri-date adjustment, and a few flags (for example "guide seen", "compass calibrated", "background question answered") and the time of your last test alert, used only to tell you if it did not arrive. They stay on your phone.

### Compass sensors
The Qibla compass reads your phone's motion and magnetic sensors **on the phone only**. Nothing is recorded or sent.

### Prayer alerts
Alerts use Android's alarm-clock alarms and notifications so they arrive on time, even when the phone is idle. Android may therefore show your next prayer alert as an alarm in the status bar. The app sets them again after the phone restarts. After the first-run guide (and once after an update) it asks whether the app may run in the background, which is Android's battery-optimization setting, so alerts are not delayed. It is optional and Android asks you to confirm; you can change it any time in Settings. All of this happens on your phone.

### Firebase Cloud Messaging (announcements)
* Announcements are **on when you install the app**. You can turn them off on the Alerts page. While they are on, the app subscribes your phone to a few general **topics** (all users, your language, and your city if it is one of the built-in cities) so it can receive occasional announcements.
* To deliver them, Google's Firebase assigns your phone an **installation ID / messaging token** and processes technical details such as app version, device model, Android version and IP address.
* Announcements are **not personalized**. We only see how many phones are subscribed to each topic, not who they are.
* Turning announcements off on the Alerts page removes the subscriptions.

### Firebase Remote Config (Hijri-date corrections)
* Moon-sighting dates differ between regions, so the app downloads a small file of **calendar corrections** from Firebase when it opens. This happens quietly and does not depend on the announcements switch. It never shows a notification.
* To do this, Firebase receives standard technical information (installation ID, app version, device model, Android version, language and region, IP address). The app does not add your location or any personal details to this request.
* If you are offline, the last saved corrections or the built-in calendar are used.

### Google Play (app updates)
* When the phone is online, the app asks **Google Play** whether a newer version is available (at most once a day, or when you tap Check for update in Settings). If you choose to update, Google Play downloads and installs it.
* This is done by Google Play on your phone. The app adds no location or personal details to the request and only remembers the time of the last check.
* If you are offline, the app does not check.

### Google Play (ratings)
* The **Rate the app** row in Settings opens the app's page in the Play Store.
* After about a week of use, the app may ask **Google Play** to show its own star-rating window. Google decides whether it appears. Anything you enter there goes to Google Play; the app does not see it.

### Feedback
The feedback button only opens **your own email app** with our address and a subject line filled in. Nothing is sent unless you write and send the email yourself.

## What the app does not do
* No sign-up, no accounts, no user profiles.
* No advertising, no ad networks, no tracking across apps or websites.
* No analytics or crash-reporting libraries.
* No access to your contacts, photos, files, microphone or camera.
* No sale of personal information.

## Permissions the app asks for
| Permission | Why |
|---|---|
| Notifications | Prayer alerts, and announcements unless you turn them off |
| Exact alarms | Alerts at the exact prayer time |
| Receive boot completed | Set your alerts again after the phone restarts |
| Vibrate | Vibration alerts |
| Foreground service | Plays the azaan or beep for a prayer alert for the few minutes it lasts |
| Foreground service (media playback) | Lets the azaan or beep play reliably while the app is closed, and pause other audio first |
| Keep the phone awake while playing | Keeps the phone awake only while the azaan or beep is playing |
| Ignore battery optimizations (optional) | Stop the system delaying alerts |
| Internet | Firebase announcements, calendar corrections, app-update checks and the spelling of place names |
| Network state | Check that the phone is online before looking for an app update |
| Location (approximate) | Prayer times and Qibla for where you are: once after the first-run guide, and when you tap the location button |

## Who else handles information
Google Play handles app updates under Google's own terms and privacy policy (https://policies.google.com/privacy). Google (Firebase Cloud Messaging and Firebase Remote Config) processes the technical information described above on our behalf. Their handling is described at https://policies.google.com/privacy and https://firebase.google.com/support/privacy. Wikidata, run by the Wikimedia Foundation, may receive a place name as described above (https://foundation.wikimedia.org/wiki/Policy:Privacy_policy). Android's system geocoder is part of your phone's software.
If your phone has Android or Google backup switched on, Android may save the app's settings (which can include a saved place) to your own Google account. That is controlled by your phone settings.
We may disclose information if the law requires it, but the developer does not hold personal data about you.

## How long information is kept
* Information on your phone stays until you clear the app's storage or uninstall it.
* Firebase keeps installation and messaging identifiers for as long as the app is installed and as described in Google's policies.

## Your choices
* Pick a city instead of using location, or revoke the permission at any time.
* Turn announcements off on the Alerts page.
* Clear the app's storage or uninstall it to remove all information saved on the phone.

## Security
The app does not collect accounts or passwords. Communication with Firebase and Wikidata uses encrypted connections.

## Children
The app is a general prayer-time tool. It does not knowingly collect personal information from anyone, including children. The "Kids" option in Settings is only a style for the app icon.

## Changes to this policy
If the app changes how it handles information, this page and the date at the top are updated.

## Contact
Questions about this policy: **SadaqahJaariyah.App@gmail.com**
