# 4-Axis CNC Process Planning & CAM Simulation

We developed a machining plan in **Autodesk Fusion 360** for a high-carbon steel component, starting from a dimensioned 2D drawing. The machine allowed only one additional spindle direction per setup. We organised **43 operations across three setups** to reach the inclined face, pocket and precision bores while accounting for workholding, datum availability and spindle power.

[Explore the interactive 3D model](https://a360.co/4BvhDwC) · [View the technical drawing](docs/drawing_2d.pdf) · [Read the full report](docs/technical_report.pdf) · [Open the Fusion project](cad/cam_project.f3d)

![Fusion 360 render of the finished component showing the inclined face, central bore and recessed surface](docs/images/part_render.png)

## Key results

| Metric | Value |
|---|---|
| Material and stock | C90E2U steel (ISO P3.1.Z.AN), 262 × 124 × 130 mm |
| Process plan | 3 setups, 43 operations, 20 cutting tools |
| Estimated cycle time | **52 min 40 s** from the individual operation times |
| Estimated throughput | **1.14 parts/hour** at the calculated cycle time |
| Peak calculated cutting power | **15.79 kW** against a 16 kW spindle limit |

The project covered CAD modelling, CAM programming, simulation and analytical checks. Physical machining and dimensional inspection were outside its scope.

<details>
<summary>Cycle time calculation and comparison with the original report</summary>

The [original report](docs/technical_report.pdf) gives a cycle time of **51 min 14 s** and a throughput of **1.17 parts/hour**. Adding the individual entries in Section 3.1 gives **52 min 40 s**. The estimates above use this sum. The reason for the discrepancy remains unresolved.

| Time component (mm:ss) | Setup 1 | Setup 2 | Setup 3 | Total |
|---|---:|---:|---:|---:|
| Machining | 12:58 | 01:31 | 24:51 | 39:20 |
| Tool changes | 01:00 | 00:15 | 04:15 | 05:30 |
| Loading and unloading | 02:00 | 02:00 | 02:00 | 06:00 |
| Spindle repositioning | 00:30 | 00:10 | 01:10 | 01:50 |
| **Sum of individual entries** | **16:28** | **03:56** | **32:16** | **52:40** |
| Reported subtotal | 15:08 | 03:56 | 32:10 | 51:14 |

Estimated throughput is 3,600 seconds per hour divided by 3,160 seconds per part. It assumes consecutive cycles with no additional downtime.

</details>

## Process plan

Each setup started with the spindle along Z and allowed one additional direction from ±X or ±Y. We machined **datum A first** to establish a reference for subsequent operations. In Setup 3, we machined the **33° face D** before drilling hole F at the same inclination. Both datums were then available for locating the four M8 holes on that face.

| Setup | Workholding and main operations | Operations | Time (mm:ss) |
|---|---|---:|---:|
| **1** | Locate on the long side and clamp from above. Machine datum A, side faces, R3 fillets and the Ø8 side hole. | 11 | 16:28 |
| **2** | Locate on the front and bottom faces and clamp from both sides. Machine the front and back faces, including datum C, and C1.5 chamfers. | 4 | 03:56 |
| **3** | Retain the front and bottom references. Machine the inclined face, R76 recess, R8 pocket, H7 holes, threads and remaining chamfers. | 28 | 32:16 |

| Setup 1 | Setup 2 | Setup 3 |
|:---:|:---:|:---:|
| ![Fusion 360 CAM simulation, setup 1](docs/images/setup_1.png) | ![Fusion 360 CAM simulation, setup 2](docs/images/setup_2.png) | ![Fusion 360 CAM simulation, setup 3](docs/images/setup_3.png) |

**Setup 3 accounts for 61% of the estimated cycle time.** Its 17 tool changes alone take 4 min 15 s. This makes tool consolidation a candidate for further study, subject to access and surface finish requirements.

<details>
<summary>Technical drawing and feature requirements</summary>

![Dimensioned drawing with sections, geometric tolerances, datums and surface finish requirements](docs/images/drawing_2d.png)

The assigned design specifies a Ø52 H7 bore, two Ø10 H7 holes, M8 × 1.25 threads and a 33° inclined face. The drawing also defines the datum relationships and local surface finish requirements.

[Open the full-resolution drawing (PDF)](docs/drawing_2d.pdf)

</details>

<details>
<summary>Machine specifications and tooling decisions</summary>

| Machine parameter | Value |
|---|---:|
| Working envelope (X × Y × Z) | 1,160 × 1,000 × 900 mm |
| Maximum spindle speed | 14,000 rpm |
| Spindle power | 16 kW |
| Rapid traverse | 42 m/min |
| Tool change | 15 s |
| Spindle repositioning | 5 s |
| Loading or unloading | 60 s each |

We used Sandvik Coromant CoroPlus ToolGuide for tool selection. The plan includes a reamer for the Ø10 H7 holes and an adjustable boring bar for the Ø52 H7 bore. The standard chamfer mill could not reach the edge of the R76 recess, so we selected a Ø0.8 mm ball-end mill for that feature.

Chapter 2 of the [technical report](docs/technical_report.pdf) maps features to operations and shows the precedence graphs. Section 3.3 lists the tools and catalogue references.

</details>

## Verification and limitations

| Check | Finding |
|---|---|
| **Power and spindle speed** | All calculated cutting powers and programmed spindle speeds stayed within the specified limits. Operation S3-H6 left just **0.21 kW (1.3%)** of power margin. |
| **Surface roughness** | For the specified Ra limit of 3.2 µm, the theoretical estimates were 0.50 µm on face D, 1.89 µm in the pocket and 0.56 µm in the bore. |
| **Datum C parallelism** | Operations S1-F1 and S1-F2 precede the machining of datum C in Setup 2. The current sequence therefore leaves the 0.1 mm parallelism requirement unverified. |
| **H7 holes** | Stock simulation indicated small deviations beyond the upper limits for the Ø10 and Ø52 holes. The cause remains unresolved. Physical inspection would be needed to confirm compliance. |
| **Pocket and blended surface** | The report describes simulated deviations of up to 0.15 mm. Each feature needs to be assessed against the tolerance for its own nominal dimension. |

The first priorities for a revised plan would be to establish datum C before the dependent finishing operations and to evaluate how reducing peak cutting power affects cycle time.

## Project files

| Resource | Contents |
|---|---|
| [Fusion 360 project](cad/cam_project.f3d) | Part, stock, setups and toolpaths. Open the **Manufacture** workspace to inspect the CAM operations and run the simulation. |
| [STEP model](cad/part.step) | Finished part geometry for other CAD applications |
| [Fixture model](cad/fixture.f3d) | Orange Vise workholding model supplied by the course |
| [Technical drawing](docs/drawing_2d.pdf) | Original course drawing with dimensions, tolerances and surface finish requirements |
| [Technical report](docs/technical_report.pdf) | Original submission with calculations, operation sequences and verification tables |
| [Image gallery](docs/images/) | Part render, drawing preview and setup screenshots |

## Team

**Computer Aided Manufacturing** · Politecnico di Milano · 2024/25 · Group 60

Andrea Venezia · Francesco Street · Francesco Urbano Sereno
