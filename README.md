# SSAssist - Privacy Policy

**Effective date:** December 3, 2026  
**Developer:** Michael Andreas  
**Contact:** [emtesupport@gmail.com](mailto:emtesupport@gmail.com)

---

## 1. Summary

SSAssist is an offline Android app. It helps you keep your screenshot folder clean: when you take a screenshot, it waits for a delay you choose and then moves the screenshot to your phone's system Trash, unless you choose to keep it.

* SSAssist does not collect, sell, or share any personal data.
* SSAssist has no internet permission. It cannot send anything off your device.
* SSAssist has no accounts, ads, analytics, or tracking.
* Everything SSAssist does happens on your device.

## 2. Information the App Uses

To work, SSAssist uses the following information. None of it leaves your device, and the developer never receives it.

### a) Screenshots
* When a new image is added to your phone, SSAssist reads its metadata from the Android media database (ID, file name, folder, and date added) to check whether it is a screenshot. Only images inside a folder named exactly `"Screenshots"` or `"Screenshot"` are handled. Other images are ignored.
* Screenshot images are shown as small thumbnails inside the app (in the Queue and Trash screens) so you can recognise them. These thumbnails are created in memory and are not saved anywhere.
* SSAssist does not analyse, upload, or copy the content of your screenshots.

### b) Settings (stored on your device)
* Whether auto-trash is turned on or off.
* The delay before a screenshot is moved to Trash.
* How long the floating Save button stays on screen.

### c) Trash record (stored on your device)
* When SSAssist moves a screenshot to Trash, it records that image's media ID and the time it was moved. This lets the in-app Trash screen show only the screenshots SSAssist moved, so you can restore them.
* A record is removed when you restore the screenshot. Records older than about 31 days are cleaned up automatically, because Android permanently deletes items in Trash after 30 days.

### d) Pending queue (memory only)
* While a screenshot is waiting to be moved to Trash, its media ID, file name, and timer are kept in memory. This list is not saved and disappears when the app's process stops.

## 3. How Screenshots Are Handled

* SSAssist never permanently deletes files. It only moves screenshots to the Android system Trash, where you can restore them for 30 days. After 30 days, Android (not SSAssist) permanently deletes them.
* You can keep a screenshot at any time by tapping the floating Save button or the Keep button in the Queue screen.
* You can restore screenshots that SSAssist moved to Trash from the in-app Trash screen.
* If a screenshot has already been deleted or moved by you or another app (for example, your Gallery app) before the timer ends, SSAssist leaves it alone.

## 4. Permissions and Why They Are Needed

* **All files access (`MANAGE_EXTERNAL_STORAGE`)**  
  To detect new screenshots and move them to Trash in the background without asking for confirmation every time. SSAssist only acts on screenshots, even though Android grants this permission for all files.
* **Read images (`READ_MEDIA_IMAGES` / `READ_EXTERNAL_STORAGE`)**  
  To read screenshot information and show thumbnails.
* **Manage media (`MANAGE_MEDIA`, Android 12 and later)**  
  A backup method so that moving screenshots to Trash and restoring them works without a confirmation popup.
* **Display over other apps (`SYSTEM_ALERT_WINDOW`)**  
  To show the small floating Save button for a few seconds after you take a screenshot.
* **Foreground service (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`)**  
  To keep watching for new screenshots while the app is not open. A permanent notification shows that the service is running.
* **Notifications (`POST_NOTIFICATIONS`)**  
  To show the service status notification and to tell you if a screenshot could not be moved to Trash.
* **Ignore battery optimization (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`)**  
  To ask you to stop the system from closing the service.
* **Run at startup (`RECEIVE_BOOT_COMPLETED`)**  
  To restart the service after your phone restarts or the app is updated, but only if you have turned auto-trash on.

You can revoke any of these permissions at any time in your phone's settings. Some features will stop working without them.

## 5. Data Sharing

SSAssist does not share any data with the developer or with any third party. The app has no internet access, so it cannot transmit data.

The app is built with standard Android libraries (Android Jetpack / AndroidX). These libraries do not collect or send data in SSAssist.

## 6. Backups

If Android backup is turned on in your phone's settings, Android may include SSAssist's settings and Trash record in your device backup (for example, to your Google account). This backup is done by Android and your backup provider, not by SSAssist, and follows their privacy policies. Your screenshots are not part of SSAssist's app data.

## 7. Data Retention and Deletion

* Settings stay on your device until you change them, clear the app's data, or uninstall the app.
* Trash records are kept for up to about 31 days, as described above.
* Clearing the app's storage or uninstalling SSAssist removes all of its data from your device.
* Screenshots already in the system Trash stay there until you restore them or Android permanently deletes them after 30 days, even if you uninstall SSAssist.

## 8. Security

All of SSAssist's data stays in the app's private storage on your device, which other apps cannot read. Because the app has no internet access, your data cannot be sent from your device by SSAssist.

To stay safe, only install SSAssist from the official source where the developer publishes it.

## 9. Children's Privacy

SSAssist is not directed at children under 13 and does not knowingly collect any personal information from anyone, including children.

## 10. Changes to This Policy

If SSAssist gains new features that change how information is used, this policy will be updated and the effective date above will change. Significant changes will be announced in the app's release notes.

## 11. Contact

If you have questions about this privacy policy, contact:  
[emtesupport@gmail.com](mailto:emtesupport@gmail.com)
