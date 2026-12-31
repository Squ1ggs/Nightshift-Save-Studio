<p align="center">
  <img src="images/header.png" alt="Nightshift Save Studio" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Squ1ggs/Nightshift-Save-Studio/releases/latest"><img src="https://img.shields.io/github/v/release/Squ1ggs/Nightshift-Save-Studio?label=download&color=2af0dc&style=for-the-badge" alt="Download"></a>
  <img src="https://img.shields.io/badge/Cyberpunk%202077-2.x%20saves-ff40a0?style=for-the-badge" alt="Cyberpunk 2077 2.x">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0b1220?style=for-the-badge" alt="Windows 10 / 11">
  <a href="https://discord.gg/snUvB3jcd2"><img src="https://img.shields.io/badge/Discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
</p>

**Nightshift Save Studio** is a save editor for Cyberpunk 2077 that works with **Steam, GOG and Epic (Windows PC) and Xbox** saves.
**New in 1.0.4 • Xbox cloud saves.** Open your Xbox save on Windows, edit V and upload a separate manual save straight to the cloud. Let your console sync and pick the new slot in **Load Game**.

[Download Nightshift](https://github.com/Squ1ggs/Nightshift-Save-Studio/releases/latest) · [Xbox cloud walkthrough](#xbox-cloud-saves)

---

## ✨ What it can do

| | |
|---|---|
| 🧬 **Character** | Attributes, level, street cred, skill trees, unspent points, lifepath, perk ranks |
| 💪 **Capacity & bonuses** | Carry weight, cyberware capacity, health, stamina, armor, RAM, crit chance / damage, movement speed |
| 🎒 **Inventory** | Money, ammo, components, any of ~10,800 items from the game's own item database, delete, stash ↔ backpack, duplicate, equip |
| 🔫 **Weapons** | Tier 1 → 5++, fit or remove mods, scopes and muzzles, stat bonuses, one-click **Max all weapons** |
| ⭐ **Iconic weapons** | Add any of 116 iconics, including Boar Carver, at your level, Tier 1 or Tier 5++ |
| 🚗 **World** | Every garage vehicle, fast travel points, quest-fact shortcuts (romance, Johnny), position, game clock, recipes, wardrobe |
| 🎨 **Appearance** | Voice, body type, appearance presets (export / import), cyber-arm look fix |
| 🔁 **Moving saves** | Xbox → Steam / PC and back, a copy for games without Phantom Liberty, full save-folder backups |
| 🏷️ **Load-menu message** | On Review, set the bottom caption stamped on the save's load-menu picture |

One-click bundles: **Give everything**, **Give basics**, **Max attributes & skills**, **Unlock all vehicles**.

## 📸 Screenshots

<p align="center">
  <img src="images/overview.png" alt="Overview with quick actions" width="49%">
  <img src="images/weapons.png" alt="Weapons: tiers, mods and scopes" width="49%">
</p>
<p align="center">
  <img src="images/inventory.png" alt="Inventory" width="49%">
  <img src="images/classic.png" alt="Classic layout" width="49%">
</p>

The app opens in the new layout (step tracker, save thumbnails, section badges). Prefer something simpler? The **classic** layout is one click away.

## ⬇️ Download & install

1. Grab **`NightshiftSaveStudio-1.0.4-portable.zip`** from the [latest release](https://github.com/Squ1ggs/Nightshift-Save-Studio/releases/latest).
2. Extract it anywhere (your Documents folder is fine) and run **`NightshiftSaveStudio.exe`** inside the `NightshiftSaveStudio` folder.
3. The Windows build is unsigned. Download it from this repository and check the release file’s SHA-256 digest if Windows prompts you.

To update, extract a newer release over the same folder — your exports, backups and settings stay. **1.0.4** edits Cyberpunk 2077 **2.5 and 2.51** saves.

## 🚀 Quick start

1. **Close the game** and give cloud sync a moment.
2. **Pick a save** on the left and click **Open save**. The app works on a copy.
3. **Edit** — quick actions on the Overview, or any section. Nothing is written yet; changes are staged.
4. **Review** your changes, undo what you don't want (Ctrl+Z), set the **bottom message on load picture**, then **Save edited copy** (Ctrl+S).
5. **Install** it: as a new Steam / PC save, over an existing one (backed up first), or into an Xbox slot.
6. Load it in game — look for your caption on the save picture.

### Xbox cloud saves

1. Let Cyberpunk finish syncing. Quit the game on PC and Xbox and remove it from Quick Resume.
2. Sign into the Xbox app on Windows with the account you play on. In Nightshift, select **Xbox cloud** and double-click the slot you want to edit.
3. Make your changes and select **Save edited copy**. Choose **Upload as new save** to keep your original, or **Replace original** to update that slot after a backup.
4. Launch Cyberpunk on Xbox, let it sync and choose **Load Game**.

To recover a previous version, go to **Xbox cloud → Local backups** on the same Windows account. Select a backup by slot and date, then choose **Restore as new save**. Your current slot stays in place.

### Local Xbox saves on Windows

For a local Xbox installation, create a manual slot in the game first, quit and let it sync. Choose **Install → Xbox** and select that slot. Nightshift backs up the local Xbox profile first.

## 🛡️ Safe by design

- Edits start on a working copy. Replacing a cloud slot requires confirmation.
- Every export is re-read and compared byte for byte with what was intended before it's published.
- Installs back up first — PC slots into their `old\` folder, local Xbox profiles into `Backups\`.
- Only save format **277** with game build **2500** (2.5) or **2510** (2.51) can be edited. Other versions are shown, but editing is blocked.

## ✅ Tested in game

Confirmed by loading edited saves on **Steam and Xbox**: capacity and character bonuses (up to 999,999 carry weight), weapon tiers,
mods and scopes, stat bonuses, Max all weapons, inventory moves and equip, perks, position and clock, fast travel, Give everything,
Xbox → Steam conversion and the load-menu label. Steam → Xbox conversion hasn't been confirmed in game yet.

## ❓ FAQ

**Will this break my save?** Use **Upload as new save** to keep your original cloud slot. Still, keep your own backups — quest facts
and some catalog items can do odd things if you go wild.

**Does it work with mods?** It edits standard save data. Saves that depend on mods should be fine, but the app can't know what a mod expects.

**Why is my save "unsupported"?** It's from an older (or newer) game version. Load it in the current game and save again.

**Something went wrong.** Errors are written to `ui-error.log` next to the EXE — bring it along when you ask for help.

## 💬 Support

Questions, bugs or ideas? Leave a comment on the mod's **Nexus Mods** page, or come say hi on **Discord**:
**[discord.gg/snUvB3jcd2](https://discord.gg/snUvB3jcd2)**

<p align="center"><img src="images/discord-qr.png" alt="Discord QR code" width="180"></p>

When reporting a problem, mention your platform (Steam / GOG / Epic or Xbox), what you changed, and attach `ui-error.log` if there is one.

## 📄 License

© 2026 Squ1ggs. **All rights reserved.** You're welcome to download the app and use it on your own saves. Please don't copy, modify,
re-upload or reuse its code or data without permission — see [LICENSE](LICENSE). Bundled third-party components keep their own
licenses (listed in `THIRD_PARTY_NOTICES.md` inside the download).

<sub>Cyberpunk 2077 is a trademark of CD PROJEKT S.A. This project is not affiliated with or endorsed by CD PROJEKT.</sub>
