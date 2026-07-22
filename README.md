# 📡 Meshtastic_PCB

**Community Meshtastic LoRa mesh network for Panama City Beach & Bay County, Florida**

> Building resilient, encrypted, off-grid communication that works when cell towers don't — beaches, neighborhoods, hurricanes, and everyday coordination.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Phase%201%20MVP-orange)]()
[![Frequency](https://img.shields.io/badge/Band-915%20MHz%20US-green)]()

**Repo:** [github.com/treyvis-work/Meshtastic_PCB](https://github.com/treyvis-work/Meshtastic_PCB)  
**Living docs:** [Notion Build Log](https://app.notion.com/p/3a40d37b17f581cab9bac1b37acbcd61)

---

## Why this exists

Panama City Beach and Bay County face real communication gaps:
- Dense wooded neighborhoods that reduce cell and LoRa range
- Hurricane season that can take down power and towers for days
- Tourist beaches and parks where signal is unreliable
- Desire for private, low-cost, infrastructure-free messaging and position sharing

**Meshtastic** turns inexpensive LoRa radios into a multi-hop mesh network. Nodes automatically relay messages for each other. No license, no monthly fees, AES-256 encryption by default, works completely offline.

This repo tracks the build: hardware choices, placement strategies for coastal Florida conditions, configuration notes, website, and lessons learned.

---

## Project Phases

| Phase | Focus | Status |
|-------|--------|--------|
| **1 – Personal MVP** | 3–5 nodes (home, vehicle, portable, first elevated/clearing relay) | 🟡 In progress |
| **2 – Neighborhood** | Strategic solar/elevated relays covering key beaches & wooded areas | ⚪ Planned |
| **3 – Community** | Public website, Discord, meetups, MQTT map, invite neighbors | ⚪ Planned |

**Initial budget target:** ~$500 for Phase 1 hardware + antennas + first solar relay.

---

## Challenge: Wooded Coastal Terrain

Much of Bay County and the Panama City Beach area includes dense tree cover. Florida canopy (especially when wet) absorbs 915 MHz signals significantly.

**Practical counter-strategies that work well here:**
1. Elevate fixed nodes as high as practical (rooftops, poles, attics with external antennas)
2. Place relay nodes in clearings, higher ground, or at the edge of tree lines when possible
3. Use real 5–8 dBi outdoor antennas instead of the tiny stock ones
4. Solar + battery for permanent relays so they stay online 24/7
5. Vehicle nodes as mobile bridges
6. Test real-world coverage by walking key routes with a portable node

With good antennas and elevation, 1–3+ km through moderate woods is realistic; much farther over water or open paths.

---

## Repository Structure

```
Meshtastic_PCB/
├── README.md                 ← you are here
├── LICENSE                   ← MIT
├── .gitignore
├── docs/                     ← guides, decisions, crash course
│   ├── beginner-crash-course.md
│   └── decisions.md
├── website/                  ← static community site (coming / in progress)
├── config/                   ← channel plans, node exports (future)
└── assets/                   ← diagrams, photos (future)
```

---

## Quick Start for New Nodes / Friends

1. Read [`docs/beginner-crash-course.md`](docs/beginner-crash-course.md)
2. Buy a supported board (Heltec V3 or RAK recommended for beginners) + a real 915 MHz antenna
3. Flash firmware at [flasher.meshtastic.org](https://flasher.meshtastic.org) — set **Region = US**
4. Install the Meshtastic app (iOS/Android), connect via Bluetooth
5. Set role to **CLIENT**, give the node a clear name (e.g. `PCB-Home`, `PCB-Relay1`)
6. Place it high or with a clear view when possible and join the mesh

Exact shopping list and first-node walkthrough live in the crash course and Notion log.

---

## Key Technical Choices (so far)

- **Frequency / Region:** 915 MHz US (FCC Part 15, license-free)
- **Starting preset:** LongFast (common in Florida meshes; may move to MediumFast later)
- **Default role:** CLIENT
- **Hardware focus:** Heltec WiFi LoRa 32 V3 (easiest beginner), RAK WisBlock (great for outdoor/solar), LilyGo options for GPS/vehicle
- **Priorities:** Weatherproofing for salt air + humidity, elevation, real antennas, solar for relays

Full decision history: [`docs/decisions.md`](docs/decisions.md)

---

## Website

A clean community site (inspired by [jaxmesh.com](https://www.jaxmesh.com) and [milkmesh.com](https://milkmesh.com)) is in progress under `website/`.  
It will include live-node placeholder, mission, getting-started steps, and links back to this repo + Notion.

GitHub Pages will be enabled once the site is ready.

---

## Contributing / Joining the Mesh

This is a friendly, beginner-welcoming project.

- Have a node in Bay County / PCB / 30A area? Open an issue or PR to get listed.
- Want to help with docs, website, solar node designs, or coverage mapping? PRs and ideas welcome.
- Just watching? Star the repo and follow along.

Private channel details and exact PSKs stay off the public repo (shared via Discord / private channels once the first nodes are live).

---

## Resources

- Official Meshtastic: https://meshtastic.org
- Web Flasher: https://flasher.meshtastic.org
- Awesome Meshtastic list: https://github.com/ShakataGaNai/awesome-meshtastic/
- Florida Mesh Map: https://map.areyoumeshingwith.us/
- JaxMesh (inspiration): https://www.jaxmesh.com

---

## License

[MIT](LICENSE) — free to use, learn from, and build upon.  
Meshtastic® is a registered trademark of Meshtastic LLC. This project is not officially affiliated.

---

**Built in public for the Bay County / Panama City Beach community.**  
*Last updated: July 22, 2026*
