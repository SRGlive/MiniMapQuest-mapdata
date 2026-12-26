# Mini Map Quest - map data

This repository holds **only the map data** that [Mini Map Quest](https://github.com/SRGlive) (MMQ) downloads on its first run. It contains no program,
no source code and no build tools. The data is published as a release asset, not as files in the repository:

- Release: [`mapdata`](../../releases/tag/mapdata)
  - `MiniMapQuest-mapdata.zip` - the map pack (maps, tiles, floors, labels, basic loot / POI / spawn layers, quest lists)
  - `MiniMapQuest-mapdata.zip.sha256` - its SHA-256 checksum (MMQ checks it before unpacking)

MMQ asks before downloading it. You can also install it by hand (unzip so that `maps` sits next to `MiniMapQuest.exe`), or load a zip someone
shared with you from inside MMQ (tray menu > Map data).

## What is inside the zip
```
maps/<map>.ini  <map>.jpg  <map>.labels.txt  <map>.layers.txt  <map>.poi.txt   one set per map
maps/tiles/<map>/<zoom>/<x>_<y>.jpg                                            zoomable map tiles
maps/floors/<map>/...                                                          floor overlays
data/quests/quests_*.json  quest_locations_*.json                              stock quest lists (no progress)
MAPDATA_LICENSE.txt                                                            attribution and licences
```
Only `.ini .txt .json .jpg .png` files. Nothing in it is ever executed. No personal data (no settings, pins, tracks, logs or quest progress).

## Where the data comes from, and the terms that apply
Everything comes from the community [tarkov.dev](https://tarkov.dev) project and the sources it names. Short version (full text: [CREDITS.md](CREDITS.md), [NOTICE.md](NOTICE.md); the licence text of CC BY-NC-SA 4.0 is in [LICENSE](LICENSE)):

- Map definitions, transforms, labels, floors: [the-hideout/tarkov-dev](https://github.com/the-hideout/tarkov-dev) `src/data/maps.json` - MIT.
- Map art of ten maps (tiles / images from `assets.tarkov.dev`): Shebuka and the contributors of [the-hideout/tarkov-dev-svg-maps](https://github.com/the-hideout/tarkov-dev-svg-maps),
  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) - attribution, **non-commercial use only**, share-alike. Changes made are listed in CREDITS.md.
- Art of The Lab and The Labyrinth, and the quest lists: **licence unknown** (none found), included in good faith and removed on request.
- Basic loot locations, extracts, transits, spawns, locked doors: tarkov.dev's public data; the loose-loot spawn points originate from Single Player Tarkov (SPT) server data
  (CC BY-NC-SA 4.0, credit SPT and tarkov.dev). Per-item lists and spawn chances were removed.

Use this pack for personal, non-commercial purposes only and share it only under CC BY-NC-SA 4.0 terms where that applies.
**Takedown or corrections:** open an issue on this repository.

This is an unofficial derivative. It is not endorsed by the tarkov.dev maintainers or by Battlestate Games Limited. *Escape from Tarkov* is a trademark of
Battlestate Games Limited; this repository contains no game logos, art, audio or models beyond what tarkov.dev itself publishes under the terms above.
The maintainer of this repository claims no ownership of any of that data.

## Community & Support

Questions or help with Mini Map Quest: join the **[MMQ.live Discord](https://discord.gg/W92PBZqf2f)**.
