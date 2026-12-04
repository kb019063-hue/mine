# Halo balloon (光环气球)

A custom Huawei EMUI / Magic UI theme by **Amy** — soft periwinkle gradients, glossy 3D "Saturn hearts", and a matching white‑and‑navy icon pack.

![Halo balloon cover](docs/cover.jpg)

## What's inside

| Piece | Details |
| --- | --- |
| Theme package | `Halo-balloon.hwt` (FHD, v9.0.102) |
| Themed apps | Launcher, System UI, Contacts/Dialer, Messages, Phone, Phone Recorder, Telecom |
| Wallpapers | Home + unlock wallpapers |
| Icons | 128 masked icons (`icon_mask`/`icon_border` applied) |
| Unlock | Classic slide‑to‑unlock |
| Preview set | `preview/` images inside the package (cover, icons, system UI, contacts, widget) |

## Install

1. Copy `Halo-balloon.hwt` to your phone (USB transfer, Huawei Share, email, cloud link…).
2. Open the file with the **Themes** app (Files → tap the file → *Open with* → Themes).
3. In the Themes app go to **Me → My themes**, pick **Halo balloon**, and tap **Apply**.

> Built for FHD-resolution EMUI/Magic UI devices. On other resolutions most assets still scale fine, but preview crops may look off.

## Repo layout

```
Halo-balloon.hwt   # the theme (zip container)
docs/              # cover + home screen preview for this README
README.md
```

The package is a plain ZIP — unzip it anywhere to inspect or edit the assets, then re-zip (stored folder structure, `description.xml` at the root) to rebuild the `.hwt`.

## Changelog

### v9.0.102 — polish pass
- **Real red restored:** `emui_functional_red` was accidentally set to the accent purple (`#7d7db0`) in six packages — warnings, missed-call badges etc. now use `#fa2a2d` (matching the Messages package).
- **Stock-blue leftovers removed:** thirteen `#007dfe` (stock Huawei blue) entries in the Launcher, Contacts and Phone color maps now use the theme accent `#7d7db0`, so switches, checkboxes and in-call highlights match the rest of the theme.
- **Folder labels fixed:** `folder_app_text_color` was white-on-white (`#ffffff` on `#fcfcff`) — app names inside folders were invisible; now `#242424`.
- **Home wallpaper legibility:** added a soft white veil over the icon-grid band and dock area (middle showcase untouched) so black icon labels read clearly.
- **Dialer/Contacts legibility:** the search bar background and list dividers were fully transparent (`#00…` alpha) — now solid `#fcfcff` / `#cacaca`.
- Renamed the package from the UUID `0E20F9…hwt` to `Halo-balloon.hwt`, cleaned up `description.xml` (title, ASCII `!`), bumped to v9.0.102.

> Note: the `preview/` screenshots inside the package and `docs/home-preview.jpg` predate this pass, so they still show the un-veiled wallpaper.

### v9.0.100 — original release
- "Halo balloon" by Amy — wallpapers, icon pack, System UI / Launcher / Contacts / Messages / Phone theming.

## Credits

- Design & artwork: **Amy**
