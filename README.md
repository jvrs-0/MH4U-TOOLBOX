# 🧰 MH4U Toolbox

🌐 **English** · [Bahasa Indonesia](README.id.md)

🔗 **Open the editor:** [https://jvrs-0.github.io/mh4u-toolbox/](https://jvrs-0.github.io/MH4U-TOOLBOX/)

An **unofficial** save editor and database for **Monster Hunter 4 Ultimate** (3DS), in a single HTML page. 🔒 Everything runs in your browser: your save file is never uploaded anywhere.

> ⚠️ **v2.0.0 Beta.** Not every feature has been fully tested. **Always back up your save before overwriting it.**

## 📦 What's inside

The toolbox has four tabs: **Save Editor**, **Copy Save**, **Database**, and **Notes**.

### 💾 Save Editor

- 👤 Hunter profile: name, Zenny (with a max Zenny button), Hunter Rank, and HR Points
- 📦 Item Box: search items, add or edit items, set to 99 per category, merge duplicate items, and presets (Starter kit, all Jewels, all Ammo)
- 🎒 Item Pouches 1-3 and Gunner Pouch: fill or edit slots, presets, and empty the pouch
- 🗑️ Bulk delete: empty the pouches, Item Box, Equipment Box, or everything
- ⚔️ Equipment Box: add or replace weapons, armor and talismans, set jewel slots, plus ready-to-use collections of armor sets, weapons and talismans
- 🐱 Palico editor: change the name and EXP of 56 Palicos, equip gear sets, and copy a Palico from the sample collection
- 🛡️ Currently equipped gear (active loadout)
- 📜 Guild Quest editor (WIP)
- ↩️ Undo the last change, or reset all changes

### 🔁 Copy Save

Copies data from one MH4U save file to another, with a summary shown before copying.

- 🧩 Parts you can copy: profile info, Item Box, Equipment Box, Palicos, and pouches
- ➕ **Merge** mode (adds to the destination without deleting what is there) or **Replace** mode (overwrites the whole section in the destination)
- 💽 A backup button for the destination file

### 📚 Database

Game data you can open **without a save file**: Monsters, Weapons, Armor, Quests, Items, Combining, Locations, Decorations, Skills, and Wyporium Trade.

### 🌐 Language

There is a button to switch between Indonesian and English.

## 🚀 How to use

> The button names below are translated from the Indonesian interface, so they may read slightly differently when the app's language is set to English.

1. 💾 Back up your original save file (`user1`, `user2`, or `user3`).
2. 📂 Open the page, pick the save file, then tap **Download original backup**.
3. ✏️ Make your changes, then tap **Apply changes** if needed.
4. ✅ Tap **Save & download file**, rename the file back to its original name if the browser changed it, then overwrite the original save.

🔐 The page checks the save's checksum before and after editing. If verification fails, the file is not downloaded.

## 📝 Notes

- 📄 Use the `userX` file, not the `system` file.
- 📁 If you move a single `userX` file to another folder on a 3DS, copy the other files too (including `system`), otherwise the character or settings may be lost.
- ⚠️ Unknown item IDs, extreme values, or edits to weapons that are not relics can produce invalid items. Change things bit by bit and test in the game.
- 🔤 Item and equipment names come from community lists, and some may be wrong.
- 🎮 This toolbox is only for Monster Hunter 4 Ultimate, not for other Monster Hunter games.

## 🙏 Credits

This project uses information and data from open-source projects. The full license texts are in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

- 🛠️ **mh4edit** by Rokumaehn (MIT): save format, equipment icons, name lists. https://github.com/Rokumaehn/mh4edit
- 🗃️ **MH4U Database** by Gathering Hall Studios / DavianCorp (MIT): skill data, item stack limits, and everything in the Database tab. https://github.com/gatheringhallstudios/MonsterHunter4UDatabase

🏷️ Monster Hunter and all related names, images and icons belong to Capcom. This is an unofficial fan project and is not affiliated with Capcom.

✍️ Made by Jvrs._

## ⚖️ License

MIT, see [LICENSE](LICENSE). Third-party components keep their own licenses, see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
