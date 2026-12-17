# List format

Each console has one file named `<system>.jsonl`, where `<system>` is the EmuELEC folder name
(for example `atari5200.jsonl`). One game per line, written as JSON. Lines that start with `#` are ignored.

```json
{"label": "Game name", "system": "atari2600", "url": "https://direct.link/to/the/game/file", "source": "where it comes from", "author": "who made it", "size": 12345}
```

| Field | Required | Meaning |
|---|---|---|
| `label` | yes | Name shown in the menu. |
| `system` | yes | EmuELEC folder name. It must match the file name. |
| `url` | one of `url` / `page` | Direct link to the game file (`.zip` or a ROM). Only `http://` and `https://` links work. |
| `page` | one of `url` / `page` | A page that contains a `download_file/<number>` link (used for Zophar's Domain). |
| `size` | no | Size in bytes. If it is missing, the device measures it the first time. |
| `source` | no | Where the game is hosted. |
| `author` | no | Who made it. |

Rules
- Only free, public-domain or homebrew games whose author allows sharing. No commercial ROMs, no ROM hacks of commercial games.
- A `.zip` must contain a file type that the console accepts (listed in the first lines of each list file).
- No comma after the last field, and no empty lines inside a JSON line.

Not available on purpose: `ports`, `setup`, `mplayer`, `karaoke`, `imageviewer` (they run scripts or are not games),
and `apple2` / `fmtowns` (they only accept command files).


## JANAROM 2: explicit, verified catalog manifest

Only lists declared in `catalog_manifest.json` are eligible. Other JSONL files are inert.
Each manifest entry must name an EmuELEC system already supported by `systems.py`,
give the exact SHA-256 of the raw JSONL bytes, valid-record count and provenance.
Use HTTPS, an explicit source, a nonempty label and unique normalized game key.
Do not enable archives of commercial ROMs without distribution rights. Source labels
do not establish permission; maintainers must verify authorization for individual games.
Current limits: 500 records per system, 5,000 total, 2 MiB per list.
A mismatch, invalid record, missing manifest or failed download rejects the whole
update and retains the existing menu and lists. Unknown sizes remain blank until download;
bulk size probing is disabled. Update Catalog refreshes metadata only; use the installer
to upgrade code. Logos are read from the two existing split directories, or logos/ as fallback.
