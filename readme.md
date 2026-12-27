# Awesome Meshtastic List [![Awesome List Badge](./media/awesome-list-badge.svg)](https://awesome.re)

![Awesome Meshtastic List Logo](media/awesome-meshtastic-list-logo.svg)

This is a curated list of useful resources, tools, tutorials, projects, and community contributions related to the Meshtastic open-source mesh communication project. Whether you're a beginner or advanced user, this list helps you explore and get the most out of your Meshtastic devices.

## Contents

- [Official Source Code Repositories](#official-source-code-repositories)
  - [Core Repositories](#core-repositories)
  - [Mobile, Web and Desktop Clients](#mobile-web-and-desktop-clients)
  - [Device Interaction and Integrations](#device-interaction-and-integrations)
  - [Tools & Utilities](#tools--utilities)
  - [Hardware and Sensors](#hardware-and-sensors)
- [How Tos](#how-tos)
- [Applications](#applications)
  - [Official Apps](#official-apps)
  - [Community Apps](#community-apps)
- [Hardware Stores](#hardware-stores)
- [Software Projects](#software-projects)
- [Standalone Firmware](#standalone-firmware)
- [Hardware Projects](#hardware-projects)
  - [Solar Powered Hardware Projects](#solar-powered-hardware-projects)
  - [Fun Hardware Projects](#fun-hardware-projects)
  - [Inspiring Hardware Projects](#inspiring-hardware-projects)
- [Communities](#communities)
  - [Official Community](#official-community)
  - [Unofficial Communities](#unofficial-communities)
- [Local Groups](#local-groups)
  - 🇦🇷 [Argentina](#argentina)
  - 🇦🇲 [Armenia](#armenia)
  - 🇦🇺 [Australia](#australia)
  - 🇦🇹 [Austria](#austria)
  - 🇧🇸 [Bahamas](#bahamas)
  - 🇧🇪 [Belgium](#belgium)
  - 🇧🇷 [Brazil](#brazil)
  - 🇧🇬 [Bulgaria](#bulgaria)
  - 🇨🇦 [Canada](#canada)
  - 🇨🇳 [China](#china)
  - 🇨🇴 [Colombia](#colombia)
  - 🇩🇰 [Denmark](#denmark)
  - 🇫🇮 [Finland](#finland)
  - 🇫🇷 [France](#france)
  - 🇩🇪 [Germany](#germany)
  - 🇮🇳 [India](#india)
  - 🇮🇱 [Israel](#israel)
  - 🇮🇹 [Italy](#italy)
  - 🇯🇵 [Japan](#japan)
  - 🇱🇻 [Latvia](#latvia)
  - 🇱🇹 [Lithuania](#lithuania)
  - 🇲🇾 [Malaysia](#malaysia)
  - 🇲🇽 [Mexico](#mexico)
  - 🇳🇱 [Netherlands](#netherlands)
  - 🇳🇿 [New Zealand](#new-zealand)
  - 🇵🇱 [Poland](#poland)
  - 🇵🇹 [Portugal](#portugal)
  - 🇸🇮 [Slovenia](#slovenia)
  - 🇿🇦 [South Africa](#south-africa)
  - 🇪🇸 [Spain](#spain)
  - 🇸🇪 [Sweden](#sweden)
  - 🇹🇼 [Taiwan](#taiwan)
  - 🇹🇷 [Türkiye](#türkiye)
  - 🇺🇦 [Ukraine](#ukraine)
  - 🇬🇧 [United Kingdom](#united-kingdom)
  - 🇺🇸 [United States](#united-states)
- [Contribute](#contribute)
- [License](#license)
- [Trademark Notice](#trademark-notice)

## Official Source Code Repositories

### Core Repositories

These repositories are at the heart of the Meshtastic project, containing firmware, APIs, and other essential code.

- [firmware](https://gitHub.com/meshtastic/firmware) - Meshtastic device firmware.
- [protobufs](https://gitHub.com/meshtastic/protobufs) - Protobuf definitions for Meshtastic.
- [web-flasher](https://gitHub.com/meshtastic/web-flasher) - Online flasher for Meshtastic device firmware.
- [meshtastic](https://gitHub.com/meshtastic/meshtastic) - Meshtastic project website and documentation.
- [api](https://gitHub.com/meshtastic/api) - Meshtastic Website API.


### Mobile, Web and Desktop Clients

These repositories offer various client applications for different platforms.

- [web](https://gitHub.com/meshtastic/web) - Meshtastic Web Client.
- [Meshtastic-Apple](https://gitHub.com/meshtastic/Meshtastic-Apple) - iOS, iPadOS & macOS Clients for Meshtastic.
- [Meshtastic-Android](https://gitHub.com/meshtastic/Meshtastic-Android) - Android app for Meshtastic.
- [network-management-client](https://gitHub.com/meshtastic/network-management-client) - Desktop client for offline deployment and mesh network management.


### Device Interaction and Integrations

Repositories related to firmware, device configuration, interactions and integrations

- [home-assistant](https://gitHub.com/meshtastic/home-assistant) - Home Assistant integration for Meshtastic.
- [python](https://gitHub.com/meshtastic/python) - Python CLI and API for interacting with Meshtastic devices.
- [node-red-contrib-meshtastic](https://gitHub.com/meshtastic/node-red-contrib-meshtastic) - Node-RED integration for Meshtastic.
- [Meshtastic-arduino](https://gitHub.com/meshtastic/Meshtastic-arduino) - Arduino drivers for interfacing with Meshtastic nodes over WiFi and Serial.
- [firmware-ota-wifi](https://gitHub.com/meshtastic/firmware-ota-wifi) - WiFi-based OTA (Over The Air) firmware updates for Meshtastic devices.
- [nrf52_factory_erase](https://gitHub.com/meshtastic/nrf52_factory_erase) - Firmware for factory erasing the nRF52 chips used in Meshtastic devices.
- [firmware-ota](https://gitHub.com/meshtastic/firmware-ota) - BLE-OTA Mini firmware for Meshtastic devices.
- [rust](https://gitHub.com/meshtastic/rust) - A Rust library for interacting with Meshtastic radios.
- [c-sharp](https://gitHub.com/meshtastic/c-sharp) - C#/.NET command-line interface and library for Meshtastic.


### Tools & Utilities

For managing, simulating, and testing Meshtastic networks and devices.

- [meshtasticator](https://gitHub.com/meshtastic/meshtasticator) - Simulator for Meshtastic, supporting discrete-event and interactive simulations.
- [meshTestic](https://gitHub.com/meshtastic/meshTestic) - End-to-end test suite for Meshtastic devices.
- [meshtastic-site-planner](https://gitHub.com/meshtastic/meshtastic-site-planner) - Site planning tool based on RF analysis using SPLAT! software.
- [mqtt](https://gitHub.com/meshtastic/mqtt) - MQTT broker boilerplate designed for Meshtastic's native packet-aware MQTT support.
- [RadioHead](https://gitHub.com/meshtastic/RadioHead) - A fork of the RadioHead library, with custom fixes for Meshtastic devices.


### Hardware and Sensors

Repos related to the hardware components and sensor integration for Meshtastic.

- [antenna-reports](https://gitHub.com/meshtastic/antenna-reports) - Community-contributed antenna testing reports and evaluations for Meshtastic devices.
- [enclosures](https://gitHub.com/meshtastic/enclosures) - 3D models for enclosures used in Meshtastic devices.
- [i2c-sensor](https://gitHub.com/meshtastic/i2c-sensor) - Arduino boilerplate for creating custom I2C sensors for Meshtastic.
- [ETHClass2](https://gitHub.com/meshtastic/ETHClass2) - Provides ETHClass2 integration for Meshtastic, originally from LilyGO T-ETH series.


## How Tos

- [LoRa Mesh Atlas](https://lorameshatlas.com/) - Independent, source-linked Meshtastic and MeshCore device comparisons, with a device finder and beginner guides.
- [Meshtastic for Makers](https://www.youtube.com/watch?v=qjJIVBOWvfc&list=PLPK2l9Knytg6jzOfcqk5y0iBH48ZATVVD) - A 1-hour video course that teaches you how to use the LoRa-powered Meshtastic network to wirelessly send data with microcontrollers, covering setup, sensor data transmission, hardware control, and MQTT integration for long-range maker projects.
- [Disaster Comms with Meshtastic + MeshCore](https://pamfinds.com/guides/disaster-comms-meshtastic-meshcore/) - A practical guide to surviving infrastructure meltdown with LoRa mesh radios, covering a 3-node household kit (Heltec base station, T-Beam go-bag node with GPS, RAK WisBlock solar relay), pre-event configuration to lock in before the disaster hits, realistic range expectations (3-15 mi per hop), power budgeting for week-long unattended runtime, and the Meshtastic vs MeshCore tradeoff for household vs city-scale deployments.
- [Meshtastic: Off-Grid Texting on $30 Radios](https://www.grep.tips/articles/meshtastic-off-grid-texting) - An explainer for first-time users covering how messages hop by managed flooding with a three-hop default, the difference between the public default channel and a private keyed channel, first-node hardware costs, and realistic 2-5 km link ranges.
- [Fallback Atlas: Meshtastic vs MeshCore vs Reticulum](https://fallbackatlas.com/mesh-compare/) - Side-by-side comparison of Meshtastic, MeshCore and Reticulum covering routing models, nRF52 vs ESP32 power draw and starter kits, plus a Mesh Hop & Solar Node Planner for link margin and hop limits.


## Applications


### Official Apps

 Official **Android** application allows you to connect to your Meshtastic device from your Apple tablet and phone via Bluetooth, Wi-Fi (if on the same network) or USB On-The-Go (OTG).

- [Official Android App on Google Play](https://play.google.com/store/apps/details?id=com.geeksville.mesh)
- [Official Android App on F-Droid](https://f-droid.org/packages/com.geeksville.mesh/)
- [Official Android App Sideloading via GitHub](https://gitHub.com/meshtastic/Meshtastic-Android/releases/latest)

Official **macOS, iPhone, and iPad** application allows you to connect to your Meshtastic device from your Apple desktop, laptop, tablet and phone via Bluetooth, Wi-Fi (if on the same network) or USB On-The-Go (OTG).

- [Official iOS and macOS App on Apple App Store](https://apps.apple.com/us/app/meshtastic/id1586432531)

Official **Web Client** is a browser-based interface that allows users to manage and configure their Meshtastic devices, offering functionalities such as messaging, device settings, and location tracking, all without the need for a mobile app.

- [Official hosted version](https://client.meshtastic.org)
- [Official web flasher](https://flasher.meshtastic.org/)
- [Served directly from an ESP32 based node](http://meshtastic.local)

### Community Apps

**Mesh-Tac-Toe** is the world's first Tic-Tac-Toe game designed for the open Meshtastic network.

- [Mesh-Tac-Toe on Google Play](https://play.google.com/store/apps/details?id=com.specfive.meshtactoe)

**CheckTastic** is a checkers game designed for the open Meshtastic network, showcasing how low-bandwidth, long-range LoRa technology can enable multiplayer gaming beyond traditional messaging.

- [CheckTastic on Google Play](https://play.google.com/store/apps/details?id=com.specfive.checkers)

**MeshChess** is a chess game designed for the open Meshtastic network, utilizing low-bandwidth, long-range LoRa technology to enable off-grid multiplayer gameplay.

- [MeshChess on Google Play](https://play.google.com/store/apps/details?id=com.specfive.chess)


## Hardware Stores

Reputable stores known for offering high-quality hardware, organized alphabetically.

- [AT Labs](https://at-labs.tech) - <sub><sup>(Jonesborough, Tennessee, USA)</sup></sub> Specializes in developing rugged Mobile Ad Hoc Network (MANET) radios, including their flagship RM-1 series, designed for resilient off-grid communication.

- [B&Q Consulting](https://store.bqvoy.com/) - <sub><sup>(Shenzhen, Guangdong, China)</sup></sub> Personal R&D lab and documentation hub by Neil Hao, focusing on embedded systems, RF design, and open-source hardware projects like Meshtastic mesh devices and smart home technologies.

- [Canary Radio](https://canaryradio.io) - <sub><sup>(Portland, Oregon, USA)</sup></sub> Specializes in rugged, ready-to-use Meshtastic-compatible communication devices like the CanaryOne, designed for reliable off-grid networking in austere environments.

- [HELTEC®](https://heltec.org) - <sub><sup>(Wan Chai, Hong Kong SAR, China)</sup></sub> Specializes in designing and manufacturing IoT hardware solutions, including LoRa, LoRaWAN, and Wi-Fi HaLow devices, catering to both makers and industrial automation sectors with products like development boards, gateways, and sensors.

- [LILYGO®](https://lilygo.cc) - <sub><sup>(Shenzhen, Guangdong, China)</sup></sub> Specializes in the development, manufacturing, and distribution of IoT (Internet of Things) products.

- [Pileup Communications](https://pileupdx.com) - <sub><sup>(Stockholm, Sweden)</sup></sub> E-Commerce site offers software‑defined radio transceivers, receivers, antennas, and accessories for ham‑radio and professional operators across Europe and beyond.

- [RAK®](https://store.rakwireless.com) - <sub><sup>(Wan Chai, Hong Kong SAR, China)</sup></sub> Specializing in modular, easy-to-deploy hardware and software for Mestastic, LoRaWAN®, 5G, and edge computing applications.

- [Rokland Technologies](https://store.rokland.com) - <sub><sup>(Gainesville, Florida, USA)</sup></sub> Specializes in Meshtastic, LoRaWAN, Wi-Fi, and 4G/5G solutions, and is North America's largest authorized distributor for ALFA Network and RAKwireless products.

- [Seeed Studio®](https://www.seeedstudio.com) - <sub><sup>(Shenzhen, Guangdong, China)</sup></sub> Specializes in IoT hardware, open-source modules, edge computing devices, and agile manufacturing services.

- [Spec5](https://specfive.com) - <sub><sup>(Florence, Texas, USA)</sup></sub> Specializes in advanced off-grid communication solutions, offering Meshtastic-enabled devices and mesh networking tools.

- [Yeti Wurks](https://www.yetiwurks.com) - <sub><sup>(Blaine, Minnesota, USA)</sup></sub> Specializes in custom firearm accessories for platforms like the CZ Scorpion Evo III, and has recently expanded into off-grid communication solutions with Meshtastic-compatible devices.


## Software Projects

- [How to Visualize Meshtastic Telemetry on Grafana](https://hackaday.io/project/202156-how-to-visualize-meshtastic-telemetry-on-grafana) - Integrates Meshtastic telemetry data with Grafana through Telemetry Harbor, enabling real-time visualization and analysis of device metrics and location data.

- [MultiMesh](https://gitHub.com/paulocode/multimesh) - The source code for a cross-platform Meshtastic mobile app for iOS and Android, built using Flutter.

- [MeshLink (Beta)](https://gitHub.com/Murturtle/MeshLinkBeta) - A Python-based tool that bridges Meshtastic and Discord, offering messaging, mesh data sharing, and plugin-driven mesh-only features like weather, ping, and HF condition checks.

- [The Harbor Meshtastic Integration](https://gitHub.com/TelemetryHarbor/harbor-meshtastic) - Seamlessly connect your Meshtastic device to Telemetry Harbor to stream and visualize telemetry data with Grafana.

- [Meshtastic Web API](https://gitHub.com/bmswens/Meshtastic-Web-API) - A RESTful interface to interact with a Meshtastic node via a serial connection.

- [Mesh Metrics](https://gitHub.com/cordelster/mesh-metrics) - Poll Meshtastic repeaters over the mesh network without internet access, using this script with Prometheus-compatible monitoring setups.

- [Node-RED Messages Node](https://gitHub.com/danpeig/node-red-meshtastic-msg) - It allows sending and receiving packets to a Meshtastic mesh network thru a device connected via HTTP.

- [Connect - A Nodeless MQTT Client for Meshtastic](https://gitHub.com/pdxlocations/connect) - A standalone Python client for communicating with Meshtastic devices via MQTT.

- [Contact - A Console UI for Meshtastic](https://gitHub.com/pdxlocations/contact) - A terminal-based Python chat and configuration client for Meshtastic devices.

- [MeshSat](https://github.com/meshsat/meshsat) - An open-source gateway for a Raspberry Pi that bridges a Meshtastic mesh to Iridium satellite, SMS, APRS, TAK and Reticulum, so messages can leave the mesh when there's no internet.

- [ridgehop](https://github.com/Joaquincuevas/ridgehop) - A command-line tool and MCP server that checks whether one node reaches another over real terrain (Copernicus GLO-30, ITM / Longley-Rice), suggests repeater sites, computes coverage and checks every pair of nodes in a mesh.


## Standalone Firmware

Firmware and on-device user interfaces that let a handheld Meshtastic device send and receive messages on its own, without a paired phone or computer.

- [Meshtastic UI (MUI)](https://gitHub.com/meshtastic/device-ui) - The official on-device touchscreen interface for TFT devices such as the LILYGO T-Deck, T-Deck Plus and T-Lora Pager, selectable in the Meshtastic Web Flasher. See the [Meshtastic UI docs](https://meshtastic.org/docs/configuration/device-uis/meshtasticui/).

- [Meshtastic Standalone UI](https://gitHub.com/meshtastic/standalone-ui) - Official firmware that runs MUI on ESP32 TFT display boards (LILYGO T-HMI, WT32-SC01 Plus, ESP32-4848S040, Makerfabs MaTouch and others) connected to a Meshtastic radio over serial, plus a native Linux client.

- [Camillia](https://gitHub.com/oumike/camillia-mt) - Meshtastic-compatible firmware for ESP32 handhelds including the LILYGO T-Deck, T-Lora Pager, M5Stack Cardputer, Heltec V4 with TFT and Elecrow ThinkNode M9, featuring eight channels, browser-based setup and YAML config import/export via microSD.

- [Plai](https://gitHub.com/d4rkmen/plai) - A standalone Meshtastic messaging terminal for the M5Stack Cardputer ADV with the Cap LoRa module, with no Wi-Fi or BLE, storing profiles, message history and the node database on SD card.

- [Meshtastic ADV](https://gitHub.com/anton-vinogradov/meshtastic-adv) - A keyboard-first Meshtastic client for the M5Stack Cardputer ADV that runs standalone on the Cap LoRa-1262 or as a companion to any stock node over BLE, with one-click browser install.

- [Meshtastic for Cardputer ADV](https://gitHub.com/mariovirgili/Meshtastic-for-Cardputer-ADV) - A fork of the Meshtastic firmware adapted to run standalone on the M5Stack Cardputer ADV with the Cap LoRa-1262.

- [Trail Mate](https://gitHub.com/vicliu624/trail-mate) - An offline-first handheld firmware for GPS navigation, team awareness and off-grid messaging over Meshtastic, MeshCore and Reticulum, targeting the LILYGO T-Lora Pager, T-Deck and other ESP32 and nRF52 devices.


## Hardware Projects

- [A Major Solution to a Miner Problem](https://meshtastic.org/blog/a-major-solution-to-a-miner-problem/) - How to repurpose an unused LoRa-based cryptocurrency mining device into functional Meshtastic node.


### Solar Powered Hardware Projects

- [Harbor Breeze Mesh Node Hack](https://hackaday.io/project/194509-harbor-breeze-mesh-node-hack) - Repurposes a $15 Harbor Breeze solar LED light as a waterproof enclosure to create a solar-powered, weatherproof Meshtastic LoRa node using a WisBlock-based development board.

- [Meshtastic or Helium Ultrasonic WX Station](https://hackaday.io/project/196990-meshtastic-or-helium-ultrasonic-wx-station) - Transforms the Ecowitt WS85 weather station into a Meshtastic-enabled device by modifying its hardware to output serial data, enabling it to transmit weather telemetry over a LoRa mesh network.

- [Meshtastic Solar Buoy](https://www.instructables.com/Meshtastic-Solar-Buoy/) - Converts a waterproof solar fishing buoy lamp into a rugged, solar-powered Meshtastic node for long-range mesh communication.

### Fun Hardware Projects

- [MeshTIEstick: The Wearable LoRa Meshtastic Node](https://www.youtube.com/watch?v=2Wf6BcZS3AY) - Turning a necktie into a fully functional mesh node.


### Inspiring Hardware Projects

These aren't directly related to Meshtastic but may inspire you.

- [ARMAWATCH & ARMACHAT - long range radio messengers](https://hackaday.io/project/171790-armawatch-armachat-long-range-radio-messengers) - Long-range radio communicator featuring a QWERTY keyboard, LoRa connectivity, and a color display, designed for off-grid messaging and disaster resilience.


## Communities


### Official Community

- [Official Bluesky](https://bsky.app/profile/meshtastic.org)
- [Official Discord Server](https://discord.com/invite/ktMAKGBnBs)
- [Official Facebook](https://facebook.com/themeshtastic)
- [Official GitHub Discussions](https://gitHub.com/orgs/meshtastic/discussions)
- [Official Instagram](https://www.instagram.com/themeshtastic/)
- [Official Mastodon](https://mastodon.social/@meshtastic)
- [Official Reddit](https://www.reddit.com/r/meshtastic/)
- [Official Telegram](https://t.me/meshint)
- [Official Threads](https://www.threads.com/@themeshtastic)
- [Official X (formar Twitter)](https://x.com/TheMeshtastic)
- [Official YouTube](https://www.youtube.com/@Meshtastic)


### Unofficial Communities

- [Meshtastic - English](https://t.me/meshtastic_eng) - <sub><sup>(Telegram)</sup></sub>


## Local Groups

A list of groups that have been actively setting up Meshtastic networks in their respective regions. For the official list of local groups, visit: [Meshtastic Local Groups](https://meshtastic.org/docs/community/local-groups/).


### 🇦🇷Argentina

- [Mesh Argentina](https://mesharg.com.ar) - <sub><sup>(Website)</sup></sub>
- [Meshtastic Argentina Community](https://gitHub.com/Meshtastic-Argentina/) - <sub><sup>(GitHub)</sup></sub>
- [Meshtastic Argentina Community](https://t.me/meshtastic_argentina) - <sub><sup>(Telegram)</sup></sub>
- [Meshtastic Argentina Community](https://www.facebook.com/groups/1174679143561270/) - <sub><sup>(Facebook)</sup></sub>
- [Meshtastic Argentina Community](https://discord.gg/wQUntsrU3a) - <sub><sup>(Discord)</sup></sub>
- [Meshtastic Argentina Community](https://xmpp.link/#mesharg%40conference.conversations.im%3Fjoin) - <sub><sup>(XMPP Link)</sup></sub>
- [Meshtastic Argentina Community](xmpp:mesharg@conference.conversations.im) - <sub><sup>(XMPP)</sup></sub>
- [Meshtastic Argentina Community](https://matrix.to/#/%23meshtastic-argentina:matrix.org) - <sub><sup>(Matrix)</sup></sub>
- [Buenos Aires Mesh](https://www.instagram.com/bairesmesh/) - <sub><sup>(Instagram)</sup></sub>


### 🇦🇲Armenia

- [Armenia Mesh](https://t.me/armeniamesh) - <sub><sup>(Telegram)</sup></sub>


### 🇦🇺Australia

- [Meshtastic Australia](https://meshtastic.au) - <sub><sup>(Website)</sup></sub>
- Australian Capital Territory
  - [Canberra Meshtastic Community](https://www.meshcanberra.com/) - <sub><sup>(Website)</sup></sub>
  - [Canberra Meshtastic Community](https://discord.com/invite/4QgFsuaC3Z) - <sub><sup>(Discord)</sup></sub>
- New South Wales
  - [Sydney Mesh Users Group](https://nswmesh.au/) - <sub><sup>(Website)</sup></sub>
  - [Meshtastic & Meshcore Sydney Community](https://www.facebook.com/groups/1041534027106861) - <sub><sup>(Facebook)</sup></sub>
  - [Sydney and Greater NSW Community](https://gitHub.com/orgs/meshtastic/discussions/10) - <sub><sup>(GitHub Discussions)</sup></sub>
- Queensland
  - [Meshtastic Brisbane User Group](https://discord.com/invite/rN66wEedMY) - <sub><sup>(Discord)</sup></sub>
- Tasmania
  - [Meshtastic User Group Tasmania](https://www.facebook.com/groups/1556630645195649) - <sub><sup>(Facebook)</sup></sub>
- Victoria
  - [Melbourne Meshtastic Users, Australia](https://gitHub.com/orgs/meshtastic/discussions/7) - <sub><sup>(GitHub Discussions)</sup></sub>
  - [Meshtastic Victoria](https://www.facebook.com/groups/meshtasticvictoria) - <sub><sup>(Facebook)</sup></sub>
  - [VicMesh - r/VicMesh](https://www.reddit.com/r/VicMesh/) - <sub><sup>(Reddit)</sup></sub>


### 🇦🇹Austria

- [Meshtastic Austria](https://meshtastic.at) - <sub><sup>(Website)</sup></sub>

### 🇧🇸Bahamas

- [Mesh Bahamas Meshtastic Users Group](https://mesh.bs/) - <sub><sup>(Website)</sup></sub>

### 🇧🇪Belgium

- [Meshtastic BE](https://www.facebook.com/groups/368474532644811/) - <sub><sup>(Facebook)</sup></sub>
- [ON-tastic (433MHz)](https://www.facebook.com/groups/1159312151703920) - <sub><sup>(Facebook)</sup></sub>
- [Namur Mesh 868](https://t.me/namurmesh868) - <sub><sup>(Telegram)</sup></sub>


### 🇧🇷Brazil

- [Meshtastic Community Brazil](https://t.me/meshtastic_br) - <sub><sup>(Telegram)</sup></sub>


### 🇧🇬Bulgaria

- [Meshtastic Community Bulgaria](https://facebook.com/groups/meshtasticbulgaria) - <sub><sup>(Facebook)</sup></sub>
- [Burgas Mesh](https://discord.gg/Kbs233rmq3) - <sub><sup>(Discord)</sup></sub>


### 🇨🇦Canada

- [Canadaverse Mesh Wiki](https://wiki.mt.gt/) - <sub><sup>(Website)</sup></sub>
- [Mesh Canada](https://t.me/meshtastic_canada) - <sub><sup>(Telegram)</sup></sub>
- [r/meshtasticCanada](https://www.reddit.com/r/meshtasticCanada/) - <sub><sup>(Reddit)</sup></sub>
- Alberta
  - [Mesht Alberta](https://t.me/meshtAlta) - <sub><sup>(Telegram)</sup></sub>
  - [Mesht Calgary](https://t.me/meshtcalgary) - <sub><sup>(Telegram)</sup></sub>
  - [Meshtastic Calgary](https://t.me/+LzO9qeIC7Ok2YTVh) - <sub><sup>(Telegram)</sup></sub>
  - [YYC Mesh](https://yycmesh.com/) - <sub><sup>(Website)</sup></sub>
- British Columbia
  - [Meshtastic BC users group](https://matrix.to/#/!kKfPDGFNasdKxwulZL:matrix.org?via=matrix.org) - <sub><sup>(Matrix)</sup></sub>
  - [Meshtastic BC users group](https://t.me/Mesh_BC) - <sub><sup>(Telegram)</sup></sub>
  - [Meshtastic Dawson Creek BC users group](https://t.me/Mesh_BC_Dawson_Creek) - <sub><sup>(Telegram)</sup></sub>
- Manitoba
  - [Mesht Manitoba](https://t.me/MeshtManitoba) - <sub><sup>(Telegram)</sup></sub>
- New Brunswick
  - [Mesht New Brunswick](https://t.me/MeshtNB) - <sub><sup>(Telegram)</sup></sub>
- Newfoundland and Labrador
  - [Mesht Newfoundland](https://t.me/MeshtNewfoundland) - <sub><sup>(Telegram)</sup></sub>
- Northwest Territories, Yukon and Nunavut
  - [Mesht NWT - YT - NU](https://t.me/MeshtNWT) - <sub><sup>(Telegram)</sup></sub>
- Nova Scotia
  - [Mesht Nova Scotia](https://t.me/MeshtNovaScotia) - <sub><sup>(Telegram)</sup></sub>
- Ontario
  - [Greater Ottawa Meshtastic Enthusiasts](https://discord.com/invite/THXwXWDRyT) - <sub><sup>(Discord)</sup></sub>
  - [GTA+ Meshtastic Community](https://discord.com/invite/snYp3ghCXC) - <sub><sup>(Discord)</sup></sub>
  - [Mesht Ontario](https://t.me/meshtOnt) - <sub><sup>(Telegram)</sup></sub>
- Prince Edward Island
  - [Mesht PEI](https://t.me/MeshtPEI) - <sub><sup>(Telegram)</sup></sub>
- Quebec
  - [Mesht Quebec](https://t.me/meshtQuebec) - <sub><sup>(Telegram)</sup></sub>
- Saskatchewan
  - [Mesht Saskatchewan](https://t.me/MeshtSaska) - <sub><sup>(Telegram)</sup></sub>
  - [Meshtastic Saskatoon](https://www.facebook.com/groups/1870643856678060/) - <sub><sup>(Facebook)</sup></sub>


### 🇨🇳China

- [Meshtastic 中国社区](https://meshcn.net)


### 🇨🇴Colombia

- [Meshtastic Colombia Community](https://meshcolombia.co) - <sub><sup>(Website)</sup></sub>
- [Meshtastic Users Colombia](https://t.me/meshtasticco) - <sub><sup>(Telegram)</sup></sub>


### Denmark

- [Danske Meshtastic Brugere](https://discord.gg/EXWWwDmfBN) - <sub><sup>(Discord)</sup></sub>
- [Danske Meshtastic Brugere](https://meshbrugere.dk/) - <sub><sup>(Website)</sup></sub>


### 🇫🇮Finland

- [Mesh Finland](https://discord.com/invite/GHnaVAjqed) - <sub><sup>(Discord)</sup></sub>
- [Mesh Finland](https://mesh-finland.gitHub.io) - <sub><sup>(Website)</sup></sub>
- [MeshAbout](https://www.meshabout.fi/) - <sub><sup>(Discord)</sup></sub>


### 🇫🇷France

- [Autour de Meshtastic](https://t.me/+EYBkU17mlcU2MWI8) - <sub><sup>(Telegram)</sup></sub>
- [Collectif Meshtastic France](https://www.facebook.com/groups/meshtastic.france) - <sub><sup>(Facebook)</sup></sub>
- [Réseau Gaulix](https://t.me/+bkCEaiI-i-Q2ZTBk) - <sub><sup>(Telegram)</sup></sub>
- [AlsaMesh](https://alsamesh.org/) - <sub><sup>(Website)</sup></sub>


### 🇩🇪Germany

- [Meshtastic Users D-A-CH](https://t.me/meshtasticgermany) - <sub><sup>(Telegram)</sup></sub>
- [Meshtastic Users Germany](https://www.facebook.com/share/o6CZ9E35UmDKjp9U/) - <sub><sup>(Facebook)</sup></sub>
- [Mesh Hessen](https://meshhessen.de/) - <sub><sup>(Website)</sup></sub>
- [Mesh Hessen](https://t.me/Mesh_Hessen) - <sub><sup>(Telegram)</sup></sub>
- [Meshtastic Users Hannover](https://discord.gg/eEnDkQKEFJ) - <sub><sup>(Discord)</sup></sub>


### 🇮🇳India

- [Bir Paragliding Community](https://bircom.in)


### 🇮🇱Israel

- ~~Israel Meshtastic Club~~ [Archived](https://web.archive.org/web/20250813160138/https://www.mesh-il.com/)


### 🇮🇹Italy

- [Meshtastic Italia Community](https://t.me/meshtastic_italia_community) - <sub><sup>(Telegram)</sup></sub>
- [Mesh_ITA](https://discord.gg/ETFmtyzbFT) - <sub><sup>(Discord)</sup></sub>

### 🇯🇵Japan

- [Meshtastic Japan Community](https://www.facebook.com/share/g/BQCGxZhw9SxFQja8/?mibextid=K35XfP) - <sub><sup>(Facebook)</sup></sub>


### 🇱🇻Latvia

- ~~Meshtastic Latvija~~ [Archived](https://web.archive.org/web/20250125044231/https://mesh.dodies.lv/)
- [Meshtastic Latvija Matrix Space](https://matrix.to/#/#meshtastic-lv:matrix.org)


### 🇱🇹Lithuania

- [Meshtastic Lietuva](https://www.facebook.com/groups/1122509422249414) - <sub><sup>(Facebook)</sup></sub>
- [LithMesh Signal Group](https://signal.group/#CjQKIBScbOkXSG2bkFh_omdxjOM-XqYIU4eERDmGEDrm3jjmEhDyZhh-EeCLSfjfV-DoPvEQ)


### 🇲🇾Malaysia

- [Meshtastic Malaysia Community](https://linktr.ee/meshtastic)


### 🇲🇽Mexico

- [Meshtastic Mexico Community](https://radioaficionados.mx/meshtastic)
- [Meshtastic User Group Mexico (MUG-Mexico)](https://t.me/meshtastic_mexico) - <sub><sup>(Telegram)</sup></sub>


### 🇳🇱Netherlands

- [MeshNet Meshtastic Community](https://www.meshnet.nl/) - <sub><sup>(Website)</sup></sub>
- [Meshtastic Netherlands](https://t.me/meshtastic_nl) - <sub><sup>(Telegram)</sup></sub>


### 🇳🇿New Zealand

- [New Zealand Meshtastic Community](https://discord.gg/xb9bBZJUpz) - <sub><sup>(Discord)</sup></sub>


### 🇵🇱Poland

- [Meshtastic Polska](https://matrix.to/#/#meshtasticpl:matrix.org) - <sub><sup>(Matrix)</sup></sub>
- Warsaw
  - [Meshtastic Warszawa](https://tinyurl.com/waw-signal) - <sub><sup>(Signal)</sup></sub>
  - [Meshtastic Warszawa](https://wiki.868.band/Home) - <sub><sup>(Website)</sup></sub>


### 🇵🇹Portugal
- [Meshtastic PT](https://meshtastic.pt) - <sub><sup>(Website)</sup></sub>
- [Comunidade Meshtastic Portugal](https://t.me/comunidademeshtasticpt) - <sub><sup>(Telegram)</sup></sub>
- [Mapa Meshtastic PT](https://meshtastic.pt/map) - <sub><sup>(Nodes map)</sup></sub>
- [Malha Meshtastic.PT](https://malha.meshtastic.pt) - <sub><sup>(Nodes dashboards and analysis)</sup></sub>


### 🇸🇮Slovenia

- [MeshNet.si](https://meshnet.si)
- [Slovenian Amateur Radio](https://discord.gg/uHDDE734DD) - <sub><sup>(Discord)</sup></sub>


### 🇿🇦South Africa

- [Meshtastic ZA](https://discord.gg/tKGFwFYvsT) - <sub><sup>(Discord)</sup></sub>
- [ZA Mesh](https://mesh.zr1rf.za.net/)


### 🇪🇸Spain

- [Meshtastic Spanish Community](https://t.me/meshtastic_esp) - <sub><sup>(Telegram)</sup></sub>


### 🇸🇪Sweden

- [Gothenburg Mesh](https://gbg-mesh.se) - <sub><sup>(Website)</sup></sub>
- [Stockholm Mesh](https://discord.gg/gchSzHkPGG) - <sub><sup>(Discord)</sup></sub>
- [Stockholm Mesh](https://sthlm-mesh.se) - <sub><sup>(Website)</sup></sub>
- [Sweden Mesh](https://www.meshat.se) - <sub><sup>(Website)</sup></sub>


### 🇹🇼Taiwan

- [Meshtastic Taiwan Community 臺灣鏈網](https://www.facebook.com/groups/413628121046386) - <sub><sup>(Facebook)</sup></sub>
- [Meshtastic Taiwan Community 臺灣鏈網](https://discord.gg/2vZkuckp8E) - <sub><sup>(Discord)</sup></sub>


### 🇹🇷Türkiye

- [Meshtastic Türkiye Topluluğu](https://tamesh.org/) - <sub><sup>(Website)</sup></sub>
- [Meshtastic Türkiye Topluluğu](https://www.facebook.com/groups/tamesh) - <sub><sup>(Facebook Group)</sup></sub>
- [Purgatory](https://dc.purgatoria.net) - <sub><sup>(Discord)</sup></sub>
- [TA Mesh](https://www.facebook.com/tamesh.org) - <sub><sup>(Facebook Page)</sup></sub>
- [TA Meshtastic](https://chat.whatsapp.com/KiLXFGcCygf7UVWwmyvAnV) - <sub><sup>(WhatsApp)</sup></sub>
- [TA Meshtastic](https://t.me/tameshtastic) - <sub><sup>(Telegram)</sup></sub>
- [TrMesh.org](https://t.me/trmesh) - <sub><sup>(Telegram)</sup></sub>
- ~~TRMesh~~ - [Archived](https://web.archive.org/web/20241207225721/http://trmesh.org/) - <sub><sup>(Website)</sup></sub>


### 🇺🇦Ukraine

- [Meshtastic Chernivtsi](https://t.me/mestastic_ua_chernivtsi) - <sub><sup>(Telegram)</sup></sub>
- [Meshtastic Lviv](https://t.me/meshtastic_lviv ) - <sub><sup>(Telegram)</sup></sub>
- [Meshtastic Odessa](https://t.me/messtastic_ua_odesa) - <sub><sup>(Telegram)</sup></sub>
- [Meshtastic Ukraine](https://gitHub.com/meshtastic-ua) - <sub><sup>(GitHub)</sup></sub>
- [Meshtastic Ukraine](https://t.me/meshtastic_ua) - <sub><sup>(Telegram)</sup></sub>
- [Mykolaiv Mesh](https://mesh.mk.ua/) - <sub><sup>(Website)</sup></sub>
- ~~WiKi Meshtastic UA~~ - [Archived](https://web.archive.org/web/20241012101501/https://wikimesh.pp.ua/uk/home)


### 🇬🇧United Kingdom

- [UK Meshtastic Kent / South East](https://www.facebook.com/groups/ukmeshtastickent/) - <sub><sup>(Facebook)</sup></sub>
- [UK Meshtastic Brighton](https://www.facebook.com/groups/3696312513946679/) - <sub><sup>(Facebook)</sup></sub>
- [UK Meshtastic North East England](https://www.facebook.com/groups/meshtasticnortheastengland/) - <sub><sup>(Facebook)</sup></sub>
- [Swansea Meshtastic Group / Meshtastic Wales](https://swansea.localmesh.org/)
- [UK Meshtastic Berkshire](https://www.facebook.com/groups/1083395923209693) - <sub><sup>(Facebook)</sup></sub>


### 🇺🇸United States

- [Meshtastic USA Community](https://www.facebook.com/groups/meshtasticusa/) - <sub><sup>(Facebook)</sup></sub>
- [Midwest Mesh](https://discord.gg/wYwD56K439) - <sub><sup>(Discord)</sup></sub>
- [Mountain Mesh (North GA / East TN)](https://mtnme.sh)
- [DMV (DC-MD-VA) Mesh](https://www.reddit.com/r/Meshtastic_DMV_Users/)
- Alabama
  - [Alabama Meshtastic Community](https://discord.gg/HdK9Rhr2ch) - <sub><sup>(Discord)</sup></sub>
  - [Birmingham Mesh](https://birminghammesh.org/)
- Arizona
  - [Tucson Meshtastic Community](https://discord.gg/7MzbMMd2kg) - <sub><sup>(Discord)</sup></sub>
  - [Arizona Meshtastic Community](https://azmsh.net)
- Arkansas
  - [Central Arkansas](https://lrme.sh)
  - [Fort Smith Mesh](https://discord.com/invite/nwsvcXeqMX) - <sub><sup>(Discord)</sup></sub>
- California
  - [SoCal Mesh](https://socalmesh.org)
  - [Laguna Mesh](https://lagunamesh.com)
  - [Mission Viejo Mesh](https://missionviejomesh.org/)
  - [Meshtastic Bay Area Group](https://bayme.sh/)
  - [MontereyBayMesh](https://mrymesh.net/)
  - [San Diego Mesh](https://discord.gg/k8RputgWgD) - <sub><sup>(Discord)</sup></sub>
  - ~~Antelope Valley Mesh~~ - [Archived](https://web.archive.org/web/20251216120736/https://www.avmesh.org/)
  - ~~AltaMesh~~ - [Archived](https://web.archive.org/web/20250122193410/https://altamesh.net/)
  - [Central Valley](https://centralvalleymesh.net/)
  - [Sac Valley Mesh](http://www.sacvalleymesh.com)
  - [Inter-Canyon Mesh - Orange County Canyons](https://icmesh.com)
  - [Meshtastic Santa Cruz County](https://groups.io/g/Meshtastic-Santa-Cruz)
- Colorado
  - [Denver Mesh](https://denvermesh.org)
  - [Colorado Springs Meshtastic Network](https://www.facebook.com/groups/cosmeshtastic) - <sub><sup>(Facebook)</sup></sub>
- Connecticut
  - [CT Mesh](https://ctmesh.org)
- Delaware
  - [Delaware Meshtastic User Group](https://deme.sh) - <sub><sup>(Website)</sup></sub>
- Florida
  - [Space Coast Mesh](https://scmesh.org/)
  - [JAXMesh](https://jaxmesh.com/)
  - [Florida Mesh](https://areyoumeshingwith.us/) - <sub><sup>(Website)</sup></sub>
  - [Florida Mesh](https://gitHub.com/flmesh) - <sub><sup>(GitHub)</sup></sub>
  - [Florida Mesh](https://discord.gg/floridamesh) - <sub><sup>(Discord)</sup></sub>
  - [Meshtastic Florida](https://www.reddit.com/r/Meshtastic_Florida/) - <sub><sup>(Reddit)</sup></sub>
- Georgia
  - [CSRA Mesh - Augusta, GA/North Augusta, SC Area](https://discord.gg/rQSTQDZKgs) - <sub><sup>(Discord)</sup></sub>
- Hawaii
  - [Hawaii Meshnet](https://www.hawaiimesh.net/)
- Illinois
  - [Chicagoland Mesh](https://chicagolandmesh.org)
  - [Clark County Illinois Meshtastic Network](https://clarkcountyill.localmesh.org/)
- Indiana
  - [Indiana Mesh](https://discord.gg/qHH6E84wFg)
  - [Indiana Mesh Facebook](https://www.facebook.com/share/g/1Gbm8Sujgm/)
  - [B-Town Mesh (Bloomington Area)](https://btownmesh.org)
- Iowa
  - [Iowa Mesh](https://iowamesh.org)
- Kansas
  - [SecKC Amateur Radio Club of Kansas City and Surrounding Cities for Amateur Radio](https://ks3ckc.radio/meshtastic) - <sub><sup>(Website)</sup></sub>
- Maine
  - [Maine Mesh](https://gitHub.com/JFRHorton/MaineMesh)
- Massachusetts
  - [Boston Meshnet](https://gitHub.com/Darachnid/Boston-Meshnet)
  - [Pioneer Valley Meshtastic Network](https://pvmesh.org)
  - [SouthCoast Mesh](https://southcoastmesh.com)
  - [Greater Boston Mesh](https://discord.gg/MUVASVEEES) - <sub><sup>(Discord)</sup></sub>
- Michigan
  - [Michigan Meshtastic Network](https://discord.gg/3A5RREcBcc) - <sub><sup>(Discord)</sup></sub>
- Minnesota
  - [MSP Mesh](https://mspmesh.org/) - <sub><sup>(Website)</sup></sub>
- Missouri
  - [Kansas City Meshtastic Group](https://www.facebook.com/share/XZ9jnhxy1YT4wWqC/) - <sub><sup>(Facebook)</sup></sub>
  - [MeshSTL](https://discord.gg/QYxUdKZpBd) - <sub><sup>(Discord)</sup></sub>
  - [CMRG Mesh ](https://www.mo-mesh.com) - <sub><sup>(Website)</sup></sub>
  - [Missouri Mesh](https://missourimesh.org) - <sub><sup>(Website)</sup></sub>
- Nevada
  - [VegasMesh](https://discord.gg/vUmWuZxYPh) - <sub><sup>(Discord)</sup></sub>
- New Hampshire
  - [NHMesh](https://discord.gg/PkbHWSEXBv) - <sub><sup>(Discord)</sup></sub>
- New Mexico
  - [Albuquerque Mesh](https://www.abqm.net)
- New York
  - [New York Mesh](https://nyme.sh) - <sub><sup>(Website)</sup></sub>
  - [BuffaLoRa](https://buffalora.org) - <sub><sup>(Website)</sup></sub>
  - [ROCMesh](https://rocmesh.com/) - <sub><sup>(Website)</sup></sub>
  - [Upstate Mesh](https://www.upstatemesh.org/) - <sub><sup>(Website)</sup></sub>
  - [Southern Tier Mesh](https://stmesh.net) - <sub><sup>(Website)</sup></sub>
  - [CNYMesh](https://cnymesh.org) - <sub><sup>(Website)</sup></sub>
- North Carolina
  - [North Carolina Mesh](https://ncmesh.net/) - <sub><sup>(Website)</sup></sub>
  - [BackCountrySignal](https://backcountrysignal.org/) - <sub><sup>(Website)</sup></sub>
  - [MeshAVL](https://meshavl.com) - <sub><sup>(Website)</sup></sub>
- Ohio
  - [Cincy Mesh](https://www.cincymesh.org)
  - [Dayton Mesh](https://daytonmesh.org/)
  - [Central Ohio (Columbus Metro Area) Mesh](https://meshcolumb.us/)
- Oklahoma
  - [Oklahoma Meshtastic Group](https://www.facebook.com/groups/942404880478488) - <sub><sup>(Facebook)</sup></sub>
- Oregon
  - [Southern Oregon Meshtastic Community](https://sites.google.com/view/someshtastic/home)
  - [PDXMesh for Portland & SW Washington](https://pdxmesh.com)
  - [Willamette Valley Mesh Eugene / Springfield](https://discord.gg/gf4mShtJz4) - <sub><sup>(Discord)</sup></sub>
- Pennsylvania
  - [Philly Radio & Meshtastic](https://discord.gg/MWWbAkRR9v) - <sub><sup>(Discord)</sup></sub>
  - [Philly Radio & Meshtastic](https://phillymesh.net/) - <sub><sup>(Website)</sup></sub>
- South Carolina
  - [Upstate SC Mesh](https://discord.gg/ZVtQeThnPU) - <sub><sup>(Discord)</sup></sub>
- Tennessee
  - [Nashville Meshville](https://meshville.org/)
- Texas
  - [Austin Mesh](https://austinmesh.org/) - <sub><sup>(Website)</sup></sub>
  - [Austin Mesh](https://www.instagram.com/austinmesh/) - <sub><sup>(Instagram)</sup></sub>
  - [Austin Mesh](https://discord.com/invite/6a5Sv2s9bG) - <sub><sup>(Discord)</sup></sub>
  - [Austin Mesh](https://www.youtube.com/@austinmesh) - <sub><sup>(YouTube)</sup></sub>
  - [Cypress, Texas Meshtastic Club](https://discord.gg/KzuwNRwE6q) - <sub><sup>(Discord)</sup></sub>
  - [DFW / North Texas Mesh (NTX Mesh)](https://ntxmesh.com/) - <sub><sup>(Website)</sup></sub>
  - [DFW / North Texas Mesh (NTX Mesh)](https://discord.com/invite/nGeQ8cbSM3) - <sub><sup>(Discord)</sup></sub>
- Virginia
  - [MadisonMesh](https://madisonmesh.com/)
  - [Albemarle Mesh](https://albemarlemesh.com/)
  - ~~Shenandoah Valley Mesh~~ - [Archived](https://web.archive.org/web/20250216025925/https://svmesh.org/)
  - [Northern Virginia Meshtastic](https://groups.io/g/NoVa-Meshtastic)
- Wisconsin
  - [Meshconsin](https://meshconsin.org)
- Washington
  - [LINC - Lincoln County Mesh Messaging](https://lincme.sh) - <sub><sup>(Website)</sup></sub>
  - [Puget Mesh](https://pugetmesh.org)
  - [Tacoma.localmesh](https://tacoma.localmesh.org)
- Washington DC
  - [DC Mesh](https://dcmesh.org)


## 🤝Contribute

Contributions welcome! Read the [contribution guidelines](contributing.md) first.


## 📝License

This Awesome Meshtastic List is licensed under the [Creative Commons Zero (CC0) 1.0 Universal License](https://creativecommons.org/publicdomain/zero/1.0/).

You are free to copy, modify, and distribute this list, even for commercial purposes, without asking permission.


## 📢Trademark Notice

Meshtastic&reg; is a registered trademark of Meshtastic LLC. This project is not affiliated with, endorsed, or sponsored by Meshtastic LLC.

All trademarks, service marks, and company names are the property of their respective owners.

