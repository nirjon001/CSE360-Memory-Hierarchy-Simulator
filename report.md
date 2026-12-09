# CSE360 Computer Architecture — Mini Project Report

## Memory Hierarchy Simulator: A Trace-Driven Cache Explorer with CLI and Graphical Front-Ends

| | |
|:---|:---|
| **Course Code** | CSE360 |
| **Course Title** | Computer Architecture |
| **Instructor** | Fouzia Risdin, Lecturer, CSE |
| **Department** | Department of Computer Science and Engineering |
| **Institution** | East West University |
| **Submitted by** | Ratul Hasan Nirjon |
| **Student ID** | 2023-3-60-498 |
| **Date** | December 2026 |

### Submitted By

| Name | Student ID | Contribution |
|:---|:---|:---|
| Ratul Hasan Nirjon | 2023-3-60-498 | Individual project: core cache/hierarchy model, workload generators, CLI, GUI, build system, testing and documentation |

---

## Table of Contents

1. [Title](#1-title)
2. [Objective](#2-objective)
3. [Theory](#3-theory)
4. [Design](#4-design)
5. [Implementation](#5-implementation)
6. [Debugging and Test Run](#6-debugging-and-test-run)
7. [Results](#7-results)
8. [Analysis](#8-analysis)
9. [Conclusion and Future Improvements](#9-conclusion-and-future-improvements)
10. [Bibliography](#10-bibliography)

---

## List of Figures

- **Figure 1.** Raylib six-tier dashboard during a Random workload.
- **Figure 2.** Three-level CLI run where L1, L2 and L3 all record hits.
- **Figure 3.** Verbose per-access trace showing the L1 → L2 path.
- **Figure 4.** Built-in demo comparing five workloads and six configurations.

*Note: Figures 2–4 are terminal-style renderings of the exact `sim_cli` output;
Figure 1 is a framebuffer capture of the Raylib GUI.*

---

## 1. Title

**Memory Hierarchy Simulator: A Trace-Driven Cache Explorer with CLI and Graphical Front-Ends**

This project implements a configurable, trace-driven simulator of a multi-level CPU
memory hierarchy in C11. It models L1, L2 and L3 caches backed by main memory, supports
several replacement and write policies, generates or loads memory-access traces, and
reports per-level statistics together with the Average Memory Access Time (AMAT). The
same simulation core drives both a terminal interface (`sim_cli` / `memsim`) and a
Raylib-based six-tier pyramid dashboard (`sim_gui`).

The complete source code is published at:

> https://github.com/nirjon001/CSE360-Memory-Hierarchy-Simulator

---

## 2. Objective

The objectives of the project are:

1. **Model a realistic cache hierarchy in software.** Implement L1, L2 and L3 caches,
   each with configurable capacity, block size, associativity, replacement policy,
   write policy, write-allocate behaviour and hit latency, connected to a main memory
   with a configurable latency.
2. **Drive the model with reproducible workloads.** Support synthetic access patterns
   (sequential, strided, random, row-major, column-major, working-set and hot/cold)
   and external address-trace files, so that cache designs can be compared on
   identical inputs.
3. **Measure and explain performance.** Report hits, misses, evictions, writebacks,
   miss rates and AMAT, and compute AMAT in two independent ways (a recursive formula
   and direct cycle counting) so that the bookkeeping can be validated.
4. **Demonstrate architectural trade-offs.** Show experimentally how associativity,
   block size, replacement policy, write policy and multi-level organization affect
   the miss rate and AMAT.
5. **Provide two front-ends over one core.** Keep the original command-line interface
   intact and add a graphical dashboard without duplicating or rewriting the cache
   mathematics.
6. **Debug and validate the simulator.** Establish that the model is deterministic,
   that measured and theoretical AMAT agree, that invalid inputs are rejected, and
   that the graphical front-end faithfully reflects the simulation state.
7. **Document and publish the work.** Produce a readable code walkthrough, a user
   guide, and a public repository so the project can be reproduced and extended.

---

## 3. Theory

### 3.1 Memory hierarchy and locality

A processor is much faster than main memory. To bridge the gap, architects insert
small, fast caches between the CPU and RAM. The hierarchy relies on two forms of
**locality of reference**:

- **Temporal locality:** a location accessed now is likely to be accessed again soon.
- **Spatial locality:** nearby locations are likely to be accessed soon after one
  another.

A cache exploits temporal locality by retaining recently used blocks and spatial
locality by fetching an entire block on a miss. The simulator models the hierarchy

```text
CPU → L1 → L2 → L3 → Main Memory
```

where every level is optional except L1. A request starts at L1; it descends only
when the current level misses.

### 3.2 Cache geometry

Let:

- `C` = cache capacity in bytes,
- `B` = block (cache-line) size in bytes,
- `E` = associativity (number of ways per set),
- `S` = number of sets.

Then

```text
S = C / (B × E)
```

`S` must be a power of two. The simulator rejects configurations for which this is
not true. The address is decomposed into three fields:

```text
┌──────────────────────┬────────────────┬─────────────────┐
│        TAG           │  SET INDEX     │  BLOCK OFFSET   │
└──────────────────────┴────────────────┴─────────────────┘
        upper bits        log2(S)           log2(B)
```

For a 64-bit address `a`:

```text
offset_bits = log2(B)
index_bits  = log2(S)
offset      = a mod B                    = a & (B - 1)
set_index   = floor(a / B) mod S         = (a >> offset_bits) & (S - 1)
tag         = floor(a / (B × S))
block_addr  = a - (a mod B)
```

A **direct-mapped** cache has `E = 1` (one line per set). A **fully associative**
cache has `S = 1` and `E = C / B`, so every block can occupy any line. A
**set-associative** cache lies between these extremes.

### 3.3 The hit path

On an access, the simulator computes the set index and tag, then compares the tag
against all `E` lines of that set:

```text
hit  ⇔  (line.valid = 1) AND (line.tag = requested_tag)
```

On a hit, the level returns its configured hit latency `h_i`. For LRU replacement,
the line's `last_used` timestamp is updated. For a store:

- a **write-back** cache marks the line dirty and returns immediately;
- a **write-through** cache also forwards the write to the next level, adding that
  level's latency to the request.

### 3.4 The miss path and replacement

On a miss, the simulator chooses a victim line in the selected set:

1. If an invalid line exists, use it (compulsory miss).
2. Otherwise apply the replacement policy:
   - **LRU:** evict the line with the smallest `last_used` timestamp.
   - **FIFO:** evict the line with the smallest `inserted` timestamp.
   - **Random:** choose a pseudo-random way using a deterministic xorshift-style
     hash of the cache clock, tag and fixed constants.

If the victim is dirty and the cache is write-back, the victim block is written to
the next level. This **writeback** is counted as traffic at the lower level but is
treated as buffered, so it does **not** stall the current request. This models a
write buffer and keeps stores off the critical AMAT path.

After victim selection, the requested block is fetched from the next level (a read),
installed with `valid = 1`, and marked dirty if the access was a write to a
write-back cache. With **no-write-allocate**, a write miss bypasses installation and
forwards the store directly to the next level.

### 3.5 Replacement and write policies

| Policy | Behaviour |
|:---|:---|
| **LRU** | Evict least recently used line; exploits temporal locality. |
| **FIFO** | Evict oldest installed line; ignores reuse. |
| **Random** | Evict a pseudo-random line; robust to some pathological patterns. |
| **Write-back (WB)** | Write only the cache; dirty line is written back on eviction. |
| **Write-through (WT)** | Write cache and next level on every store. |
| **Write-allocate (WA)** | On a write miss, fetch the block into the cache. |
| **No-write-allocate (NWA)** | On a write miss, forward the store without allocating. |

### 3.6 Average Memory Access Time (AMAT)

For a single cache,

```text
AMAT = hit_time + miss_rate × miss_penalty
```

For a hierarchy, the miss penalty of one level is the AMAT of the next level. With
three caches and main-memory latency `M`:

```text
AMAT = h1 + m1 × [ h2 + m2 × ( h3 + m3 × M ) ]
```

where `h_i` is the hit latency and `m_i` the miss rate of level `i`. The recursive
form used in the code is

```text
penalty(n)   = M
penalty(i)   = h(i+1) + m(i+1) × penalty(i+1)
AMAT         = h1 + m1 × penalty(1)
```

The simulator prints two AMAT values:

- **AMAT (formula):** the recursive expression above using the observed miss rates.
- **AMAT (measured):** `total_cycles / total_accesses`, where `total_cycles` is the
  sum of the latencies actually consumed by every request.

When these two values agree, the hit/miss accounting and the cycle accounting are
consistent.

### 3.7 Overall versus read miss rate

For L1, the overall miss rate is appropriate because L1 sees every program access,
including stores. For deeper levels, the picture is different: a lower level sees

- demand misses forwarded from above (as reads), and
- dirty writebacks forwarded from above (as writes).

Counting writeback hits in the miss-rate denominator would make a deeper cache look
better than it is on the critical fill path. The AMAT formula therefore uses the
**read miss rate**

```text
read_miss_rate = (reads - read_hits) / reads
```

for L2 and L3, while the printed per-level table reports the overall miss rate. This
distinction explains why a level can show a moderate overall miss rate yet still
contribute its full latency to AMAT.

### 3.8 The three Cs of cache misses

| Type | Cause | Addressed by |
|:---|:---|:---|
| **Compulsory (cold)** | First-ever access to a block. | Larger blocks, prefetching (not modelled). |
| **Capacity** | Working set larger than the cache. | Larger cache, better replacement. |
| **Conflict** | Too few ways for the set mapping. | Higher associativity, better indexing. |

The workload generators are designed to expose these effects: sequential and
row-major scans are dominated by compulsory misses; column-major scans and the
working-set pattern create conflict and capacity misses; the hot/cold pattern
isolates replacement-policy behaviour.

### 3.9 Complexity of the model

For a hierarchy with `L` levels, associativity `E`, `N` accesses and a cache holding
`C / B` lines:

- **Lookup:** `O(E)` per level (scan the ways of one set).
- **Victim selection:** `O(E)` for LRU/FIFO, `O(1)` for random.
- **Per access:** `O(E × L)`.
- **Whole trace:** `O(N × E × L)`, i.e. `O(N)` for a fixed cache geometry.
- **Space:** `O(C / B)` cache lines plus `O(N)` trace entries.
- **AMAT recursion:** `O(L)`.

The worst case is a fully associative cache, where `E = C / B`; each access then
costs `O(C / B)`. This is acceptable for the educational cache sizes used here, but
a production simulator would use a hash map or a vectorized tag array.

---

## 4. Design

### 4.1 Overall architecture

The project separates the cache mathematics from the user interfaces. Both
front-ends call the same shared runner, which in turn calls the hierarchy and cache
modules.

```text
                    ┌──────────────────────────┐
                    │  Workload / trace file   │
                    │  (7 generators + parser) │
                    └────────────┬─────────────┘
                                 │
              ┌──────────────────┴──────────────────┐
              │                                     │
              ▼                                     ▼
    ┌──────────────────┐                  ┌──────────────────┐
    │     sim_cli      │                  │     sim_gui      │
    │  (src/main.c)    │                  │  (gui/main.cpp)  │
    └────────┬─────────┘                  └────────┬─────────┘
             │                                     │
             └──────────────┬──────────────────────┘
                            ▼
                  ┌───────────────────┐
                  │    sim_runner     │
                  │ build · step ·    │
                  │ snapshot · AMAT   │
                  └─────────┬─────────┘
                            ▼
                  ┌───────────────────┐
                  │    hierarchy      │
                  │  L1 → L2 → L3     │
                  └─────────┬─────────┘
                            ▼
                  ┌───────────────────┐
                  │      cache        │
                  │ decode · lookup · │
                  │ victim · writeback│
                  └───────────────────┘
```

The key design decision is that **no cache logic lives in either front-end**. The
CLI and the GUI only parse input, call `sim_step()`, and render results. This keeps
the original terminal behaviour intact and guarantees that the two front-ends
simulate exactly the same model.

### 4.2 Core data structures

| Structure | Purpose | Main fields |
|:---|:---|:---|
| `CacheLine` | One cache line. | `tag`, `last_used`, `inserted`, `valid`, `dirty` |
| `Cache` | One cache level. | geometry, policy, `sets[][]`, `next`, counters |
| `LevelConfig` | Parsed configuration for one level. | capacity, block, assoc, policy, latency |
| `Hierarchy` | The whole chain. | `levels[3]`, `configs[3]`, `nlevels`, memory latency, totals |
| `TraceEntry` | One program access. | `addr`, `is_write` |
| `Trace` | Dynamic array of accesses. | `items`, `count`, `capacity` |
| `SimStepInfo` | What happened on one access. | `reached[]`, `hit[]`, `latency`, `memory_access` |
| `SimLevelSnapshot` | Read-only view of a level for the GUI. | geometry, counters, miss rates |

### 4.3 Cache access algorithm

```text
cache_access(cache, addr, is_write):
    clock ← clock + 1
    accesses ← accesses + 1
    set  ← (addr >> offset_bits) & (num_sets - 1)
    tag  ← addr >> (offset_bits + index_bits)

    search all ways in set for (valid && tag match)

    if HIT:
        hits ← hits + 1
        last_used ← clock
        if is_write:
            if write-back:   dirty ← 1
            else:            forward(write)          # write-through
        return hit_latency (+ forwarded latency)

    else MISS:
        misses ← misses + 1
        victim ← first invalid way, else replacement policy

        if victim is dirty:
            forward(victim block, write)             # buffered writeback
            writebacks ← writebacks + 1

        if read OR write-allocate:
            lower ← forward(addr, read)
            install block (valid=1, tag, dirty if write-back store)
            if write-through: forward(addr, write)
        else:                                        # no-write-allocate
            lower ← forward(addr, write)

        return hit_latency + lower.latency
```

### 4.4 Hierarchy construction

A hierarchy is built from up to three comma-separated specifications of the form

```text
CAP,BLOCK,WAYS[,REPL][,WB|WT][,WA|NWA][,HITCYC]
```

For example:

```text
16K,64,1
256K,64,8,lru
2M,64,16,wb,wa,30
```

The parser accepts `K`, `M` and `G` suffixes, the associativity keywords
`direct`, `2way`, `4way`, `8way` and `full`, and the policies `lru`, `fifo`, `rand`,
`wb`, `wt`, `wa`, `nwa`. `full` is resolved to `C / B` once capacity and block size
are known.

`hierarchy_init()` then:

1. resolves associativity,
2. sets the next-level latency of each cache (next cache's hit latency, or main
   memory for the last level),
3. allocates the sets and lines,
4. links each cache to the next with `cache_connect()`.

Levels must be contiguous: L3 requires L2, and L2 requires L1. Passing `-l3`
without `-l2` is rejected.

### 4.5 Workload generators

| Generator | CLI name | Pattern | Purpose |
|:---|:---|:---|:---|
| Sequential | `seq` | 8-byte stream | Compulsory misses, spatial locality |
| Strided | `stride` | Fixed byte stride | Conflict behaviour |
| Random | `random` | Uniform in a 1 MiB region | Capacity misses |
| Matrix row | `row` | Row-major matrix scan | Ideal spatial locality |
| Matrix column | `col` | Column-major scan | Conflict/capacity misses |
| Working set | `ws` | `N` lines with 2 KiB stride | Associativity and replacement |
| Hot/cold | `hot` | 4 hot + 2 cold lines per set | Replacement-policy stress test |

All generators use a fixed xorshift seed, so a given command produces the same trace
every time. This is intentional: it makes experiments reproducible and allows two
simulator versions to be compared byte-for-byte.

### 4.6 CLI design

| Option | Meaning | Default |
|:---|:---|:---|
| `-l1 SPEC` | L1 configuration | `16K,64,1` |
| `-l2 SPEC` | Add an L2 | none |
| `-l3 SPEC` | Add an L3 | none |
| `-m N` | Main-memory latency (cycles) | `100` |
| `-n N` | Number of generated accesses | `200000` |
| `-b ADDR` | Base address (decimal or `0x`) | `0x10000000` |
| `-p N` | Generator parameter | `512` |
| `-g KIND` | Workload kind | `seq` |
| `-t FILE` | Load a trace file | none |
| `-o FILE` | Save the generated/loaded trace | none |
| `-v` | Show the first 12 accesses with per-level HIT/MISS | off |
| `-d`, `--demo` | Run the comparison demo | off |
| `-h`, `--help` | Show help | — |

With no arguments the program runs the demo. This makes a fresh checkout immediately
useful: `make && ./memsim`.

### 4.7 GUI design

The Raylib dashboard is a 1280 × 800 window with a dark `#1e1f22` background. Its
central visual is a six-tier pyramid:

| Tier | Displayed latency | Modelled meaning |
|:---|:---|:---|
| Registers | 0.5 ns | 0% — trace entries are memory requests, not register accesses |
| L1 Cache | 1 ns | Live L1 hit rate (or slider override) |
| L2 Cache | 4 ns | Live L2 hit rate (or slider override) |
| L3 Cache | 15 ns | Live L3 hit rate (or slider override) |
| Main RAM | 80 ns | Share of requests that miss every cache |
| SSD Storage | 50 µs | 0% — paging is not modelled |

The Registers tier is the true triangular apex; the five lower tiers are coloured
trapezoid bands, each with a fill bar proportional to its percentage. Because the
apex is narrow, the Registers name and latency are printed just above the tip and
only its percentage sits inside the triangle. Colours run from dark red (registers)
through amber, olive, teal and slate blue to indigo (SSD). A glowing yellow dot
travels down the pyramid on every simulated request and stops at the first level that
hit. The top-right corner has a circular play/pause button.

Three metrics are displayed below the pyramid:

- **AVG LATENCY (AMAT)** in nanoseconds,
- **TOTAL REQUESTS** processed,
- **CACHE EFFICIENCY** = `(1 − P(request reaches RAM)) × 100%`.

The bottom card contains:

- a workload preset dropdown: **Highly Localized**, **Sequential**, **Random**;
- three sliders for the **L1 / L2 / L3 hit rates** (0–100%);
- a **Reset Statistics** button.

The sliders implement a **what-if override**. While a slider is untouched it follows
the live simulation. As soon as the user drags it, that level's hit rate is detached
from the simulation and the pyramid, AMAT and efficiency are recomputed from the
chosen value. Reset re-attaches the sliders and clears the counters.

The GUI uses the same `sim_core` as the CLI, but its AMAT is expressed in nanoseconds
from the six displayed tier latencies, whereas the CLI's AMAT is in cycles from the
configured hit latencies. They are two views of the same model, not two models.

![Figure 1: Raylib six-tier memory hierarchy dashboard](docs/images/gui_dashboard.png)

*Figure 1. The Raylib dashboard after 20,000 requests of the Random preset. The
six-tier pyramid has a true triangular apex for the Registers tier; the five lower
bands show the live L1/L2/L3 hit rates and the share of requests that reach main
memory. The three metrics report AMAT in nanoseconds, total requests processed, and
cache efficiency. The bottom card holds the workload preset, the three hit-rate
sliders and the Reset Statistics button. The L3 band is briefly lightened because
the travelling dot is passing through it at the moment of capture.*

### 4.8 Build design

Two build systems are provided:

- **GNU Make** builds the original C11 CLI `memsim`.
- **CMake** builds a shared static library `sim_core`, the CLI `sim_cli`, the Raylib
  GUI `sim_gui`, and an optional legacy ImGui GUI `sim_gui_imgui`.

The CMake build compiles the core `.c` sources as C++17. The sources are valid C11
and valid C++17 as written, so this requires no source changes and lets both C and
C++ front-ends link the exact same object code. The Make build continues to compile
them as C11. The CLI output was verified to be byte-identical before and after the
shared-runner refactor.

---

## 5. Implementation

### 5.1 Functional modules

| File | Lines | Responsibility |
|:---|---:|:---|
| `include/cache.h` | 95 | Cache structures, policies, public API |
| `src/cache.c` | 306 | Address decoding, lookup, victim selection, writeback, statistics |
| `include/hierarchy.h` | 48 | Hierarchy structures and API |
| `src/hierarchy.c` | 232 | Spec parsing, chain construction, access, AMAT, reporting |
| `include/trace.h` | 42 | Trace structures and generator API |
| `src/trace.c` | 194 | Trace loading, seven generators, deterministic RNG |
| `include/sim_runner.h` | 62 | Front-end adapter API |
| `src/sim_runner.c` | 104 | Build, step, snapshot, AMAT wrappers |
| `src/main.c` | 326 | CLI parsing, single run, demo |
| `gui/main.cpp` | 628 | Raylib pyramid dashboard |
| `gui/imgui_main.cpp` | 608 | Legacy optional ImGui dashboard |
| `CMakeLists.txt` | 166 | Three targets, Raylib fetch, platform detection |
| `Makefile` | 42 | C11 CLI build and convenience targets |

The module dependency graph is acyclic:

```text
sim_runner ──► hierarchy ──► cache
     │              │
     └──────────────┴──────► trace
```

`cache.c` knows nothing about traces or front-ends. `hierarchy.c` knows about caches
and configuration but not about CLI flags. `sim_runner.c` knows how to drive a
hierarchy one access at a time. Only `main.c` and `gui/main.cpp` know about user
interfaces.

### 5.2 Cache implementation details

- **Address arithmetic** is done with shifts and masks, not division, because block
  size and set count are validated powers of two.
- **Line allocation** uses one `calloc` per set and a `CacheLine **sets` array. This
  makes indexing simple and keeps each set contiguous.
- **LRU** uses a monotonically increasing `clock`; **FIFO** uses the `inserted`
  timestamp written at installation; **random** uses a hash of the clock and tag, so
  it is deterministic and does not disturb global `rand()` state.
- **Writeback** reconstructs the victim address from its tag, the set index and the
  block offset, then forwards a write to the next level. The writeback is counted
  but its latency is not added to the current request, modelling a write buffer.
- **Stats** include accesses, reads, writes, hits, read/write hits, misses, evictions,
  writebacks and cycles. Read hits are tracked separately so that the read miss rate
  can be computed for AMAT.
- **Validation** rejects non-power-of-two block sizes or set counts, capacities not
  divisible by `B × E`, zero associativity and zero capacity.

### 5.3 Hierarchy implementation details

`hierarchy_parse_level()` copies the spec into a scratch buffer and uses `strtok_r`
so it is re-entrant. It parses the mandatory first three fields, then the optional
replacement, write, allocate and latency fields. Unknown keywords are rejected
rather than silently ignored.

`hierarchy_init()` sets each cache's `next_latency` to the following cache's hit
latency, or to the main-memory latency for the last cache. It then calls
`cache_connect()` so that a miss can recurse directly into the next level.

`hierarchy_access()` increments the total access count, calls `cache_access()` on
L1, and adds the returned latency to `total_cycles`. Because `cache_access()`
already includes lower-level latency recursively, the total is counted exactly once
per request.

`hierarchy_theoretical_amat()` implements the recursive formula. For levels deeper
than L1 it uses `cache_read_miss_rate()` rather than the overall miss rate, for the
reason explained in Section 3.7.

### 5.4 Shared runner

`sim_runner.c` is the seam between the model and the front-ends:

- `sim_build_hierarchy()` accepts `l1`, `l2`, `l3` strings where `NULL` means "no
  such level", parses them with the default hit latencies `1, 10, 30` cycles, and
  initialises the chain.
- `sim_step()` records the counters before and after one access and derives
  `reached[i]` and `hit[i]` for each level. This is what powers the GUI's travelling
  dot and the CLI's `-v` output.
- `sim_snapshot()` copies geometry and counters into a plain struct so the GUI never
  reaches into cache internals.
- `sim_amat_measured()` and `sim_amat_formula()` expose the two AMAT values.

This layer was added during the project without changing the original CLI's output;
the refactored CLI was verified to be byte-identical to the pre-refactor version.

### 5.5 CLI implementation

`main()` initialises defaults, then parses options. With no arguments it calls
`run_demo()`. Otherwise `run_single()`:

1. loads a trace file or generates a trace,
2. optionally saves the trace with `-o`,
3. builds the hierarchy from the `-l1/-l2/-l3` specifications,
4. steps through every access,
5. prints the hierarchy report.

`-v` prints the first 12 accesses with a per-level trace such as

```text
 0: 0x10000000 R  -> L1:MISS  L2:MISS
 1: 0x10000004 R  -> L1:HIT   L2:---
```

`L2:---` means L2 was never reached because L1 hit.

`run_demo()` builds five 200,000-access workloads and runs six configurations on each:
direct-mapped, 2-way, 4-way, fully associative, 2-level and 3-level. It then runs a
separate LRU/FIFO/Random comparison on the hot/cold workload.

### 5.6 GUI implementation

The Raylib front-end maintains an `App` state containing the hierarchy, the trace,
the cursor, the play state, the preset, the slider values, a `follow[]` flag per
level, the latest snapshot and the latest `SimStepInfo`. Each frame:

1. rebuilds the trace if the preset changed,
2. advances the simulation at a fixed rate while playing,
3. refreshes live hit rates for sliders that are still following the simulation,
4. draws the pyramid, the dot, the metrics and the bottom card.

Because all simulation calls go through `sim_runner`, the GUI cannot diverge from
the CLI's cache behaviour. The only GUI-specific logic is presentation and the
what-if slider override.

The pyramid is drawn as a triangular apex followed by five trapezoid bands. Each
band is filled as two triangles that share the exact diagonal from its top-left to
its bottom-right corner; the top band collapses to a single triangle at the apex.
This avoids the rasterisation seams that appear when a band is assembled from
independently rounded shapes (see Section 6.4). The Registers name and latency sit
above the apex so they stay readable, and a vertical fill bar inside each lower tier
shows its percentage. The travelling dot is drawn as three concentric circles for a
glow effect.

On a fractionally scaled desktop the logical window size and the OpenGL framebuffer
differ. After `BeginDrawing`, `fit_canvas_to_framebuffer()` stretches the logical
canvas across the real framebuffer with `rlViewport` and keeps the orthographic
projection in logical units, using `GetWindowScaleDPI()` to obtain the ratio. The
mouse stays in logical coordinates, so hit-testing and drawing always agree (see
Section 6.4).

### 5.7 Build and run instructions

**Make (original C11 CLI):**

```bash
make
./memsim --demo
./memsim -l1 32K,64,8 -l2 256K,64,8 -g row -p 512 -n 100000
make test
make clean
```

**CMake (CLI + Raylib GUI):**

```bash
cmake -S . -B build -G Ninja
cmake --build build
./build/bin/sim_cli --demo
./build/bin/sim_gui
```

Raylib 5.5 is fetched automatically with `FetchContent` when it is not installed.
The optional legacy ImGui target is enabled with `-DBUILD_IMGUI_GUI=ON`.

### 5.8 System requirements

| Requirement | Version used / notes |
|:---|:---|
| Operating system | Linux (tested on Fedora 44, kernel 7.3.4) |
| C compiler | GCC 15.2.0, C11 |
| C++ compiler | G++ 15.2.0, C++17 (for the GUI and CMake build) |
| Build tool | GNU Make; CMake 4.4.4 (minimum 3.20); Ninja 1.13.2 |
| Debugger | GDB |
| GUI library | Raylib 5.5 (system or auto-fetched) |
| Graphics | OpenGL 3.3-capable driver; X11 or Wayland |
| Optional GUI | SDL3, OpenGL, Dear ImGui (legacy target only) |
| Editor | VS Code 1.139.1 with `ms-vscode.cpptools` (optional) |
| Disk / RAM | Small: a 200,000-access trace uses about 3.2 MB; the largest default cache uses about 1 MiB of line storage |

---

## 6. Debugging and Test Run

### 6.1 Testing strategy

The project was tested at four levels:

1. **Build tests:** both the Make and CMake builds must complete successfully.
2. **Unit-style behavioural tests:** specific workloads with known expected results,
   checked by hand.
3. **Invariant tests:** measured AMAT must equal formula AMAT on every run; repeated
   identical commands must produce identical output.
4. **Interface tests:** CLI help, invalid input, trace round-trips, and visual
   verification of the GUI.

### 6.2 Test matrix

| # | Test | Command | Expected result |
|:--|:---|:---|:---|
| 1 | C11 build | `make` | `memsim` produced, exit 0 |
| 2 | Help | `./memsim -h` | Usage text, exit 0 |
| 3 | Demo | `./memsim --demo` | Comparison table, exit 0 |
| 4 | Sequential single level | `./memsim -l1 16K,64,1 -g seq -n 200000` | L1 miss 12.50%, AMAT 13.5000 |
| 5 | Two levels | `./memsim -l1 16K,64,1 -l2 256K,64,8 -g seq -n 20000` | L1 12.50%, L2 stats present, AMAT 14.7500 |
| 6 | Three levels | `./memsim -l1 32K,64,8 -l2 256K,64,8 -l3 2M,64,16 -g col -p 512 -n 200000` | L3 stats present, AMAT 53.5440 |
| 7 | Verbose trace | `./memsim -t traces/sample.trace -l1 8K,32,4 -v` | First 12 accesses with HIT/MISS |
| 8 | Trace round-trip | `./memsim -g seq -n 100 -o /tmp/t.trace` then `-t /tmp/t.trace` | Identical statistics |
| 9 | Invalid spec | `./memsim -l1 16K,63,1` | Error message, exit 1 |
| 10 | Missing L2 | `./memsim -l1 16K,64,1 -l3 2M,64,8` | `Invalid cache specification: (null)`, exit 1 |
| 11 | Zero accesses | `./memsim -n 0` | Error, exit 1 |
| 12 | Determinism | run test 4 twice and `cmp` the outputs | Byte-identical |
| 13 | CMake build | `cmake -S . -B build -G Ninja && cmake --build build` | `sim_cli` and `sim_gui` produced |
| 14 | GUI visual | launch `sim_gui`, screenshot, sample pixels | All six tier colours, dot, metrics, controls present |
| 15 | Optional ImGui | configure with `-DBUILD_IMGUI_GUI=ON` | `sim_gui_imgui` produced when SDL3/GL present |

### 6.3 Correctness invariants and hand checks

**Invariant 1: measured AMAT = formula AMAT.** Every demo row prints the two values
side by side, and they agree to the printed precision. This is strong evidence that
the recursive model and the direct cycle count describe the same behaviour.

**Hand check 1 — sequential, 16K,64,1.** A 64-byte block holds eight 8-byte accesses,
so a pure stream misses once per eight accesses:

```text
L1 miss rate = 1/8 = 12.5%
AMAT = 1 + 0.125 × 100 = 13.5 cycles
```

The simulator reports exactly `13.500`.

**Hand check 2 — sequential, two levels.** L1's 12.5% misses are forwarded to L2.
Because L1 absorbs the other seven accesses of each block, L2 sees only cold block
misses, so its read miss rate is 100%:

```text
AMAT = 1 + 0.125 × (10 + 1.00 × 100) = 14.75 cycles
```

The simulator reports `14.750`.

**Hand check 3 — matrix-column, three levels.** L1 and L2 both miss 100%; L3 misses
12.54%:

```text
AMAT = 1 + 1.00 × (10 + 1.00 × (30 + 0.1254 × 100))
     = 1 + 10 + 30 + 12.54
     = 53.54 cycles
```

The simulator reports `53.544`.

**Hand check 4 — working set, fully associative.** With 32 distinct lines and a
fully associative 16K cache (256 lines), only the first touch of each line misses:

```text
miss rate ≈ 32 / 200000 = 0.016% ≈ 0.02%
AMAT = 1 + 0.00016 × 100 ≈ 1.016 cycles
```

The simulator reports `0.02%` and `1.016`.

### 6.4 Defects found and fixes applied

| # | Symptom | Root cause | Fix | Verification |
|:--|:---|:---|:---|:---|
| 1 | Pyramid bands were not filled correctly; regions were missing or overlapped. | `DrawTriangleFan` with the chosen vertex order did not tessellate the trapezoid reliably. | Replace the fan with explicit triangle geometry for each band. | Screenshot and pixel sampling showed the expected six colours. |
| 2 | The right side of the RAM and SSD bands showed a 1-pixel vertical slit, so the right-hand piece looked like a detached triangle. | The band was built from an integer-truncated centre rectangle plus float-positioned side triangles, so the rectangle's right edge and the triangle's left edge did not coincide exactly. | Fill each band with two triangles that share the exact diagonal from top-left to bottom-right; the apex is one triangle. | A pixel scan found no background holes or vertical seam inside any band, and the recaptured figure shows solid bands. |
| 3 | On GNOME at 125% scaling the dashboard was drawn into the bottom-left of the window with a wide empty strip on the right, and the Play/Pause and Reset buttons did not respond to clicks. | Raylib kept its GL viewport at the logical window size while the compositor gave the surface a 1.25× larger framebuffer, then scaled the whole buffer down. The visible widgets therefore sat at different coordinates from the app's mouse hit boxes. | Fit the canvas to the real framebuffer with `rlViewport` and an orthographic projection over the logical size, using `GetWindowScaleDPI()`. | The recaptured image fills the full framebuffer, and the Play/Pause and Reset hit areas now coincide with the drawn widgets. |
| 4 | Raylib configuration failed after the earlier ImGui build. | A stale CMake cache variable `OPENGL_VERSION=26.2.5` from `pkg-config` was incompatible with Raylib's enum values. | Unset `OPENGL_VERSION` from the cache before fetching Raylib; rename the pkg-config prefix to `GLPKG` to avoid reuse. | Clean configure and build of `sim_gui` succeeded. |
| 5 | GCC emitted a `-Warray-bounds` warning in the recursive AMAT function at high optimisation. | The compiler could not prove that `i + 1` stays in range, although the recursion is guarded by `i != nlevels - 1`. | Add `-Wno-array-bounds` to `sim_core` only, with an explanatory comment. | Warning-free build; logic unchanged. |
| 6 | GLFW printed "platform does not provide/support window position" warnings on Wayland. | The environment has `WAYLAND_DISPLAY` but no `DISPLAY`; GLFW's default backend attempted X11-style positioning. | Force the Wayland backend only when `WAYLAND_DISPLAY` is set and `DISPLAY` is unset. | Warning is benign; GUI runs and renders correctly. |
| 7 | Screenshots from the automated visual check landed in the working directory despite an absolute path. | Raylib's `TakeScreenshot` resolves the name relative to the process working directory. | Treat this as a test-harness detail; add the screenshot file to `.gitignore`. | No product impact. |
| 8 | `-l3` without `-l2` printed `Invalid cache specification: (null)`. | The runner builds a contiguous chain; a missing middle level leaves a `NULL` spec. | Documented that levels must be contiguous; a friendlier diagnostic is listed as a future improvement. | Error is emitted and the program exits non-zero. |

### 6.5 Determinism test

The random generator uses a fixed xorshift seed. Running

```bash
./memsim -g random -n 20000 > run1.txt
./memsim -g random -n 20000 > run2.txt
cmp run1.txt run2.txt
```

produces no difference. Changing `-n`, `-b`, `-p`, `-g`, `-t` or the cache
configuration changes the result, as expected. Determinism is valuable for grading,
regression testing and reproducible experiments; a `--seed` option is suggested in
Section 9 for users who want varying random runs.

### 6.6 Input validation and robustness

- Block size and set count must be powers of two; otherwise `log2_exact()` returns
  an error and the configuration is rejected.
- Capacity must be exactly divisible by `block_size × associativity`.
- `-n 0`, a missing cache spec, an unknown generator, an unknown option and an
  unreadable trace file all produce a diagnostic and a non-zero exit code.
- Main-memory latency is capped at 1,000,000 cycles to avoid overflow in the
  latency accumulator.
- The hierarchy depth is bounded by `MAX_LEVELS = 3`, so recursion depth is bounded.
- `cache_destroy()` and `trace_free()` release every allocation on normal shutdown,
  and the handled input-error paths return without leaving the process running.

The program is therefore robust against malformed input, but it has not been
formally verified and does not use a fuzzing harness; see Section 9.

### 6.7 Sample test runs

**Two-level run (per-level statistics):**

```text
$ ./memsim -l1 16K,64,1 -l2 256K,64,8 -g seq -n 20000

  Hierarchy configuration (2 levels):
    L1     16384 B  block= 64 B  ways=1    sets=  256  LRU  write-back  wa=1  hit=1 cyc
    L2    262144 B  block= 64 B  ways=8    sets=  512  LRU  write-back  wa=1  hit=10 cyc
    MEM    100 cycle main-memory latency

  Per-level statistics (each level sees only requests that miss above):
  L1   : accesses=20000   hits=17500  misses=2500   evictions=2244  writebacks=2244  miss rate= 12.50%
  L2   : accesses=4744    hits=2244   misses=2500   evictions=0     writebacks=0     miss rate= 52.70%

  Accesses       : 20000
  Total cycles   : 295000
  AMAT (measured): 14.7500 cycles/access
  AMAT (formula) : 14.7500 cycles/access
  Global hit rate: 87.50%
```

The L2 access count is smaller than L1's because L2 sees only L1's misses plus
writeback traffic: `2500 demand misses + 2244 writebacks = 4744`. The L2 overall miss
rate is 52.70%, but its read miss rate is 100%, which is why AMAT is 14.75 rather
than `1 + 0.125 × (10 + 0.527 × 100)`.

**Three-level run (L3 visible):**

```text
$ ./memsim -l1 32K,64,8 -l2 256K,64,8 -l3 2M,64,16 -g col -p 512 -n 200000

  Hierarchy configuration (3 levels):
    L1     32768 B  block= 64 B  ways=8    sets=   64  LRU  write-back  wa=1  hit=1 cyc
    L2    262144 B  block= 64 B  ways=8    sets=  512  LRU  write-back  wa=1  hit=10 cyc
    L3   2097152 B  block= 64 B  ways=16   sets= 2048  LRU  write-back  wa=1  hit=30 cyc
    MEM    100 cycle main-memory latency

  Per-level statistics:
  L1   : accesses=200000  hits=0       misses=200000  evictions=199608  writebacks=0  miss rate=100.00%
  L2   : accesses=200000  hits=0       misses=200000  evictions=196864  writebacks=0  miss rate=100.00%
  L3   : accesses=200000  hits=174912  misses=25088   evictions=0       writebacks=0  miss rate= 12.54%

  Accesses       : 200000
  Total cycles   : 10708800
  AMAT (measured): 53.5440 cycles/access
  AMAT (formula) : 53.5440 cycles/access
  Global hit rate: 0.00%
```

This run directly demonstrates two points:

1. **L3 exists and works.** It catches 87.46% of the requests that L1 and L2 drop,
   reducing AMAT from 111.0000 cycles (two-level) to 53.5440 cycles.
2. **Lower-level counts are not errors.** Each level sees only the traffic that
   missed above it. In a worst-case workload, all three levels legitimately see
   200,000 accesses.

The matrix-column run above proves that L3 works, but L1 and L2 have zero hits there
by construction. To show all three levels active at the same time, Figure 2 uses a
random workload instead.

![Figure 2: Three-level CLI run with hits at every cache level](docs/images/cli_three_level.png)

*Figure 2. A three-level random workload in which every cache records hits: L1 has
323 hits, L2 has 7,951 hits and L3 has 6,848 hits. The measured and formula AMAT
agree at 92.3485 cycles/access, which validates the per-level accounting and confirms
that all three cache levels are active. The low L1 hit rate is expected because a
16K L1 cannot hold the 1 MiB random working set; the point is that every level
contributes hits, not that every level has a high rate.*

**Verbose trace run:**

```text
$ ./memsim -t traces/sample.trace -l1 8K,32,4 -l2 64K,64,8 -v

  First accesses:
   0: 0x10000000 R  -> L1:MISS  L2:MISS
   1: 0x10000004 R  -> L1:HIT   L2:---
   2: 0x10000008 R  -> L1:HIT   L2:---
   3: 0x1000000c R  -> L1:HIT   L2:---
   4: 0x10000010 R  -> L1:HIT   L2:---
```

`L2:---` is the visual proof that a request never reaches L2 when L1 hits.

![Figure 3: Verbose per-access trace](docs/images/cli_verbose.png)

*Figure 3. Verbose output for the hand-written sample trace. The first access misses
in both L1 and L2 (`L1:MISS  L2:MISS`), while the following accesses hit in L1 and
show `L2:---`, proving that a lower level is consulted only when the level above it
misses.*

### 6.8 GUI verification

The Raylib dashboard was verified by launching it, taking screenshots, and sampling
pixel colours at the six tier positions. The checks confirmed:

- the window background is `#1e1f22`,
- all six tier colours are present and distinct (the tier under the dot is briefly
  lightened),
- the silhouette tapers to a true apex, and no band shows a vertical seam,
- the canvas fills the framebuffer on a fractionally scaled desktop, so the
  Play/Pause and Reset buttons line up with their hit areas,
- the fill bars change as the simulation runs,
- the yellow dot moves and stops at the hitting level,
- the three metrics update,
- the preset dropdown opens and changes the workload,
- the sliders drag and detach from the live rate,
- Reset restores the live rates and clears counters.

The capture itself is reproducible: `SIM_GUI_SHOT=1 SIM_GUI_PRESET=2
SIM_GUI_STEPS=20000 ./build/bin/sim_gui` steps exactly 20,000 requests, saves
`sim_gui_raylib.png`, and reproduces the same 20,000-request dashboard state.

The optional ImGui dashboard was also built and run before the Raylib front-end
replaced it. It remains available behind `-DBUILD_IMGUI_GUI=ON` so that the earlier
work is preserved.

---

## 7. Results

### 7.1 Demo comparison

The built-in demo runs five 200,000-access workloads against six configurations.
The measured and formula AMAT columns are identical on every row, which validates
the cycle accounting.

```text
==========================================================================
 MEMORY HIERARCHY DEMO  -  identical traces, different configurations
==========================================================================
  L1 hit=1cyc, L2 hit=10cyc, L3 hit=30cyc, memory=100 cyc
  Trace length: 200000 accesses per workload

  Workload     Configuration                           L1 miss% L2 miss%     AMAT   Measured
  ------------------------------------------------------------------------------------------
  sequential   direct-mapped 16K,64,1                     12.50     0.00   13.500     13.500
  sequential   2-way 16K,64,2                             12.50     0.00   13.500     13.500
  sequential   4-way 16K,64,4                             12.50     0.00   13.500     13.500
  sequential   fully associative 16K,64,full              12.50     0.00   13.500     13.500
  sequential   2-level 16K,64,1 + 256K,64,8               12.50    50.26   14.750     14.750
  sequential   3-level 32K,64,8 + 256K,64,8 + 2M,64,16    12.50    50.52   18.500     18.500
  ------------------------------------------------------------------------------------------
  matrix-row   direct-mapped 16K,64,1                     12.50     0.00   13.500     13.500
  matrix-row   2-way 16K,64,2                             12.50     0.00   13.500     13.500
  matrix-row   4-way 16K,64,4                             12.50     0.00   13.500     13.500
  matrix-row   fully associative 16K,64,full              12.50     0.00   13.500     13.500
  matrix-row   2-level 16K,64,1 + 256K,64,8               12.50   100.00   14.750     14.750
  matrix-row   3-level 32K,64,8 + 256K,64,8 + 2M,64,16    12.50   100.00   18.500     18.500
  ------------------------------------------------------------------------------------------
  matrix-col   direct-mapped 16K,64,1                    100.00     0.00  101.000    101.000
  matrix-col   2-way 16K,64,2                            100.00     0.00  101.000    101.000
  matrix-col   4-way 16K,64,4                            100.00     0.00  101.000    101.000
  matrix-col   fully associative 16K,64,full             100.00     0.00  101.000    101.000
  matrix-col   2-level 16K,64,1 + 256K,64,8              100.00   100.00  111.000    111.000
  matrix-col   3-level 32K,64,8 + 256K,64,8 + 2M,64,16   100.00   100.00   53.544     53.544
  ------------------------------------------------------------------------------------------
  random       direct-mapped 16K,64,1                     98.42     0.00   99.418     99.418
  random       2-way 16K,64,2                             98.44     0.00   99.436     99.436
  random       4-way 16K,64,4                             98.44     0.00   99.442     99.442
  random       fully associative 16K,64,full              98.42     0.00   99.422     99.422
  random       2-level 16K,64,1 + 256K,64,8               98.42    63.73   86.255     86.255
  random       3-level 32K,64,8 + 256K,64,8 + 2M,64,16    96.85    64.63   41.502     41.502
  ------------------------------------------------------------------------------------------
  working-set  direct-mapped 16K,64,1                    100.00     0.00  101.000    101.000
  working-set  2-way 16K,64,2                            100.00     0.00  101.000    101.000
  working-set  4-way 16K,64,4                            100.00     0.00  101.000    101.000
  working-set  fully associative 16K,64,full               0.02     0.00    1.016      1.016
  working-set  2-level 16K,64,1 + 256K,64,8              100.00     0.02   11.016     11.016
  working-set  3-level 32K,64,8 + 256K,64,8 + 2M,64,16   100.00     0.02   11.021     11.021
  ------------------------------------------------------------------------------------------

  LRU vs FIFO vs Random on a 4-way set with 4 hot + 2 cold lines:

  working-set  LRU                                        95.00     0.00   96.000     96.000
  working-set  FIFO                                       95.00     0.00   96.000     96.000
  working-set  Random                                     86.95     0.00   87.946     87.946

  Reading the table: AMAT = hit time + miss rate x miss penalty.
  Smaller AMAT is better. Compare rows vertically for each workload.
```

Note: the `L2 miss%` column prints `0.00` for single-level configurations because
no L2 exists. It is a display convenience, not a measured zero. Figure 4 shows the
same demo run as a terminal-style rendering for visual reference.

![Figure 4: Built-in demo comparison](docs/images/cli_demo.png)

*Figure 4. The built-in demo rendered in a terminal-style frame. Five workloads are
run against six cache configurations, and the `AMAT` and `Measured` columns match on
every row. The table makes the conflict, capacity and associativity effects visible
at a glance.*

### 7.2 Two-level versus three-level

For the matrix-column workload, adding L3 is the difference between going to RAM on
every access and catching most accesses in a large on-chip cache:

| Configuration | L1 miss | L2 miss | L3 miss | AMAT (cycles) |
|:---|---:|---:|---:|---:|
| L1 16K + L2 256K | 100.00% | 100.00% | — | 111.000 |
| L1 32K + L2 256K + L3 2M | 100.00% | 100.00% | 12.54% | 53.544 |

L3 cuts AMAT by a factor of about 2.07. This is the classic multi-level trade-off:
the small L1 is fast but cannot hold the column working set, the L2 is still too
small, and the large L3 absorbs the spill. Figure 2 in Section 6.7 shows the
complementary case: a random workload in which all three levels record hits, proving
that the hierarchy is not merely a two-level chain with an unused third level.

### 7.3 Replacement-policy result

On the hot/cold workload (four hot lines and two cold lines mapping to the same
4-way set), LRU and FIFO both miss 95% of accesses, while random misses 86.95%.
This is a useful counter-intuitive result: LRU is not always best. The cyclic
hot/cold pattern causes LRU to evict a hot line just before it is needed, whereas a
random victim occasionally leaves the hot lines in place.

### 7.4 GUI results

The Raylib dashboard displays:

| Metric | Example live value | Meaning |
|:---|:---|:---|
| AVG LATENCY (AMAT) | a few ns to tens of ns | Weighted latency using the six displayed tier latencies |
| TOTAL REQUESTS | 0 … 200,000 | Accesses processed so far |
| CACHE EFFICIENCY | 0–100% | `(1 − P(reach RAM)) × 100` |

The six tier bars show the live L1/L2/L3 hit rates, the RAM reach probability, and
the display-only register and SSD tiers. The travelling dot stops at the first
level that hit, so the animation is a direct visualization of the model's
`SimStepInfo`. Figure 1 in Section 4.7 shows the dashboard during a Random
workload, where all three cache tiers are active.

---

## 8. Analysis

### 8.1 Workload-by-workload interpretation

**Sequential (12.50% miss, AMAT 13.500).** The stream touches every byte in order.
A 64-byte block serves eight 8-byte accesses, so exactly one access in eight misses
compulsorily. There is no reuse beyond a block, so associativity cannot improve the
result: direct-mapped, 2-way, 4-way and fully associative all report 12.50%. This is
the compulsory-miss floor for this block size.

**Matrix row (12.50% miss, AMAT 13.500).** Row-major traversal matches row-major
storage, so the access stream is effectively sequential. The result is identical to
the sequential case. The two-level row looks surprising: L2 miss is 100%, yet AMAT is
only 14.75. The explanation is that L1 absorbs seven of every eight accesses, so L2
only sees cold block misses; its read miss rate is 100%, and each of those misses
pays the 100-cycle memory latency. The overall L2 miss rate can be lower because
writebacks sometimes hit in L2, but writeback hits are not on the critical fill path.

**Matrix column (100% miss at L1 and L2; AMAT 111.000 with two levels, 53.544 with
three).** With `N = 512` and 8-byte elements, the column stride is 4096 bytes. A
16K direct-mapped cache with 64-byte blocks has 256 sets; a 4096-byte step advances
the set index by 64, so only four sets are used. The 512-line working set therefore
thrashes four direct-mapped sets, producing 100% conflict misses. Making the cache
fully associative does not help because the working set (512 lines) exceeds the
capacity (256 lines), so the misses become capacity misses. Adding a 2 MiB L3
(32,768 lines) holds the column and catches 87.46% of the requests, cutting AMAT to
53.544. This is the clearest demonstration in the project that **capacity at the
right level matters more than associativity alone**.

**Random (98.42% miss at L1; AMAT 99.418 with one level, 86.255 with two, 41.502
with three).** The generator draws addresses uniformly from a 1 MiB region, which
contains 16,384 64-byte blocks. A 16K L1 holds 256 lines, so almost every access
misses. A 256K L2 holds 4,096 lines, which is still smaller than the working set, so
it helps only modestly. A 2 MiB L3 holds 32,768 lines, enough to retain the whole
1 MiB region, so after warm-up most accesses hit in L3 and AMAT falls to 41.502.
This is a textbook capacity-miss curve.

**Working set (100% miss for direct-mapped, 2-way and 4-way; 0.02% for fully
associative).** The pattern touches 32 lines with a 2 KiB stride. In a 16K
direct-mapped cache, that stride maps the 32 lines onto only eight sets, four lines
per set, so the cache thrashes. A 4-way 16K cache has 64 sets and the stride maps
onto two sets, sixteen lines per set, so four ways are still not enough. Only a fully
associative 16K cache, with 256 lines, can hold all 32 lines; then only the first
touch of each line misses (32 / 200,000 = 0.016% ≈ 0.02%). The two-level and
three-level rows show that a 256K L2 can absorb the working set even when L1 cannot,
reducing AMAT from 101 to about 11.

### 8.2 Associativity versus capacity

The results separate two effects that are often confused:

- **Associativity fixes conflict misses.** The working-set workload improves from
  100% to 0.02% when the same 16K capacity becomes fully associative.
- **Associativity cannot fix capacity misses.** The matrix-column workload stays at
  100% even when the 16K cache is fully associative, because its working set is
  larger than the cache.
- **A larger lower level can fix both.** The 2 MiB L3 absorbs the column working set
  and the 256K L2 absorbs the working set, even though L1 still thrashes.

### 8.3 Why AMAT is a better metric than hit rate

A cache can have a high hit rate and still deliver poor performance if its misses
are expensive, and a cache with a lower hit rate can be faster if it sits closer to
the CPU. The demo makes this concrete: the sequential two-level configuration has an
L1 hit rate of 87.5%, but its AMAT is 14.75 because every L1 miss also misses L2 and
pays 100 cycles. Comparing hit rates alone would hide the memory penalty. AMAT
combines hit time, miss rate and miss penalty, so it is the correct figure of merit
for a hierarchy.

The project reports both measured and formula AMAT. Their agreement across all
thirty demo rows is the strongest correctness signal in the project: two independent
calculations—one counting simulated cycles, the other combining observed miss
rates—produce the same number.

### 8.4 The per-level count and L3 visibility questions

Two behaviours are worth documenting because they are easy to misread:

1. **Lower levels see fewer accesses.** In the two-level sequential run, L1 sees
   20,000 accesses and L2 sees 4,744. The difference is not a bug: L2 sees only the
   2,500 L1 misses plus 2,244 writebacks. In a worst-case workload such as
   matrix-column, every access misses L1 and L2, so all levels legitimately see
   200,000.
2. **L3 only appears when it is built.** A two-level run has no L3; L2's misses go
   straight to main memory. The demo table prints only L1 and L2 miss rates, so even
   its three-level row does not show an L3 column. To see L3 counters, run a single
   simulation with `-l3` and read the `Per-level statistics` block. This distinction
   is important when interpreting the demo: `L2 miss = 100%` in a two-level row
   means "L2 missed and went to RAM", not "L3 is broken".

### 8.5 Complexity analysis

For fixed cache geometry, the simulator is **linear in the number of accesses**:

```text
Time  = O(N × E × L) = O(N)   for fixed E and L
Space = O(C / B + N)
```

- `E` is at most `C / B` for a fully associative cache. The educational
  configurations use `E ≤ 16`, so the constant is small.
- `L ≤ 3`, so the recursion is shallow.
- Trace generation is `O(N)` and uses a fixed amount of state.
- The dynamic trace array doubles its capacity, giving amortized `O(1)` append.

The **worst case** is a large fully associative cache: every lookup scans every way.
For a 2 MiB, 64-byte, fully associative cache, `E = 32,768`, which would make each
access expensive. The simulator does not use such a configuration in the demo, but a
production tool should replace the linear scan with a hash table or a sorted tag
array.

The **space** cost is dominated by the trace (`16 bytes × N`, about 3.2 MB for
200,000 accesses) and by the cache lines (`32 bytes × C / B`, about 1 MiB for a 2 MiB
cache). Both are modest for a teaching tool.

### 8.6 Robustness

The simulator is robust in the following senses:

- **Deterministic:** fixed seed and no global RNG state; identical commands produce
  identical output.
- **Validated:** malformed capacities, non-power-of-two block/set counts, unknown
  policies, empty traces and zero-length runs are rejected with diagnostics.
- **Bounded:** at most three levels and a capped memory latency, so recursion and
  arithmetic are bounded.
- **Self-checking:** measured and formula AMAT are printed together; a mismatch
  would reveal a bookkeeping error.
- **Portable core:** the C11 sources also compile as C++17, and the only external
  dependency is Raylib for the GUI.

It is **not** formally verified, not fuzz-tested, and not thread-safe (the model is
single-threaded by design). These are acceptable limitations for a course project.

### 8.7 Limitations of the model

| Limitation | Consequence |
|:---|:---|
| Only L1–L3 are modelled. | No L4, TLB, victim cache or prefetcher. |
| Writebacks are buffered and do not stall the request. | Store-heavy workloads may look slightly better than a real cache with a full write buffer. |
| No inclusion or exclusion policy between levels. | A block can be present in L1 and absent in L2, or vice versa. |
| No cache coherence or multithreading. | Cannot model multicore sharing or false sharing. |
| SSD/paging is not modelled in the core. | The GUI's SSD tier is display-only (0%). |
| Registers are display-only in the GUI. | The trace represents memory requests, not register accesses. |
| Random workload uses a fixed seed. | Runs are reproducible but not statistically varying unless parameters change. |
| GUI AMAT is in nanoseconds using fixed display latencies. | It is illustrative and not numerically identical to the CLI's cycle-based AMAT. |
| Demo table prints only L1/L2 miss rates. | L3 must be inspected through a single run. |
| No automatic 3C classification. | Compulsory/capacity/conflict must be inferred from experiments. |

### 8.8 Applications

The simulator is useful for:

- **Teaching:** demonstrating locality, associativity, replacement, write policy and
  AMAT with immediate feedback.
- **Design exploration:** quickly comparing cache geometries before committing to a
  hardware design.
- **Workload characterization:** measuring how a program's access pattern interacts
  with a given cache.
- **Interview and laboratory demonstrations:** the GUI makes the hierarchy visible,
  and the CLI makes results scriptable.
- **A base for research extensions:** TLB, prefetching, coherence and non-blocking
  caches can be added behind the existing `cache`/`hierarchy` interfaces.

---

## 9. Conclusion and Future Improvements

### 9.1 Conclusion

The project set out to build a configurable, trace-driven memory hierarchy simulator
and to demonstrate the architectural trade-offs behind cache design. It achieved
that goal:

- A clean C11 core models L1–L3 caches with configurable capacity, block size,
  associativity, replacement policy, write policy, write-allocate behaviour and hit
  latency, backed by main memory.
- Seven synthetic workloads and an external trace format provide reproducible
  experiments.
- The simulator reports per-level statistics and computes AMAT both by direct cycle
  counting and by the recursive formula; the two agree on every tested run.
- Hand calculations for sequential, two-level, three-level and fully associative
  cases match the reported numbers exactly.
- The built-in demo shows the expected qualitative behaviour: compulsory misses for
  streams, conflict misses for column-major and working-set patterns, capacity misses
  for random access, and a large AMAT reduction when an appropriately sized L3 is
  added.
- The same core drives both the original CLI and a Raylib pyramid dashboard, with no
  duplicated cache logic.
- The code, documentation and results are published in a public repository and can
  be reproduced with two commands.

The most important lesson from the results is that **cache design is a balance, not
a single number**. A small direct-mapped L1 is fast and cheap but suffers conflict
misses; a fully associative L1 removes conflicts but cannot beat capacity limits; a
large L3 can rescue a thrashing L1/L2 pair, but only if the working set fits. AMAT,
not hit rate alone, captures that balance.

### 9.2 Future improvements

| Area | Improvement |
|:---|:---|
| **Hierarchy** | Add L4, a TLB, a victim cache and a stride prefetcher. |
| **Policies** | Add LFU, ARC, RRIP and a configurable random seed. |
| **Write path** | Model a finite write buffer and writeback stalls. |
| **Inclusion** | Support inclusive, exclusive and non-inclusive multi-level policies. |
| **Parallelism** | Add multithreading, cache coherence and false-sharing experiments. |
| **Storage** | Model SSD/page-fault latency instead of displaying SSD as 0%. |
| **Metrics** | Add MPKI, automatic 3C classification, speedup versus a no-cache baseline and energy estimates. |
| **CLI** | Add `--seed`, JSON/CSV export, parameter sweeps and a plotting mode. |
| **GUI** | Load user traces, add real-time charts, step/back controls and report export. |
| **Performance** | Replace per-set allocations with one contiguous line array; use a hash table for fully associative lookups. |
| **Testing** | Add a unit-test framework, sanitizer runs, fuzzing and GitHub Actions CI with golden outputs. |
| **Diagnostics** | Replace `Invalid cache specification: (null)` with a message that explains the required contiguous L1 → L2 → L3 order. |
| **Portability** | Add Windows and macOS build instructions and a CMake install target. |
| **Documentation** | Add a short video demo and a one-page quick-reference card. |

Some of these were deliberately left out because of time limits: the project
prioritizes a correct, well-documented core and two working front-ends over a broad
but shallow feature set. The modular design makes the listed extensions
straightforward to add without touching the existing cache mathematics.

---

## 10. Bibliography

1. D. A. Patterson and J. L. Hennessy, *Computer Organization and Design: The
   Hardware/Software Interface*, 5th ed. Waltham, MA: Morgan Kaufmann, 2014.
2. J. L. Hennessy and D. A. Patterson, *Computer Architecture: A Quantitative
   Approach*, 6th ed. Cambridge, MA: Morgan Kaufmann, 2019.
3. W. Stallings, *Computer Organization and Architecture: Designing for
   Performance*, 11th ed. Hoboken, NJ: Pearson, 2022.
4. R. E. Bryant and D. R. O'Hallaron, *Computer Systems: A Programmer's
   Perspective*, 3rd ed. Boston, MA: Pearson, 2016.
5. A. J. Smith, "Cache Memories," *ACM Computing Surveys*, vol. 14, no. 3,
   pp. 473–530, Sep. 1982.
6. M. D. Hill and A. J. Smith, "Evaluating Associativity in CPU Caches," *IEEE
   Transactions on Computers*, vol. 38, no. 12, pp. 1612–1630, Dec. 1989.
7. G. Marsaglia, "Xorshift RNGs," *Journal of Statistical Software*, vol. 8, no. 14,
   pp. 1–6, 2003.
8. Raylib, "Raylib: A Simple and Easy-to-Use Library to Enjoy Videogames
   Programming," [Online]. Available: https://www.raylib.com/.
9. Kitware, "CMake Documentation," [Online]. Available:
   https://cmake.org/documentation/.
10. GNU Project, "GCC Online Documentation," [Online]. Available:
    https://gcc.gnu.org/onlinedocs/.
11. R. H. Nirjon, "CSE360 Memory Hierarchy Simulator," GitHub repository,
    2026. [Online]. Available:
    https://github.com/nirjon001/CSE360-Memory-Hierarchy-Simulator.

---

*End of report.*
