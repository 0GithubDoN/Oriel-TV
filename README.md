# Oriel TV

Content and updates for **Oriel**, a fast, lightweight home screen for Android TV.

This repository has no source code. The launcher reads it directly:

| Folder | What Oriel does with it |
| --- | --- |
| [`wallpapers/`](wallpapers) | Every image here appears in **Oriel options → Background**. Focus one to preview it live; select to use it. "Change automatically" rotates through them hourly or daily. |
| [`icons/`](icons) | Icon themes: one folder per theme (`icons/flat/`, `icons/glass/`, …), files named after the app's package, e.g. `com.netflix.ninja.png`. Pick one in **Oriel options → Icon theme**, or icons + wallpaper together in **Oriel options → Theme**. See [icons/README.md](icons/README.md). |
| [`fonts/`](fonts) | `.ttf` / `.otf` files show up in **Oriel options → Font** after "Get fonts from GitHub". |
| [Releases](../../releases) | Each release carries the signed APK. TVs check every few hours and offer the update from Oriel options. |

## Adding wallpapers

Upload `.jpg`, `.png` or `.webp` files into `wallpapers/` (GitHub → *Add file* → *Upload files*).
The file name becomes the title: `misty-harbour.jpg` shows as "Misty harbour".

- 1920×1080 or larger, 16:9. Bigger images are fine; Oriel downsizes them on the TV.
- Keep files under ~5 MB so they load quickly. JPEG at quality 85–90 is ideal.
- Calm images work best: the bottom third sits behind the app rows.

The TV refreshes the list about once an hour, or immediately via *Background → Refresh list*.
