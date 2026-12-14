# Roadmap

## Generic exact witness verification (2026-11-30)

Status: Proposed; implementation and validation pending. Evaluate reuse of the existing bounded inference kernel and exact arithmetic for independently supplied finite algebraic counterexamples. Inventory the existing rules and bounds before proposing extensions; require exact statement binding, recomputed witness arithmetic, rejection of unsupported domains, malformed certificates and altered goals, and independent replay with pinned public toolchain. Keep the existing K4/K5 evidence, release boundary, license and historical compiler pin unchanged. Any new public artifact requires separate release authorization. No new proof or kernel soundness claim.

Pointer: new work of this section can need integers wider than 12 base-1000 limbs. That work uses the wide integers of the compiler standard library. See the compiler roadmap, section "Phase 11.6 — Exact-Arithmetic Tier (`std/bignum.mind` + a second π path)". It builds no limb library of its own. The existing kernels keep their limb format, and the K4 and K5 certificates, hashes and evidence do not change.

## Limb kernels as a number-table control (2026-12-01)

Status: Proposed; implementation and validation pending.

Based on recent research. This entry adds a replay profile. It waits for one entry of the compiler roadmap. The entry has the title "One normative table of integer, conversion and evaluation-order results (2026-12-01)". It stands in the section "Deterministic numbers, parallel loops, trap records and library base (2026-12-01)" of the compiler roadmap. The K4 and K5 evidence, the release boundary, the license and the historical compiler pin do not change.

Owned work: the finite kernel and the polynomial kernel keep their 12 base-1000 limbs. Their sources use integer division and remainder on values that guards keep in a small range. Each source also has one left shift under a guard. The two kernels, the K4 and K5 suites and the independent probe become consumer programs of the cell matrix of the compiler. An index file lists each use of division, remainder and shift in the two kernel sources. It names the cell of the table that the use reaches. The first slice also lists the cells that the kernels never reach, with the guard for each. Likely cells are division by zero, the smallest value divided by minus one, negative operands and a shift count at or above the width. No kernel source byte changes. No published digest moves. A change of the table that moves a used cell is a new profile. It is never an edit of an old result.

Acceptance: a check fails when a use of these operators has no entry in the index. The matrix gives 0 cells that disagree on the cells of the index. It runs on the interpreter, the MLIR path and the native path, at each level. The accept and reject counts of the existing suites do not change. A planted change of one cell in a scratch copy of the matrix turns the check red. The suite output has one SHA-256 on CPU, GPU, TPU and NPU wherever a run record exists. This package holds run records for CPU only. It has no GPU, TPU or NPU path, so those three substrates stay unverified.

## Replay profile with poison and levels (2026-12-01)

Status: Proposed; implementation and validation pending.

Based on recent research. This entry adds a replay profile. It waits for one entry of the compiler roadmap. The entry has the title "Determinism and optimizer gate pack (2026-12-01)". It stands in the section "Deterministic numbers, parallel loops, trap records and library base (2026-12-01)" of the compiler roadmap. The historical compiler pin and its evidence stay as they are.

Owned work: a new profile builds each suite with a released compiler. It runs each build in a fixed matrix. The first axis is the fill byte of fresh and reused memory, 0x00 and 0xA5. The second axis is the build path and level: the interpreter, the MLIR path and each native level. Each run gives the same exit status and the same SHA-256 of its standard output. A missing substrate is an error and never a skip. The build record keeps the compiler digest, the level and the fill byte. It also keeps the SHA-256 of each executable and of each output. Two clean builds of the same source give equal executable bytes. The profile records its own compiler digest. It never replaces the pin of the older results.

Acceptance: the two fills and each level give one SHA-256 for each suite. A planted read of one byte of unset workspace, in a scratch copy of a kernel, gives two different hashes. That change turns the gate red. A missing substrate makes the run fail. The Make targets of the historical pin run unchanged. The output hash is the same on CPU, GPU, TPU and NPU wherever a run record exists. This package holds run records for CPU only. GPU, TPU and NPU have no path here and stay unverified.


## Exploration contraction mitigation and governed hypothesis search (2026-12-14)

Status: P1 research/review candidate; NOT_RUN. Based on recent research; verify exact claims and artifact rights before reproduction.

Owned work: Review existing exact counterexample/proof research for independent candidate families, mathematically distinct search directions, canonical duplicate checks, bounded restarts, retained negative results and independently checked witnesses. Separate finite search, explicit counterexamples and general nonexistence/proof claims; preserve exact arithmetic, scope and existing release gates.

Acceptance: fold into existing owners where applicable; freeze rights-cleared fixtures, budgets, independent oracles and stop rules; retain failed directions, negative results, uncertainty and full resource costs. Novelty is not proof; no benchmark leakage, judge manipulation or denominator changes. Pure MIND for eligible new owned implementation/tests; name prerequisites. Roadmap only: no implementation, training, spend, deployment, proof promotion, release or owner-freeze changes authorized.
