# 📡 Meshtastic_PCB

**Community Meshtastic LoRa mesh network for Panama City Beach & Bay County, Florida**

> Building resilient, encrypted, off-grid communication that works when cell towers don't — beaches, neighborhoods, hurricanes, and everyday coordination.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Phase%201%20MVP-orange)]()
[![Frequency](https://img.shields.io/badge/Band-915%20MHz%20US-green)]()

**Repo:** [github.com/treyvis-work/Meshtastic_PCB](https://github.com/treyvis-work/Meshtastic_PCB)  
**Living docs:** [Notion Build Log](https://app.notion.com/p/3a40d37b17f581cab9bac1b37acbcd61)  
**Operator:** Complete beginner building in public for portfolio + community

---

## Why this exists

Panama City Beach and Bay County face real communication gaps:
- Dense wooded neighborhoods that kill cell and LoRa range
- Hurricane season that can take down power and towers for days
- Tourist beaches and parks where signal is unreliable
- Desire for private, low-cost, infrastructure-free messaging and position sharing

**Meshtastic** turns inexpensive LoRa radios into a multi-hop mesh network. Nodes automatically relay messages for each other. No license, no monthly fees, AES-256 encryption by default, works completely offline.

This repo tracks the full build: hardware choices, placement strategy, configuration, website, and lessons learned — especially for **wooded coastal Florida** conditions.

---

## Project Phases

| Phase | Focus | Status |
|-------|--------|--------|
| **1 – Personal MVP** | 3–5 nodes (home, vehicle, portable, first elevated/clearing relay) | 🟡 In progress |
| **2 – Neighborhood** | Strategic solar/elevated relays covering key beaches & wooded pockets | ⚪ Planned |
| **3 – Community** | Public website, Discord, meetups, MQTT map, invite neighbors | ⚪ Planned |

**Initial budget target:** ~$500 for Phase 1 hardware + antennas + first solar relay.

---

## Special Challenge: Wooded Lot

Primary operator lives in a **heavily wooded** residential area. Dense (especially wet) Florida canopy absorbs 915 MHz signals badly.

**Counter-strategy:**
1. Elevate every fixed node as high as practical (attic, pole, tree)
2. Place at least one strong relay **away from the house** in a clearing or higher ground
3. Use real 5–8 dBi outdoor antennas (not the stock tiny ones)
4. Solar + battery for permanent relays so they stay online 24/7
5. Vehicle node as a mobile bridge
6. Test coverage by walking the property with a portable node first

Realistic expectations with good antennas + elevation: 1–3+ km through moderate woods; much farther over water or clear paths.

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
6. Place it high or in a clearing and join the mesh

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

Private channel details and exact PSKs stay off the public repo (shared via Discord / Notion once the first nodes are live).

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

**Built in public by a complete beginner who just wanted reliable comms when the power goes out.**  
*Last updated: July 22, 2026*
