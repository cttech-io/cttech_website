---
title: "Lighthouse"
date: 2026-12-22T09:04:00Z
draft: false
description: "A free, open-source game launcher for Android handhelds, built to be driven entirely from a controller. No ads, no accounts, no tracking."
menus:
  main:
    parent: Apps
    weight: 30
---

<div class="app-header">
    <img src="/images/lighthouse/icon.png" alt="Lighthouse app icon" width="110" height="110">
    <div class="app-header-text">
        <p>A free, open-source game launcher for Android handhelds. Lighthouse puts your emulated games, Android games, PC games and streaming in one library, and you can drive all of it from the controller.</p>
    </div>
</div>

<img src="/images/lighthouse/home.webp" alt="Lighthouse's HOME page, with Continue playing, Favourites and Recently added rows" style="width:100%;border-radius:6px;margin:1rem 0 2rem;">

<div class="app-badge">
    <a class="button primary" href="https://github.com/cttech-io/lighthouse/releases/latest">Download the APK</a>
    <a class="button secondary" href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/cttech-io/lighthouse">Add to Obtainium</a>
</div>

## Key Features
<ul style="list-style: none; padding: 0;">
{{< feature >}}**Finds your games for you** on internal storage and SD cards, and picks up new ones within seconds of you copying them over{{< /feature >}}
{{< feature >}}**More than 20 systems**, from the NES to the Switch, with a choice of emulator for each platform{{< /feature >}}
{{< feature >}}**PC games and streaming** through Moonlight, DroidDeck and GameNative{{< /feature >}}
{{< feature >}}**A HOME page** with Favourites, Continue playing and Recently added, in the order you like{{< /feature >}}
{{< feature >}}**Three layouts** for each platform: Carousel, Grid, and List with details{{< /feature >}}
{{< feature >}}**Covers and game info**, with a picker for any cover you want to change{{< /feature >}}
{{< feature >}}**Themes**: use a built-in one or write your own{{< /feature >}}
{{< feature >}}**No root needed**. If your device is rooted, you get a few optional extras{{< /feature >}}
</ul>

<img src="/images/lighthouse/list.webp" alt="A PlayStation 2 tab in the List layout, with the selected game's cover and description" style="width:100%;border-radius:6px;margin:2rem 0 1rem;" loading="lazy">
<img src="/images/lighthouse/grid.webp" alt="A Game Boy Advance tab in the Grid layout, with box art" style="width:100%;border-radius:6px;margin:1rem 0;" loading="lazy">
<img src="/images/lighthouse/details.webp" alt="A game's details page, with its description, genre and release date" style="width:100%;border-radius:6px;margin:1rem 0 2rem;" loading="lazy">

## Private by design
There are no analytics, accounts or ads. Lighthouse only goes online to fetch covers and game info, when you ask it to or if you turn on the automatic options. If it crashes, the report stays on your device unless you choose to send it. The [README](https://github.com/cttech-io/lighthouse#privacy) lists every service it uses.

## Requirements
An Android handheld running Android 11 or later, and the emulators you want to use. I use Lighthouse every day on an AYN Odin 2 Portal. It's also been tested on emulated screens the size of other popular handhelds.

[Obtainium](https://github.com/ImranR98/Obtainium) keeps Lighthouse up to date for you. If you download the APK yourself, you can [check it's genuine](https://github.com/cttech-io/lighthouse/blob/main/SECURITY.md#verifying-a-release) before installing.

## Help test it
If you have a handheld other than the Odin 2 Portal, I'd love to know how Lighthouse runs on it. The [testing guide](https://github.com/cttech-io/lighthouse/blob/main/docs/TESTING.md) has what to try, and even a one-line report is useful.

## Feedback and source code
Lighthouse is licensed under GPL-3.0, and the code is [on GitHub](https://github.com/cttech-io/lighthouse). Report bugs or request an emulator in the [issues](https://github.com/cttech-io/lighthouse/issues), or email [lighthouse@cttech.io](mailto:lighthouse@cttech.io).

You can also read [how I built it](/blog/building-lighthouse-launcher/).

---

<small>Lighthouse is an independent project. It doesn't include any games, BIOS files or emulators. Game artwork and trademarks belong to their respective owners. Android is a trademark of Google LLC.</small>
