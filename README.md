# paintwarden-mega-pack

A catalog source (plugin) for [Paintwarden](https://paintwarden.com) with:

| Content | Count |
|---|---|
| Paints (Citadel, Pro Acryl, Vallejo, The Army Painter) | 1,392 |
| Paint schemes | 552 |
| Miniature templates | 4,565 |

## Install

In Paintwarden, open **Settings → Plugins** and add this GitHub repository:

```
opencodexpaint/paintwarden-mega-pack
```

## Format

`source.json`, `catalog.json`, `assets.json` and `images/` follow Paintwarden's source format (`formatVersion: 1`). Every image is listed in `assets.json` with its SHA-256 hash. Increase `version` in `source.json` whenever the catalog or images change.

Paint, brand and product names are trademarks of their respective owners. This project is not affiliated with or endorsed by them.

Images are AVIF, WebP or JPEG, 6,412 files in total.
