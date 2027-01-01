# DX Mesh · Android ARM64 · 0.1.5 preview

[返回圖解 · Desktop guide](README.md)　·　[下載 · Download](https://github.com/ccdevprj/PS2DX-HKRevival/releases/tag/v1.0-r7)　·　[授權 · License](LICENSE.md)

> **DX Mesh 預覽版教學 · Preview guides**　HK v8 · TW v6 · EN v2  
> Android / RG477M　[香港](docs/android/README.md) · [台灣](docs/android/zh-TW.md) · [English](docs/android/en.md)  
> 電腦版 / Desktop　[香港](docs/desktop/README.md) · [台灣](docs/desktop/zh-TW.md) · [English](docs/desktop/en.md)  
> 網上對戰同兩人房需要相容嘅測試版。公開版 v1.0-r7 仍然係四人區域網絡對戰。  
> Internet play and two-player rooms require compatible preview apps. The public v1.0-r7 download supports four-player LAN play.

**Android 9+ · ARM64 · HK v6 · TW v6 · EN v2**  
`DX-Mesh-0.1.5-preview-android-arm64.apk` · versionCode 7 · org.ccdev.dxmesh

三種語言都可以直接匯入今版譯本。單機請在模擬器重新開機，喺主選單或任務地圖等候操作時按 1P **SELECT**。  
All three editions use the same discs as desktop Mesh. To use the offline menu, boot the ISO directly in your emulator and press player 1 **SELECT** at the main menu or while the mission map is idle. Skip old save states.

## 香港繁中 · 台灣繁中

1. 在發佈頁核對下載檔案的 SHA-256，安裝 DX Mesh。另裝支援 PINE 的 ARMSX2，準備自己的 BIOS 和 PS2 日版 **SLPM-65076 v1.02**。在模擬器啟用 PINE，使用本機連接埠 **28011**。
2. 預留 5 GB。在版權下方選介面語言，再選遊戲語言和原碟 ISO。匯入後請等候核對。
3. 已有譯本請選「已翻譯 ISO」，對照 README 嘅 SHA-256。連線前會檢查秘技是否已鎖定。
4. 四人連接同一個可信任的私人 Wi-Fi。房主建立私人房，將完整的 `dxp://` 邀請傳給三位朋友。其他人貼上、測速再加入。讓 Mesh 保持運作，等候開啟 ARMSX2。每局後停止連線並重開房間。

尚未在手機實機驗證對戰、跨平台連線或斷線接手。Android 版未提供語音。只支援指定的 ARMSX2 連接方式。

## English

1. Check the APK against the release checksums. Install DX Mesh and a separate PINE-capable ARMSX2. Set up your own BIOS and enable local PINE on port **28011**. This preview targets ARMSX2. AetherSX2, iOS and iPadOS are unsupported.
2. Allow 5 GB free. Choose the interface language below the copyright, then choose the game language and **Import disc**. Use your own clean Japanese **SLPM-65076 v1.02** ISO. Wait for verification.
3. Choose **Already patched** to import an exact image from the [disc table](README.md#checksums). Mesh checks the built-in cheat lock before play.
4. Connect four players to the same trusted private Wi-Fi. Choose a private room and share the complete `dxp://` invite with three friends. Each friend pastes it, tests the connection and joins. Allow notifications for session status. Keep Mesh running while it opens ARMSX2. Stop the session and start a new room for each round.

The preview has no voice chat. Disc import was checked for all three languages. Physical Android gameplay, cross-platform battles and CPU takeover remain unverified. Use the desktop build for voice and rematches.

**© 2026 CC Dev Project** · [Noncommercial License 1.0](LICENSE.md) · ccdevprj@gmail.com
