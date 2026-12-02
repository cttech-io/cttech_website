---
title: "Building Lighthouse, a game launcher for my Android handheld"
date: 2026-12-02T10:00:00Z
draft: false
categories: ["Tech"]
tags: ["Android", "Open Source", "Gaming", "Kotlin", "AI", "Claude"]
description: "Why I built my own controller-first launcher for the AYN Odin 2 Portal, how it went from idea to daily driver in a day, and what six weeks of releases have taught me."
---

For the last six weeks or so, I have been building **Lighthouse**, an open-source game launcher for Android handhelds. It's the first thing I see when I turn on my AYN Odin 2 Portal, and as of this week it's on its 0.4 release candidate. This post is the story of how it got here.

<img src="/images/lighthouse/home.webp" alt="Lighthouse's HOME page on the Odin 2 Portal, with Continue playing, Favourites and Recently added rows"
     style="width:100%;border-radius:6px;margin:2rem 0;" loading="lazy">

## Background

If you haven't come across them, Android handhelds are basically a phone's insides in a games console shape, with proper sticks, buttons and triggers. The Odin 2 Portal is mine. Out of the box it gives you a normal Android home screen, which is built for a touchscreen, not a controller. So most people install a "frontend" or launcher: an app that replaces the home screen and shows your games as a library of covers, sorted by system, that you can browse with the D-pad and launch straight into the right emulator.

I'd been using a paid launcher for this, and to be fair it did the basics well. Tabs for each system switched with the shoulder buttons, Android games and ROMs in the same library, and a quick setup. But a few things kept bugging me:

**1. Theming**
You could pick from seven preset accent colours and that was about it. My Favourites tab couldn't even have a background.

**2. Covers**
The cover scraper missed some of the apps I use most, like DroidDeck and ARMSX2, and setting a cover by hand was awkward.

**3. Privacy**
It's closed source and ships with Firebase Analytics and Crashlytics. For an app that sits on my home screen and knows everything I play, I'd rather it didn't phone home at all.

None of these are huge on their own. Together, they were enough for me to wonder how hard it would really be to build my own.

## Ground rules

Before writing any code I wrote down a few rules, and they've held up well:

- **No tracking.** No analytics, no crash reporting SDKs, no accounts. Lighthouse only uses the network when you ask it to (fetching covers or game info).
- **Root is optional.** My Portal is rooted, but most people's handhelds aren't. Everything core has to work without it. Root just adds extras, like switching Wi-Fi silently.
- **Fast first.** Animations are nice, but never at the cost of input feeling slow.
- **Clean room.** Nothing from the old launcher, not its code, assets, name or database layout. Lighthouse is written from my own description of what I wanted.
- **Portal first, but not Portal only.** Tuned for the Portal's 1080p screen, without hard-coding anything that would break on other devices.

It's licensed under GPL-3.0, so anyone can read, change and share it.

## Building it with AI

I should be upfront about this, because it's a big part of how Lighthouse exists at all. Like my [Bitwarden bug fix](/blog/fixing-a-bitwarden-bug-with-ai/), Lighthouse was built with [Claude Code](https://www.anthropic.com/claude-code) doing most of the typing. It writes the Kotlin, builds the app, installs it on the device over ADB and takes screenshots to check its own work. My job is deciding what Lighthouse should be, play-testing every build on the Portal and coming back with what's wrong.

To be honest, that split works really well for a project like this. I know exactly how I want a launcher to feel in my hands, and I'm the only one who can tell whether pressing B in a particular menu does the right thing. The git history is public and keeps the trail of how it was built, so there's nothing hidden there.

## From idea to daily driver

The first commit landed on 19 October. By the evening of the same day, every system I play could launch from Lighthouse: Switch games in Eden, PS2 in ARMSX2, GBA and Game Boy through RetroArch's mGBA core, and PC games through DroidDeck. It had covers, a first go at themes and a settings page too.

Version 0.1 was tagged the next day, and that's when it replaced the old launcher as the Portal's home screen. I kept the old one installed as a fallback, just in case. On 21 October I made the repository public and published the first signed release, 0.1.3, so that the first version anyone else saw was one I'd already lived with for a day.

From there, the releases followed what I noticed using it every day:

