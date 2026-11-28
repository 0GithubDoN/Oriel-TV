# Icon themes

Pick one on the TV in **Oriel options → Icon theme**, or **Oriel options → Theme** to apply icons
and a matching wallpaper in one step. Only the icons for apps you have installed are downloaded.

| Theme | Folder | Style |
| --- | --- | --- |
| Flat | [`flat/`](flat) | One white symbol on the app's own colour |
| Glass | [`glass/`](glass) | Frosted glass symbols on deep navy |
| Neon Line | [`neon-line/`](neon-line) | Glowing line symbols on near-black |
| Warm Paper | [`warm-paper/`](warm-paper) | Cut-paper banners with the app name |
| Dark Luxe | [`dark-luxe/`](dark-luxe) | Thin gold marks and names on matte black |

## Make your own theme

Create a folder `icons/<theme-name>/` and put one image per app in it, named after the package:

    icons/my-theme/com.netflix.ninja.png
    icons/my-theme/com.google.android.youtube.tv.jpg

- **Wide (16:9, e.g. 640×360)**: used as the full tile. Write the app name into the image.
- **Square (e.g. 512×512)**: centred on a card, and Oriel writes the app name under it.
  If the square has a solid background, the card takes that colour, so the tile looks seamless.
- Keep one format per theme so the tiles look like one family.

Optional `theme.json` in the same folder:

```json
{
  "name": "My Theme",
  "text": "#FFFFFF",
  "card": "#141A2E",
  "wallpaper": "wallpapers/my-wallpaper.jpg",
  "clock": 0
}
```

- `text`: colour of the app name under square icons. `card`: card colour for transparent squares.
- `wallpaper`: a file in `wallpapers/`. With it, the theme also appears in **Oriel options → Theme**.
- `clock`: optional clock style (0–4) to apply with the theme.

Find a package name on the TV: hold OK on an app in Oriel; the name is under the title.

## Classic (single set)

Images placed straight in `icons/` (no folder) still work and show up as the **Classic** theme.
