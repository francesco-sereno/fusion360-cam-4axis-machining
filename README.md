# 4-Axis CNC Machining Process Planning in Fusion 360 CAM

**Course:** Computer Aided Manufacturing (CAM Lab), Politecnico di Milano, A.Y. 2024/25
**Team (Group 60):** Andrea Venezia · Francesco Street · Francesco Urbano Sereno
**Tools:** Autodesk Fusion 360 (CAD + CAM + simulation) · Sandvik Coromant CoroPlus ToolGuide

I took a 2D technical drawing of a steel part and turned it into a full machining plan for a **4-axis CNC machining center**. The work covers setups, operation sequence, tool selection, cutting parameters and toolpaths. Each operation was checked against the machine's power and spindle-speed limits and against the drawing's tolerance and roughness requirements.

**Interactive 3D model:** [Open in Autodesk Fusion Viewer](https://a360.co/4BvhDwC)

![Finished part render](docs/images/part_render.png)

---

## Key results

| Metric | Value |
|---|---|
| Material | C90E2U steel (ISO P3.1.Z.AN) |
| Stock | 262 × 124 × 130 mm |
| Setups | 3 |
| Operations | 43 (milling, pocketing, 3D finishing, drilling, reaming, boring, tapping, chamfering) |
| Cutting tools | 20 |
| Total cycle time | **51 min 14 s**, including loading/unloading, tool changes and repositioning |
| Throughput | **1.17 parts/hour** |
| Peak cutting power | 15.79 kW out of the 16 kW available |

---

## Repository contents

| File | What it is |
|---|---|
| [`cad/cam_project.f3d`](cad/cam_project.f3d) | **Main deliverable:** Fusion 360 archive with the part model, stock, the 3 setups, every toolpath and the simulation |
| [`cad/part.step`](cad/part.step) | Neutral CAD export (STEP) of the finished part, viewable in any CAD tool |
| [`cad/fixture.f3d`](cad/fixture.f3d) | Workholding fixture model (Orange Vise) provided by the course and used in every setup |
| [`docs/drawing_2d.pdf`](docs/drawing_2d.pdf) | **Input:** technical drawing supplied by the course, with dimensions, GD&T, tolerances and roughness |
| [`docs/technical_report.pdf`](docs/technical_report.pdf) | **Full technical report:** formulas, feature/operation tables, precedence graphs, cycle times, tool list and verification of power, roughness and tolerances |
| [`docs/images/`](docs/images/) | Part render, 2D drawing preview, and Fusion 360 CAM setup screenshots |

> **How to inspect the 3D model:** view it directly in the browser via the [Autodesk Fusion Viewer](https://a360.co/4BvhDwC), open [`cad/part.step`](cad/part.step) in any CAD viewer, or open [`cad/cam_project.f3d`](cad/cam_project.f3d) in Fusion 360 (*File → Open → Open from my computer…*, CAM data is in the **Manufacture** workspace).

---

## Problem definition

**Group-specific variables:**

- **V1, material:** P3.1.Z.AN, i.e. C90E2U high-carbon steel in the Sandvik Coromant classification
- **V2, threaded holes:** M8 × 1.25
- **V3, tilted face angle:** 33°
- **V4, stock size:** 262 × 124 × 130 mm

**Machine tool:** 4-axis machining center. The spindle starts along Z, and each setup may use only **one** additional direction (±X or ±Y).

| Parameter | Value |
|---|---|
| Working area (X, Y, Z) | 1160 × 1000 × 900 mm |
| Max spindle speed | 14 000 rpm |
| Spindle power | 16 kW |
| Rapid speed | 42 m/min |
| Tool change / spindle repositioning / load-unload | 15 s / 5 s / 60 s |

**Main drawing requirements:**

- Ø52 H7 bore and 2 × Ø10 H7 holes, with Ra 3.2 on the bore
- 33° inclined datum face D (Ra 3.2), with 4 × M8 holes positioned relative to D and F
- R76 hollow surface and R8 pocket (Ra 3.2), symmetric about datum E
- Parallelism, perpendicularity, inclination and position tolerances of 0.1 mm relative to datums A, C, D, E and F
- Defaults: chamfers C1.5, fillets R3, size tolerance H10/h10, Ra 12.5

![2D Technical Drawing](docs/images/drawing_2d.png)

---

## Process plan

```mermaid
flowchart LR
    S0["Raw stock<br/>262×124×130"] --> S1
    S1["Setup 1 (15:08)<br/>Face A datum, side faces,<br/>R3 fillets, Ø8 side hole"] --> S2
    S2["Setup 2 (03:56)<br/>Front/back faces (datum C),<br/>C1.5 chamfers"] --> S3
    S3["Setup 3 (32:10)<br/>Top faces, 33° face D, R76 hollow,<br/>pocket, Ø52 H7 bore, holes, threads"] --> P["Finished part"]
```

| Setup | Workholding | Main operations | Time |
|---|---|---|---|
| **1** | Located on the long side and clamped from the top | Face milling of the bottom face (**datum A**, machined first so later features can reference it) and side faces; rough and finish R3 fillets; Ø8 drilling | 15:08 |
| **2** | Located on the front and bottom faces, clamped from the right and left | Face milling of the front and back faces (datum C); C1.5 chamfers | 03:56 |
| **3** | Located on the front and bottom faces, clamped from the right and left | Top-face milling; 33° face D; R76 hollow (parallel finishing + blending); rough and finish pocketing; Ø10 H7 (drill + ream); 6 × M8 (drill + tap); Ø52 H7 (drill + boring bar); chamfers | 32:10 |

| Setup 1 | Setup 2 | Setup 3 |
| :---: | :---: | :---: |
| ![Setup 1](docs/images/setup_1.png) | ![Setup 2](docs/images/setup_2.png) | ![Setup 3](docs/images/setup_3.png) |

The precedence graphs for every setup and the complete feature → operation tables (S1-M1 … S3-C5) are in **Chapter 2** of the report.

### Tooling highlights

Most tools come from **Sandvik Coromant**, with a few from McMaster-Carr and Kennametal:

- Ø16 / Ø25.4 flat and face mills for roughing and facing
- Ø3 to Ø8 ball-end mills for fillets and the R76 hollow; a Ø0.8 ball-end mill for the smallest edge chamfer
- Ø6.7 drills + M8 taps, a Ø10 H7 reamer, and an **adjustable boring bar** (Ø51 → Ø52) for the H7 bore

The full tool table with catalogue codes is in **Section 3.3** of the report.

---

## Verification

Every operation was checked analytically, using the cutting-force and power formulas in Chapter 1 of the report together with the toolpath parameters from Fusion 360:

- **Cutting power:** computed per operation with the specific cutting force k<sub>c</sub>. The model distinguishes three cases by the number of teeth engaged (z < 1, 1–2, > 2). All operations stay under 16 kW.
- **Spindle speed:** every operation is at or below 14 000 rpm.
- **Roughness:** theoretical R<sub>max</sub> and R<sub>a</sub> from the feed per tooth and the tool nose radius (or entering angle). The Ra 3.2 features reach Ra 0.5 (face D), 1.89 (pocket) and 0.56 (bore).
- **Tolerances:** tools were chosen for their H7/h10 capability, then checked with Fusion's stock-simulation deviation tool.

---

## Challenges and limitations

These are the critical points we found and how we handled them. They are what a reviewer should look at first.

1. **Running right at the power limit.** The machine limit is 16 kW, and the C90E2U steel is hard to cut. To hold that limit while still keeping cycle time down, many roughing passes were tuned to **15–15.8 kW**: S3-H6 (bore pre-drilling) at 15.79 kW, and S1-M5 and S3-M3 at 15.6 kW. That leaves almost no safety margin. On a real machine these passes would need lower a<sub>p</sub> or f<sub>z</sub>.
2. **Only one extra spindle direction per setup.** Because of this constraint the part needed **3 setups**. The inclined face D and its holes had to share a setup with the rest of the top-side features, so **Setup 3 makes up about 63 % of the cycle time** and has 17 tool changes.
3. **Datum C parallelism not guaranteed.** The surfaces finished by S1-F1/F2 must be parallel (0.1) to datum C, but datum C is only machined in Setup 2. The requirement therefore **cannot be guaranteed** with this setup order. This is a known weakness of the plan.
4. **H7 holes slightly out of tolerance in simulation.** For Ø10 H7 (S3-H2, +0.018 mm) and Ø52 H7 (S3-H7, +0.035 mm), Fusion's simulation never went below nominal but went **slightly over the upper deviation**. Because the selected reamer and boring bar are rated for H7, we attributed this to the simulation's resolution rather than to the process. A real part would still need measuring to confirm.
5. **Pocket and blended surface vs. h10.** The R8 pocket (S3-PO1/PO2) and the R76 blend (S3-B1) show deviations of up to **0.15 mm** in simulation, which is larger than the +0.087 mm h10 band that applies to the smallest features.
6. **Datum-driven sequencing.** Datum A is machined first in Setup 1. Face D is machined before hole F, and hole F is drilled at the same tool inclination as face D, which satisfies the ⊥ Ø0.1 requirement relative to D. The 4 × M8 holes come last, so both of their reference datums (D and F) already exist.
7. **Small-radius details.** The edge chamfer at the R76 hollow (S3-C5) could not be reached with the chamfer mill and needed a **Ø0.8 mm ball-end mill**. That single operation takes 1:24 of cycle time.

### Possible improvements

- Re-plan the setup order so datum C exists before the S1 fillet finishing, which would fix the parallelism issue.
- Use high-feed or trochoidal (adaptive) roughing to get more power margin without losing cycle time.
- Combine tools, for example by using one ball-end mill for more of the fillet operations, to cut Setup 3's tool changes.

---

## Notes

- The fixture and the part drawing were provided by the course. The CAM programming, tool selection, verification and report are the team's work.
- The report was written for academic assessment, so it has a few typos and cross-reference errors (for example an unresolved "tab ??" reference). The technical content is unchanged.
