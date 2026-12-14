# Mini Map Quest - map data

This repository holds **only the map data** that [Mini Map Quest](https://github.com/SRGlive) (MMQ) downloads on its first run. It contains no program,
no source code and no build tools. The data is published as a release asset, not as files in the repository:

- Release: [`mapdata`](../../releases/tag/mapdata)
  - `MiniMapQuest-mapdata.zip` - the map pack (maps, tiles, floors, labels, loot / POI / spawn layers, quest lists)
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
Everything comes from the community [tarkov.dev](https://tarkov.dev) project. Terms, exactly as stated by Mini Map Quest's THIRD_PARTY_NOTICES:

- Map definitions, transforms, labels, floors: [the-hideout/tarkov-dev](https://github.com/the-hideout/tarkov-dev) `src/data/maps.json` - MIT.
- Map tiles / images (`assets.tarkov.dev`): map art by Shebuka and other contributors credited by tarkov.dev, licensed
  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) - attribution, **non-commercial use only**, share-alike.
- Loot containers, loose-loot spawns, extracts, transits, spawns, locked doors, quests, item prices: dumps of the `tarkov-api` /
  `tarkov-data-manager` projects of [the-hideout](https://github.com/the-hideout) (GPL-3.0 projects). Item prices are a one-day snapshot, not live.

Because of the map art licence, **use this pack for personal, non-commercial purposes only** and share it only under CC BY-NC-SA 4.0 terms.
See [NOTICE.md](NOTICE.md).

This is an unofficial derivative. It is not endorsed by the tarkov.dev maintainers or by Battlestate Games Limited. *Escape from Tarkov* is a trademark of
Battlestate Games Limited; this repository contains no game logos, art, audio or models beyond what tarkov.dev itself publishes under the terms above.
The maintainer of this repository claims no ownership of any of that data.
