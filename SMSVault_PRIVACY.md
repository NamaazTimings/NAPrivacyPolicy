# Privacy Policy for SMS Vault 🛡️

**Last Updated:** December 29, 2026

At **SMS Vault**, your privacy is our absolute priority. SMS Vault is a **serverless, on-device** SMS & MMS client and vault application. SMS Vault has no servers of its own. We never sell or share your personal data, and we receive none, except what you choose to email us yourself: a reported message (section 5) or a question (section 7). You can read this policy in the app at any time, in **Settings → Help → Privacy policy**.

---

## 🔒 1. Core Privacy Commitments

* **No servers, no tracking**: SMS Vault makes **no network requests** for telemetry, analytics, crash reporting, or advertising, and never sends your messages anywhere by itself.
* **The app reaches outside your phone only for the following**, apart from the messages you send, the calls you make, the backups you set up and Android's own backup (section 3). All but the daily update check are things you start yourself:
  * **Choosing a location to share**: the map pictures and place search come from **OpenStreetMap** (operated by the OpenStreetMap Foundation). When you open the location picker, the area you look at, what you type into the search box and your internet address go to OpenStreetMap's servers, under [their privacy policy](https://osmfoundation.org/wiki/Privacy_Policy). The picker says so on screen. Your messages are never sent.
  * **Checking a balance by missed call**: SMS Vault opens your phone app with the bank's number filled in, and you place the call. The bank sees your number, as with any call, and replies by SMS.
  * **Opening a link** in a message: it opens in your browser or the linked app.
  * **Sharing an exported conversation** (PDF or HTML): it goes to the app you pick.
  * **Emailing reported messages** (see section 5): only when you choose to, through your own email app.
  * **Checking for updates**: if you installed SMS Vault from Google Play, it asks the Play Store app on your phone whether a newer version is out: by itself the first time you open the app each day, and when you tap Check for updates. Nothing downloads until you tap Update. Google Play does the check under [Google's own privacy policy](https://policies.google.com/privacy); SMS Vault adds none of your messages, contacts or payments to it.
* **On-device processing**: All message processing, MMS decoding, contact lookup, and vault encryption/backups happen locally on your Android device. So do these features, which read your messages on the phone only:
  * **Accounts**: payments, balances and card bills read from bank, card and wallet messages.
  * **Payment alerts from apps** (off until you turn it on and allow notification access): notifications from the apps you tick (Gmail or Outlook for bank emails, UPI apps, bank apps) are read on the phone for payments. Only the payment found (amount, date, account digits, payee) is saved; the notification itself, and every notification from any other app, is ignored and never saved. Remove access any time in Settings.
  * **Reminders**: due dates, trips and appointments, closed automatically when a later message says a bill was paid or a booking cancelled.
  * **Scam check**: a score with reasons for messages that look like scams.
  * **Smart cards and conversation summaries**: bookings, deliveries and bills shown as cards, and a short summary at the top of a conversation.
  * **RCS message alerts**: when Google Messages saves a copy of an RCS message in your phone's shared message storage, SMS Vault reads that copy on the phone to show the sender's name and alert you. You can turn the alerts off in Settings > Notifications.
  * **Sender and link labels**: names of registered Indian businesses for their sender codes, and what a link is for (track, pay, give feedback, raise a complaint, report fraud).

---

## 🔑 2. Permissions & How They Are Used

SMS Vault requests system permissions strictly to deliver core messaging, vaulting, and privacy functions.

SMS access is asked for only after you make SMS Vault your default SMS app. SMS Vault does not ask for your call log.

| Permission | Purpose |
| :--- | :--- |
| `READ_SMS` / `RECEIVE_SMS` / `SEND_SMS` | Core SMS functionality to view, send, receive, and automatically back up text messages. |
| `RECEIVE_MMS` / `RECEIVE_WAP_PUSH` / `SEND_RESPOND_VIA_MESSAGE` | Receiving and sending MMS multimedia messages and attachments, and quick replies from the phone app. |
| `READ_CONTACTS` | Resolving phone numbers into contact names and photos for displaying in conversation threads. |
| `READ_PHONE_STATE` | Showing your SIM names when you have two SIMs, and picking the right one to send from. |
| `CALL_PHONE` | Calling a number from a message when you tap it. |
| `RECORD_AUDIO` | Recording a voice message, only from when you tap Record until you tap Stop (2 minutes at most). |
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | Sharing your current location in a message, only when you ask to. |
| `INTERNET` / `ACCESS_NETWORK_STATE` | The map and place search in the location picker (see section 1), and waiting for a connection, or for Wi-Fi if you choose that, before a backup. |
| Notification access (`BIND_NOTIFICATION_LISTENER_SERVICE`) | Payment alerts from apps, only after you turn it on and allow it in Android's settings (see section 1). |
| `POST_NOTIFICATIONS` | Alerting you to new incoming messages, reminders and vault background status updates. |
| `SYSTEM_ALERT_WINDOW` | The optional pop-up of a new message over other apps, only if you turn it on. |
| `USE_BIOMETRIC` / `USE_FINGERPRINT` | Unlocking the app with your fingerprint or face, if you turn on the app lock. Android checks it; SMS Vault never sees your fingerprint or face. |
| `VIBRATE` | Vibrating for new messages and for touch feedback. |
| `SCHEDULE_EXACT_ALARM` / `RECEIVE_BOOT_COMPLETED` | Sending scheduled SMS messages and showing reminders at the right time, also after a restart. |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Asking you to let the app run in the background, so alerts and backups are not delayed. |
| `WAKE_LOCK` / `FOREGROUND_SERVICE` | Added by Android's own background-work library, so a backup or restore can finish. |

---

## 📁 3. Storage Access Framework (SAF) & Vault Backups

* SMS Vault uses Android's **Storage Access Framework (SAF)** to back up messages.
* Backup files are written into the folder **you choose**. An empty folder is used as it is; a folder that already holds other files gets an `SMS Vault` folder inside, so nothing is mixed:
  * `YYYY-MM.txt` and `raw/YYYY-MM.json`: each month's messages. A message deleted from the phone stays in the backup, marked as deleted, so it can be put back.
  * `YYYY-MM/` and `raw/YYYY-MM/`: small change files with the newest messages of a month, combined into the month files once the month ends.
  * `snapshots/YYYY-MM.json`: a frozen copy of each month that has ended, never written again.
  * `YYYY-MM.damaged`: a month file that could not be opened, kept beside the good copy that took its place.
  * `mms/`: picture, voice and other multimedia messages (MMS) with their attachments, unless you turned this off. RCS messages that Google Messages saved on your phone are included only if you turn on "RCS messages".
  * `calls/`: call history, only in backups made by a version before 1.3.1. It is left as it is and no longer added to.
  * `meta.json` and `settings/`: pins, tags, blocked senders, your settings, the accounts you hid and the debit cards you linked to an account or said are not linked (bank name and last four digits), reminders and scheduled messages that have not been sent yet. The app lock PIN and the backup passphrase are never saved there.
* While a backup file is being saved, a private copy of it stays in the app's own storage on your phone until the saved file has been checked. Then it is deleted.
* When you turn on encryption, the next backup also encrypts the readable files SMS Vault saved there before. Your cloud provider may keep older versions of a file for some time.
* If you select a cloud-synced directory (e.g., Google Drive, Nextcloud, or Syncthing), file synchronization is managed entirely by your selected cloud provider—not by SMS Vault.
* **Android's own backup** (Google's cloud backup, if you have it on) gets only SMS Vault's settings. These include the bank name and last four digits of accounts you hid, cards you linked (or said are not linked) and accounts a UPI app pays from, the apps you ticked for payment alerts, and any missed-call number you saved; never a balance or a payment. Your drafts, scheduled messages, picture messages waiting to be downloaded and the numbers you blocked or marked as spam or not spam are left out, so message text and other people's numbers stay off Google's servers. SMS Vault's own backup, above, keeps them. The locked backup passphrase is never included.
* Saved payments, reminders and reports stay in the app's private storage on your phone and are not part of Android's backup. Reminders and scheduled messages are in SMS Vault's own backup, above.

