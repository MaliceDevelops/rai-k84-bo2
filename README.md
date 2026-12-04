# R.A.I. K-84 for BO2 Zombies (Plutonium)

Black Ops Cold War's R.A.I. K-84 wonder weapon from Firebase Z, in Black Ops 2 Zombies. Its model, animations, textures, effects and sounds all come from Cold War.

### [⬇ Download the latest version](https://github.com/MaliceDevelops/rai-k84-bo2/releases/latest)

Under **Assets**, download `RAI_K84_v<version>.zip`.

## How it works

- **Mystery Box.** It's in the box with Black Ops 2's wonder weapon rules: one in the game at a time.
- **Main fire:** fast energy bolts that burn zombies away.
- **Alt fire** (the launcher under the barrel, 10 rounds a shot) opens a field that slows zombies down. Shoot main-fire bolts through it to charge it: the 8th one blows it up.
- **Pack-a-Punch** makes it the **Discordian Disruptor**: it hits harder and gets Cold War's own green Pack-a-Punch camo, or the map's own camo (see Settings).
- **Maps.** It works on every BO2 zombies map, on the **Zombies Declassified** maps if you have it, and on custom maps.

## Settings

In the installer, press **Settings** next to the R.A.I. K-84:

- the maps it's on (in the Mystery Box),
- **Cold War's Pack-a-Punch camo**, or the map's own Black Ops 2 camo.

Changes take effect in your next game.

## Install

1. Close Black Ops 2.
2. Unzip the download anywhere and double-click **Install.bat**.
3. Choose where it goes, press **Install** and play:
   - **Into Zombies Declassified:** launch it like always. It works on its maps (in **Private Match**) and on the normal BO2 maps. To play Zombies Declassified without it, press **Turn off** in the installer (**Turn on** puts it back).
   - **Alongside Zombies Declassified:** your own Zombies Declassified stays exactly as it is, and the Mods menu gets a second entry with the mod. Pick **Zombies Declassified + MaliceDevelops Mods**, then **Private Match** for its maps.
   - **On its own** (the only choice without Zombies Declassified): open **Mods**, pick **MaliceDevelops Mods**, then play any map.

Everything happens in the installer's window: it shows the progress, says where the mod is and how to play it, and explains every part - hover over anything, or press **Help**.

The installer stays on your PC: a **MaliceDevelops BO2 Mods** shortcut on your desktop and in the Start menu opens it again, so you don't need to keep the zip.

Install.bat needs Windows 10 or 11 and an internet connection. **On Linux** (Steam Deck, Lutris, Bottles, Heroic, Wine): get the [MaliceDevelops BO2 Mods installer](https://github.com/MaliceDevelops/bo2-mods-installer#on-linux-steam-deck-lutris-bottles-heroic-wine) and run `bash Install.sh` - it has every one of my mods.

Windows may warn about running a downloaded `.bat`. Install.bat only downloads my mods from github.com/MaliceDevelops (checking every file's SHA-256) and copies them; you can read `installer\install.ps1` to check.

## Want my other mods too?

They all work together in the same game (like the [Apothicon Servant](https://github.com/MaliceDevelops/apothicon-servant-bo2) and the [Upgraded Cymbal Monkey](https://github.com/MaliceDevelops/upgraded-cymbal-monkey-bo2)). Get the **[MaliceDevelops BO2 Mods installer](https://github.com/MaliceDevelops/bo2-mods-installer/releases/latest)**: tick the mods you want and it downloads each one from its own page.

## Update, repair or move it

Open the **MaliceDevelops BO2 Mods** shortcut (or run Install.bat again). It always installs the newest version, keeps your settings, and doesn't download again what's already up to date. If it acts broken, press **Repair**: it downloads again only what's missing or damaged.

## Uninstall

Close BO2 and double-click **Uninstall.bat** (or press **Uninstall** in the installer). It removes the R.A.I. K-84; any other mods of mine stay. It also puts back anything it set aside. The installer and its **MaliceDevelops BO2 Mods** shortcut stay, so you can install again; to remove them too, delete the shortcut and the folder `%LOCALAPPDATA%\MaliceDevelops`.

## Good to know

- **Co-op:** everyone in the game needs the same mods installed. The K-84 hasn't been tested in co-op yet.
- **Ammo counter:** the installer also puts one small file in Plutonium's `raw` folder (`ui_mp\t6\zombie\otherammocounters.lua`), so the ammo counter keeps the right numbers when the alt fire reloads. If another mod already has a file there, the installer leaves it alone (the K-84 works without it).
- **Known issues:** in alt fire with fewer than 10 rounds in the magazine, the drum stays lit (Cold War turns it dark). Cold War's Pack-a-Punch camo is always the green one (Cold War also has blue and magenta).
- **After a Zombies Declassified update or install:** if the K-84 stops showing up, open the installer and press **Repair**.

## Bugs

Open an [issue](https://github.com/MaliceDevelops/rai-k84-bo2/issues). Include:

- the map,
- whether you have Zombies Declassified,
- the lines starting with `RAIK` from `%LOCALAPPDATA%\Plutonium\storage\t6\main\console_zm.log`.

## Changes

See [CHANGELOG.md](CHANGELOG.md).

## Credits

Made by **MaliceDevelops**. Built with [OpenAssetTools](https://github.com/Laupetin/OpenAssetTools) and [Plutonium](https://plutonium.pw).

The R.A.I. K-84's model, animations, textures, effects and sounds are © Activision / Treyarch, from Call of Duty: Black Ops Cold War. This is a free fan mod, not affiliated with or endorsed by Activision. Don't sell it.
