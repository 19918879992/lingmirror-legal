# Privacy Policy

LingMirror (hereinafter referred to as the "App") is a mobile language learning application that prioritizes local offline processing to minimize personal data uploads. **The App requires no account registration and does not collect registration information such as your name, phone number or email address.** This policy explains how we collect, use, and store your information.

Effective: 2026-11-05 · Updated: 2026-11-26

## 1. Information We Collect

1.1 **Audio recordings**: Microphone audio is captured in real time only when you start a shadowing practice. The audio is held in memory solely for real-time analysis and is released immediately once analysis completes — never saved as a file, and never automatically uploaded to any server.

1.2 **Device identifier**: Read from the app-scoped identifier provided by the system (identifierForVendor on iOS, ANDROID_ID on Android), or generated locally at random if the system does not provide one. It normally stays on your device and is compared locally to validate membership status and membership entitlements. In the following cases the App uploads the device identifier to our cloud server over an encrypted network connection: (1) when you activate with an authorization code, submitted together with the code to verify the authorization and bind it to your device; (2) after a subscription purchase, submitted together with the product ID, store receipt and order ID to verify the subscription receipt and restore and maintain membership; (3) when issuing a membership-status credential to your device; (4) when you take part in the cloud leaderboard or claim leaderboard rewards, uploaded together with your anonymous leaderboard ID to associate your rank with your device and grant rewards; (5) when delivering in-app messages, stored and displayed keyed by the device identifier. This information is used solely for authorization verification, subscription-receipt verification, membership maintenance, leaderboard association and message display; it is never used for advertising or profiling, and is not linked to your real name, contact details or other identity information. Apart from these cases the identifier is not uploaded and is not shared with any third party. In addition, when you voluntarily copy and report the Device ID, you provide it to us for membership verification.

1.3 **App logs**: Used only to diagnose crashes. Not used for advertising.

1.4 We do NOT collect: contacts, precise location, SMS, call logs, health data, or the list of installed apps. The leaderboard avatar is a locally generated Emoji; the App does not access or upload your photo library and requests no camera permission.

1.5 **Support-application materials (only when you apply):** If you apply by email for free access, you may voluntarily provide your school, grade and evidence of financial hardship (such as a student-loan agreement, a minimum-living-security certificate, or a statement issued by your school). Such materials are sent by you in the email and are used solely to review eligibility; please mask sensitive details such as ID numbers, home address and bank account numbers before sending. We never ask for them proactively and never request information unrelated to the review. We will complete the review and reply within 7 business days of receiving your email. Once the review is complete we delete the original materials and retain only the outcome (whether approved and for how long).

## 2. Use of Information

2.1 **Local audio**: Used for on-device speech recognition and analysis of speaking rate, pauses, filler words and volume.

2.2 **Device ID**: Compared on-device locally to validate membership status. It is uploaded over an encrypted connection during authorization-code activation, subscription-receipt verification, membership-status issuance, leaderboard association and in-app message delivery, to verify the authorization, verify the subscription purchase receipt (product ID, receipt, order ID), maintain membership, associate leaderboard rank and display messages; it is never used for advertising or profiling and is not linked to your identity.

2.3 **Logs**: Used to fix bugs and improve the product.

## 3. Information Sharing

The developer does not sell, rent or trade your personal data with third parties. The information involved in this App is limited to: the device identifier (used on-device to validate membership entitlements, and uploaded to our server during authorization-code activation, subscription-receipt verification, membership-status issuance, leaderboard association and in-app message delivery), the authorization code, subscription purchase receipts (product ID, store receipt, order ID), and local practice data (scores and points, stored on-device only). When you take part in the cloud leaderboard, we upload an anonymous ID, the nickname you set, an emoji avatar, your weekly points and the device identifier used to associate membership entitlements to our cloud server for leaderboard display, ranking and reward issuance. The anonymous ID is generated randomly on your device and does not contain your real name, contact information, audio or precise location. The App does not collect your contacts, SMS or other sensitive information. We disclose this information to third parties only when required by applicable law or by a competent authority in accordance with legal process.

## 4. Data Storage & Deletion

The App does not save any audio files; audio is released immediately after real-time analysis. No audio data is stored on our servers. The leaderboard avatar is an Emoji generated locally by the App and does not contain or access any of your photos. Local practice data (such as score records) remain on your device until you delete them in the App or uninstall the App. When you take part in the cloud leaderboard, only your anonymous ID, nickname, emoji avatar, weekly points and the device identifier used to associate membership entitlements are uploaded to the cloud, for leaderboard display, ranking and reward issuance. Cloud reward records (rank, reward days, claim status) and their binding to the device identifier are retained on our servers so that membership rewards can be settled across devices. The binding between an authorization code and a device identifier, and subscription-verification records (product ID, order ID, receipt, membership type and expiry) are retained on our servers to verify membership across devices, prevent duplicate order redemption, and restore membership after a device change. The in-app messaging feature stores, keyed by device identifier, the titles, bodies, read status and creation time of system messages delivered to you, so that notifications can be shown inside the App; you may delete any single message or clear all messages in the App's "System Messages" page, after which the server no longer retains those message records. You may stop taking part in the leaderboard at any time in the App; once you do, new results are no longer uploaded. If you need us to delete cloud-stored leaderboard data or device-identifier bindings, you may contact us and we will assist upon verification.

