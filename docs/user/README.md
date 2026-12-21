# User guide

## Install

1. Install [Violentmonkey](https://violentmonkey.github.io/) (or Tampermonkey) in Brave or Chrome.
2. Open the [raw script](https://raw.githubusercontent.com/roko-tech/x-userscripts/main/x-quran-font/x-quran-font.user.js) and click **Install**. The manager downloads the font once, about 80 KB, from jsDelivr.
3. Reload x.com. Posts with Quran verses now appear larger, in Scheherazade New.

Updates: the manager checks the same raw URL and installs any version with a higher `@version`. If you installed before v1.0.2, reinstall once from the link above to pick up the update URL.

If you edit the script yourself, a later update will overwrite your edits. Turn off **Allow update** in the script's settings to keep them.

## Which posts change

A post is restyled when its text contains either:

- Uthmani script: alef wasla (ٱ) or a Quranic annotation mark such as ۖ ۗ ۚ ۡ ۥ ۦ; or
- full vocalisation in ordinary spelling: at least 20 harakat, and at least one haraka for every two Arabic letters.

Everything else, including Arabic with only a few harakat, keeps X's normal look.

![X's default font compared with the candidate fonts](font-comparison.jpg)

1 = X's default, 2 = Scheherazade New (used), 3 = Noto Naskh Arabic, 4 = Amiri Quran (its verse-number brackets break).

## Settings

Edit the script in Violentmonkey, then save:

| Change | Where |
| --- | --- |
| Text size | `FONT_SIZE`, default `1.5em` (1.5 times X's own text size) |
| Line spacing | `LINE_HEIGHT`, default `1.9` |
| Font | the `@resource quranFont` URL. Noto Naskh Arabic: `https://cdn.jsdelivr.net/npm/@fontsource/noto-naskh-arabic@5.3.0/files/noto-naskh-arabic-arabic-400-normal.woff2` |

After changing `@resource`, reinstall the script so the manager downloads the new font.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Verses are bigger but still look like the old font | The font did not load | Reinstall the script so the manager downloads the font again. In the console, `[...document.fonts].map(f => f.family + ':' + f.status)` should include `X Quran Font:loaded`. |
| A Quran post is not restyled | It has no Uthmani marks and fewer than 20 harakat, such as a short verse in ordinary spelling | Known limitation; see below. |
| An ordinary post is restyled | It is fully vocalised (poetry, a du'a) | Expected: the detection treats any fully vocalised text as verse-like. |

## Privacy

The script reads post text only in your browser and sends nothing anywhere. The only network requests come from the userscript manager: downloading the font from jsDelivr at install time, and checking GitHub for script updates.

## Known limitations

- Short verses typed in ordinary spelling with fewer than 20 harakat are not detected.
- Translated posts, the post composer and direct messages are not restyled; only post text, including quoted posts, is.
- Verse numbers and Latin text use X's normal font, because the bundled font covers Arabic only.
- Tested in Brave with Violentmonkey on Windows. Other browsers and managers have not been tested.
