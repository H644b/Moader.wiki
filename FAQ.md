# Frequently asked questions

## Do I need a Mac?

Linux and Windows with WSL2 are options for several computer-assisted methods. Seedsow on-console (standalone) uses a computer for initial preparation. The [installation guide](Installation#start-the-backend-for-this-boot) lists supported hosts and requirements for each method.

## Do I need FS access every time I toggle a mod?

Start the backend once after a full reboot. During that boot you can upload, enable or remove mods. Your library and preferences stay on the SD card.

## Can I use Civilization VII?

Moader's CivSwitch method is experimental. Its installation on a console still needs verification. [Compare the setup methods](Installation#start-the-backend-for-this-boot)

## Where do mods go on SD?

Use `/moader/library/TITLE_ID/mod-folder/romfs/`, with a lowercase Title ID and lowercase `romfs`. Each mod has its own folder. Browser ZIP uploads create this structure automatically. See [SD card layout](Using-Moader#sd-card-layout).

## How is kaiHEN modified?

Moader publishes the complete kaiHEN source patch, upstream revision and shipped HEN/bootstrap hashes. The [kaiHEN modification disclosure](kaiHEN-Modifications) explains the read-only trace query and cooperative plugin reload, separately from Moader's FS hook. [Reload instructions](Plugin-Reload).

## Can I close Moader while playing?

Yes, with the resident backend running. Press **+** to return to hbmenu; the independent service keeps the browser available. In foreground mode the listener belongs to the app and closes with it.

## Why is the game unchanged after enabling a mod?

Read the apply state. A request may still be Pending, or a game may have cached its content. Same-sized replacements of existing loose files can affect later reads. New/resized files, images and executable changes can need new mounts or a game relaunch. [Apply requirements](How-Moader-Works#what-can-change-while-a-game-runs) explain the differences.

## Is live changing actually tested?

One equal-sized Mario Kart 8 Deluxe course-preview texture changed through enable, disable, re-enable and removal while the same game remained running. Its cached preview refreshed after a race, quitting to the main menu and reopening course selection. This establishes that workflow, rather than every game or mod type. [Validation](Validation).

## Does Remove erase the mod's files immediately?

Removal hides the entry and updates routing. Payloads stay available for older open filesystem objects and recovery. It is recoverable library removal, not an immediate disk purge. Avoid manually deleting retained payloads during the active boot.

## Does a game error require another FS setup?

A game-only error is expected to leave the separate backend available. If the browser still connects, disable/remove the offending mod and relaunch the game. Recovery after a forced game error has not been hardware-tested. An FS/HEN/system failure or console reboot can invalidate the backend. [Software-error recovery](Troubleshooting#a-mod-caused-a-software-error).

## Can I show game names instead of Title IDs?

Open **Settings → Show game names**. Missing names fall back to the real Title ID; details always retain the ID. The display preference does not change which game receives a mod.

## Why does a mod say Game unavailable?

Select the game and open **Settings → Game copy**. Cartridge and game-key copies require their matching inserted card. Digital is your explicit copy selection, not an ownership check. Enabled requests stay saved while new routing omits unavailable games. A failed query is reported separately from a known missing card. See [Game-card checks](Game-Card-Checks) for acknowledgement, cached-content and host-only validation limits.

## Where is the pairing code?

Press **ZR** for **Connection**. If the web listener is off, select **Start listener**. Open the displayed address on your local network and enter all six digits, including leading zeros. [Pair a browser](Using-Moader#connect-a-browser)

## How do I report a problem?

Start with [Troubleshooting](Troubleshooting#reporting-a-problem). Include the release, steps, exact error/apply state, and whether content or the game was reopened. Remove pairing values, session commands, personal paths and network details from excerpts. Do not upload game assets, firmware, keys or saves.
