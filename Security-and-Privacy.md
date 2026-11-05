# Security and Privacy

Digital Soft Book is intended to organise financial records, so protect
both the app and its configuration.

## API keys and secrets

-   Never commit a real Gemini API key.
-   Never commit Firebase service-account credentials or signing keys.
-   Rotate credentials immediately if they are exposed.
-   Keep local secrets in ignored files or the configured secrets
    manager.

## Financial data

Before storing real records, verify: - Whether data is local,
cloud-synchronised, or both. - Firebase authentication and Firestore
security rules, if Firestore is used. - Backup, restore, and deletion
behaviour. - Whether logs or crash reports include personal information.

## APK trust

Download builds from the project owner's trusted distribution channel.
Verify the APK signature and checksum when the publisher provides them.
This documentation does not independently certify the APK.
