# Hamo Chat releases

Public release host for **Hamo Chat** (Wi-Fi Chat), the Android app that chats over Wi-Fi or a hotspot with no internet.

- **Download:** the newest APK is always on the [latest release](https://github.com/hamotheghost/hamo-chat/releases/latest) page.
- **Update check:** when the app has internet it reads one small manifest at a fixed URL:

```
https://github.com/hamotheghost/hamo-chat/releases/latest/download/latest.json
```

## latest.json

```json
{"versionCode":88,"versionName":"8.8","apk":"HamoChat.apk","sha256":"<64 hex>","notes":"ايه الجديد"}
```

- `versionCode` is compared with the installed build; a higher number means an update is available.
- `apk` is either the APK's file name next to the manifest in the same release, or a full https URL.
- `sha256` is checked against the downloaded file, and the APK's signing certificate must match the installed app, before Android's installer opens.

Test builds are not published here.
