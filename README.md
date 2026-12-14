# No Chat

Offline nearby and internet chat in one Android app.

No Chat is being built so people can chat in two ways:
- Offline nearby: discover people close by and chat over Bluetooth / Wi-Fi peer-to-peer without internet.
- Internet: chat with people far away through Firebase.

## Planned features
- User profile with display name and photo
- Nearby mode on/off, nearby user discovery, connection request and accept
- One-to-one offline text chat
- One-to-one internet text chat
- Chat list and local chat history with sync
- Message status: sending, sent, delivered, read
- Online, last seen and typing status in internet mode
- Image sharing and push notifications
- Block and report
- Later: group chat, voice messages, documents, voice/video calling and mesh relay

## Technology
- Android: Kotlin and Jetpack Compose
- Offline nearby: Android Nearby Connections over Bluetooth, BLE and Wi-Fi peer-to-peer
- Internet backend: Firebase Authentication, Cloud Firestore, Firebase Storage and Firebase Cloud Messaging
- Local storage: Room for offline history, pending messages and sync

## Firebase database design
- users/{userId}: name, phone, profileImage, about, online, lastSeen, nearbyId
- chats/{chatId}: participants, lastMessage, updatedAt, type
- chats/{chatId}/messages/{messageId}: senderId, message, type, timestamp, status, deliveryMode
- groups/{groupId}: name, photo, members, admins, lastMessage, updatedAt
- reports/{reportId}: reporterId, reportedUserId, reason, timestamp

## Privacy and safety
- Nearby discovery only works when the user turns Nearby mode on in the app.
- The first connection must be accepted by both people. Bluetooth or Wi-Fi being on does not give silent access to another phone.
- Block and report are required.
- Firestore and Storage rules must allow users to access only their authorised chats and data.
- Passwords and OTPs must never be stored in plain text.

## Roadmap
1. Repository and project setup
2. Firebase project, Authentication, Firestore and Storage setup
3. Basic Android screens: splash, profile, chats list and chat screen
4. Internet one-to-one chat
5. Offline nearby discovery and one-to-one chat
6. Local history, pending messages and sync
7. Image sharing and notifications
8. Groups and voice messages
9. Voice/video calling
10. Security testing, privacy policy and Play Store publishing

## Status
Planning and setup phase. App name spelling, primary login method and profile display name are still to be confirmed.
