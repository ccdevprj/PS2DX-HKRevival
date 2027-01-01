# Play Gundam DX on Android with a friend

[繁體中文（香港）](README.md) · [繁體中文（台灣）](zh-TW.md) · **English**　|　[DX project](../../README.md) · [Desktop setup](../desktop/en.md)

**ARMSX2 runs the game. DX Mesh connects the players.** Set up both apps once. After that, start each online match in Mesh and let it open ARMSX2. Each player uses one device. You can play over Wi-Fi without a USB cable or a computer attached to the Android device.

> [!IMPORTANT]
> **Preview guide** · DX Mesh for Android and Mac · HK v8 · TW v6 · EN v2  
> [Download the Mac 1.1.15 and Android 0.1.18 preview apps](https://github.com/ccdevprj/PS2DX-HKRevival/releases/tag/v1.1.15-preview). Update both devices for Internet play, two-player rooms or handheld-to-Mac battles.
>
> These steps describe a test build. [Public release v1.0-r7](https://github.com/ccdevprj/PS2DX-HKRevival/releases/tag/v1.0-r7) covers four-player LAN play with Android 0.1.5 and **HK v6 · TW v6 · EN v2**. If you have that release, use [its Android guide](../../Android.md).

**Already set up?** [Join over the Internet](#internet) · [Play on the same Wi-Fi](#lan) · [Troubleshooting](#help)

## 1 · Prepare your Android device

- Use a compatible **ARM64 Android phone, tablet or handheld**. The example uses **ARMSX2 3.1**, Android 13+ ARM64 build (`a13-armv8.2-sdk33`), and the separate **DX Mesh** Android ARM64 app. The Mesh screenshots use the Hong Kong interface. AetherSX2 can stay installed for offline play. It cannot run these Mesh battles.
- Copy your own **PS2 BIOS** and **Japanese DX disc backup** to separate folders on the Android device. Use **SLPM-65076 v1.02** or an exact supported translation. Keep at least **5 GB free in internal storage** after copying. The project provides neither the game nor a BIOS.
- Obtain ARMSX2 from its developer. Use the matching DX Mesh package and verify its checksum against the release notes. Open each APK from Files. If Android asks, allow that file manager to install the packages, then turn the permission back off. Choose **Update** if Mesh is already installed. Uninstalling can erase the imported game and player profile.

## 2 · Set up ARMSX2 once

1. Open **ARMSX2**. In the setup wizard, choose a writable data folder. Tap **Pick BIOS Folder**, select the folder with your own BIOS and allow access. Wait for the scan. Choose the BIOS and tap **Use Selected BIOS**. Already set up? Use **BIOS Location** in the menu if you need to change it.
2. If you want to test offline, select the game folder at **Pick ROMs Folder**. Keep the initial graphics settings and tap **Apply & Finish**. Check that DX starts, then close the game before joining a room.
3. In **All Settings → Search settings**, enter `PINE`. Open **PINE (Remote Control)** and turn on **Enable PINE**. Mesh connects to port **28011** on this same device. Keep the default port. **Skip the adb command shown below.** No computer, USB debugging or router forwarding is needed for PINE. Turn PINE off after play if you no longer need it.

![PINE enabled in ARMSX2 on the Android device](dx-android-pine.png)

4. Use the built-in controls or connect a gamepad. Open **All Settings → Controls → Controller Preview**. Press the D-pad, face buttons and shoulders one at a time. Each should light up separately. Keep the Android device on **Player 1**, even if Mesh assigns you to 3P. For a missing input, find that PS2 button in controller mapping, tap **Bind** and press the physical key you want. Global changes affect other games.

![Use Controller Preview in the Controls tab to check each input](dx-android-controls.png)

<details>
<summary>See an example button mapping</summary>

![The four PS2 face buttons mapped to separate Android buttons](dx-android-pad.png)

Android button names can differ from the letters printed on your controller. Use the preview to identify each key.

</details>

## 3 · Import DX in Mesh

1. Open **DX Mesh**. Set **Interface language** at the top. This changes the app menus. Choose the game text separately in **01 Game language**.
2. Select the option for your file, then tap **Import ISO**.

| Your file | Option |
| --- | --- |
| Clean Japanese ISO | Choose the translation you want. Mesh applies it during import. |
| Matching translated ISO, such as `DX-zh-HK-v8.iso` | Choose **Already patched**. Keep the original file unchanged. |

![The HK v8 reimport prompt, Game language and Import ISO in Android Mesh](dx-android-iso.png)

3. Wait for **Verified** and check the edition next to **SLPM-65076**. Skip the import only if your edition matches. **Upgrading from an older HK edition?** Import the clean Japanese ISO with HK v8 selected or use a verified HK v8 file. Updating Mesh keeps your player ID. Each player may use a different supported language.
4. Scroll to **02 Battle room → My side**. For a first match, use **Auto** on both devices to play on opposite sides. To choose a side yourself, select **Earth Federation** or **Zeon** and leave the other device on **Auto**. Only the host sets **Format when hosting**. Pick **1 vs 1** for two people, **One CPU ally each** for two people with partners, or **Four players** for four people.

The screenshot shows **Four players**. For a duel the host must change this to **Two players · 1 vs 1**. Guests can leave the dropdown alone.

![Choose a side and, if hosting, a match format](dx-android-internet.png)

<a id="internet"></a>
## 4A · Play on different networks, including a 5G hotspot

**First match with a Mac?** Connect the Android device to the hotspot’s Wi-Fi and leave the Mac on its own network. Let the Mac host. On Android, scroll down to join a friend. You do not have to pick a 5G mode.

1. **Host on Mac** · In DX Mesh choose PCSX2, your BIOS and your ISO. Choose **Internet Battle**, a side and **1 vs 1**, then **Friends room · 30 min**. When the Mac hosts or joins, Mesh requests a temporary UDP port from the router and asks for its removal on exit. You can switch this off in **Advanced network settings**.
2. **Or host on Android** · Under **Host a room**, tap **Start a friends room · 30 min**. Only one person opens a room.
3. **Host** · Tap **First time · Copy pairing link**. Send the full link privately to each friend. The first room needs just this link. It grants access during this session. Keep the room open.
4. **Guest** · On Mac, paste the link into **Friend’s invitation** in **Internet Battle** and click **Join**. On Android, paste it into **Join a friend** and tap **Join**. If tapping the link already opened Mesh, check the field and tap **Join**. **Test** only checks connectivity and leaves the seat empty.

![The invite field, Test button and Join button](dx-android-join.png)

**If a countdown appears**, the guest scrolls to the top, taps **Copy reply code**, sends it privately to the host and stays on the waiting screen. The host enters the 16 characters in the **reply field** on the open room. Either case works. Dashes appear automatically and O counts as 0. Connection starts automatically. No extra approval is required. A cleared field only confirms submission. Check that both devices show the same players. If the 85 seconds expire, tap **Join** again for a fresh reply. If neither device gets a signal, try another network.

> Direct connections can reveal your IP address to other players. Keep pairing links, invitations, codes and screenshots of live rooms private. Only pair with people you trust.

<a id="lan"></a>
## 4B · Play on the same Wi-Fi

1. Connect everyone to the same trusted local network. Choose **LAN** on the Mac. On Android, scroll to **Local network · LAN**.
2. An Android host chooses **Host public** to let nearby players find the room. On Android, guests tap **Find rooms**, then the correct room. This fills the invitation and runs a test. Scroll back to **Join a friend** and tap **Join**.
3. For an unlisted room, choose **Host private** on Android or **Create private room → Copy invitation** on Mac. Send the full LAN invite privately. Guests paste it and choose **Join** on Android or **Test and join** on Mac. No Internet pairing code is needed.

## 5 · Launch and play

1. Look for **2/2** or **4/4**. Leave Mesh open while it checks the connection. Allow notifications if you want session updates. Mesh stays in the background when it opens ARMSX2. Leave it running.
2. Skip the game’s original network service. At unit selection, choose your machine and confirm with **○**. In a two-person match the players are **1P and 3P**. Ignore the prompts for 2P and 4P. Mesh handles the other slots.

*This HK v8 briefing shows one human and one CPU ally on each side.*

![One human and one CPU ally on each side at the mission briefing](DX-zh-HK-v8-briefing.png)

3. Test these PS2 buttons on the RX-78. Weapons vary by machine.

| PS2 button | Action |
| --- | --- |
| D-pad | Move |
| □ Square | Main weapon |
| △ Triangle | Beam saber |
| × Cross | Jump or boost |
| ○ Circle | Switch targets |
| R1 | Secondary weapon |
| L1 | Greet your teammate or report your own unit’s status. |

Here the Gundam has 75 armor left. **L1** sends a critical damage report. It does not give orders to CPU allies.

![The HK v8 damage message on the Android device](DX-zh-HK-v8-signal.png)

Mesh locks the built-in cheats during network battles. Keep the emulator at normal speed and avoid pausing, opening settings or loading a save state. This Android preview has no voice chat.

## 6 · Another round

End the battle and close the game. Return to Mesh, tap **Stop** if the previous session is still active and start a new room. Android cannot rematch in the same room yet.

- **Internet friends room** · Leave Mesh running on both devices. Within the same 30-minute session the host selects **Next friends room** on Mac or **New room for this group** on Android and shares the new **10-character code**. Enter it in **Join a friend** and tap **Join**. Use either case. The code changes for each room. You can skip **Save friend** for this method.
- **Pair again** if the session expired, either Mesh app restarted, or the host or host’s public address changed.
- **LAN** · Find the new room or use its new invitation.

Done playing? Stop the room. An Android host can also choose **End group pairing** to stop new friends rooms using this pairing.

<a id="help"></a>
## Troubleshooting

| What you see | What to check |
| --- | --- |
| ISO rejected or CDVD error | Choose the full `.iso` file. Ignore tiny Mac metadata files beginning with `._`. For an older translation, import the clean Japanese source and select the language again. |
| PINE not responding | Close the running game. Confirm **Enable PINE** and port **28011** in ARMSX2. Restart ARMSX2, then enter a new room through Mesh. |
| Room stays at 1/4 | Two players need a two-player room. Confirm the host’s choice and tap **Join** on the guest device. |
| Side full | Set **My side** to **Auto** and join again. |
| No reply before timeout | Keep the room open and check the four groups of characters. Try switching hosts or changing networks. Some routers and mobile carriers block direct connections. |
| No LAN rooms | Check both devices are on the same local network and can reach each other. Guest Wi-Fi may isolate devices. Try a private LAN invite. |
| Every attack fires the rifle | Update both Mesh apps together, start a fresh room and check each key in **Controller Preview**. |

**© 2026 CC Dev Project** · [Noncommercial License 1.0](../../LICENSE.md)
