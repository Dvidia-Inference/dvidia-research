# How fast can PiPER start tidying a familiar table?

A camera sees that one block has moved. What does a simulator need to rebuild before the arm can respond? For a known table, we can keep the arm model, camera and renderer ready and start a fresh physics state for each arrangement. That reduced median time to the first measurable simulated arm motion from **390 ms to 56 ms** across twelve paired shuffles on an Apple M5.

## Reuse the workspace

We registered eight combinations of arrangement and goal rules, each with two fresh draws of block positions within ±4 mm of their slot centers. The two variants ran every case once, using separate local worker processes and alternating which variant went first within each combination. Both loaded the same remembered goal. One reconstructed the model per episode. The other reused the compiled model, kinematics and renderer, initialized new object and joint state, settled the blocks and rendered a fresh observation. The gripper controller and 1 ms physics timestep were identical. [Registered cases](https://research.dvidia.org/downloads/topics/physical-grounding/runs/2026-12-02-piper-table-reuse-v01/registration.json)

| Local wall time | Build each episode, median / p95 | Reuse prepared scene, median / p95 | Paired cases |
| --- | ---: | ---: | ---: |
| Set up and settle | 351 / 896 ms | 19 / 39 ms | 16 |
| First decision | 400 / 1,081 ms | 51 / 151 ms | 16 |
| First measured motion | 390 / 852 ms | 56 / 197 ms | 12 |
| Decision to leave a tidy table alone | 615 / 1,386 ms | 72 / 105 ms | 4 |
| Complete episode, including failed attempts | 2,097 / 5,303 ms | 2,029 / 4,732 ms | 16 |

The arm reached its first measured 0.001 rad excursion sooner on every changed layout. The median saving within pairs was **334 ms**. Reuse cost **2.066 s** to prepare once. Including that cost, the first already-tidy decision took 2.161 s, versus 1.493 s for rebuilding. Cumulative first-decision time recovered the preparation cost on the second request in this particular sequence. Local worker timing excludes interpreter startup, interprocess transport, earlier reference capture and evidence hashing. Percentiles describe the registered cases on this host. [Timing summary](https://research.dvidia.org/downloads/topics/physical-grounding/runs/2026-12-02-piper-table-reuse-v01/summary.json)

## Which tables did the arm finish?

Each variant completed six of twelve changed tables and left all four already-tidy tables alone. The same six shuffles timed out during descent toward the right-hand block before the fingers closed. All 28 corresponding camera images matched byte for byte. The measured native start and end states, decision sequences, move phases, first-motion ticks, critical contacts and scorer outcomes agreed across all 16 pairs. Intermediate states between recorded events remain unobserved. This lets us attribute the quicker response to initialization while preserving the six failures as targets for grasp research. [Paired attempts](https://research.dvidia.org/downloads/topics/physical-grounding/runs/2026-12-02-piper-table-reuse-v01/pairs.jsonl) · [Earlier tidy-table study](https://research.dvidia.org/papers/piper-tidy-table-v01/)

## Bring a recorded tabletop into the simulator

A second experiment starts with a PNG and an explicit survey. Four fixed markers define a plane in robot-base coordinates. A fifth marker tests the mapping at a position withheld from the fit. One tag centered on top of each cube identifies the block. On every image the importer corrects for the lens, solves the table projection, checks the held-out marker and estimates each block’s offset from its slot. It refuses incomplete or conflicting tag observations and placements outside the tested envelope.

We generated two 960 × 720 views with known coordinates. The first shows the remembered arrangement. In the second, the camera viewpoint has changed and block C sits in the buffer. The largest cube-center error across the two images was **0.324 mm**. The largest held-out corner error was **0.365 mm**. Forty warm in-process file imports alternated between those views and took **2.35 ms median / 2.75 ms p95**, from reading the PNG and survey through returning verified coordinates. These are synthetic images with known geometry. [Image import measurements](https://research.dvidia.org/downloads/topics/physical-grounding/runs/2026-12-02-piper-table-reuse-v01/tagged-table-import.json)

In a fresh wheel installation, the preview planned a single move for C and ran zero physics steps. Fifty repeated previews of the shuffled file took 2.51 ms median / 2.74 ms p95 from file to plan and 2.85 / 3.16 ms including both record writes. Ten fresh Terminal invocations took 105.76 / 110.46 ms, including process startup. Each clock covers a separate experiment. No observation here contains a live camera exposure timestamp. [Installed preview measurements](https://research.dvidia.org/downloads/topics/physical-grounding/runs/2026-12-02-piper-table-reuse-v01/installed-photo-preview.json)

The installed simulator also executed that one imported layout. Across 832 control updates it moved C from the buffer to the right zone. The native scorer confirmed all three resting assignments and recorded zero critical-contact ticks. This single run demonstrates the handoff from a file to a physics episode. It was excluded from the paired timing study. [Imported layout execution receipt](https://research.dvidia.org/downloads/topics/physical-grounding/runs/2026-12-02-piper-table-reuse-v01/installed-photo-simulation.json)

## What a physical camera must demonstrate

A short physical trial can answer the next question before anyone moves a real arm. Mount the fixed markers at the height of the cube tops. Survey their coordinates relative to the arm base and independently measure the cube centers. Photograph legal placements and deliberately difficult cases, including an obscured tag, a shifted reference, a tilted block and a moved camera. Record per-frame position error in millimetres, accepted incorrect layouts, refusals and exposure-to-verified-layout latency on a shared clock. The same table can then test how position error changes simulated grasp success.

For the supported setup, optical calibration can use ChArUco views from several board orientations. The current plane model assumes upright 40 mm cubes on a known support. A shifted base datum, an unmarked obstacle or an object raised off that plane needs independent evidence. Physical acquisition latency, live control and real grasp success remain open measurements. [OpenCV camera calibration](https://docs.opencv.org/4.x/da/d13/tutorial_aruco_calibration.html)

The prerelease includes the two fixture PNGs, a printable marker kit, an example survey, the image importer and local Studio and Terminal flows. The dataset contains the registered layouts, paired simulation receipts and tagged-image evidence. [GitHub prerelease](https://github.com/Dvidia-Inference/dvidia-training/releases/tag/tidy-table-v0.2) · [Hugging Face dataset](https://huggingface.co/datasets/Dvidia/piper-table-reuse-v01)