---

## 🚫 4. Third-Party Analytics & Advertising

SMS Vault contains **no advertising frameworks, no analytics and no tracking scripts**. The one Google service library in it is **Google Play's in-app updates**, used only to check for and install new versions (see section 1). Your messages, contacts and usage habits are never analyzed off your phone or shared with third parties.

SMS Vault includes these works, used under their licences:
* **Noto Emoji** animations by Google, CC BY 4.0.
* **TRAI's list of headers registered in DLT** (15 Dec 2026): the names of registered SMS senders and banks, read only on your phone.
* **Leaflet** map library by Volodymyr Agafonkin, BSD 2-Clause License.
* Map data © **OpenStreetMap** contributors, Open Database License.

---

## 📨 5. Reported Messages ("This wasn't read correctly")

* You can mark a message the app read wrongly. SMS Vault saves it **on your phone**, with account, card, phone and reference numbers, email and UPI addresses, links and the name after "Dear" hidden. You check and can edit the text before saving.
* Nothing is sent unless you choose **Send by email** in Settings → Reported messages. Before the first send you see who receives it, what is and is not sent, and you can agree or not. You then see the whole email, and your own email app sends it from your address.
* Reports go to the developer at **ssh.ai.solutions.apps@gmail.com**. They are used only to improve how the app reads messages, kept no longer than needed for that, and deleted if you ask by replying to your email.
* What is sent: the message text you saved, the sender's name (like HDFCBK, never a person's number), what the app read, the problem you chose, your note and the app's version. Your phone number, contacts and other messages are never sent.
* You can withdraw your agreement on the same screen at any time.

---

## 🗑️ 6. Data Control & Retention

You hold complete control over your data:
* Deleting a conversation thread or message within SMS Vault deletes it from your device's local database.
* You can remove or purge backup files at any time through your device's File Manager or cloud storage app.
* Uninstalling SMS Vault removes everything it saved in its private storage (payments, reminders, reports); it does not affect the backup files stored in your SAF directory.

---

## 📬 7. Contact & Support

If you have any questions or security concerns regarding SMS Vault, please email **ssh.ai.solutions.apps@gmail.com**.
