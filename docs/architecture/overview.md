# Architecture overview

- Status: Current (v1.0.2)
- Owner: @rokogan
- Last reviewed: 2026-11-19

## Shape

One file, [`x-quran-font.user.js`](../../x-quran-font.user.js), run by a userscript manager on x.com and twitter.com at `document-start`. There is no server, no build, no stored state and no runtime dependency. [ADR-0001](decisions/0001-default-to-a-modular-monolith.md) applies only trivially: there is one module.

```mermaid
flowchart LR
    User[Reader in Brave] --> X[x.com page]
    Manager[Violentmonkey] -->|injects| Script[x-quran-font.user.js]
    Manager -->|install time: @resource| CDN[jsDelivr: Fontsource Scheherazade New 5.3.0]
    Manager -->|update checks: @updateURL| Raw[GitHub raw main]
    Script -->|reads post text, sets data-quran-font| X
    Script -->|FontFace from bytes| Fonts[document.fonts]
```

## Flow

1. **Font.** `GM_getResourceURL('quranFont', false)` returns the font the manager cached at install, as a `data:` URL. The script decodes it to bytes and adds `new FontFace('X Quran Font', bytes)` to `document.fonts`. No URL is fetched, so X's CSP does not apply. See [ADR-0002](decisions/0002-load-the-font-from-its-bytes.md).
2. **Style.** One `<style>` rule targets `[data-quran-font]` and sets the font, `1.5em` size and `1.9` line height. Descendant spans inherit them. `em` follows the size the text inherits from the page (15px by default); X's root is 16px, so `rem` would not.
3. **Detection.** A `MutationObserver` on the whole document (child lists and text) queues at most one scan per animation frame. Each scan re-tests every post text and toggles `data-quran-font`. Post text is a `[dir="auto"]` block inside a post (`[role="article"]` in timelines, a plain `article` for the post opened on its own page) that either has a `lang` attribute or holds the span whose id ends in `-text`. Quoted posts' text has `lang`; display names have neither. Re-testing on every scan keeps the mark right when X re-renders or swaps text.

State lives in a `data-*` attribute because X rewrites `class` on re-render.

## External contracts the script relies on

| Contract | Owner | If it changes |
| --- | --- | --- |
| Post text is a `[dir="auto"]` block with `lang` or a child id ending in `-text`, inside `[role="article"]` or `article` (X's redesign, December 2026) | X | Nothing matches; X's normal look returns |
| Post text inherits X's base text size | X | Size scales differently; adjust `FONT_SIZE` |
| `GM_getResourceURL(name, false)` returns a `data:` URL | Violentmonkey and Tampermonkey | Font decoding fails; posts still enlarge |
| Pinned Fontsource 5.3.0 file on jsDelivr | jsDelivr/npm (immutable versions) | Install fails to fetch the font |
| `raw.githubusercontent.com/roko-tech/x-quran-font/main/x-quran-font.user.js` | This repository | Installed copies stop receiving updates |

## Data

The script reads post text in the page and writes only the `data-quran-font` attribute and one style element. It stores and sends nothing. See the [threat model](../security/threat-model.md).

Decisions are indexed in [decisions/README.md](decisions/README.md).
