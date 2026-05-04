# CNC Manufacturing — Mastercam, HAAS, Mill & Lathe

> CAM design from scratch in Mastercam, executed on HAAS milling machines. Plus manual lathe + mill work — speeds, feeds, tolerances, materials.

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Course](https://img.shields.io/badge/course-CNC555%20%2B%20MMF455-blue)
![CAM](https://img.shields.io/badge/CAM-Mastercam-red)
![Machine](https://img.shields.io/badge/machine-HAAS%20Mill-orange)

This repo collects deliverables from **CNC555 — CNC Technology**, **MMF455 — Material and Machining Fundamentals**, and **THY200 — Machining Theory** at Seneca Polytechnic. CNC555 emphasized CAM-driven workflows in Mastercam executed on HAAS mills; MMF455 / THY200 covered the manual side — lathe work, milling, threading, and the underlying theory of cutting speeds, feeds, climb vs. conventional, and material selection.

---

## What's inside

### CNC555 — Mastercam → HAAS

Designed parts in CAM **from scratch using only the engineering drawing** — no model handed off, just dimensions and notes. Selected appropriate tooling per feature, set toolpaths (contour, pocket, drill cycles), simulated, and ran on real HAAS mills. Final project: a multi-feature aluminum part machined to drawing tolerances with surface finish callouts.

**Representative deliverables:**
- `fINALpROJECT.emcam` — CNC555 final project
- `Mill_Harpreet Singh.pdf` — milling project documentation
- `Haas Certification_Hands-on test.pdf` — HAAS hands-on certification

### MMF455 / THY200 — manual machining

- **Lathe work:** ground a custom lathe bit on a pedestal grinder, then used it to thread, bore, and cut a part to spec
- **Milling:** dovetails using endmills + flycutters, surfacing, drilling
- **Theory:** cutting-speed and feed-rate calculations for various tool/material combinations, climb vs. conventional milling, tolerance bands, alloy selection (AL 6061-T6 was the workhorse)

### Drawing → part

A typical workflow: receive a Seneca-format drawing (`Bored Shaft — DWG L-10` is a representative example), interpret tolerances and finish callouts, choose the toolpath sequence, machine, and verify with a caliper / micrometer.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **CAM** | Mastercam |
| **Machine** | HAAS VM-2 / Mill (3-axis) |
| **Manual** | Bridgeport-style mill + manual lathe |
| **Inspection** | Calipers, micrometers, surface plate, GD&T basics |
| **Materials** | AL 6061-T6 (workhorse), 1018 steel, brass |
| **Documentation** | Drawing reading per ASME Y14.5 conventions |

---

## What I learned

- **Speeds and feeds aren't theoretical.** They're a starting point. Listen to the cut, watch the chip, and adjust. The chart in the front of the textbook gets you 70% of the way there; the last 30% is your ear.
- **Climb vs. conventional matters.** Climb on a rigid machine, conventional on a sloppy one. Picking the wrong one gives chatter or a poor finish, and the chart in the textbook will not tell you that.
- **Workholding is half the battle.** A part you can't hold reliably is a part you can't machine reliably. Plan workholding before you plan toolpaths.
- **Drawings are contracts.** Tolerances aren't suggestions. Reading a drawing carefully — especially surface-finish symbols and GD&T callouts — is a skill in itself, and one I underestimated until I had to inspect parts I'd machined.
- **CAM gives you leverage; it doesn't give you judgment.** Mastercam will let you generate a toolpath that breaks tools or runs the spindle into the table. The judgment to spot that lives in the operator, not the software.

---

## Repo contents

```
.
├── README.md
├── mastercam/
│   ├── fINALpROJECT.emcam
│   ├── Lab1ProjZeeshan.emcam
│   ├── TOOLPATH TUTORIAL.emcam
│   └── ...                    # Other .emcam files
├── drawings/
│   └── bored-shaft-L-10.pdf
├── docs/
│   ├── Mill_Harpreet Singh.pdf
│   └── Haas Certification_Hands-on test.pdf
├── theory/
│   ├── speeds-feeds-notes.md
│   └── climb-vs-conventional.md
└── assets/
    └── machined-aluminum-part.jpeg
```

---

📫 **Harpreet Singh** — [harpreetsingh.cloud](https://harpreetsingh.cloud) · [GitHub](https://github.com/harpreetsingh52004)
