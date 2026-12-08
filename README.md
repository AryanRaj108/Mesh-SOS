<div align="center">

# 📡 Mesh-SOS: Encrypted Offline LoRa Mesh Emergency & GPS Triage Network

### *Infrastructure-Free Multi-Hop Tactical Communications, Hardware-Accelerated AES-128-GCM Security & 3D WebGL2 Command Center*

![C++17](https://img.shields.io/badge/C%2B%2B17-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32--WROOM--32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![LoRa](https://img.shields.io/badge/LoRa_865MHz-0EA5E9?style=for-the-badge&logo=wireless&logoColor=white)
![AES-128-GCM](https://img.shields.io/badge/AES--128--GCM-10B981?style=for-the-badge&logo=lock&logoColor=white)
![WebGL2](https://img.shields.io/badge/WebGL2_3D_Engine-8B5CF6?style=for-the-badge&logo=webgl&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite_WAL-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

## 📌 Executive Overview & Problem Statement

During earthquakes, floods, landslides, and remote wilderness emergencies, conventional cellular towers, fiber backhauls, and municipal power grids are often the first infrastructure to fail—leaving first responders blind to casualty locations and triage priorities.

**Mesh-SOS** solves this by establishing a **self-healing, battery-powered, zero-infrastructure LoRa mesh network** built on ESP32 microcontrollers and SX1276 sub-GHz transceivers. Field units autonomously relay encrypted GPS coordinates, medical triage classifications, SOS distress beacons, and text dispatches across multiple wireless hops without requiring internet connectivity, cell towers, or external cloud servers. Telemetry received by any base node is bridged via **Web Bluetooth (BLE)** or **USB Serial** directly into an **offline 3D WebGL2 Tactical Command Dashboard** and logged into a **Python SQLite telemetry gateway** for post-mission geospatial analysis.

---

## 🏗️ End-to-End System Architecture

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                           OFFLINE FIELD MESH LAYER (865–867 MHz)                       │
│                                                                                        │
│  ┌─────────────────────┐      LoRa RF       ┌─────────────────────┐      LoRa RF       │
│  │   Node 4 (Field)    │ ═════════════════▶ │   Node 2 (Relay)    │ ═════════════════▶ │
│  │ • GPS NEO-6M Fix    │   AES-128-GCM      │ • Deduplication     │   TTL: 4 ──▶ 3     │
│  │ • SOS Triage Button │   9-Byte AAD       │ • CAD Listen-Before │   (AAD Invariant)  │
│  │ • Li-Ion ADC Sense  │                    │ • 150–900ms Jitter  │                    │
│  └─────────────────────┘                    └─────────────────────┘                    │
└────────────────────────────────────────────────────────────────────────────────────────┘
                                                                               │
                                                                               ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                          COMMAND BASE & TACTICAL VISUALIZATION                         │
│                                                                                        │
│  ┌─────────────────────┐   BLE NUS / UART   ┌───────────────────────────────────────┐  │
│  │   Node 1 (Gateway)  │ ─────────────────▶ │   Offline 3D WebGL2 Tactical UI       │  │
│  │ • ESP32 + SX1276    │                    │   (dashboard/index.html)              │  │
│  │ • SSD1306 OLED HUD  │                    │ • Procedural 3D Terrain & Hop Arcs    │  │
│  └──────────┬──────────┘                    │ • 3D Explodable Hardware Digital Twin │  │
│             │ USB Serial                    │ • 5-Node Multi-Hop Mesh Simulator     │  │
│             ▼                               └───────────────────┬───────────────────┘  │
│  ┌─────────────────────┐                                        │ Local REST Polling   │
│  │ Python Telemetry    │ ◀──────────────────────────────────────┘                      │
│  │ Gateway (WAL Mode)  │ ──▶ mesh_sos.db ──▶ CSV Range Logs & GeoJSON Topology         │
│  └─────────────────────┘                                                               │
└────────────────────────────────────────────────────────────────────────────────────────┘


🔐 Cryptographic Frame Design (TTL-Invariant AES-128-GCM)
A core challenge in encrypted multi-hop wireless networks is allowing intermediate relay nodes to decrement the Time-To-Live (TTL) hop counter without possessing the end-to-end payload decryption key or invalidating the message authentication tag.

Mesh-SOS solves this using Authenticated Encryption with Associated Data (AEAD) via hardware-accelerated mbedtls AES-128-GCM on the ESP32:

Authenticated Header (9-Byte AAD): Protects src_id, dst_id, pkt_id, and packet_type against spoofing or replay tampering while intentionally excluding ttl from the AAD calculation.

Mutable Hop Counter: Relay nodes verify duplicate cache membership, decrement ttl, apply randomized jitter (150–900 ms), and re-broadcast the frame—preserving the 16-byte GCM authentication tag intact from origin to base station.

Replay & Storm Mitigation: A 48-entry (src, id) circular ring buffer drops previously seen packets, while Channel Activity Detection (CAD) ensures nodes listen before transmitting on the 865.2 MHz ISM channel.

✨ Key Engineering Pillars
1. Modular Embedded C++17 Firmware (firmware/)
Controlled Flooding Mesh Router (mesh_router.cpp): Implements 32-bit monotonic/random packet identifiers, duplicate ring-buffer filtering, configurable hop limits (default TTL = 4), and randomized backoff jitter to eliminate RF collisions.

SX1276 Listen-Before-Talk (CAD): Executes hardware radio.scanChannel() preamble detection prior to TX and defers transmission when channel energy is detected.

Reliable Direct Messaging (T_ACK): Supports targeted node-to-node commands (D:<node_id>:<text>) with end-to-end encrypted acknowledgements and automatic timeout retransmission.

Power & Display Subsystems (battery.cpp, oled_display.cpp): Non-linear 1S Li-Ion discharge curve mapping via GPIO34 ADC voltage divider and auto-probed I2C SSD1306 OLED status telemetry.

2. Zero-CDN 3D WebGL2 Tactical Command Dashboard (dashboard/)
100% Air-Gapped Operation: Engineered in pure vanilla JavaScript, HTML5, and WebGL2 with zero external CDN dependencies—runs completely offline from localhost.

Interactive 3D Terrain & Tactical World (scene3d.js, models3d.js, engine3d.js): Renders procedural elevation terrain, a Command Base with rotating radar dish, Relay Towers with translucent RF coverage domes, an airborne Rescue UAV Drone with spinning rotors, a 4×4 Triage Rover, pulsing SOS shockwave beacons, medical shelter/helipad zones, and animated 3D parabolic hop arcs.

3D Hardware Digital Twin (hardware3d.js): Interactive 3D CAD-style model of the ESP32 + SX1276 + NEO-6M GPS + SSD1306 OLED + 18650 battery stack featuring an Explode PCB Layers inspection mode.

Multi-Transport Connectivity: Connects directly via Web Bluetooth (Nordic UART Service), Web Serial, Python Gateway Sync, or the built-in 5-Node Multi-Hop Mesh Simulator (Demo Mesh), complete with a 2D tactical radar, live RSSI trend graph, AES packet inspector, and one-click CSV / GeoJSON export.

3. Python SQLite Telemetry Gateway (gateway/)
High-Concurrency Storage (WAL Mode): Logs live serial packets, node states, and Haversine range-vs-RSSI propagation samples into SQLite (nodes, packets, and range_samples tables).

Field Reporting & GIS Export: Serves a local HTTP REST API and exports field-ready CSV propagation logs and GeoJSON network topologies compatible with QGIS and GIS tools.

4. Multi-Language Automated Verification Suite (tests/)
Native C++17 Unit Tests: Validates AES-128-GCM encryption/decryption, TTL mutation invariance, ciphertext tamper rejection, multi-hop forwarding, ACK retry timers, CAD deferral, and battery discharge curves.

Python unittest Suite: Verifies SQLite WAL ingestion, Haversine distance math, HTTP API endpoints, CSV/GeoJSON serializers, and cryptographic key generation.

Node.js node:test Suite: Tests BLE command framing, geospatial projections, and the JavaScript multi-hop simulator engine.

📂 Repository Structure
mesh-sos/
├── firmware/                  # Modular C++17 PlatformIO firmware for ESP32 + SX1276
│   ├── include/               # Configuration, protocol definitions & crypto headers
│   └── src/                   # mesh_router.cpp, crypto.cpp, protocol.cpp, battery.cpp, oled_display.cpp
├── dashboard/                 # Zero-dependency offline 3D WebGL2 tactical command center
│   ├── index.html             # Tactical HUD layout & controls
│   └── js/                    # scene3d.js, models3d.js, engine3d.js, hardware3d.js, simulator & BLE/Serial
├── gateway/                   # Python USB serial bridge, SQLite WAL storage & local REST server
│   └── gateway.py
├── tools/                     # Developer utilities & automated test runner
│   ├── keygen.py              # Cryptographic 128-bit AES-GCM key generator
│   └── verify_all.py          # Unified C++ / Python / Node.js test orchestrator
├── tests/                     # Cross-language automated test suites (cpp/, python/, js/)
├── docs/                      # Protocol specifications & RF link budget documentation
│   ├── ARCHITECTURE.md
│   └── TESTING_AND_BENCHMARKS.md
├── .gitignore
└── README.md

