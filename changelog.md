## 📦 Version 2.7.1

- Now supports Minecraft 26.4.1


## 📦 Version 2.7.1

### ⚙️ Updated
- Updated config registration for compatibility with **NeoForge 26.3.0.37-beta**.
- Requires NeoForge **26.3.0.37-beta or newer**.


## 📦 Version 2.7.0

- Now available for Minecraft 26.3.


## 📦 Version 2.7.0

### ⚙️ Updated
- Configuration now uses **server settings**, synchronized to connected clients running the mod.
- Settings can now be overridden for each world using its `serverconfig` folder.
- Renamed the config file from `enchantonce-common.toml` to `enchantonce-server.toml`.
  - To preserve existing settings, copy the old file to the new name in the `config` folder with the game/server stopped.
  - If the new file already exists, merge your settings into it instead. The old common config is no longer loaded.


## 📦 Version 2.6.2

### ⚙️ Updated
- Updated mod metadata for NeoForge **26.2.0.50-beta and newer**:
  - Replaced the deprecated `logoFile` property with `iconFile` and `bannerFile`.
  - Moved the license URL to the new `licenseURL` property.


## 📦 Version 2.6.1

### ✨ New
- Added an in-game config screen accessible via **Mods → EnchantOnce → Config**.


## 📦 Version 2.6.0

- Now supports Minecraft 26.2

### ✨ New
- The **Too Expensive** anvil limitation is now also removed for enchanting operations (previously, only repairs with materials were affected).
- Can be changed in config.


## 📦 Version 2.5.2

### 🐞 Fixed
- **Wind Burst 🔒** marker is no longer added to the result when the `preventIncreaseEnchantmentLevel` config option is disabled.


## 📦 Version 2.5.1

### 📝 Changes
- Anvil XP cost calculation is now closer to vanilla behavior.
  - Enchantments incompatible with the target item no longer increase XP cost.
  - Custom names on input items no longer increase XP cost.


## 📦 Version 2.5.0

### ✨ New
- Added a config option to keep gear items when moving enchantments to a book (disabled by default).
- **Warped Fungus on a Stick** and **Carrot on a Stick** can now be repaired with **String** using the fixed repair cost mechanics.


## 📦 Version 2.4.2

### 📝 Changes
- Updated mod metadata (home URL and description).
- No gameplay changes.


## 📦 Version 2.4.1

- Now supports Minecraft 26.1.1

### ✨ New (testing)
- Added console commands for testing:
  - `dayLock [night|cancel]` — set clear weather, set time (day or night), and freeze the weather & day/night cycle.
  - `xp500 [level]` — set player experience to 500 levels by default.
  
### 📝 Changes
- Updated *license* link in mod metadata.
- Simplified and clarified license text.


## 📦 Version 2.4.0

### ✨ New
- Added configurable system to enable or disable individual mod features:
  - `allowBookCopying` – allow creating copies of enchanted books
  - `allowGearCopying` – allow copying enchantments directly between gear items
  - `allowMoveEnchantmentsToBook` – allow moving enchantments from gear to books
  - `allowDecreaseEnchantmentLevel` – allow decreasing enchantment level on books using flint
  - `allowFixedRepairCost` – enable fixed XP cost for repairing items with materials
  - `fixedRepairCost` – set XP cost (in levels) for material repairs when fixed repair cost is enabled
  - `preventIncreaseEnchantmentLevel` – prevent combining items from increasing enchantment levels beyond original values
  - `allowNonstandardRepairs` – allow repairing normally non-repairable items with materials (Trident, Shears etc.)
  - `moveEnchantmentsToBookCost` – XP cost (in levels) for moving enchantments from gear to books
  - `gearCopyingCost` – XP cost (in levels) for copying enchantments between gear
  - `maxBookCopies` – maximum number of copies allowed per enchanted book copy operation

- Replaced the `damageMainHandGear` console command with the following new commands:
  - `damageMainHand [half | <damageValue>]` – set damage of main-hand item
  - `damageArmor [half | <damageValue>]` – set damage of worn armor
  - `repairMainHand [half | <durabilityValue>]` – set durability of main-hand item
  - `repairArmor [half | <durabilityValue>]` – set durability of worn armor
  - `hp [<hpValue>]` – set player health
  - `food [<foodLevel>]` – set hunger level (resets saturation)
  - `enchantMax [all | basic | clear]` – apply max compatible enchantments to main-hand item
  - `enchantArmorMax [all | basic | clear]` – apply max compatible enchantments to worn armor

