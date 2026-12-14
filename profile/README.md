<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/getvelvet/velvet/master/assets/brand/velvet-lockup-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/getvelvet/velvet/master/assets/brand/velvet-lockup-light.svg">
    <img alt="Velvet" src="https://raw.githubusercontent.com/getvelvet/velvet/master/assets/brand/velvet-lockup-light.svg" width="200">
  </picture>
</h1>

Velvet is a free, self-hosted home cinema built around a simple split: one always-on Rust brain on a machine you already own handles catalogs, artwork, hardware-aware stream ranking, and watch state, so your TVs stay fast even on cheap, low-RAM sticks. Streams play straight through your TV's hardware decoder with no video transcoding.

It runs on Android TV, Google TV, Fire TV, and LG webOS (preview), plus a zero-install browser remote and bedside player served at `/remote` for phones and laptops. Bring your own sources (Wasm plugins, Stremio addons, local folders, or an existing Jellyfin, Plex, or WebDAV library). No Velvet account and no subscription.

### Repos

- [**velvet**](https://github.com/getvelvet/velvet) — Rust brain, Zig TV clients, `/remote` web app, and core metadata plugins (`AGPL-3.0-only`, with an `MIT` wire protocol and WIT plugin ABI).
- [**provider-pack**](https://github.com/getvelvet/provider-pack) — Optional `MIT`-licensed Wasm scraper and debrid plugins.
- [**homebrew-tap**](https://github.com/getvelvet/homebrew-tap) & [**scoop-bucket**](https://github.com/getvelvet/scoop-bucket) — Package manifests for Homebrew and Scoop.

Start at [**getvelvet.tv**](https://getvelvet.tv) or jump into the [install guide](https://github.com/getvelvet/velvet#getting-started).
