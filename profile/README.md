# Project AEGIS

**Aid, Emergency Guides, & Information System**

Offline emergency reference for first aid, survival facts, maps, wild food and radio. Version 1.0, December 2026. It runs in a browser from a folder or a USB stick. No network. No install. No server.

**Full guide, screens, limits and download steps: [project-aegis-offline.github.io](https://project-aegis-offline.github.io/)**

## What it is

Project AEGIS is a backup reference for when the internet is down or a signal is not there. The whole app is plain files. Open `aegis/index.html` in a modern browser and it starts. You can keep the folder on a computer, copy it to a USB stick, or write the live USB image to start a PC straight into AEGIS.

AEGIS is built for reading, searching and printing stored text. It is not a chatbot, a radio tuner or a replacement for emergency services.

[More about what it is on the live site](https://project-aegis-offline.github.io/#what)

## What is inside

AEGIS has six modules:

| Module | What it holds |
| --- | --- |
| **Emergency Guides** | 25 step-by-step protocols for CPR, choking, heavy bleeding, shock, anaphylaxis, burns, fractures, hypothermia, heat illness, bites, poisoning and more. Emergency and poison numbers for 10 regions. |
| **Wikipedia Library** | 157 English Wikipedia articles, 577,362 words, text only. Medical topics come first: 52 emergency and first aid and 24 wilderness medicine articles, then 42 wilderness food, 16 survival and navigation, 15 radio and comms and 8 emergency reference articles. Search, category filters, find in article, text size and print. |
| **Offline Maps** | Natural Earth 1:110m vector base map with 177 countries, 24 lakes, 13 rivers and 243 places. City search, place marks, straight-line measure, geolocate, JSON export and optional offline tile packs. |
| **Wilderness Food Guide** | 39 entries: 3 rules, 15 edible plants, 10 toxic look-alikes, 4 fish and game, 4 water and 3 preservation. Safety notes and look-alike warnings come first. |
| **Radio & Comms** | 10 services and 85 channels, with MAYDAY, PAN-PAN and plain-language call scripts. A Morse tone and lamp tool (5 to 25 WPM), a station log with text export and a field guide. |
| **Local helper** | Ask a question in plain words. It searches and ranks stored guides, food entries and articles, and shows the source text. The app tab is named "Offline AI", but it is a lookup tool: it has no generative model and contacts no cloud service. |

The whole library fits in a 1.6 MB zip file.

The live site explains each module and every screen: [What is inside](https://project-aegis-offline.github.io/#inside) and [How it looks](https://project-aegis-offline.github.io/#screens).

## How it works

The app has seven screens: **Overview**, **Emergency Guides**, **Wikipedia Library**, **Local helper**, **Offline Maps**, **Wilderness Food** and **Radio & Comms**. Each screen has one job. Press `/` to move to the search box from anywhere in the app.

AEGIS is plain files opened by your browser:

```text
aegis/
  index.html
  assets/   styles, scripts
  data/     articles, guides, food, radio, map
  vendor/   Leaflet map engine
```

There is no build step, framework, account or outside font or script. The app works from `file://` with no web server. Guide text, article text, map data, styles and scripts stay inside the folder. The app makes no network requests.

Saved map marks, the radio station log, text size and region choice stay in the browser's local storage on that computer. Nothing is uploaded. On the live USB image, there is no persistence: all of it, including saved PDFs, is erased at power off.

[How it works on the live site](https://project-aegis-offline.github.io/#how)

## Get it

Both links open an AnonDrop page. Click the download button, then confirm **"I understand, download anyway"**. Check the SHA256 after download.

| Download | Size | What it is |
| --- | ---: | --- |
| [Offline app (ZIP)](https://anondrop.net/hfzf5a4litzdg43ucwwa) | 1,646,963 bytes | The full AEGIS v1.0 app, 28 files. Unzip, then open `aegis/index.html` in Chrome, Edge, Firefox or Safari. It works from a folder or a USB stick. |
| [Live USB image (ISO)](https://anondrop.net/zlegsfwm55io3m7cbv3a) | 444,088,320 bytes | A bootable x86_64 image that starts a PC straight into AEGIS, full screen, from a USB stick. Legacy BIOS and UEFI. Read-only, no install, no network. |

The live ISO is not in git because it is over the GitHub 100 MB file limit. Write it to a USB stick as a raw image (DD mode). Writing erases the whole USB stick.

**Checksums, write and boot steps, keys, and tested limits:** [Get it on the live site](https://project-aegis-offline.github.io/#download). The app repository also has [DOWNLOAD.md](https://github.com/Project-AEGIS-Offline/Project-AEGIS/blob/main/DOWNLOAD.md) and [USB.md](https://github.com/Project-AEGIS-Offline/Project-AEGIS/blob/main/USB.md).

## Limits and safety

Read this before you rely on AEGIS.

- **This is a backup reference.** Call local emergency services first. The guides are study and memory aids. They do not replace certified training, a clinician or your emergency dispatcher.
- **Wild food can kill.** Never eat a plant or mushroom unless you are sure of its identity. The guide does not cover every region or species.
- **The map is generalized.** The Natural Earth 1:110m map is not for precise navigation, surveying or border decisions. Carry a local map and compass.
- **The helper is retrieval only.** It searches stored text. It does not reason like a chatbot and can miss unusual questions.
- **Radio is a reference.** A web page cannot tune a radio. Carry a battery radio, a handheld, an amateur transceiver or a computer SDR for real use. For rescue far from roads, a PLB or satellite messenger is the strongest option.
- **Local details change.** Emergency numbers, poison lines, radio channels and radio laws differ by country and can change. Check them before an emergency.
- **The live USB image has limits.** x86_64 only. Secure Boot must be off. The keyboard layout is US. Nothing is saved after power off. All boots were tested in QEMU/KVM, not on a physical PC or USB stick. Real sound output is untested.

Full limits: [Before you rely on it](https://project-aegis-offline.github.io/#limits) and [USB.md](https://github.com/Project-AEGIS-Offline/Project-AEGIS/blob/main/USB.md).

## Source and verification

The project is public on GitHub:

| Repository | Contents |
| --- | --- |
| [Project-AEGIS](https://github.com/Project-AEGIS-Offline/Project-AEGIS) | All 28 app files in `aegis/`, launchers, the live USB build script (`iso/build-iso.sh`), rebuild tools in `tools/`, tests and docs (`README.md`, `DOWNLOAD.md`, `USB.md`). |
| [project-aegis-offline.github.io](https://github.com/Project-AEGIS-Offline/project-aegis-offline.github.io) | Source of the landing page: plain HTML, CSS and JS with no build step. |
| `.github` | This organization profile README. |

Version 1.0 checks:

- `python3 tools/verify_offline.py` passes: all local references exist, with no remote loads, network APIs or external requests.
- Browser smoke test: 109 of 109 checks pass in Chromium and 109 of 109 in Firefox, over HTTP, over `file://` and at 390 x 844 pixels.
- Deep audit: 325 of 325 checks pass on Chromium and 326 of 326 on Firefox. Headings stay with their content: 0 orphan headings in Chromium and Firefox, checked on A4 and Letter.

Full results and rebuild steps: [app README](https://github.com/Project-AEGIS-Offline/Project-AEGIS/blob/main/README.md), [How it works](https://project-aegis-offline.github.io/#how) and [Source](https://project-aegis-offline.github.io/#source).

Data and sources: Wikipedia text is CC BY-SA 4.0. Natural Earth 1:110m data is public domain. Leaflet 1.9.4 is BSD-2-Clause. The first aid guides were checked against public guidance from the American Heart Association (2025), European Resuscitation Council (2025), Red Cross, NHS and CDC. The wild food and water guide was checked against CDC, EPA and FDA guidance and articles in the library. The radio reference was checked against NOAA, USCG, FCC / eCFR, AMSA, ARRL and Wikipedia.

AEGIS is independent. It is not affiliated with Wikipedia, Natural Earth, Leaflet or the emergency organizations cited in its guides.

## Read more

The live site has the full explanation, screens, limits, download steps, checksums and source notes:

**[project-aegis-offline.github.io](https://project-aegis-offline.github.io/)**
