# What Aegis asks for, and why

Aegis has **no accounts, no sign-in and no ads**, and includes no analytics or tracking libraries. Your medical card, tracks, waypoints and settings are stored **on your phone only**.

## Android permissions

| Permission | Why |
|---|---|
| Location (precise and approximate) | Show where you are, guide you, and record your tracks. |
| Background location, foreground service (location) | Keep recording a track and guiding you while the screen is off. A notification shows while this is running. |
| Notifications | The recording and navigation notice, and the turnaround alarm. |
| Bluetooth (scan, advertise, connect) | Find and talk to other phones running Aegis, for parties and SOS beacons. Works while the app is open on screen. |
| Camera | Scan an invite or share code (QR). |
| Internet and network state | Download map and routing data for a region, and use optional online fallbacks (below). |
| Keep awake | Keep tracking steady while recording. |

## What goes over the network

- **Map and routing data:** regions are downloaded from the project's cloud storage when you ask for them. After that they are used offline.
- **Optional online fallbacks:** when the phone is online and "strict offline" is off, the app can use online services for a route, a place search, or points of interest. Turning on strict offline stops this.
- **Nothing is sent to an Aegis account or server,** because there are none.

## What leaves your phone only when you say so

- **SOS message and trip plan:** Aegis prepares the text and opens your messaging app. **You press send.** Aegis never sends or calls on its own.
- **Shared tracks and waypoints:** exported as a file or a QR code that you hand to someone.
- **Your medical card:** included in an SOS or share **only if you tick it**.
- **Party positions:** shared with party members over Bluetooth while the app is open. Party commands are encrypted; a member's position can be read by other Aegis phones in range, which the app is upfront about.

## Honest limits

This is an early build, tested on one phone. If something looks wrong, please [open an issue](../../issues).
