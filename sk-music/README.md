# SK Music updates

Signed APK updates for the SK Music player.

- Current version: 7.3 (64)
- APK SHA-256: `cee9a2104449e831af6a14d732fe204ad434702edaf075be6c490fe4355418e1`
- Signing certificate SHA-256: `e93babb5e654424f4ba0142a859b18baa4e45aa4eb3d4b2d87b0637725257217`

The app checks `update.json`, downloads `music.apk.b64`, verifies the SHA-256,
the versionCode, and that the signing certificate matches the installed app,
then opens the installer. The private signing key is never stored in this repository.
