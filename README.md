# rboard Releases

Official OTA update repository for **rboard** (`com.rboard.inputmethod.latin`).

## How Mandatory Updates Work
1. Publish a new Release at: https://github.com/001rafsan/rboard-releases/releases/new (e.g., Tag `v1.2.2`, attach `rboard-v1.2.2.apk`).
2. Update `update.json` in this repo with the new `version` and `apkUrl`.
3. Every user on an older version will automatically receive a **system update notification** + **blocking in-app Update Popup** that downloads the new APK from GitHub. Once updated, the popup stops appearing until the next release.