- **0.2** turned it into a proper daily driver: search, filters, play time, collections and a HOME page with Continue playing, Favourites and Recently added. It took sixteen release candidates, which is a bit embarrassing, because new features kept landing in it instead of waiting for the next version.
- **0.3** added a details page for every game (genre, release date, developer and a description), a List + Details layout, fonts, and a lot of work to make it behave on devices other than mine.
- **0.4**, out as a release candidate now, adds backup and restore. One file holds your settings, favourites, collections, covers and play time, and Lighthouse matches it back up to your games even if they're on a different SD card or a new device.

<img src="/images/lighthouse/list.webp" alt="The List + Details layout, with a cover and game description beside a list of games"
     style="width:100%;border-radius:6px;margin:2rem 0;" loading="lazy">

## What went wrong

Plenty! A few of the more interesting ones:

**RetroArch couldn't see my games.** It's an older-style Android app that needs a storage permission Android had quietly set to "ignore". Lighthouse now checks before launching, and offers to fix it with root or opens the right settings page without.

**Lighthouse had no internet.** LineageOS, which my Portal was running at the time, had blocked network access for the app specifically, so every cover download failed. Lighthouse now spots this and points you at the setting.

**Pokémon games never got covers.** The cover site spells it "Pokémon" with the accent and my ROMs don't, so nothing ever matched. Accents are now ignored when matching.

**On older Android, the controller did nothing until you touched the screen.** Android 11 and 12 start apps in "touch mode", where nothing has focus, so the D-pad had nothing to move.

**libretro covers were broken for everyone.** I only found this one this week, while retaking the screenshots for the project page. I wanted them to show real games rather than made-up ones, and when Lighthouse went to fetch their box art, the libretro thumbnail server turned out to be empty. Lighthouse now falls back to libretro's thumbnail repositories on GitHub instead.

<img src="/images/lighthouse/details.webp" alt="A game's details page with its cover, genre, release date, developer and description"
     style="width:100%;border-radius:6px;margin:2rem 0;" loading="lazy">

## Where it is now

Today Lighthouse can:

- Show your ROMs, Android games, Moonlight streams and PC games (DroidDeck and GameNative) in one library, with a tab per system and a HOME page.
- Launch over 20 systems in the emulator of your choice, from RetroArch cores to Eden, ARMSX2, Dolphin, Azahar and Flycast, and you can pick the emulator per system or per game.
- Find covers from your own images, libretro or SteamGridDB, and game info from the libretro database, the Steam store or Wikipedia.
- Look the way you want, with Carousel, Grid or List + Details views, themes and fonts.
- Give you quick settings for Wi-Fi, Bluetooth, volume and battery without leaving the launcher.

All of it works without root, with no accounts and no analytics. There's also a setup wizard for first-time setup, which in 0.4 can restore a backup too.

<img src="/images/lighthouse/setup.webp" alt="Lighthouse's first-run setup wizard"
     style="width:100%;border-radius:6px;margin:2rem 0;" loading="lazy">

## What's next

The rest of 0.4 is about making Lighthouse safer to rely on: making sure settings always survive updates, an accessibility pass (larger fonts and screen reader support), and getting it listed on IzzyOnDroid so it's easier to install and keep updated. After that comes 1.0.

The bigger thing I need now is testers. I've only been able to try Lighthouse on my own Portal and on emulated screens, and I'd love to know how it does on a Retroid, an Anbernic, an Ayaneo or anything else, especially without root. There's a [10-minute testing guide](https://github.com/cttech-io/lighthouse/blob/main/docs/TESTING.md) and a short [device report form](https://github.com/cttech-io/lighthouse/issues/new?template=device_report.yml). Even one line like "PS2, ARMSX2, reached gameplay" really helps.

## Trying it yourself

Lighthouse is free on [GitHub](https://github.com/cttech-io/lighthouse). You can install it from the [Releases page](https://github.com/cttech-io/lighthouse/releases), or add the repository to [Obtainium](https://github.com/ImranR98/Obtainium) to get updates automatically. It won't replace your current launcher unless you choose it as your Home app, and uninstalling it brings your old one straight back.

I use it as my Home app every day. If you've got an Android handheld, give it a go and let me know what you think.
