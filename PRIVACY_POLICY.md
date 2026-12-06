# Privacy Policy for CallMusicGuard

**Last Updated:** 2026-12-07

This Privacy Policy describes how **CallMusicGuard** (`com.dx9901mk5.callmusicguard`) handles information when you use the application.

## 1. Notification Access & Media Control (On-Device Only)
- CallMusicGuard uses Android's `NotificationListenerService` solely **on your device** to detect incoming/ongoing call notifications from messaging apps you select (such as LINE, WhatsApp, Telegram, or Messenger) so it can pause your music during calls and resume playback afterward.
- Notification contents, caller names, messages, and installed app lists are **never** stored permanently, logged, or transmitted off your device.

## 2. Pro License Verification & Device Limit
- If you purchase or restore **CallMusicGuard Pro** via Google Play Billing, the app sends your Google Play `purchaseToken`, a SHA-256 hashed Widevine device identifier, and your device model name over HTTPS (encrypted in transit) to our Firebase verification server solely to verify purchase validity and enforce the 10-device binding limit.
- Device bindings cannot be removed or transferred by users.
- As part of that verification, the app also requests a Google Play Integrity token and sends it to our server, which asks Google whether the request comes from the genuine app on a genuine device. Google processes this under the [Google Privacy Policy](https://policies.google.com/privacy).

## 3. Optional Problem Report (User-Initiated)
- The app keeps a small diagnostic log **on your device only**, used solely to diagnose problems with the app itself (it does not involve your privacy). It records event names and times (for example "call detected", "music paused", "playback resumed"), the app version, Android version, device brand and model, and the package names of the call and music apps **you selected**.
- It does **not** record caller names, notification titles or text, contacts, accounts, location, advertising IDs or any other personal data. Values are filtered so that free-form text cannot be stored.
- The log is **never uploaded automatically**. Choosing "Report a problem" shows you the exact content first; it is sent to the developer only if you press Send and confirm in your own email app. You can clear the log at any time from the same screen.
## 4. No Ads & No Third-Party Tracking
- CallMusicGuard contains **no advertisements**, **no analytics SDKs**, and **no third-party tracking**.

## 5. Contact
If you have any questions about this Privacy Policy, please contact the developer via GitHub:  
https://github.com/dx9901mk5/CallMusicGuard/issues
