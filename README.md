# inkFish 🦑

**Sovereign Steam/VR gaming sovereignty layer for Gaia.**

2.0MB compiled binary. Live on eastGate. Part of the ecoPrimals organism.

## What inkFish Does

Like an octopus squirts ink to mark territory, inkFish marks Gaia's territory in the Steam ecosystem.

### Commands

```bash
inkfish mesh         # Show which gates have Steam + Remote Play
inkfish interweave   # AR pairs — desktop + VR game combos
inkfish identity     # HOLDER/PLAYER accounts and Family
inkfish stream       # Start cross-stream (Gate↔Frame bidirectional)
inkfish solar        # Solar panel mode — Frame sensors when idle
inkfish topology     # Full organism gaming topology
```

## Architecture

### HOLDER / PLAYER Identity Model

- **HOLDER** (TamisonEcoPrimal/gaia): Permanent identity on all hardware. Hours active = agent metric.
- **PLAYER** (gw_kevinmok/Tamison): Human user via Family Sharing. Play time = human metric.
- **LEGACY** (MokVive/Napalm): VR library donor from HTC Vive era.

### Cross-Stream Stability

Bidirectional Gate↔Frame streaming creates qualitatively more stable connections than one-way.
See `docs/cross-stream-stability.md` for the formal paper.

### AR = Augmented VR

Not camera passthrough. Desktop + VR games interweaved on one display.
gamescope `--backend openvr` IS the AR compositor.

### Solar Panel Inversion

Frame has two modes:
- 🚀 **LANDER** — active gaming, RT cores render OUT
- ☀️ **SOLAR PANEL** — idle sensing, all signal is INPUT

Same silicon, inverted data flow.

### Mesh-Frame-Gate Triangle

```
    northGate ═══video═══→ frameGate
    northGate ←══sensors══ frameGate
              ↕               ↕
         eastGate (BRAIN, data layer)
```

Minimum stable topology. All edges bidirectional.

## Steam Family — gaia@gaming

| Account | Persona | Role | Status |
|---------|---------|------|--------|
| TamisonEcoPrimal | gaia | HOLDER | Online |
| gw_kevinmok | Tamison | PLAYER | Away |
| MokVive | Napalm | LEGACY | VR donor |
| AvatarLeo | AvatarLeo | PLAYER | Invited |

**1421 titles, 9 VR games, 4/6 family slots.**

## Gaming Hardware

| Device | GPU | RT Cores | VRAM | Role |
|--------|-----|----------|------|------|
| northGate | RTX 5090 | 192 RT4 | 32GB | HEART — primary render |
| ironGate | RTX 5070 | 70 RT4 | 12GB | FORGE 2 — secondary |
| eastGate | RTX 4070 | 46 RT3 | 12GB | BRAIN — data + Gaia HUD |
| southGate | RTX 4060 | 34 RT3 | 8GB | South Pole render |
| swiftGate | RTX 3070 | 46 RT2 | 8GB | Polaris H2 (asleep) |
| frameGate | Adreno 750 | — | — | FACE — display + sensors |

**398 RT cores, 708 RT TFLOPS across organism.**

## Cross-Spring Connections

```
inkFish (Steam sovereignty, VR/AR, hardware management)
    │
    ├─→ ludoSpring (game science: Fitts, Hick, flow, engagement)
    ├─→ primalSpring (composition: NUCLEUS cells, capability mesh)
    ├─→ hotSpring (compute: GPU dispatch for VR rendering)
    ├─→ neuralSpring (AI: XRService perception, eye tracking ML)
    ├─→ healthSpring (biometrics: play session health, eye strain)
    └─→ blueFish (sibling garden: same BYOB composition pattern)
```

## License

AGPL-3.0-or-later
