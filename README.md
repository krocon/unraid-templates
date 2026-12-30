# Unraid templates by Marc Kronberg

Docker templates for [Unraid](https://unraid.net) and its Community Apps.

Unraid® is a registered trademark of Lime Technology, Inc. This application is not affiliated with, endorsed, or sponsored by Lime Technology, Inc.

| App | Template | What it is |
|---|---|---|
| [Comic Commander](https://github.com/krocon/comic-commander-tauri) | [`templates/comic-commander.xml`](templates/comic-commander.xml) | Comic browser and reader (CBZ, CBR, CB7, CBT, PDF) in the browser: cover thumbnails, bookshelf, built-in reader; the library is mapped read-only |
| [Files and Folders](https://github.com/krocon/files-and-folders-tauri) | [`templates/files-and-folders.xml`](templates/files-and-folders.xml) | Dual-pane file manager for the shares of the server, in the browser: copy, move, rename, search, duplicates, disk usage; the system share is locked, deleted files go to a `.Recycle.Bin`, a password is required |
| [Photo Commander](https://github.com/krocon/photo-commander) | [`templates/photo-commander.xml`](templates/photo-commander.xml) | Photo viewer (JPEG, HEIC, PNG, TIFF, WebP, JPEG XL, PSD, camera RAW) in the browser: folder tree, thumbnails or justified rows, zoom, EXIF data; the photos are mapped read-only |

**Installing:** step by step in the Unraid guide of each app –
Comic Commander ([English](https://github.com/krocon/comic-commander-tauri/blob/main/docs/unraid.md),
[Deutsch](https://github.com/krocon/comic-commander-tauri/blob/main/docs/unraid-de.md)),
Files and Folders ([English](https://github.com/krocon/files-and-folders-tauri/blob/main/docs/unraid.md),
[Deutsch](https://github.com/krocon/files-and-folders-tauri/blob/main/docs/de/unraid.md)),
Photo Commander ([English](https://github.com/krocon/photo-commander/blob/main/docs/unraid.md),
[Deutsch](https://github.com/krocon/photo-commander/blob/main/docs/unraid-de.md)).

**Support:** questions and bugs go to the issues of the app:
[Comic Commander](https://github.com/krocon/comic-commander-tauri/issues),
[Files and Folders](https://github.com/krocon/files-and-folders-tauri/issues),
[Photo Commander](https://github.com/krocon/photo-commander/issues).

## Layout

- `ca_profile.xml`, `icon.png` – the maintainer's profile for Community Apps
- `templates/` – one XML file per app
- `images/<app>/` – icon and screenshots of the app

## Image credits

The comics in the screenshots under `images/comic-commander/` are episodes 1–23 of
**Pepper&Carrot** by **David Revoy** (art and scenario), [www.peppercarrot.com](https://www.peppercarrot.com), licensed
under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). English translation: Alex Gryson, David Revoy.
Proofreading: Alex Gryson, Amireeti, CalimeroTeknik, Craig Maloney, GunChleoc, Irina, Jihoon Kim, Luke Bertot, Rémi
Rampin, sn0wmonster, Willem Sonke. Scenario contributions: Craig Maloney, Juan José Segura. Changes: the pages are shown
scaled down inside the interface of Comic Commander. The author does not endorse this project.

The pictures in the screenshots under `images/files-and-folders/` were drawn by a script, the file names are invented.
The photos in the screenshots under `images/photo-commander/` were rendered by a script, too; places, camera and lenses are
invented.

## License

[MIT](LICENSE) – except for the comics shown in the screenshots, see above.
