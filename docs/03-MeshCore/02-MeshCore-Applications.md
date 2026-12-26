---
sidebar_label: Applications
---
# Apps and Tools for MeshCore

- **[Client Apps](#client-apps)**: apps for talking on the mesh from your phone or computer.
- **[Coverage Maps](#coverage-maps)**: see where the mesh reaches.
- **[Network Analysis](#network-analysis)**: watch and troubleshoot traffic on the mesh.
- **[Custom Firmware](#custom-firmware)**: community firmware built on MeshCore.

:::note
The project descriptions under Coverage Maps and Network Analysis are taken from each project's own website.
:::

## MeshCore Client Apps {#client-apps}
You can find all of the links to the official apps on the [MeshCore](https://meshcore.io) website.

### MeshCore Hardened {#meshcore-hardened}
[MeshCore Hardened](https://github.com/thatSFguy/meshcore-mobile-app) is an independent, open-source MeshCore client for Android. It needs no Google Play Services and nothing phones home: no analytics, accounts, or servers. Messages are encrypted on the phone as well as on the air. It connects over Bluetooth, USB-C, or TCP and covers direct messages, channels, a node map, repeater administration, and firmware updates for nRF52 boards over Bluetooth. It can also show the route a message actually took across the mesh, hop by hop.

It can join a mesh by scanning a settings QR code. See [Quick Setup by QR](./01-Getting-Started.md#quick-setup-by-qr-android) for Michigan's. Install it through [Obtainium](https://obtainium.imranr.dev/) for automatic updates, or grab the APK from the [latest release](https://github.com/thatSFguy/meshcore-mobile-app/releases/latest). Needs Android 8.0 or later; AGPL-3.0.

### MeshCore One
[MeshCore One](https://meshcoreone.com) is a third-party client for iPhone, iPad, and Apple Silicon Macs. It is not the official app, and it is open source under the GPLv3. Alongside the usual messages, channels, and QR contact sharing, it leans into diagnostics: trace path, line of sight analysis, RX logging, and remote management of repeaters and room servers. Free on the [App Store](https://apps.apple.com/us/app/meshcore-one/id6757419477), needs iOS 18 or later; source and sideload builds are on [GitHub](https://github.com/Avi0n/MeshCoreOne).

### MeshCore Open
[MeshCore Open](https://meshcoreopen.org/) is an unofficial, MIT-licensed Flutter app for MeshCore — the open LoRa mesh radio protocol. Pairs to your node over BLE, USB, or TCP from Android, iOS, Linux, macOS, Windows, or web. No internet, no cell service, no accounts. Available on iOS devices via [MeshCore Open TestFlight](https://meshcoreopen.org/install/ios/), and Android [Google Play](https://play.google.com/store/apps/details?id=com.meshcore.meshcore_open).

### CairnOS {#cairnos}
[CairnOS](https://www.cvhvisuals.com/cairn.html) (CAIRN on its website) is a third-party MeshCore client for iPhone and iPad, from CVH Visuals. It can wardrive, mapping where each node was heard, and it works with CarPlay. There are no accounts, analytics or servers, and a demo mode lets you look around without a radio. Free with every feature on the [App Store](https://apps.apple.com/us/app/cairnos/id6819076554); needs iOS 18 or later.

## Coverage Maps {#coverage-maps}

### MeshMapper
[MeshMapper](https://meshmapper.net) visualizes real-world MeshCore coverage using data collected by local mesh operators. Its data comes from observers, both fixed ones and ones out "wardriving", which makes it great for seeing node coverage if your area has been onboarded.

As of August 2026, the following 'zones' have been onboarded and have activity:
- [Detroit / DET](https://det.meshmapper.net) - Covers the greater Detroit metro area.
- [Flint / FNT](https://fnt.meshmapper.net) - Covers Genesee County and parts of Lapeer.
- [Gladwin / GDW](https://gdw.meshmapper.net) - Covers Midland, parts of Mount Pleasant and Houghton Lake, plus Traverse City and, for now, the Upper Peninsula.
- [Kalamazoo / AZO](https://azo.meshmapper.net) - Covers the Kalamazoo area in southwest Michigan.
- [Kent County / Grand Rapids](https://grr.meshmapper.net) - Covers the Grand Rapids Metro area including a few parts of Ottawa county.
- [Midland/Bay City/Saginaw / MBS](https://mbs.meshmapper.net/index.php?lat=43.675&lon=-83.526&zoom=10.35) - Covers parts of Mid Michigan and the Thumb.

### MapMe
[MapMe](https://mapme.sh) is another mesh-mapping tool that visualizes where your MeshCore network actually works. Connect your device via Bluetooth, enable mapping, and as you move around it automatically logs which hexes have coverage based on packets you receive.

### MeshSonar
[MeshSonar](https://meshsonar.com) maps where MeshCore reaches. Pair a companion radio with the free app (iPhone, Android) and drive; each ping shows which repeaters answered. Your region's map is on [meshsonar.com/regions](https://meshsonar.com/regions). Observers can report over MQTT: [meshsonar.com/observers/join](https://meshsonar.com/observers/join).

## Network Analysis {#network-analysis}

### MeshCore Analyzer
[MeshCore Analyzer](https://analyzer.letsmesh.net/map?lat=43.35599&long=-84.7746&zoom=7) is a real-time packet and reliability analysis tool for the MeshCore network aimed at helping repeater owners (MeshCore network operators) improve the reliability, monitor for abuse or bugs, ensure uptime, and optimize the mesh network for everyone's benefit. Packet data is collected by observers (MQTT-connected nodes) and ingested into the service for realtime analysis, enabling the website to "hear" and visualize the network from many perspectives.

### MeshMapper Analyzer {#meshmapper-analyzer}
[MeshMapper Analyzer](https://analyzer.meshmapper.net) is MeshMapper's live packet analyzer, built on the open-source [Beacon](https://github.com/MeshCore-Beacon/beacon-docs). It decodes the packets observers hear and shows the network as it happens: packets, channels, nodes, observers, routes and stats, on a map and in lists.

It's nice to use on your phone with **BEACON Mobile**, Beacon's free app for [iPhone and iPad](https://apps.apple.com/us/app/beacon-mobile/id6818921013) and [Android](https://play.google.com/store/apps/details?id=meshcorebeacon.app). On first launch, tap **Add server** and enter `https://analyzer.meshmapper.net`.

### CoreScope {#corescope}
[CoreScope](https://github.com/Kpa-clawbot/CoreScope/) is a self-hosted, open-source MeshCore packet analyzer. Collects MeshCore packets via MQTT, decodes them in real time, and presents a full web UI with live packet feed, interactive maps, channel chat, packet tracing, and per-node analytics. Perfect for those with a homelab server, or even a spare Raspberry Pi sitting around and want to put it to work.

Michigan has several CoreScope instances. They're all linked, sharing packet data with each other, so each one shows traffic heard across all of them:

- [West Michigan Mesh CoreScope](https://www.westmichmesh.org/map)
- [Detroit CoreScope](https://corescope.timmins.net)
- [Thumb Mesh CoreScope](https://cs.tarratt.net)

## Custom Firmware {#custom-firmware}

Community developers build their own firmware on top of MeshCore, usually to add an on-device interface or a new job for a node. These work on the same mesh as the official firmware.

:::note
These aren't official MeshCore releases, and the MeshCore developers don't support them. Read each project's own install guide before flashing, and set the same radio settings as the rest of the mesh.
:::

### MQTT Observer Firmware
[MQTT Observer Firmware](https://observer.gessaman.com/) turns a MeshCore repeater or room server into an observer: it publishes the packets it hears over Wi-Fi to up to six MQTT brokers. Observers are where tools like [MeshMapper Analyzer](#meshmapper-analyzer) and [CoreScope](#corescope) get their data. Flash it from the MeshCore Observer Flasher on that site, in Chrome or Edge. The source is on [GitHub](https://github.com/agessaman/MeshCore/tree/observer-firmware).

### Cairn
[Cairn](https://github.com/cvhviz/CAIRN) is a fork of the MeshCore companion firmware with its own on-device interface: a full touch interface on larger screens, and compact ones for small screens and repeaters. It's from the same developer as the [CairnOS](#cairnos) app. Free and open source under the MIT license; the [Cairn website](https://www.cvhvisuals.com/cairn.html) lists supported radios and has a browser installer.

### wadamesh
[wadamesh](https://github.com/ALLFATHER-BV/wadamesh) is touch-screen MeshCore companion firmware, with a map, chat, contacts, channels and settings right on the device. It runs on the LilyGo T-Deck and T-Deck Plus, the Heltec V4 with a TFT screen, and other ESP32-S3 boards. Open source under GPL-3.0.

### meshcomod
[meshcomod](https://github.com/ALLFATHER-BV/meshcomod) is companion firmware for Heltec and Seeed boards with an OLED screen, an e-ink screen or none. One build serves USB, Bluetooth and Wi-Fi (TCP) at the same time, so you can use the phone app, the web client and something like Home Assistant together. It's from the same developers as wadamesh, which was split out of it.
