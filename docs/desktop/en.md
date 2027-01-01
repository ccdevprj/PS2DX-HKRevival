# DX Mesh on desktop · Your first match

[繁體中文（香港）](README.md) · [繁體中文（台灣）](zh-TW.md) · **English**　|　[DX project](../../README.md) · [Android / RG477M](../android/en.md)

**First game with a friend?** Have the Mac host **1 vs 1** and leave both sides on **Auto**. Use **LAN** on the same home network, or **Internet Battle** if the handheld is on a separate 5G connection. Each player needs their own copy of DX. Only Mesh and the emulator need to run.

> [!IMPORTANT]
> **Standalone desktop preview** · HK v8 · TW v6 · EN v2  
> [Download the Mac 1.1.15 and Android 0.1.18 preview apps](https://github.com/ccdevprj/PS2DX-HKRevival/releases/tag/v1.1.15-preview). Update both devices for Internet play, two-player rooms or handheld-to-Mac battles.
>
> [Public release v1.0-r7](https://github.com/ccdevprj/PS2DX-HKRevival/releases/tag/v1.0-r7) uses **HK v6 · TW v6 · EN v2** and supports four computers on a trusted LAN with room voice. The Mac walkthrough shows a different interface.

**Already set up?** [Join over the Internet](#internet) · [Play on the same Wi-Fi](#lan) · [Troubleshooting](#help)

## 1 · Prepare your computer

Use the matching standalone package if available for your system. Check the package checksum against the release notes if provided. Extract the whole folder, keeping any included patches with the app. **This preview walkthrough covers Mac and Android.** The Windows and Linux rows list system requirements only. The public v1.0-r7 packages for those platforms lack these new features. Wait for a matching standalone release before joining this preview.

| Computer | Open Mesh | Select your separate PCSX2 2.8.2 installation |
|---|---|---|
| Apple silicon Mac, macOS 12 or later | **DX Mesh.app** | Choose the PCSX2 **.app** in Applications. An Intel build needs Rosetta. |
| Windows x64 | **DXMesh.exe** with WebView2 Runtime | Choose **pcsx2-qt.exe** inside the full PCSX2 folder. |
| Linux desktop x64 or experimental ARM64 | **dxmesh** with GTK 3 and WebKitGTK 4.1 or 4.0 with Web Audio | Choose a compatible **pcsx2-qt** or PCSX2 AppImage. Allow execution in file properties. |

1. Prepare an ISO from your own Japanese DX disc **SLPM-65076 v1.02**, your own **4 MiB PS2 BIOS** and about **5 GB free** per translation. Keep the files private.
2. Connect your controller. In a separate, non-portable PCSX2 2.8.2 installation, set up your BIOS and try starting the game offline. Close PCSX2 after the check.
3. Open **DX Mesh**. Choose **Interface language** at the top. In **Local setup**, use **Browse** for the **DX ISO**, **PS2 BIOS** and **PCSX2** fields.

   ![Mac preview showing the DX ISO, PS2 BIOS and PCSX2 choices](dx-desktop-local.png)

4. For an original ISO, choose **Patch language**. Mesh checks the files and applies the patch locally. A compatible translated ISO keeps its language. To switch translations, select your original ISO again.
5. **Spoken language** and **Room language** tell friends what you speak. Players can use different game languages. Choose **Any language** to welcome everyone.

Mesh starts PCSX2 with a temporary match profile and sets up the local emulator connection automatically. Your usual PCSX2 mappings may differ. Game sound is muted and memory cards are disabled in this profile. Leave PCSX2 closed until Mesh starts it. Keep the first controller on Player 1 even if Mesh gives you 3P.

## 2 · Choose sides and a format

Each player chooses **My side** before hosting or joining. Pick **Federation**, **Zeon** or **Auto**. In a two-player room, Auto puts you on opposite sides. If a side is full, choose Auto and join again.

Only the host sets **Format when hosting**. Guests inherit the choice.

| Host chooses | Who plays | Ready count |
|---|---|---|
| **1 vs 1** | Two humans, no partners | 2/2 |
| **One CPU ally each** | Two humans, each with one CPU partner | 2/2 |
| **Four players** | Four humans, two per team | 4/4 |

## 3 · Meet in the same room

<a id="lan"></a>
### On the same home network

1. Both players select **LAN** and choose the address of the active Wi-Fi or Ethernet connection under **Network interface**.
2. The host selects **Create private room** → **Copy invitation** and sends it privately.
3. Guests paste the full invitation into **Friend’s invitation** and click **Test and join**. For a **Public room**, refresh the list on the same LAN and join from there.

<a id="internet"></a>
### On different networks, including 5G

![Mac Internet Battle, showing Auto and Four players selected](dx-desktop-modes.png)

*The screenshot shows Four players. For two people, click the middle option for 1 vs 1, or the right option for one CPU partner each.*

1. Select **Internet Battle**. On Mac, **5G Direct** automatically requests a temporary UDP port on the router when hosting or joining, and requests removal on leaving. You can turn this off in **Advanced network settings**. Leave the manual address blank.
2. **Host** · Choose **Friends room · 30 min** → **First time · Copy pairing link**. Send the full link privately to each friend. The first time only needs this link.
3. **Guest** · Paste the link into **Friend’s invitation** and click **Join**. On Android, use **Join a friend** → **Join**. A speed test alone leaves the seat empty.
4. **Only if the guest sees a countdown** · Send the **16-character reply** back to the host immediately and keep the joining screen open. The host types or pastes it into the waiting room’s reply field. Either case works, dashes appear automatically and O counts as zero. Entry starts the connection automatically.
5. **Check both rosters**. A cleared reply field means the code was accepted. Look for the same players at **2/2** or **4/4**. Mesh tests the connection and starts the emulators. Skip the original game’s network service.

> Keep links and codes between trusted friends. They can reveal your IP address. Leave Mesh running on both devices. Internet play depends on a direct peer connection, which some routers and mobile carriers block.

## 4 · Select your machine and fight

In two-player rooms, the humans occupy **1P and 3P**. Pick your unit at your assigned seat. Ignore the Start prompts for 2P and 4P.

*This HK v8 capture shows the Mac player in the 3P seat.*

![Two-player selection. The Mac player occupies 3P on the Zeon side.](DX-zh-HK-v8-selection.png)

| Action | PS2 control | Keyboard |
|---|---|---|
| Move | D-pad or left stick | Arrows |
| Confirm / change target | ○ | L |
| Back / jump or boost | × | K |
| Main weapon | □ | J |
| Melee | △ | I |
| Secondary weapon | R1 | E |
| Team signal | L1 | Q |
| Start / Select | Start / Select | Enter / Backspace |

Press **Q** on the keyboard or **L1** on the controller to greet your teammate or report your unit’s condition. The blue banner here reports heavy damage.

![The HK v8 damage message on Mac](DX-zh-HK-v8-signal.png)

Weapons vary by unit. Mesh disables practice options and cheats during network play. Keep the emulator running at normal speed. Pausing, changing settings or loading a save state during battle can break synchronization.

## 5 · Talk and play another round

- **Desktop voice is optional.** Choose **Join voice** and allow microphone access, or **Listen only**. Use **Mute** as needed. With **Push to talk**, hold **V** in Mesh or **V / R3** during play. The Android preview has no voice chat.
- **Room** reaches listeners in the Room channel. For a private team conversation in a four-human room, both teammates choose **Team only**. Wait for **2/2** in the voice panel before talking. Switching back to Room mutes your microphone. Unmute when ready. Two-person rooms have no human teammate.
- **All desktop** · After a normal finish, if **Play again** appears, everyone should select it within two minutes. Stay in the room to keep voice connected.
- **With Android** · Return to Mesh and create a new room after each battle. In the same 30-minute Internet session, keep both apps open. The same host chooses **Next friends room** and sends the new **10-character code** to paired friends. Enter it in the invitation field in either case and click **Join**. Pair again with the full link after expiry, an app restart or a change of host or network.

<a id="help"></a>
## If you get stuck

| Symptom | Try this |
|---|---|
| The ISO fails verification | Select the full-size ISO. Files starting with `._` contain Mac metadata. Check the disc version. For an older translation, select the clean Japanese ISO and patch it again. |
| PCSX2 does not start | Close other PCSX2 copies. Recheck the non-portable 2.8.2 installation, BIOS file and full room count. |
| No LAN rooms appear | Check that both devices are on the same local network and guest Wi-Fi is not isolating them. Use a private invitation if the room list stays empty. |
| The connection test fails | Stop large downloads, improve the Wi-Fi signal or use Ethernet. A room can fill before the connection passes the test. |
| Two friends are stuck at 2/4 | The host selected four humans. Recreate the room in a two-human format. |
| A reply is rejected or the room stays at 1/2 | Correct the reply in the same room. If the 85-second timer expires, join again for a fresh reply. Repeated timeouts call for a different network or LAN on the same Wi-Fi. |
| Only shooting works | Update both players to matching preview apps. Check **J**, **I**, **K** and **E** in battle. On the handheld, check the PS2 buttons in ARMSX2. |
| One pilot drops out of a four-player battle | A CPU can finish for that pilot if the remaining three stay synchronized. Another loss or disagreement ends the match. Start a fresh room afterward. |

When reporting a problem, include the platform, app version, translation version and last action. Hide all codes, player IDs, network addresses and personal file paths in screenshots.

**© 2026 CC Dev Project** · [Noncommercial License 1.0](../../LICENSE.md)