## 5. Permissions

- **Microphone**: Used only to capture your pronunciation in real time for on-device analysis during shadowing practice; audio is never saved. Practice features cannot work without it.
- **Speech recognition**: Used to transcribe your shadowing pronunciation into text for word-by-word scoring. Both the Android and iOS versions use an on-device offline recognition engine (Vosk); neither the audio nor the recognition results are uploaded.
- **Notifications**: Used only for the persistent notification required by the foreground service during listening practice. You can disable them in system settings.
- **Foreground service and background playback**: Used to keep audio playing in the background during listening practice, so sound is not interrupted when you switch away from the App.
- The leaderboard avatar is generated locally as an Emoji and never reads your photo library; no camera permission is requested.
- The App does not request unnecessary permissions such as contacts or precise location.

## 6. Third-Party Services

6.1 **App Store Billing**: Processes membership/subscription purchases and renewals. The iOS version is billed through Apple's App Store; any future version distributed via Google Play would be billed through Google Play. After purchase, the product ID, store receipt and order ID are sent to our server together with the device identifier to verify the subscription and restore membership. Payment information is handled directly by the corresponding store; the developer never receives your card number or billing address.

6.2 **CDN (Content Delivery Network)**: Used for downloading speech recognition models and practice content packages. This is publicly read-only resource retrieval that does not carry your personal information, recordings, or device identifier.

6.3 **Cloud leaderboard and reward storage (Cloudflare D1 database)**: When you take part in the cloud leaderboard or claim leaderboard rewards, we store the anonymous ID, nickname, emoji avatar and weekly points you upload, as well as the device identifier used to associate membership entitlements and the reward records (rank, reward days, claim status), for leaderboard display, ranking and membership reward settlement. No audio is stored. This processing is subject to Cloudflare's privacy policy.

6.4 **Vosk (on-device speech recognition engine)**: Both the Android and iOS versions run entirely offline on your device; audio never leaves the device. The App never uploads audio or recognition results to its own servers.

6.5 **Screen wake lock (wakelock_plus)**: Keeps the screen from sleeping only on the shadowing page and restores it when leaving; it collects no information.

6.6 **device_info_plus**: Reads only device model and OS version for UI layout adaptation; does not collect personally identifiable information.

6.7 **connectivity_plus**: Checks only network connection status; does not record network content.

6.8 **Local storage (sqflite / shared_preferences)**: Practice records and settings are stored locally on your device; not uploaded to servers.

6.9 **Audio playback and recording (audioplayers / record / flutter_tts)**: All processed locally; audio is not uploaded.

6.10 **File picker and share (file_picker / share_plus)**: Triggered only when you actively import a voice pack, change your avatar, or share a check-in result. Selected files are processed locally and are never uploaded to any server.

6.11 **Permission management (permission_handler)**: Used only to request necessary system permissions such as microphone and notifications and to explain when you decline; it collects no information itself.

6.12 **Opening external links (url_launcher)**: Called only when you actively tap the contact email or a merchant page, handing the link to the system browser; it does not read your browsing content.

## 7. Children's Privacy

The App is not directed to children under 13 and does not knowingly collect personal information from children. The App does not save audio, and local practice data is processed on-device in real time. The cloud leaderboard involves only the anonymous ID, nickname, emoji avatar, weekly points, and the device identifier and reward records used to associate membership entitlements; it does not contain children's identity information, photos or audio. If you are a parent or guardian and believe a child has used the App without your consent, please contact us to describe the situation and we will do our best to assist and respond to your concerns.

## 8. Your Rights

You have the right to delete your local practice data and avatar settings, to stop using the App, and to raise questions or complaints about this Policy. Local practice data can be deleted directly on your device; our servers only retain anonymous leaderboard data and the device identifier used to associate membership entitlements, which you may request us to delete via the contact details at the end of this Policy, and we will handle it upon verification.

## 9. Policy Updates

This Policy may be updated. Changes will be displayed on this page; material changes affecting your rights will be highlighted. Continued use constitutes acceptance of the updated Policy.

## 10. Contact Us

For any questions, concerns or complaints about this Privacy Policy, please contact the developer:

- Email: l445659082@gmail.com
- Developer: Junlong Liu
- Response time: Usually within 7 business days

## 11. Precedence

This Policy is consistent with the web version of the Privacy Policy. In the event of any discrepancy, the web version prevails.