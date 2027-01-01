# Gundam DX · 連邦 vs. 自護 DX

**HK v6 · TW v6 · EN v2**　·　[遊戲畫面 · Gameplay](#gameplay)　·　**DX Mesh 1.0-r7**　·　**Android ARM64 0.1.5 preview**

[下載補丁及 Mesh · Release downloads](https://github.com/ccdevprj/PS2DX-HKRevival/releases/tag/v1.0-r7)　·　[四人對戰 · 2v2 LAN](#mesh-setup)　·　[Android](Android.md)　·　[光碟核對 · Disc checks](#checksums)

> **DX Mesh 預覽版教學 · Preview guides**　HK v8 · TW v6 · EN v2  
> Android / RG477M　[香港](docs/android/README.md) · [台灣](docs/android/zh-TW.md) · [English](docs/android/en.md)  
> 電腦版 / Desktop　[香港](docs/desktop/README.md) · [台灣](docs/desktop/zh-TW.md) · [English](docs/desktop/en.md)  
> 網上對戰同兩人房需要相容嘅測試版。公開版 v1.0-r7 仍然係四人區域網絡對戰。  
> Internet play and two-player rooms require compatible preview apps. The public v1.0-r7 download supports four-player LAN play.

適用於 PS2《機動戦士ガンダム 連邦vs.ジオンDX》日版 **SLPM-65076 v1.02**。請自備原碟備份。部分文字仍為日文。  
For *Mobile Suit Gundam Federation vs. Zeon DX* on PS2. Use your own Japanese disc backup. Some text, including certain player names, remains in Japanese. No game, BIOS or emulator is included.

## 今次更新 · What changed

今次統一咗翻譯版本號碼，亦加咗十張香港版遊戲畫面。如果現有譯本嘅 SHA-256 同下表一致，就可以繼續用，毋須改名或者再套補丁。連線時請四位玩家一齊更新電腦版 Mesh。

This update simplifies translation labels and adds ten HK gameplay screenshots. The game data is unchanged from [the previous release](https://github.com/ccdevprj/PS2DX-HKRevival/releases/tag/v1.0-r6). If your ISO matches the full SHA-256 below, keep it. No renaming or repatching is needed. All four desktop players should update Mesh together.

## 任務模式 · Mission Mode

香港版修正咗第一關後部分任務文字變返日文嘅問題。三個版本都修正咗高分時訓練目標可能唔出現嘅問題。  
The HK edition restores translated mission text after stage one. In all three editions, training targets now appear even with a high campaign score.

## 一碟兩用 · Use one disc offline and online

**每種語言只需一個 ISO · One ISO per language**

- **單機**　直接開啟譯本，喺主選單或者任務地圖（等候操作時），用 1P 按 **SELECT** 開秘技選單。↑↓ 揀項目，←→ 改設定，△ 全關，× 返回。請另存進度。
- **連線**　四人更新至同一版電腦 Mesh，各自匯入平時單機用嘅譯本。每人可以用唔同語言。開局同留房再戰都會自動清除七項秘技並鎖住選單。檢查失敗會停止對戰。
- **Offline**　Start the ISO directly. At the main menu or while the mission map is idle, press **SELECT** on controller 1. Use ↑↓ to choose, ←→ to change, △ to reset all and × to close. Keep a separate save.
- **LAN**　Update all four desktop Mesh clients and choose the same ISO you use offline. Languages can differ. Mesh clears all seven built-in cheats, disables their menu and checks the lock throughout each battle and rematch. A failed check stops play. To play offline again, close Mesh and start the ISO fresh. Skip old save states.

香港版及台灣版已補回片頭捲動文字、兩個標示及 15 個自動選用的機師名。輸入名字時，由「全形」按 ↑ 移到「自動」，按 ○ 換名，再按 START 確認。日文輸入鍵盤仍可使用。

Both Chinese editions now translate the opening scroll, its two labels and all 15 automatic pilot names. On the HK name screen, press ↑ from 全形 to 自動, press ○ to cycle names and press START to confirm. The Japanese keyboard remains available.

請用日版原碟重新製作或核對下方 SHA-256。換語言時請由原碟開始。  
Use your own clean Japanese disc or an ISO matching the SHA-256 below. Always patch the original when changing languages.

<a id="gameplay"></a>

## 遊戲畫面 · Gameplay

**HK v6**　·　PCSX2 2.8.2　·　任務模式 · Mission Mode　·　[下載 · Download](https://github.com/ccdevprj/PS2DX-HKRevival/releases/tag/v1.0-r7)

| 任務過程 · Campaign | 出擊與戰果 · Battles and results |
| --- | --- |
| [![Training target lock](https://github.com/user-attachments/assets/c235b37d-6f34-4949-9f86-c43b19a1a14b)](https://github.com/user-attachments/assets/c235b37d-6f34-4949-9f86-c43b19a1a14b)<br>訓練場鎖定目標 · Training target lock | [![New York night battle](https://github.com/user-attachments/assets/b585261f-8b7b-496c-be2b-67f599b58b94)](https://github.com/user-attachments/assets/b585261f-8b7b-496c-be2b-67f599b58b94)<br>紐約夜戰 · New York night battle |
| [![Opening subtitles](https://github.com/user-attachments/assets/6c9d16a0-cf2f-431e-bfd9-4b41b34644c9)](https://github.com/user-attachments/assets/6c9d16a0-cf2f-431e-bfd9-4b41b34644c9)<br>序章字幕 · Opening subtitles | [![Federation orders](https://github.com/user-attachments/assets/a61bb7ba-eaf5-4f1a-8f5d-474379cc6b7c)](https://github.com/user-attachments/assets/a61bb7ba-eaf5-4f1a-8f5d-474379cc6b7c)<br>聯邦軍指令 · Federation orders |
| [![Training objectives](https://github.com/user-attachments/assets/c05b8725-2e25-41c6-83f5-98cfa3a65a86)](https://github.com/user-attachments/assets/c05b8725-2e25-41c6-83f5-98cfa3a65a86)<br>首戰勝負條件 · Training objectives | [![Beam saber practice](https://github.com/user-attachments/assets/54fd1948-19c5-496c-a82a-c8d607a8782a)](https://github.com/user-attachments/assets/54fd1948-19c5-496c-a82a-c8d607a8782a)<br>光束劍訓練 · Beam saber practice |
| [![Battle report](https://github.com/user-attachments/assets/a04fc495-f7ff-48ee-867b-a545eefbd23d)](https://github.com/user-attachments/assets/a04fc495-f7ff-48ee-867b-a545eefbd23d)<br>首戰戰果 · Battle report | [![Next mission briefing](https://github.com/user-attachments/assets/f8069ed9-7fd1-470c-9468-9eb457b171a5)](https://github.com/user-attachments/assets/f8069ed9-7fd1-470c-9468-9eb457b171a5)<br>第二關作戰指示 · Next mission briefing |
| [![Unit selection](https://github.com/user-attachments/assets/6de2e5f3-bd89-49ef-9997-4c537b2e4a5f)](https://github.com/user-attachments/assets/6de2e5f3-bd89-49ef-9997-4c537b2e4a5f)<br>選擇出擊機體 · Unit selection | [![Offline practice menu](https://github.com/user-attachments/assets/2ba6ede9-06ad-4e08-9895-d71582321fd6)](https://github.com/user-attachments/assets/2ba6ede9-06ad-4e08-9895-d71582321fd6)<br>任務地圖秘技選單 · Offline practice menu |

## 揀下載檔案 · Choose a download

| 用途 · Use | 檔案 · File | 開啟 · Open |
| --- | --- | --- |
| 離線補丁 · Offline · Windows x64 / macOS 12+ Universal | `DX-Patchers-HK-v6-TW-v6-EN-v2.zip` | 系統 / platform → zh-HK, zh-TW or en |
| Mesh · Windows x64 | `DX-Mesh-1.0-r7-windows-amd64.zip` | `DXLAN.exe` |
| Mesh · Mac · Apple silicon | `DX-Mesh-1.0-r7-macos-arm64.zip` | `DX HK Mesh.app` |
| Mesh · Linux x64 | `DX-Mesh-1.0-r7-linux-amd64.zip` | `Start DX Mesh.sh` |
| Mesh · Linux ARM64 · 實驗版 / experimental | `DX-Mesh-1.0-r7-linux-arm64.zip` | `Start DX Mesh.sh` |
| [Android 9+ · ARM64 · 預覽版 / preview](Android.md) | `DX-Mesh-0.1.5-preview-android-arm64.apk` | DX Mesh + ARMSX2 |

在發佈頁核對 `SHA256SUMS.txt`，再用檔案對應的 SHA-256 核對下載。請完整解壓縮。舊版補丁請由原碟重新製作。  
Check the SHA-256 of `SHA256SUMS.txt` against the release notes, then check your file against its entry. Extract the entire ZIP. Use the named downloads above. The automatic source archives contain guides only. Windows apps are unsigned. Mac apps use local signatures without Apple notarization. Only run a verified copy.

> **下次更新 · Team-only voice chat**  
> 目前電腦版使用全房語音。下次更新計劃加入隊內語音，讓你只跟隊友通話。  
> Desktop voice chat currently includes the whole room. The next Mesh update is planned to add team-only voice chat so you can talk privately with your teammate.

## 圖解教學 · Quick start

**自己玩**用光碟圖示的補丁程式。**約朋友對戰**可直接用網絡圖示的 Mesh。[跳到四人連線教學](#mesh-setup)  
For solo play, open the patcher with the disc icon. For a LAN match, [start with Mesh](#mesh-setup). Mesh can translate your original disc during setup.

### 1　製作翻譯版 · Patch your disc

<img src="https://github.com/user-attachments/assets/afbf8ce2-2fd5-43ca-952f-4f26ce9d8f3e" width="544" alt="DX macOS patcher, SLPM-65076 v1.02, showing the ISO picker and CC Dev Project copyright" />

1. **揀版本 · Pick a version**　解壓縮所需語言的補丁，雙擊 macOS 的 `.app` 或 Windows 的 `.exe`。  
   Extract the **zh-HK**, **zh-TW** or **EN** patcher for macOS or Windows x64. Double-click to open it. The screenshots show the previous release. The controls are unchanged.
2. **選擇日版 ISO · Choose your ISO**　核對碟號 **SLPM-65076 v1.02**，預留 5 GB。請用未修改的日版原碟備份。  
   Check the disc ID above. Choose your own clean Japanese ISO and leave 5 GB free.
3. **另存新檔 · Save a new copy**　保留原檔，等核對完成後，用新 ISO 重新啟動遊戲。香港版的檔名是 `DX-zh-HK-v6.iso`。  
   Keep the suggested filename and wait for verification. Boot the new file in your emulator. To change languages, start again from the original.


<a id="mesh-setup"></a>

### 2　約朋友對戰 · Host or join a LAN match

四人各用一部電腦，在同一私人網絡開啟 **DX Mesh 1.0-r7**。每人可用不同譯本。  
Use four computers on one trusted private network. Extract the full desktop package and open **DX Mesh 1.0-r7**. Keep the local control page open.

每人自備 PCSX2 2.8.2、4 MiB 的 PS2 BIOS 和桌面瀏覽器。每份翻譯預留約 5 GB。無互聯網配對或中繼服務，請勿轉發連接埠。  
Each player needs PCSX2 2.8.2, their own 4 MiB PS2 BIOS, a desktop browser and 5 GB per new translation. Use a trusted private IPv4 network. There is no internet lobby or relay. Keep the local control URL and player profile private and avoid port forwarding.

- **Windows**　把整個 PCSX2 資料夾放在啟動器旁。Place the complete emulator folder alongside DXLAN.exe with `PCSX2/pcsx2-qt.exe` inside.
- **macOS**　把模擬器放在「應用程式」或 Mesh 旁。Place `PCSX2.app` or `PCSX2-v2.8.2.app` in `/Applications` or beside Mesh. Intel PCSX2 needs Rosetta.
- **Linux**　請用相容的 PCSX2。Keep `PCSX2/pcsx2-qt` and its runtime files beside the launcher folder’s `dxlan`. Enable execution of the launcher and start script in your file manager if necessary.

#### 介面語言 · Interface language

電腦版在畫面頂部，Android 版在版權標示下方。首次開啟會按瀏覽器或裝置語言選擇介面。你可改選 **繁體中文（香港）**、**繁體中文（台灣）** 或 **English**，Mesh 會記住選擇。介面、遊戲和房間語言可分開設定。

Use **Interface language** at the top of the desktop lobby or below the copyright on Android. Mesh starts in the browser or device language when supported and remembers your choice. Changing the interface leaves the ISO, spoken language and room preference alone.

<img src="https://github.com/user-attachments/assets/8a581dfc-4c4a-4b68-86e3-628757029aad" width="700" alt="DX Mesh desktop setup showing the ISO, language, invitation and private room controls" />

<details>
<summary>繁體中文（台灣） · 查看台灣版介面</summary>

<img src="https://github.com/user-attachments/assets/a62ed575-b304-43fd-a779-95ad0527c16e" width="700" alt="DX Mesh 台灣繁體中文介面，使用香港版遊戲" />

</details>

<details>
<summary>English · View the English interface</summary>

<img src="https://github.com/user-attachments/assets/611cab99-6463-4306-bdfe-68210c6e3f39" width="700" alt="DX Mesh in English with the Hong Kong game translation selected" />

</details>

#### 四人連線 · Play with friends

*圖中地址只作示範，請選自己電腦的網絡。 The screenshot uses a test profile. Select your own LAN address.*

| 步驟 · Step | 香港繁中 | English |
| --- | --- | --- |
| 1 · 設定 / Setup | 選日版原碟和翻譯語言，或直接用統一譯本。準備 PCSX2 2.8.2 及自己的 BIOS，選「四人直連 P2P」。 | Use PCSX2 2.8.2 and your own BIOS. Choose a clean ISO and patch language, or use a verified unified ISO. Select **Four-player P2P**. |
| 2 · 開房 / Host | 房主按「建立私人房」，只把完整的 `dxp://` 邀請傳給三位朋友。 | Choose **Invite only**. Share the entire `dxp://` invitation privately with your three friends. |
| 3 · 加入 / Join | 其他三人貼上邀請，按「測速加入」。房間語言只用於溝通。 | Paste the invitation and select **Test and join**. Room language is for conversation. Your ISO sets the game language. |
| 4 · 開始 / Play | 等四人連線測試通過，再按畫面指示開始。 | Wait for all connections to pass and follow the prompts. |
| 5 · 語音 / Voice | 選「加入語音」，按住 **V** 或在對戰中按住 **R3** 發言。可隨時靜音。 | Choose **Join voice**. Hold **V** or, during battle, **R3** to talk. You can mute or listen only. |
| 6 · 再戰 / Rematch | 四人留房同意再戰，語音會繼續。若由電腦接手打完一局，請另開新房。 | All four players can vote to play again without leaving voice. After a CPU finish, create a fresh room. |

**公開房 · Public room**　同一網絡可用「建立公開房」。其他人重新整理、測速，通過後加入。  
LAN friends can refresh the room list, test and join a public room. The launcher checks all six links. Keep normal speed and avoid pauses, save states and external cheats. The network profile mutes game audio. After a normal finish, all four players have two minutes to choose **Play again**.

**封鎖玩家 · Block list**　離房後可在個人黑名單封鎖或解除封鎖玩家 ID。  
Outside a room, block or unblock a recent player or enter their ID. The list stays on your device. Changing profiles can change an ID.

<details>
<summary>無法加入或核對失敗 · Connection and disc checks</summary>

- **找不到房間**　私人房不會出現在公開列表。核對遊戲、Mesh 版本和網絡，再向房主索取新邀請。  
  Private rooms stay off the public list. Check the game, desktop version and LAN, then ask the host for a fresh invitation.
- **連線未通過**　確認四部電腦都在同一私人網絡，避免使用隔離裝置的訪客 Wi-Fi，再試一次。  
  If the connection check fails, avoid guest Wi-Fi that isolates devices. Check the network adapter on each computer.
- **光碟不符**　核對上方碟號及下方 SHA-256。請用日版原碟重新製作，切勿疊加補丁。  
  If verification fails, compare the disc ID and SHA-256. Rebuild from your clean original.

</details>

**[Android · 0.1.5 preview](Android.md)**  
Android 預覽版支援三種譯本。連線另需安裝 ARMSX2 及開啟 PINE，暫無手機語音。  
The Android preview accepts all three editions. Network testing requires a separate ARMSX2 installation with PINE. Mobile voice is unavailable. Android-to-desktop battles remain unverified.

## 三語版本及玩法 · Languages and play modes

| 功能 · Feature | 用法 · How to use it |
| --- | --- |
| 翻譯 · Translation | 香港繁中 **zh-HK** · 台灣繁中 **zh-TW** · English **EN** |
| 四人連線 · Desktop Mesh | 四人可各用自己的語言。同一私人網絡，房主分享邀請，另外三人加入。Use the same desktop release for all four players. Each player can choose their own translation. |
| 語音及再戰 · Voice and rematch | 按鍵發言、靜音。四人同意即可留房再戰。Use push-to-talk or mute. All four human players can vote to play again in the same room. |
| 離線秘技 · Offline cheats | 主選單或任務地圖等候操作時按 1P **SELECT**。Press **SELECT** on controller 1 at the main menu or while the mission map is idle. |

**離線秘技 · Offline cheats**  
離線版可選自己或全隊裝甲回滿、主武器及副武器補彈、無限推進力、敵機剩 1 HP、點數和街機續關倒數暫停。上下揀項目，左右調校，△ 全關，× 返回。請用獨立存檔。連線時秘技停用。

Use up/down to select and left/right to change a setting. Triangle clears all settings. Cross returns to the menu. Options include self or team armour refill, main and sub ammo, unlimited boost, enemies at 1 HP, mission points (9,999) and holding the arcade continue timer. Points can affect saves.

## 一人斷線，電腦接手 · Mesh CPU takeover

電腦版四人對戰開始後，如果一名玩家（包括房主）斷線，只要其餘三部電腦確認斷線座位及操作紀錄一致，Mesh 就會自動接手該機體，讓大家繼續打完這一局。毋須投票。再有一人斷線、同步失敗或逾時，對戰就會結束。電腦接手的對戰完結後，請重新開四人房。

If one player drops out during a desktop battle, even the host, **Mesh can finish the round as 2 vs 1 + CPU**. The three remaining computers automatically check which seat dropped and compare input histories. If they agree, Mesh generates the missing player's controls. A second disconnect, a mismatch or a timeout ends the battle. Start a new four-player room after a CPU finish.

This is a Mesh desktop feature. The patch alone cannot take over a seat. Android takeover has not been verified.

<a id="checksums"></a>

## 光碟核對 · Disc checks

檢查完整 ISO，並非 PCSX2 顯示的遊戲執行檔校驗值。  
These checksums cover the whole ISO. The CRC shown by PCSX2 covers the game executable.

| ISO | PCSX2 CRC | ISO CRC-32 | SHA-256 |
| --- | --- | --- | --- |
| 日版原碟 · Original | — | C4CA92F0 | `c68668fc767d56c94a28dca4ca42f3359cd5d22a11b304e97bb27119ad6c0727` |
| `DX-zh-HK-v6.iso` | 992272CA | 9179D7D6 | `2edd81263fc2fa52f7866bc79e318120eea155acc6fd28c0dcc1e867e6dac5e5` |
| `DX-zh-TW-v6.iso` | 1918484F | B07B8456 | `f26b5b1100df10ecb8efb73a9403979040448841306eb3875406624258caa861` |
| `DX-en-v2.iso` | 72FD42FF | 3C9FF641 | `7bfc61d72a1c5d3961b6a9b815d50219bf06b33c336387d529f919b40d6a7667` |

## 台灣繁中 · 快速開始

使用自己的日版 ISO 建立譯本，單機與連線共用同一個檔案。單機在主選單或任務地圖待命時按 1P SELECT 開啟密技。連線與再戰會自動停用密技。四台電腦連上同一個私人區域網路，選「四人直連 P2P」，由一位玩家分享完整邀請。其他三人貼上後按「測速加入」。四人都同意即可留在房間再戰。若電腦接手打完本局，請重新開房。

## 日本語 · クイックガイド

日本版の原盤から翻訳版を作成してください。オフラインではメインメニューで 1P の SELECT を押すと練習機能が使えます。同じ ISO で対戦でき、再戦時も練習機能は自動で無効になります。対戦には同じ LAN 上の PC 4 台と各自の PCSX2 2.8.2、BIOS が必要です。1 人が部屋を作り、招待を残りの 3 人に送ります。各自のゲーム言語は異なっていても構いません。対戦中は練習機能が無効になります。

## 測試範圍 · Compatibility

今次已核對三個版本嘅補丁、譯本匯入同連線秘技鎖定。未有再做四人實戰或手提機實機測試。  
This release passed patching, import and automated match and rematch cheat checks in all three languages. No new four-player session or physical handheld test was run.

早前版本已用四部 Linux ARM64 虛擬機，以香港繁中、台灣繁中同英文混合連線，完成一場 PCSX2 對戰同一次留房再戰，並逐幀核對秘技鎖定狀態。  
In a previous release, four Linux ARM64 virtual machines completed a mixed-language PCSX2 match and a same-room rematch. Each player’s built-in cheat lock was checked every frame. This test covered one setup. Physical handhelds, cross-platform matches, voice and disconnect recovery were outside this run.

**[支持我們 · Support CC Dev Project](https://ko-fi.com/ccdevprj)**

鍾意《DX》嘅翻譯？歡迎留低少少心意，請我哋飲杯咖啡，或者請貓貓食零食。多謝你支持翻譯校對同四人連線測試！贊助全屬自願，補丁同 Mesh 都可以免費使用。

Enjoying the DX translation? Leave a tip, buy us a coffee or treat the cats. Your support helps us review translations and test four-player matches. The patches and Mesh are free for everyone.

[![Leave a tip, buy us a coffee or treat the cats on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ccdevprj)

**© 2026 CC Dev Project**　·　[CC Dev Project Noncommercial License 1.0](LICENSE.md)　·　[ccdevprj@gmail.com](mailto:ccdevprj@gmail.com)

歡迎免費分享、建立分支及翻譯。請保留署名、授權及第三方聲明，列明改動，清楚標示非官方版本。禁止商業銷售授權涵蓋的全部或任何部分。

You may share, fork and translate the covered material free of charge under the same terms. Credit CC Dev Project, retain the license and third-party notices, describe changes and label unofficial versions. **Commercial sale of any covered part is prohibited.** Independent fan project. The game, trademarks, fonts, emulator and third-party components remain subject to their owners’ rights and separate licenses.
