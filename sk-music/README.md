# SK Music updates

Signed APK updates for the SK Music player.

- Current version: 1.5 (6)
- APK SHA-256: `827c2e1a8a2785f3c61c2028e3b506238a0a50169af30991065a7f7e561c323a`
- Signing certificate SHA-256: `e93babb5e654424f4ba0142a859b18baa4e45aa4eb3d4b2d87b0637725257217`

The app checks `update.json`, downloads `music.apk.b64`, verifies the SHA-256,
the versionCode, and that the signing certificate matches the installed app,
then opens the installer. The private signing key is never stored in this repository.
