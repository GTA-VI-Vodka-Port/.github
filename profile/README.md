# 🍸 GTA VI Vodka Port — Build Notes & Tooling

### 🌴 Named Build | Install Order & Compatibility | Windows PC (port build)

<p align="center">
  <strong>🍸 GTA VI VODKA PORT 🍸</strong>
</p>

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="Download" width="420">
  </a>
</p>

<p align="center">
  <strong>Build Identity • Install Order • Tooling Match • Known Quirks</strong>
</p>

## 🔥 Overview

VODKA is one of the labelled port builds, and the label is the useful part: it gives you something to match against, which a bare folder of files never does. Builds like this run under a loader, and the loader's own quirks decide how the game behaves — which is why the install order below matters more than the patch line.

What is written here is deliberately narrow. Identity first, because half of the failures come from mixing a repack with the wrong loader. Order second, because a loader started at the wrong moment produces a black window that looks exactly like a broken build. Compatibility third — the menu and extender versions that will attach to this specific string.

The honest part is that nothing about it is standardised. A repack with a slightly different file set is not VODKA, and a tool built for a later build will refuse or misdraw. When in doubt, the hash decides.

## 🍸 Identity

- 🍸 **Build String Match** — The loader version and build string are checked together before launch. One without the other is the usual cause of a black window.
- 🔐 **Repack Warning** — Tournament repacks circulate with the name and a different file set. Hash both before treating one as the other.
- 📌 **Pin the Pair** — The loader and the build are pinned as a pair, since a newer loader can change how the game opens.

## 🚀 Install Order

- 🚀 **Dependencies First** — Runtimes go in before anything else, because the build will not get to a menu without them.
- ¶ **Loader After Menu** — The loader starts once the game has reached the main menu, never alongside the splash. That single rule clears most failed attempts.
- 🧊 **Cold Cache Once** — The first launch compiles shaders from empty. The pre-pass finishes before the game is judged.

## 🧰 Tooling Match

- 🧰 **Menu Compatibility** — Kerosene and similar menus match particular loader builds. A menu that opens empty is a version mismatch, not a broken menu.
- 🧩 **Extender Lock** — The script extender carries the same lock and refuses a build it was not written for.
- 🗂️ **Config Paths** — Tool configs live beside the loader, not in the game folder, so an update does not wipe them.

## ⚠️ Quirks

- ⚠️ **Black Window** — Loader started too early, or the wrong loader for the build. Close everything and follow the order again.
- 🔁 **Repack Drift** — A repack's behaviour belongs to the repack. Comparing notes across two of them produces false conclusions.
- 📉 **Removal Exposure** — The build lives on removable repositories like the rest. Local pin or nothing.

## 🧩 Compatibility & Information

- **Related technology:** Grand Theft Auto VI (Rockstar Games) on the unofficial PC port — VODKA is one labelled build with its own loader
- **Platform:** Windows 10 / 11, x64, loader-paired build
- **Category:** Build reference — identity, order, tooling
- **Release status:** Reference build
- **Developer affiliation:** Unofficial — not affiliated with Rockstar Games or the build authors

## 🔗 Download

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="Download" width="420">
  </a>
</p>

gta vi vodka port, gta 6 vodka build, gta vi port loader, vodka port hash, gta vi vodka install, gta vi port black window, gta vi vodka kerosene, gta vi port build string

loader pairing, repack warning, cold shader cache, tooling lock, config paths

gta vi vodka download, gta 6 port named build, gta vi vodka tooling, gta vi port loader order, gta vi vodka archive
