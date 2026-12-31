# Aegis OS

**An offline-first navigation, track recorder and safety kit for your phone. It keeps working when your signal doesn't.**

[![Watch the demo](media/poster.jpg)](media/aegis-demo.mp4)

*Demo (2 min 49 s). The trek and the party in the video are simulated: a scripted GPS trip near Manali and simulated friends, driven through the app's own screens.*

---

## Why I built it

Most map apps stop being useful the moment your signal does, and that is exactly when you need them most: on a mountain trail, in a metro tunnel, on a road with no coverage. I wanted one app that keeps guiding you, keeps recording, and keeps you safe when the network is gone, and that is honest with you when it is unsure instead of pretending.

Aegis is the result of months of work and a lot of testing.

## What makes it different

**1. Make your own routes.**
In the mountains there is often no road to follow and no trail on any map. In Aegis you press record and walk. Every step is kept. Save it, and that path is yours: follow it again later, forward or in reverse, all the way back to your tent. Tracks can be shared as Aegis files, GPX or KML, or as a code.

**2. Your group on one map, with no internet.**
Create a party and phones running Aegis find each other directly. Your friends show up on your map and move as they move. If someone is in trouble, their SOS appears in red with how far away they are and an arrow pointing the way.

**3. Safety tools that prepare, never act on their own.**
A medical card that stays on your phone, an SOS message written for you (where you are, who you are), a turnaround alarm so you head back in time, and offline field guides. Aegis prepares everything and **you press send**. It never calls or messages anyone by itself.

**4. It never just stops.**
If the signal gets blurry, Aegis says so instead of guessing. If it drops completely, your route stays on screen and nothing freezes. Gaps in a recorded track are shown as gaps, not as made-up straight lines.

## A quick tour

| Tab | What it does |
|---|---|
| **MAP** | Offline maps, your position, routes, recording, waypoints, party members and SOS markers. |
| **DATA** | Download regions, see saved tracks and waypoints, share or import them (Aegis file, GPX, KML, QR code). |
| **INTEL** | The emergency hub: SOS, your medical card, safety alarm, field guides, and the nearby / party tools. |
| **SYS** | Battery saver, high contrast for bright sun, and a live view of what the phone is doing (GPS, network, sensors). |

## Screenshots

| | | |
|---|---|---|
| ![Recording a track](media/screenshots/01-record-your-own-track.png) | ![Following it back](media/screenshots/02-follow-it-back-in-reverse.png) | ![Weak and lost signal](media/screenshots/03-weak-and-lost-signal.png) |
| Record your own track | Follow it back in reverse | Weak and lost signal, handled honestly |
| ![Party on the map](media/screenshots/04-party-on-the-map.png) | ![Incoming SOS](media/screenshots/05-incoming-sos.png) | ![Medical card](media/screenshots/06-medical-card.png) |
| Your group on the map | An incoming SOS | The medical card (dummy details) |
| ![Turnaround alarm](media/screenshots/07-turnaround-alarm.png) | ![High contrast](media/screenshots/08-high-contrast-and-battery.png) | ![Share and import](media/screenshots/09-share-and-import.png) |
| Turnaround alarm | Battery saver and high contrast | Share and import |

## How it fits together

Short diagrams that explain the app. Start with the first one.

| | |
|---|---|
| [At a glance](diagrams/png/00-at-a-glance.png) | What the app does and who it is for |
| [Architecture](diagrams/png/01-architecture.png) | The layers, from screens to storage |
| [One position, drawn everywhere](diagrams/png/02-position-pipeline.png) | How a GPS fix is cleaned once and used by the dot, the route and the recording |
| [Navigation](diagrams/png/03-navigation.png) | Road, trail and hybrid routes, and what happens when things go wrong |
| [The route line](diagrams/png/04-route-line.png) | Why the line always starts at the dot |
| [Track recording](diagrams/png/05-tracks.png) | From raw fixes to a track you can trust |
| [Emergency hub](diagrams/png/06-emergency-hub.png) | SOS, card, alarm and nearby tools |
| [Nearby radio and parties](diagrams/png/07-radio-and-parties.png) | Phones talking to phones |
| [Sharing and import](diagrams/png/08-sharing-and-import.png) | Every way a track goes out, and one smart way in |
| [Data pipeline](diagrams/png/09-data-pipeline.png) | How regional maps and routing data are prepared and delivered |
| [Quality](diagrams/png/10-quality.png) | The ways the app is checked |

![At a glance](diagrams/png/00-at-a-glance.png)

## Honest status

- **Early build.** Android only for now. It has been run on **one real phone**; most of the testing so far is a GPS simulator that replays metros, tunnels, drifting signal and dead zones.
- **iOS** is built but has not been tested on a real iPhone yet.
- **Nearby radio and parties** work while the app is open on screen, and only between phones running Aegis. Two-phone field tests are still to do.
- Map and routing data for a region are downloaded once and then kept on the phone. Downloading needs a connection.
- Not a replacement for professional rescue services or proper navigation gear. Use it as an extra, not as your only plan.

## Try it (Android)

1. Download the APK from the [latest release](../../releases/latest).
2. Check the file is the one published: `shasum -a 256 aegis-*.apk` should match the value on the release page.
3. Open the APK on your phone. Android will ask once to allow installs from your browser or file app.
4. See [what the app asks for and why](PERMISSIONS.md) before you accept the permissions.

## Feedback

This is the part I care about most: tell me what is confusing, what broke, and what you would add. Open an [issue](../../issues) or comment on the post where you found this.

## About

Built by one person. The source code is private for now. If there is interest, I will open it up.

© All rights reserved. The app, diagrams and media in this repository may not be copied or redistributed without permission.
