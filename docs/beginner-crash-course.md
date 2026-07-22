# Beginner Crash Course — Meshtastic_PCB

*Optimized for wooded neighborhoods + coastal Florida (Panama City Beach / Bay County)*  
Updated: July 22, 2026

---

## 1. What is Meshtastic in plain English?

Imagine walkie-talkies that are smart enough to pass messages for each other.

- You type a text on your phone.
- Your little radio (the “node”) sends it over **LoRa** (a long-range, low-power radio technology).
- If your friend is too far or blocked by trees, other nodes in between automatically relay the message.
- No cell towers, no Wi-Fi, no internet, no monthly bill, no license required.

That’s a **mesh network**. Meshtastic is the open-source software that makes cheap LoRa boards do this extremely well.

### Key terms

| Term | Meaning |
|------|---------|
| **Node** | One Meshtastic radio device |
| **LoRa** | The radio technology (Long Range) |
| **Mesh** | Nodes helping each other forward messages |
| **Channel** | Like a group chat (public or private/encrypted) |
| **MQTT** | Optional bridge that lets the mesh talk to the internet (for maps, etc.) |
| **Preset** | A radio speed/range setting (LongFast, MediumFast, etc.) |
| **Role** | What the node does (CLIENT = normal helper, CLIENT_MUTE = doesn’t relay, etc.) |

---

## 2. Why trees are the enemy (and how we beat them)

Dense foliage (especially wet Florida leaves) absorbs 915 MHz signals.

**Realistic expectations with stock antennas:**
- Dense wet woods: often only 300–800 m
- Moderate woods / clearings: 1–2.5 km possible
- Clear line-of-sight or over water/beach: several miles easily

**Our strategy for wooded PCB lots:**
1. **Elevate** every fixed node as high as practical
2. Place relay nodes **away from the house** in clearings or higher ground
3. Use **better antennas** (5–8 dBi outdoor)
4. Start with LongFast (or MediumFast) preset
5. Add solar-powered “set and forget” relays
6. Use the vehicle node as a mobile bridge

Being able to place nodes away from home is a big advantage — use it.

---

## 3. Recommended Starter Kit (Phase 1, ~$500 budget)

**Goal:** 3–5 solid nodes that cover personal use + first outdoor relay.

| Qty | Item | Why | Approx. |
|-----|------|-----|---------|
| 2 | Heltec WiFi LoRa 32 V3 (OLED) | Best beginner board — easy flash, screen, WiFi+BT | $25–35 ea |
| 1 | RAK WisBlock (or outdoor-ready RAK) | Excellent for elevated/solar relay | $40–70 |
| 1 | LilyGo T-Beam or similar (optional) | Built-in GPS, good for vehicle | $40–55 |
| 4 | Real 915 MHz antennas (5–8 dBi fiberglass or quality whip) | #1 range upgrade | $12–25 ea |
| 2–3 | IP65/IP67 enclosures + cable glands | Salt air + humidity protection | $10–20 ea |
| 1 | 6–10 W solar + charge controller + battery | Permanent outdoor relay | $40–80 |
| — | USB-C batteries / 18650 holders / power banks | Portable power | $20–40 |
| — | Antenna adapters (u.FL ↔ SMA as needed) | | $5–15 |

**Priority order:** Better antennas + elevation beat almost everything else in the woods.  
Exact current buy links will be added once we lock the final cart.

---

## 4. First Node — High-Level Steps (Heltec V3 example)

1. Unbox and attach the antenna **before** powering on (never run without an antenna).
2. Go to https://flasher.meshtastic.org in Chrome/Edge.
3. Plug in via USB-C, select **Heltec V3**, flash.
4. Install the Meshtastic app on your phone.
5. Connect via Bluetooth.
6. Required first settings:
   - Region: **US**
   - LoRa Preset: **LongFast** (starting point)
   - Device Role: **CLIENT**
   - Node name: something clear like `PCB-Home`
7. Save, reboot, send a test message.

Full step-by-step with screenshots/descriptions lives in the Notion log and will be expanded here.

---

## 5. Channel & Security Starter Plan

- One public/community channel (details published once first nodes are up)
- One private friends/family channel with a strong random PSK (never put the private key on a public MQTT node)
- Default role CLIENT for almost everything

---

## 6. Placement Strategy (Wooded Lot)

```
[Your House] ----trees---- [Clearing / Higher spot] ---- [Next area / Beach direction]
     |                              |
  Home node                    Relay node (solar + good antenna, elevated)
  (attic or high window)       ← Most important node you will build early
```

Walk the property with a portable node first. Note where signal is usable.  
Best first permanent relay: any spot with even partial sky view, as high as you can safely mount.

---

## 7. Common Beginner Mistakes to Avoid

✅ Always attach antenna before power  
✅ Set region to US immediately  
✅ Start with CLIENT role  
✅ Elevate and use real antennas  
✅ Name nodes clearly  

❌ Don’t set everything to ROUTER/REPEATER (causes network storms)  
❌ Don’t rely on the tiny stock antenna outdoors long-term  
❌ Don’t put nodes in metal boxes without external antenna  
❌ Don’t share private channel PSKs publicly  

---

## Next Actions

1. Finalize exact shopping cart within the $500 budget
2. Order hardware
3. Flash and name the first nodes together
4. Document real-world range tests from the wooded lot

*Questions? Open an issue or check the Notion living log.*
