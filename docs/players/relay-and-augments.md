---
id: players-relay-augments
slug: relay-and-augments
audience: players
module: subspacefoundation
title: Subspace Relay, Wrench & Hardware Augments
summary: Wireless RF/Fluid/Item distribution with the Subspace Relay, smart per-face I/O config, and Hardware Augments.
order: 40
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["players", "relay", "wrench", "augments", "side-config"]
---

# Subspace Relay, Wrench & Hardware Augments

## Subspace Relay (Wireless Distribution)
The **Subspace Relay** wirelessly transfers **RF**, up to **4 distinct fluids**, and **items** to up to **16 linked machines** within **32 blocks** (all configurable):
1. **Right-click** any target machine (Liquefier, chest, mod machine, etc.) with a **Subspace Wrench** to memorize its coordinates.
2. **Right-click** the **Subspace Relay** to link (or unlink) that machine.
3. **Shift + Right-Click** a Relay with the Wrench to clear all links.
4. When linked to a **Subspace/Quantum Liquefier**, the Relay automatically **pulls** produced fluids into its 4 internal tanks and distributes them to other linked machines!

## Smart Per-Face I/O Panel
Open any machine GUI and click the **`I/O`** panel on the right to configure each of the 6 faces (`U`, `N`, `W`, `E`, `D`, `S`) independently:
- **Violet (`I/O`)**: Combined Input + Output + RF on the same face!
- **Cyan (`IN`)**: Input + RF only.
- **Orange (`OUT`)**: Output + RF only.
- **Gray (`OFF`)**: Face completely disconnected.

## Hardware Augments
- **Speed Coil**: `+50%` speed per coil, `+35%` RF cost per coil.
- **Energy Capacitor**: `-15%` RF cost per capacitor (max `-75%`), `+50%` internal RF capacity.
- **Matter Catalyst**: `-12%` material cost on consumers, or `+15%` bonus fluid output on the Quantum Liquefier.
