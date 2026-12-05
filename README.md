# Amiibo Emulator

Version 1.5.

**Prebuilt FAP:** download `flipper_amiibo.fap` from [Releases](https://github.com/Soap-n-Cartridge/flipper_amiibo/releases) (latest: [v1.2](https://github.com/Soap-n-Cartridge/flipper_amiibo/releases/tag/v1.2)). Copy it to `apps/NFC/` on the SD card. Build it yourself with `ufbt` if you prefer. Match the FAP to official Flipper firmware (this build targets **1.5.1**).

This app is similar to the devices that are selling online for $30-50, except this is even better! Whether you want to backup your Amiibo collection and use them on the go, or download a complete set of Amiibos (use Google to find them), this app will ocme in handy! You can then generate random identifiers, so games like Ocarina of Time will allow unlimited loot drops. The "Amiibo Blast" option gives you a new Amiibo identifier sent to your game every couple seconds until you stop it. Then on your game controller, just activate the Amiibo option over and over, and watch the bombs, hearts, arrows, etc rain down around you!

This app saves Amiibos you already own, so you can use them again later on compatible Nintendo game software on various systems, such as Switch / Switch 2, 3DS, and Wii. You do not need a downloaded list of Amiibos. You do not need a key file to save and play your own.

1. Scan your real Amiibo.
2. Save a copy in Favorites.
3. Press Emulate and hold the Flipper on the game reader. The game sees that same Amiibo.

A downloaded library is optional. The app cannot include Nintendo's key file, or the specific Amiibo files. You add those yourself. A new ID needs that key. Without it, New UID and Auto UID cannot change the ID. Emulate still works. It uses the ID from your Amiibo.

The code was written with an AI coding assistant under my direction, and I tested it on my Flipper Zero (official firmware 1.5.1).

The shipped FAP is built with official `ufbt` for firmware **1.5.1** / API **88.2**. Custom firmware (Momentum, Xtreme, and similar) usually needs a matching rebuild. About and Help say this in plain language; there is no startup banner.

Open Help in the app for the short steps on the Flipper.

## Main menu

The main menu is a row of pictures. Left and Right move. OK opens one. Back returns to the pictures.

1. **Amiibo Database** is for Amiibo files you add yourself. You do not need this to use your own scans.
2. **Favorites** keeps copies of Amiibos you want to use again.
3. **Scan Amiibos** reads a real Amiibo.
4. **Amiibo Blast** lists the same Amiibos as Favorites. Blast sends a new ID for 1 second, pauses 2 seconds, and repeats. It does not save that ID. Back ends the run.
5. **Amiibo Playlist** runs a built-in list of dumps from the Amiibo Database folder. The MK8 preset unlocks all amiibo-gated Mii costumes in Mario Kart 8 Deluxe. Each dump stays on air until you press Next; Back ends the run; missing dumps stay on their slot as Missing dump; UIDs are unchanged.
6. **Settings** shows the app version, Auto UID, whether the key file is ready, Sort lists, Refresh Database, and delete options for Favorites and Scanned Amiibos.
7. **Help** explains the steps on the Flipper.
8. **About** says Amiibo is a Nintendo trademark and that the characters are copyright Nintendo. It also says the app is open source and written by Soap-n-Cartridge. The app does not own Amiibo or Nintendo content.

From one of these screens, Left and Right jump to the next one.

## Scan Amiibos

Hold your real Amiibo on the back of the Flipper. The name is already on it. You do not type it.

The scan stays in Scanned Amiibos. Fav saves a copy in Favorites and leaves you on that Amiibo. The ID stays the same.

If a scan does not work, press OK to try again. Back returns to the Scan menu.

## Favorites

Open a saved Amiibo. The buttons are New UID, Emulate, and Del. Saving a favorite Amiibo is particularly useful for LoZ:OOT 40th, where the fifth daily scan of your Amiibo gives you a bonus scan. In order to reach this requirement, the UID of the Amiibo tag must not change.

- **Emulate** plays that Amiibo. Hold the Flipper on the game reader.
- **New UID** asks first. Press it again to make a new ID. Back cancels. The new ID is saved on that favorite.
- **Del** asks before it removes the Amiibo. Cancel or Back keeps it.

## Amiibo Database

This list is optional. It is for Amiibo files you put on the SD card yourself. You do not need it to use a scan or a favorite. Folders come first, then files, A to Z.

Database opens on the real series folders and any loose dumps. If `apps_data/flipper_amiibo/db` is empty, it uses the Amiibo library under `/ext/nfc` and skips wrapper folders (for example a single `Amiibo db` directory). If both locations have dumps, that first screen lists both; matching names keep the apps_data copy. `/ext/nfc` is read-only: Fav copies into Favorites; the original is never changed or deleted. Empty and keys-only folders stay hidden.

The first open of a large library still walks the SD card (hourglass if it takes more than a moment). After that, Database reuses a saved folder list under `apps_data/flipper_amiibo/db_cache.bin` until the library listing changes. Settings **Refresh Database** deletes that cache file and rebuilds the list. That cache is only in the app folder. Amiibo files are not modified.

A .bin file is listed only at 520, 540, or 572 bytes. An .nfc file is listed only when its header looks like an NTAG215 Amiibo. Other NFC dumps are skipped. One folder shows at most 200 names and then says the list was shortened. Favorites and Scanned Amiibos use the same file check, show 40 names, and say so when more are there.

Open a file. The buttons are Fav, Emulate, and New UID.

- **Fav** saves a copy in Favorites and stays on this Amiibo.
- **Emulate** plays it.
- **New UID** makes a new ID for this visit only. It does not change the file. This needs the key file.

All app writes (scans, favorites, settings, UID saves on favorites) stay under `/ext/apps_data/flipper_amiibo/`.

A folder named ZE always tries to make a new ID. That needs the key file. A folder named SSB keeps the ID saved in the file.

## Settings

- **Auto UID**, when on, makes a new ID when you emulate a file from the database. Next ID makes another one on that screen. Both need the key file. A scan or a favorite keeps its own ID.
- **Keys** says if the key file is ready. That line is only on this screen.
- **Sort lists** is Unsorted or By Series. It applies to Favorites and to Scanned Amiibos. Unsorted is the flat list, and it is the default the first time you open the app. By Series makes a folder for each series that has Amiibos, with a count, using the series byte in the figure ID. A series with nothing in it is hidden. Anything this app cannot name goes in Other. The choice stays after you close the app.
- **Refresh Database** deletes only `apps_data/flipper_amiibo/db_cache.bin` and rebuilds the Database folder list (same slow scan as when the listing fingerprint misses). An hourglass shows if it takes more than a moment, then a short confirmation. Amiibo files and `/ext/nfc` are not changed.
- **Delete Scanned Amiibos** removes only the scans. The screen names what will be removed. Hold Up for 2 seconds. The downloaded library stays.
- **Delete Favorites** removes only Favorites. The screen names what will be removed. Hold Up for 2 seconds. The downloaded library stays.

## The key file

The app cannot ship Nintendo's key file. Emulate of a scanned Amiibo works without it.

New UID and Auto UID cannot change the ID unless that key file is on the SD card. Put `key_retail.bin` or `amiibo_keys.bin` under `apps_data/flipper_amiibo`, the Amiibo database folder, or `/ext/nfc` (any nested subfolder is fine). Split keys work too: `unfixed-info.bin` and `locked-secret.bin` in the same folder. Keys under `/ext/nfc` are read-only. Open Settings to see if the key is ready.

## Copyright & Trademark Notice

amiibo™ and Nintendo® are trademarks of Nintendo Co., Ltd. All associated characters, names, artwork, designs, and other intellectual property are owned by Nintendo and/or their respective rights holders. © Nintendo. All rights reserved.

This application is an independently developed, third-party utility and is not affiliated with, endorsed by, sponsored by, licensed by, or otherwise officially associated with Nintendo Co., Ltd. or any of its subsidiaries or affiliates.

## Application Usage & User Responsibility

This application provides tools for the local storage, management, scanning, and transmission of user-supplied amiibo NFC data. The application does not include, host, distribute, or provide downloadable amiibo NFC data.

Users are responsible for obtaining and managing their own NFC data and for ensuring that their use of such data complies with applicable laws, intellectual property rights, and relevant terms of service.

## NFC Data & UID Functionality

This application includes functionality for generating randomized NFC unique identifiers (UIDs), which may alter how compatible games or devices recognize previously used NFC data.

Such functionality is independently implemented and is not authorized, endorsed, or supported by Nintendo. Users acknowledge that modifying or randomizing NFC identifiers may affect normal game functionality or circumvent software-imposed usage limitations.

Use of these features is undertaken at the user's own discretion and responsibility.

## Disclaimer of Affiliation

All product names, trademarks, and registered trademarks referenced within this application remain the property of their respective owners. References to Nintendo products are made solely for identification and compatibility purposes.

No affiliation with or endorsement by Nintendo is expressed or implied.
