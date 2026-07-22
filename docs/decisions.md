# Decision Log — Meshtastic_PCB

We record important choices here so future contributors understand *why*.

## 2026-07-21 / 2026-07-22 — Project Kickoff

- **Repo name:** Meshtastic_PCB (covers Panama City Beach + broader Bay County)
- **Public from day one** for portfolio + community visibility
- **Primary site inspiration:** jaxmesh.com + milkmesh.com
- **Starting hardware focus:** Heltec V3 (easiest beginner board) + RAK for outdoor/solar relays
- **Frequency / Region:** 915 MHz US only (FCC Part 15)
- **Initial LoRa preset:** LongFast (common in Florida meshes; re-evaluate if mesh densifies)
- **Default device role:** CLIENT
- **Terrain strategy:** Elevate nodes, prefer clearings/higher ground for relays, use real 5–8 dBi antennas, solar for fixed relays (addresses typical Bay County wooded + coastal conditions)
- **Initial budget target:** ~$500 for Phase 1 (multiple nodes, antennas, enclosures, first solar setup)
- **Docs home:** This repo + private Notion living page
- **License:** MIT
- **Privacy stance:** Public docs stay general. Personal property details, exact coordinates, and private channel PSKs stay offline / in private notes only.
- **Grok Build CLI:** Deferred until website polish or heavier local coding tasks

## Open Decisions

- Final public channel name + PSK (will publish once first nodes are live)
- Exact domain for community site (pcbmesh.com preferred if available)
- Preferred solar node enclosure rated for salt air + high humidity
- Discord creation timing
- Specific node naming convention finalization (`PCB-Home`, `PCB-Relay1`, etc.)
