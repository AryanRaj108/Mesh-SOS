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
