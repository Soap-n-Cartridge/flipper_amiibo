v1.5:
Amiibo Database keeps a folder-list cache as `db_cache.bin` under `apps_data/flipper_amiibo`. The first open of a large library still scans; later opens reuse that list until a listing fingerprint (names, dir/file, sizes) no longer matches. Official Flipper FAP APIs do not expose a FatFS dirty-flag or per-folder Modified bit, so invalidation uses that fingerprint instead. The cache is never written under `/ext/nfc`. User Amiibo files are not modified.

Back during Amiibo Blast (pause or on-air) returns to the tag view immediately. Abort no longer runs chip SPI reset or `nfc_stop` on the GUI thread, and the Blast worker does not wait on the GUI event queue. Favorites and `/ext/nfc` are not written.

Settings has Refresh Database, below Sort lists and above the delete actions. It deletes only that apps_data cache file, then rebuilds the folder list the same way as a fingerprint miss (hourglass if it takes more than a moment). `/ext/nfc` and user Amiibo files are not changed.

v1.4:
Amiibo Blast runs UID regen and NFC stop/start on a worker thread so the GUI tick does not block on NFC. Blast stays silent. The Settings Click volume option and its speaker helpers are removed. Back still ends the run without joining the NFC worker: if the listener is stuck under a live reader field, Back still returns to the tag view. One NFC session is reused for the whole run, with a short wait for the field to drop before each pause. A watchdog stops the run if a cycle hangs. Timing is still 1 second on air and 2 seconds pause. Favorites files are not written. About and Help include a plain note that the app is for Flipper official software and that custom software (Momentum, Xtreme, etc.) may need a matching app build. No startup banner. Splash overall duration is 750 ms shorter (last-frame hold 2.0 s → 1.25 s).

Amiibo Database opens on the real series folders (and loose dumps), not wrapper stubs such as **NFC saved** or a single **Amiibo db** folder under `/ext/nfc`. If `apps_data/flipper_amiibo/db` is empty, Database uses the flattened NFC library. If both have dumps, the first screen lists both (apps_data names win on a clash). Nested folders work. Empty and keys-only folders stay hidden. The app never overwrites, moves, renames, or deletes files outside `/ext/apps_data/flipper_amiibo/`.

Key discovery walks `/ext/nfc` recursively the same way as apps_data and the database folder: `key_retail.bin`, `amiibo_keys.bin`, and split `unfixed-info.bin` + `locked-secret.bin` in any nested folder. Fixed top-level `/ext/nfc` and `/ext/nfc/assets` key paths still work first. Keys stay read-only.

v1.3:
Amiibo Playlist is a new main-menu picture after Amiibo Blast. It lists one built-in preset, MK8 - All Mii Costumes. That preset walks 21 dumps under the Amiibo Database folder to unlock every amiibo-gated Mii costume in Mario Kart 8 Deluxe. A short description shows before the run. Each dump stays on air until you press Next (Center); Back exits. There is no auto-advance and no playlist click. Missing or bad dumps show as Missing dump on that slot (numbers stay 1–21); Next continues. UIDs are left alone. Paths assume a Full Set layout under apps_data/flipper_amiibo/db. Rosalina also tries Super Mario Amiibo/Rosalina.bin if the Smash name is missing. Splatoon prefers Smash Inkling.bin, then Splatoon Amiibo/Inkling Girl.bin (and color / series alts).

Settings has Click volume: Off, Low, Med, High, or Max (equal steps 0.25–1.0). It applies to the transmit click for Amiibo Blast (not Playlist). Med is the default. Off plays no click. Changing the setting plays a test click at the new level (Off stays silent). The choice is saved with the other settings.

Key files are found under apps_data/flipper_amiibo or the Amiibo database folder even when they sit in a subfolder. key_retail.bin works, and so do unfixed-info.bin plus locked-secret.bin in the same folder. Existing nfc/amiibo_keys.bin paths still work.

v1.2:
Settings can delete scanned Amiibos or Favorites. Each one names what will be removed and asks you to hold Up for 2 seconds. The downloaded library on the SD card stays. Deleting one Amiibo you have open still asks first.

Sort lists is Unsorted or By Series. It applies to Favorites and to Scanned Amiibos. Unsorted is the flat list, and it is the default the first time you open the app. By Series groups them from the figure ID and shows a count for each series that has Amiibos. A series with nothing in it is hidden. One this app cannot name goes in Other. The choice stays after you close the app.

Lists keep Amiibo-shaped files: .bin files of 520, 540, or 572 bytes, and .nfc files that look like NTAG215. Other NFC dumps are skipped. One database folder shows at most 200 names, then a short note that the rest were left off. Favorites and Scanned Amiibos show 40 and say so when more are there.

About, on the main menu, says Amiibo is a Nintendo trademark and that the characters are copyright Nintendo. It also says the app is open source and written by Soap-n-Cartridge. The app does not own Amiibo or Nintendo content.

On launch the app plays the splash over 1.2 seconds, holds the last frame for 2 seconds, then opens the main menu.

Amiibo Blast lists the same Amiibos as Favorites. You cannot favorite or delete from that list. Blast makes a new ID, sends it for 1 second, pauses 2 seconds, and repeats until you press any key. Those IDs are not saved, and the favorite file stays as it was. This needs the key file. If the key is missing, Blast says so.

v1.1:
Folder names show how many Amiibos are inside, including folders within them. A folder with none shows no number. Every number ends on the same right edge. The main menu has an About picture for the Nintendo trademark and copyright notice. About also says the app is open source and written by Soap-n-Cartridge. After a scan works, the app returns to the Scan menu so the next Amiibo can be scanned.

v1.0:
The main menu is a row of pictures: Amiibo Database, Favorites, Scan Amiibos, Settings, and Help. You can scan a real Amiibo, save a favorite, and make a new ID. On a favorite, New UID asks first and then saves the new ID on that favorite. Settings is the only screen that says whether the key file is ready.

v0.1:
First version. Browse dump files on the SD card and emulate them.
