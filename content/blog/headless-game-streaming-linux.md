---
title: "Four Things That Silently Break Headless Game Streaming on Linux"
date: 2026-08-27T15:00:00Z
draft: false
categories:
  - Tech
  - Homelab
tags:
  - Linux
  - Gaming
  - Self-hosting
  - Homelab
  - GNOME
  - systemd
  - Open-Source
description: A weekend of chasing failures that all looked like success — a dialog nobody was there to click, a disconnect that isn't a quit, and a systemd cycle that deletes your unit without telling you.
---

My gaming PC moved from Windows to Linux earlier this month. Everything came across fine except one thing I actually care about: streaming games to another room with [Sunshine](https://github.com/LizardByte/Sunshine) and Moonlight, from a machine sitting in the corner with its monitor switched off.

I wanted two behaviours. When I connect from another room, the desk monitor should go dark and the stream should render on an HDMI dummy plug at a sane 1080p. When I disconnect, the desk monitor should come back and the dummy plug should vanish, so windows stop wandering onto a display that doesn't exist. And the whole thing should survive a cold boot with nobody in the room.

None of that is exotic. Sunshine does it natively on Windows. On Linux it took an afternoon, and every single failure looked like success right up until it didn't.

## The dialog nobody was there to click

Under GNOME on Wayland you can't reconfigure monitors with `xrandr` — it only sees XWayland — and mutter implements neither the wlroots output protocol nor KDE's. The only supported route is mutter's own D-Bus API, `org.gnome.Mutter.DisplayConfig`, so I wrote a small Python script to call `ApplyMonitorsConfig`.

That method takes a "method" argument: verify, temporary, or persistent. Persistent sounded obviously right — I want the change to stick, not evaporate.

It worked perfectly. Then, about twenty seconds later, the monitor came back on by itself.

`PERSISTENT` is the code path GNOME Settings uses when you click **Apply**. It writes your config to disk *and* it puts up the **"Keep these display settings?"** dialog with a revert timer, the one that protects you from picking a mode your monitor can't display. If nobody confirms, it silently undoes the change.

Which is exactly right when a human is sitting there, and exactly wrong when the entire point is that nobody is. My script would dutifully switch the displays, a dialog would appear on a screen no one was looking at, and twenty seconds later everything would snap back — with the script reporting success, because from its perspective the call had succeeded.

`TEMPORARY` applies instantly with no dialog and no revert timer. The only thing it doesn't do is write `monitors.xml`, which turned out to be a feature. More on that shortly.

I went looking for the `ConfirmConfiguration` method to dismiss the dialog programmatically. It doesn't exist on modern mutter — the confirmation lives inside gnome-shell. There is nothing to call. Not using `PERSISTENT` is the whole fix.

## A disconnect is not a quit

Sunshine has a config option called `global_prep_cmd`: a `do` command run before your stream and an `undo` after it. Perfect fit. I wired my script in, tested it, watched the desk monitor go dark on connect and come back on disconnect, and considered the job done.

It wasn't. The `undo` had fired because I'd used Moonlight's **Quit** button. When I merely *disconnected*, nothing happened at all.

The docs describe prep-commands as running "before/after all applications", which I read as "before and after a stream". It actually means before and after the *application*, and a client disconnecting doesn't end the application. Sunshine deliberately keeps the session alive so you can reconnect and pick up where you left off. Sensible design; it just means `undo` doesn't run when you close the client, or when your Wi-Fi drops, or when your phone rings.

So I wrote a small service that watches Sunshine's journal and restores the desk monitor on `CLIENT DISCONNECTED`. Tested it. Worked. One second from disconnect to the monitor coming back.

Then I reconnected, and the desk monitor stayed on.

This is the half that isn't documented anywhere I could find. Because that first session was still alive, reconnecting *resumed* it rather than launching the application again — so `global_prep_cmd` was skipped entirely. The `do` command never ran. The stream came back up in the wrong state, and the logs showed no error, because nothing had failed. Something simply hadn't happened.

My first instinct was to have the watcher handle the connect side too. That doesn't work either, and the reason is worth knowing: Sunshine binds its capture to a specific display connector *before* it logs `CLIENT CONNECTED`. By the time any journal watcher sees the event, the decision has already been made. Reacting to it is structurally too late, and switching displays afterwards would yank the connector out from under a live capture.

The fix is blunter than I'd like. On disconnect, the watcher restores the desk monitor and then *restarts Sunshine*, clearing the stale session so the next connect is genuinely fresh and the prep command runs at the right moment. It costs about seven seconds of downtime while nobody's connected. I'd rather have a correct display than a fast reconnect.

## The bugs that only exist at boot

At this point everything worked. Connect, disconnect, reconnect, all clean, all verified in the logs. I wrote it up and called it finished.

Then I rebooted to check, and the desk monitor came up dark.

Remember `PERSISTENT` writing `monitors.xml`? Those early experiments had left one behind, recording the *streaming* layout — desk monitor disabled, dummy plug on. Mutter was faithfully restoring it on every single boot. My scripts were fine. The state they were fighting had been written to disk hours earlier by code I'd already deleted.

That was the smaller of the two.

The service that restores my monitor on disconnect — the one I'd tested repeatedly and watched work — had **never once run after a boot**. I'd given it `After=` the Sunshine unit, which seemed tidy. But Sunshine is itself ordered against `graphical-session.target`, so my unit was ordered after something ordered after my unit. A cycle. And systemd's response to a cycle is to break it by deleting one of the jobs:

```
Found ordering cycle: sunshine-display-watch.service/start after
  app-dev.lizardbyte.app.Sunshine.service/start after graphical-session.target/start
  - after sunshine-display-watch.service
Job sunshine-display-watch.service/start deleted to break ordering cycle
```

It's in the journal, it's clearly worded, and I had never looked because the service worked every time I started it by hand. It was dead on precisely the unattended path it existed for — the one where I boot the machine remotely and nobody is there to notice.

The ordering wasn't even needed. `journalctl -f` follows a *unit*, whether or not that unit is currently running.

Both of these were invisible to every test I'd run, because I'd been testing the convenient path instead of the real one. If you take one thing from this post: when your thing is supposed to work unattended after a reboot, test it by rebooting. Not by restarting the service.

## The good idea that didn't work

Getting a cold boot to reach a streamable desktop means GDM autologin, because Sunshine can't capture the login screen — it needs a session that already exists. Which does mean the machine now boots straight to an unlocked desktop.

So: lock the screen immediately after autologin. Best of both.

It very nearly works, and the way it fails is instructive. Sunshine's capture reads the framebuffer directly and its input arrives as virtual kernel input devices, so neither goes anywhere near the lock. I locked the session, connected from another room, got a clean view of the lock screen, typed my password over Moonlight, and the desktop appeared. Genuinely delightful.

Then I rebooted, and Moonlight showed the machine as offline.

A *running* Sunshine tolerates a locked session. A Sunshine *starting up* in one does not: the display query returns a resolution of zero by zero, capture initialisation fails, and every encoder fails along with it — while the process stays up and keeps listening on all its ports. It looks completely healthy from the outside and refuses every stream. And since `loginctl` can't unlock a GNOME session, the only way back is typing the password at the machine.

Reverted. I've written it up as a dead end rather than pretending I never tried it, because the half that works is convincing enough that I'd otherwise try it again in six months.

I did briefly consider TPM-backed disk encryption to claw back the security autologin gives up, and talked myself out of that too — with automatic unlock, a thief who takes the whole machine just boots it into my desktop. It would only protect against someone pulling the drive out. Requiring a PIN would fix that and destroy the unattended boot this entire project exists for. Sometimes the honest answer is that you can't have both.

## Where it ended up

Sixteen seconds from power-on to stream-ready, unattended. Connect and the desk monitor goes dark within a second; disconnect and it comes back. The dummy plug stays disabled while I'm sitting at the desk, so nothing wanders onto it.

The scripts are on GitHub as [sunshine-display-swap](https://github.com/cttech-io/sunshine-display-swap), MIT licensed, with all four traps written up in the README. It's been tested on exactly one machine and the README says so.

I also sent a [documentation PR](https://github.com/LizardByte/Sunshine/pull/5562) upstream to Sunshine clarifying the prep-command lifecycle. The disconnect half was already a known request; the reconnect half didn't seem to be written down anywhere, and it's the one that had me convinced my own code was broken.

Four failures, and not one of them produced an error message. A dialog nobody was there to click. A command that quietly didn't run. A config file written hours earlier by deleted code. A systemd unit deleted at boot with a perfectly clear explanation I never read. The lesson isn't really about Sunshine — it's that "no errors in the log" and "working" are different claims, and only one of them is worth trusting.
