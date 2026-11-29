# Emberfall — Game & Build Stats

## Platform and file format

| Detail | Count / value |
|---|---:|
| Game files opened by the player | **1 HTML file** |
| HTML documents / app pages | **1** |
| Technologies bundled in the file | **HTML + CSS + JavaScript** |
| External game-data files required | **0** |
| Embedded archive entries | **93** |
| Approximate size of this HTML build | **3.46 MB** |
| Installer required | **0** |
| Main workspace tabs | **3** — Menu, Game, Editor |
| Iframes | **0** |
| Authored map size limit | **1,024 × 1,024 tiles** |
| Maximum authored tile capacity | **1,048,576 tiles** |
| Target device categories | Desktop, laptop, tablet, mobile |
| Browser requirements | JavaScript and WebGL-capable browser |

Game code, styles, and compressed map/campaign data are embedded in the HTML. Some rendering libraries and fonts are loaded from CDNs, so an internet connection may be needed when those resources are not cached. Actual device compatibility depends on browser, WebGL, and available hardware support.

## Campaigns and game modes

| Detail | Count |
|---|---:|
| Campaigns / game modes | **7** |
| Story campaigns | **4** |
| Special campaigns | **3** |
| Campaign entries shown in Menu | **7** |
| Campaign level entries after generation | **80** |

### Campaign list

1. The Bells of Evermere
2. Emberfall
3. The Ferryman's Lantern
4. Vanquish the Evil Dragon
5. Ocean Survival
6. Sky Practice Trials
7. The Endless Frontier

**Sunhallow** is a map in **Vanquish the Evil Dragon**, not a separate campaign.

## Maps and levels

| Map statistic | Count / value |
|---|---:|
| Bundled map JSON files / templates | **60** |
| Bundled campaign map files / templates | **51** |
| Standalone map files | **9** |
| Ocean Survival templates replaced at runtime | **2** |
| Ocean Survival generated map levels | **30** |
| Unique map datasets after Ocean generation | **88** |
| Runtime level paths, including the Frontier alias | **89** |
| Campaign level entries after generation | **80** |

The 89 runtime level paths refer to 88 unique map datasets because The Endless Frontier adds a campaign path that reuses the bundled Frontier map data. It does not store a second copy of that map.

### Campaign level counts

| Campaign | Levels |
|---|---:|
| The Bells of Evermere | **8** |
| Emberfall | **11** |
| The Ferryman's Lantern | **5** |
| Vanquish the Evil Dragon | **3** |
| Ocean Survival | **30 generated** |
| Sky Practice Trials | **22** |
| The Endless Frontier | **1 procedural campaign entry** |
| **Total** | **80** |

## Sky Practice Trials

| Feature | Count / value |
|---|---:|
| Islands / trial levels | **22** |
| Monster trials | **15** |
| Boss trials | **7** |
| First island dimensions | **8 × 8 tiles** |
| Last island dimensions | **50 × 50 tiles** |
| Dimension increase per island | **+2 tiles per axis** |

## Ocean Survival

| Feature | Count / value |
|---|---:|
| Wave levels | **10** |
| Ship decks per wave | **3** — weather deck, middle cabin, lower bilge |
| Generated deck-level maps | **30** |
| Kraken bosses | **1** |
| Kraken level | **1** |
| Bilge-clog side-mission objectives | **1 per run** |
| Plank reward for clearing the clog | **3** |
| Ordinary enemy count | **Matches player level, up to 64 and available spawn capacity** |
| Ordinary enemy level | **Matches player level, up to 64** |
| Random-heal roll | **1% per elapsed game second** |
| Random-heal amount | **1–100% of maximum HP** |

## The Endless Frontier

| Feature | Count / value |
|---|---:|
| Authored core map | **128 × 128 tiles** |
| Stored map copies | **1** |
| Terrain beyond the core | **Procedurally generated as the player explores** |

## Character options

| Category | Count |
|---|---:|
| Base character presets | **15** |
| Additional named character appearances | **97** |
| Total appearance options | **112** |

## Interface, controls, and loading

| Feature | Count / value |
|---|---:|
| Persistent workspace tabs | **3** — Menu, Game, Editor |
| Map preview canvas | **440 × 248 px** |
| Room preloading radius | **42 world units** |
| Room preparation budget | **3–9.5 ms**, scaled by distance to the exit |
| Joystick movement speed | **Matches normal movement speed** |
| Reloads for workspace / map navigation | **0** |
| Additional browser pages for workspace views | **0** |

## Save and recovery features

| Feature | Count / value |
|---|---:|
| Current save-backup format | **Version 2** |
| Legacy backup format accepted | **Version 1** |
| Version 2 encodings | **Gzip + Base64**, with JSON fallback |
| Save transfer controls | **2** — Download and Upload |
| Map/model assets included in portable backups | **0** |
| Automatic runtime recovery | **1 event-driven system** |

## Automated verification for this build

| Check | Result |
|---|---:|
| Inline JavaScript blocks syntax-checked | **30 passed** |
| Embedded engine bundle syntax check | **Passed** |
| CSS style blocks parsed | **48** |
| CSS parser errors | **0** |
| Bundled JSON files parsed | **73 passed** |
| Generated campaign count | **7** |
| Generated Ocean deck levels | **30** |
| Practice Trials dimensions checked | **22** |
| Campaign exit links checked | **110, 0 unresolved** |
| Duplicate map-object IDs | **0** |
| Legacy and current save round-trip tests | **Passed** |

<sub>Counts were measured from the Emberfall HTML build and its startup map/campaign generators. Automated code and data checks do not replace live playtesting on desktop and mobile browsers.</sub>
