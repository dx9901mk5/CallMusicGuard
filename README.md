# CallMusicGuard 更新說明 / Release Notes

通訊軟體來電時自動暫停音樂，通話結束後恢復播放。
Automatically pauses your music during messaging-app calls and resumes it afterwards.

## 加入 Google Play 封閉測試 / Join the Closed Test

1. [加入測試人員 Google 群組 / Join the testers group](https://groups.google.com/g/callmusicguard-testers)
2. [申請成為測試人員 / Opt in to testing](https://play.google.com/apps/testing/com.dx9901mk5.callmusicguard)
3. [前往 Google Play 下載 / Get it on Google Play](https://play.google.com/store/apps/details?id=com.dx9901mk5.callmusicguard)

## 更新紀錄 / Changelog

### v1.6.16（2026-12-07）
- 輔助開關改名為「進階輔助」，只有偵測到 Android CN 時才會出現。
- 「回報問題」明確標示：記錄只用於診斷 App 問題，不涉及個人隱私。
- The assist switch is now called "Advanced assist" and appears only when the Android CN app is detected.
- "Report a problem" states clearly that the log is used only to diagnose app problems and does not involve privacy.

### v1.6.15（2026-12-07）
- 偵測到 Android CN 時，首頁才會出現輔助開關；通話後音樂沒恢復時，可請它補送播放指令。
- An assist switch appears only when the Android CN app is detected; if music does not resume after a call, it can send a play command.

### v1.6.14（2026-12-07）
- 首頁 Pro 卡片新增獨立的「兌換碼」入口；修正 Pro 視窗在小螢幕被截斷的問題。
- Added a dedicated "Redeem code" entry on the Pro card; fixed the Pro dialog being cut off on small screens.

### v1.6.13（2026-12-07）
- 新增「回報問題」：在「關於」視窗可先檢視診斷記錄，再用電子郵件寄給開發者。記錄不含來電者姓名、通知內容或個人資料，也不會自動上傳。
- New "Report a problem": in the About dialog you can read a diagnostic log first, then email it to the developer. It contains no caller names, notification content or personal data, and is never uploaded automatically.

### v1.6.12（2026-11-29）
- 授權狀態改為每台裝置各自驗證，不隨系統備份轉移。
- 購買驗證加入 Google Play Integrity 檢查。
- 更新 Pro 方案說明文字。
- Pro status is now verified on each device and no longer travels with system backups.
- Added a Google Play Integrity check to purchase verification.
- Updated the Pro plan description.

### v1.6.11（2026-11-29）
- 修正購買驗證：伺服器或網路異常時不再取消已解鎖的 Pro。
- App 啟動時自動同步購買紀錄。
- 免費期結束後正確套用免費版數量限制。
- Fixed purchase verification: server or network errors no longer lock out Pro.
- Purchases now sync automatically when the app opens.
- The free plan limit applies correctly after the free testing period.

### v1.6.10（2026-11-26）
- 測試期間全功能免費開放至 2026-12-05。
- Pro 提供兩種買斷方案：10 台裝置版、永久不限裝置版。
- All features are free during testing, through 2026-12-05.
- Two one-time Pro plans: 10 devices, or unlimited devices.

### v1.6.9（2026-11-25）
- 支援 Android 16 即時更新（Live Updates）／原子島顯示暫停狀態。
- Android 16 Live Updates support for the paused-music status.

### v1.6.8（2026-11-24）
- 更新 Google Play 結帳元件。
- Updated the Google Play Billing library.

### v1.6.7（2026-11-24）
- 啟用 Pro 購買驗證服務。
- Enabled Pro purchase verification.

### v1.6.5（2026-11-23）
- 新增設定備份與還原（本機資料夾或 Google 雲端硬碟）。
- Added settings backup and restore (local folder or Google Drive).

## 想要增強版功能？ / Want the enhanced version?

想使用搭配 Shizuku 的增強版功能，請看 GitHub 版的 Android CN 專案：
https://github.com/dx9901mk5/Android-CN-System-Enhancer

For the enhanced features that work with Shizuku, please see the GitHub edition of the Android CN project:
https://github.com/dx9901mk5/Android-CN-System-Enhancer
## 隱私權政策 / Privacy Policy

[PRIVACY_POLICY.md](PRIVACY_POLICY.md)