### 🐞 Fixed
- Fixed client-server synchronization issue where XP cost sometimes displayed incorrectly


## 📦 Version 2.3.2

### 🐞 Fixed
- History weight (the accumulated "prior work" of a gear or book, affecting XP cost for anvil operations) is now copied to the result when copying books or gear.
- The only case when the history is cleared is moving enchantments to a book.


## 📦 Version 2.3.1

### 🐞 Fixed
- XP cost for combining enchantments now correctly accounts for existing enchantments and prior work, matching Vanilla behavior.


## 📦 Version 2.3.0

### 📝 Improvements
- The XP cost calculation algorithm for combining items and books has been adjusted.
  - It now accounts for cases where vanilla increases an enchantment level but the mod intentionally does not.
  - In all other cases, the XP cost matches vanilla or differs only negligibly.
  - **Wind Burst 🔒** enchantment no longer increases the XP cost.
- The *Wind Burst* enchantment level is now increased:
  - When combining a **Mace** with an **Enchanted Book**.
  - When combining two books and the right book does not contain the **Wind Burst 🔒** marker, regardless of whether the left one does.  
    In this case, the marker is moved to the result item.


## 📦 Version 2.2.1

### 📝 Improvements
- Book downgrading now removes the **Wind Burst 🔒 lock marker** if no *Wind Burst* enchantment remains on the book.


## 📦 Version 2.2.0

### 📝 Improvements
- Added a **controlled scaling exception** for the Wind Burst enchantment.
- Introduced an internal **Wind Burst 🔒 lock marker** to distinguish vanilla-origin books from duplicated ones.
- Wind Burst enchantment level can now increase **only when combining unmodified vanilla books**.
- Prevented Wind Burst level scaling on **duplicated, extracted, or modified enchanted books**.
- Ensured Wind Burst progression remains possible without reintroducing infinite scaling exploits.

### 🔒 Enchantment Safety & Exploit Prevention
- Duplicating an enchanted book with Wind Burst now applies the 🔒 lock to the original and all copies.
- Extracting Wind Burst from an item onto a book applies the 🔒 lock to the resulting book.
- The 🔒 lock is preserved during enchantment downgrading with Flint.
- The 🔒 lock exists **only on books** and is never transferred to items.

### ⚙️ Technical Changes
- Vanilla enchantment combination logic selectively restored **only for Wind Burst** under strict conditions.
- Enchantment scaling rules updated to support Wind Burst’s unique vanilla generation mechanics.


## 📦 Version 2.1.0

### 🐞 Fixed
- Fixed a bug where an existing enchantment with a higher level was ignored and didn't influence the resulting item.

### 📝 Improvements
- Now multiple **flints** can be consumed at once.


## 📦 Version 2.0.2

### 🐞 Fixed
- Fixed a bug in *Survival Mode* where incompatible enchantments could be combined on a single item under certain conditions (e.g. *Silk Touch* and *Fortune*).


## 📦 Version 2.0.1

### 🐞 Fixed
- Fixed a bug where combining two items with the same enchantment level increased the resulting enchantment level.


## 📦 Version 2.0.0

### ✨ New
- **Flint** can now downgrade *enchanted books* by decreasing the level of their enchantments by 1.
    - Enchantments at their minimum level are removed.
    - *Curse* enchantments are preserved.
- A vanilla behavior has been overridden: when combining two items with the same enchantment level, the resulting enchantment level no longer increases. This change is intentional to preserve balance and prevent enchantment scaling (see the description for details).


## 📦 Version 1.1.2
- Code optimizations related to `damageMainHandGear` command.
- No impact on gameplay.


## 📦 Version 1.1.1

### 📝 Improvements
- Allow consuming the required number of repair materials in a single operation.
- Added `damageMainHandGear` console command.

### 🐞 Fixed
- Undamaged staff can no longer be "repaired" or consume resources.
- Number of consumed materials is calculated correctly now. **Trident** now consumes up to **4** items to be completely repaired.
- Mod was split into two separate versions due to incompatibilities between Minecraft *1.21.5–1.21.8* and *1.21.9–1.21.11*.


## 📦 Version 1.0.5

### 🐞 Fixed
- Fixed an anvil bug where **all books in the right slot** were consumed when copying enchantments from an enchanted book. Now only the necessary number of books (up to 4) is used.
- Fixed a similar issue when **transferring enchantments from a tool or armor to a book**: previously all books were consumed, now only one is used as intended.


## 📦 Version 1.0.4
- Promoted from beta to stable release

## 📦 Version 1.0.0-beta
- Initial publishing
