# Benchmarks

Measured on 3 November 2026, the two looks on 6 November and the faster drawing on 25 December, on one desktop:

- Intel Core i5-14400F (10 cores, 16 threads), 32 GB, NVIDIA GeForce RTX 5060, Windows 11
- Rust 1.99.1, release builds

The raw results are in [benchmarks/2026-11-03](benchmarks/2026-11-03), [benchmarks/2026-11-06](benchmarks/2026-11-06) and
[benchmarks/2026-12-25](benchmarks/2026-12-25).
Each section says how to repeat it.

## Terrain

```bash
cargo run --release -p zenith-mesh --example throughput -- 2026 16
```

1,089 chunks around the spawn point of seed 2026:

| Work | Time a chunk | Chunks a second |
| --- | --- | --- |
| Generation, one thread | 0.46 ms | 2,193 |
| Generation, 16 threads | 0.07 ms | 14,873 |
| Light and mesh, one thread | 2.88 ms | 347 |

A meshed chunk is 102.3 KiB on the GPU on average: 1,310 quads, at 20 bytes a vertex.

Generation is cheap enough for a client to make every untouched chunk itself, which is what lets the server skip
sending them. Merging matching faces saves less than hoped: about 1.4 times. Smooth lighting and corner shading make
neighbouring faces differ on rough ground and in caves, and those faces cannot merge.

## The renderer

```bash
cargo build --release
```

```bash
tools/bench-client.sh 8 16 32
```

The game itself with no window (`--offscreen --uncapped`), at 1920 by 1080, standing at the spawn point of seed 2026
and looking out to sea and the mountains. It waits for the GPU at the end of every frame, so the frame time includes the
GPU's share. "Time to a complete view" runs from starting the program, making a new world included, to every chunk in
view being on the GPU.

The tables up to [Drawing less each frame](#drawing-less-each-frame) were measured before the changes it describes, and
that section has the numbers as they are now.

| View distance | Time to a complete view | fps | Frame ms, average | Frame ms, p99 | CPU ms a frame | Sections drawn | Quads | Vertex MB |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 8 | 2.1 s | 432 | 2.36 | 3.59 | 0.84 | 433 | 75,287 | 22 |
| 16 | 1.7 s | 278 | 3.71 | 10.57 | 1.62 | 1,818 | 333,051 | 83 |
| 32 | 2.9 s | 158 | 6.32 | 11.27 | 3.00 | 7,032 | 1,460,236 | 360 |

A video call, a game and an animated wallpaper were drawing on the same GPU during this run, and repeat runs of the
same build varied: 387 to 432 fps at view distance 8, 239 to 282 at 16, and 153 to 177 at 32. An hour earlier, with the
GPU less busy, the same drawing code reached 480, 333 and 196 fps, with p99 frame times of 2.7, 3.8 and 6.4 ms. The
CPU's share of a frame hardly moved between runs, so most of the difference is time spent waiting for the GPU.

That earlier run also turned up a real problem: a complete view at distance 32 took 23 seconds. The client asked for
new chunks only on its 20 ticks a second, eight at a time, so it could never load more than 160 chunks a second
however fast the machine was. It now asks on every frame and keeps 32 jobs a worker queued. Its worker pools are also
sized so that, all busy at once, they leave the frame a core of its own: with more busy workers than cores, frames
waited their turn and loading stuttered. Loading a large view still makes for some uneven frames, of 10 to 25 ms,
while every worker is busy.

### The two looks

```bash
BENCH_FLAGS="--look classic" tools/bench-client.sh 16 32
```

The classic look draws the same sections with no shadow-map passes and no bloom. Measured on 6 November 2026, one look
right after the other, on the same machine as everything else here:

| View distance | Look | Time to a complete view | fps | Frame ms, average | Frame ms, p99 | CPU ms a frame |
| --- | --- | --- | --- | --- | --- | --- |
| 16 | classic | 1.8 s | 640 | 1.62 | 2.35 | 0.75 |
| 16 | modern | 1.8 s | 343 | 2.94 | 3.80 | 1.27 |
| 32 | classic | 3.5 s | 342 | 2.93 | 3.62 | 1.48 |
| 32 | modern | 2.9 s | 195 | 5.15 | 6.02 | 2.57 |

### With ray tracing

```bash
BENCH_FLAGS=--ray-tracing tools/bench-client.sh 16 32
```

The same runs with shadows and water reflections traced, beside runs without, taken one after the other on the same busy
machine. Every section within 16 chunks is traced, and the times wait for all of them.

| View distance | Ray tracing | Time to a complete view | fps | Frame ms, average | Frame ms, p99 | CPU ms a frame |
| --- | --- | --- | --- | --- | --- | --- |
| 16 | off | 2.3 s | 242 | 4.17 | 14.85 | 1.70 |
| 16 | on | 2.5 s | 236 | 4.25 | 13.70 | 1.30 |
| 32 | off | 4.3 s | 176 | 5.72 | 8.43 | 3.02 |
| 32 | on | 3.6 s | 232 | 4.34 | 6.43 | 2.23 |

Tracing costs less than what it replaces: the two shadow-map passes, which draw every section in the sun's view again.
The first version cost about 2 ms of CPU time a frame, because it rebuilt the top-level structure around the camera every
frame. Now the sections sit around an anchor that moves only every kilometre, and the top level is rebuilt only when
sections come, go or change.

### Drawing less each frame

Measured on 25 December 2026: the build before these changes against the build after them, taking turns run by run so
that a busier or quieter machine falls on both alike. Each figure is the average of two runs.

Standing still, as in the runs above:

| Look | View distance | fps | Frame ms, average | Frame ms, p99 | CPU ms a frame |
| --- | --- | --- | --- | --- | --- |
| modern | 16 | 311 → 562 | 3.28 → 1.83 | 4.19 → 2.52 | 1.61 → 0.72 |
| modern | 32 | 194 → 382 | 5.20 → 2.65 | 6.54 → 3.50 | 2.75 → 0.96 |
| modern, ray traced | 16 | 428 → 454 | 2.39 → 2.25 | 3.18 → 2.91 | 1.03 → 0.84 |
| modern, ray traced | 32 | 265 → 332 | 3.82 → 3.06 | 4.81 → 3.94 | 1.84 → 1.11 |
| modern, ray traced | 48 | 181 → 243 | 5.61 → 4.16 | 7.05 → 5.31 | 2.97 → 1.53 |
| classic | 16 | 645 → 729 | 1.61 → 1.42 | 2.19 → 1.84 | 0.73 → 0.49 |
| classic | 32 | 349 → 457 | 2.91 → 2.22 | 3.70 → 2.92 | 1.46 → 0.73 |

Flying forward at a sprint, about 11 blocks a second, timed from the third second of flight:

| Look | View distance | fps | Frame ms, average | Frame ms, p99 | CPU ms a frame |
| --- | --- | --- | --- | --- | --- |
| modern | 16 | 303 → 518 | 3.40 → 1.95 | 4.85 → 2.97 | 1.59 → 0.66 |
| modern | 32 | 192 → 348 | 5.27 → 2.95 | 7.17 → 4.69 | 2.73 → 1.10 |

At view distance 32 in the modern look, a frame took about 3 ms of CPU time and as much again on the GPU. Half the CPU
time went on handing wgpu one draw call for each section in each pass, over 13,000 calls, and nearly a third on culling
sections one at a time. On the GPU the two shadow-map cascades took about 1.7 ms, though a shadow map hardly changes from
one frame to the next. Three changes:

- **One call for each pass.** The sections of a pass go to the GPU as a single indirect multi-draw, from a list of
  arguments written once a frame. wgpu checks every indirect draw's arguments on the GPU by default. The game turns
  that off, because it writes the arguments itself and keeps them inside its buffers; `WGPU_VALIDATION_INDIRECT_CALL=1`
  turns it back on. Submitting a frame went from 1.5 ms to about 0.1. A device that cannot start an indirect draw at a
  given instance draws one section at a time as before, and `ZENITH_NO_BATCHED_DRAWS=1` makes any device do so.
- **Culling a column at a time.** Sections are kept by chunk column, with a bit for each one present. A column wholly
  outside a view is passed over with one test, and one wholly inside takes all its sections untested. Culling for the
  camera and both shadow cascades went from 0.93 ms to 0.29, picking exactly the same sections, which a test checks
  against culling them one by one.
- **Shadow maps are kept.** A cascade is drawn again only when the camera has moved more than a block (the near one) or
  four (the far one), the sun has turned by 0.03 degrees, too little to move most shadows by a texel, or a section inside
  it has changed. Otherwise the last map is used, with its matrix shifted by however far the camera has moved. In play
  the sun alone has both drawn again about every 150 ms.

Pictures of the same places from both builds differ by less than 0.6 of 255 on average, mostly in animated water.

The modern look gains the most, because it alone draws shadow maps. Flying keeps most of the gain: at that speed the
near cascade is drawn again about 11 times a second, still a small share of 350 to 500 frames. Frames that draw a cascade
again are the slower ones, and the p99 times include them. The classic look and ray tracing draw no shadow maps, so they
gain only the CPU time.

Ray tracing used to cost nothing, because it replaced the shadow-map passes. Kept maps now cost less than tracing every
frame: at view distance 16 the modern look draws 562 frames a second without it and 454 with it, and at 32, 382 and 332.

## The server under load

```bash
cargo run --release -p zenith-server --example load -- --mode walk --bots 1,10,25,50,100,200
```

`--mode build` and `--mode explore` give the other two tables. Real bots over TCP on 127.0.0.1. Each does what a client does on the wire: says hello, subscribes to the chunks within
10 of it, sends its keys every tick and answers pings. It keeps no world of its own. The server has a view and
simulation distance of 10 chunks, mobs on, and saves to disk as usual. After the bots join and 15 seconds pass, 30
seconds of ticks are timed. TPS is ticks a second, 20 being full speed. "Process MB" is the whole process, bots
included.

- **walk**: survival, wandering within 64 blocks of the spawn point, as players at a base do.
- **build**: creative, wandering, and breaking or placing a block every second, with a chat line every 10 seconds.
- **explore**: creative, flying straight out at full speed, each its own way, so the server keeps loading new terrain.

### walk

| Bots | TPS | Mean ms | p50 | p95 | p99 | Worst | Process MB | KiB/s per bot | Chunks held |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 20.0 | 0.44 | 0.36 | 0.80 | 1.47 | 4.9 | 22 | 2.4 | 526 |
| 10 | 20.0 | 1.83 | 1.62 | 2.72 | 7.60 | 21.2 | 26 | 7.3 | 617 |
| 25 | 20.0 | 1.47 | 1.44 | 2.00 | 3.77 | 4.9 | 30 | 14.8 | 618 |
| 50 | 20.0 | 2.77 | 2.70 | 4.09 | 7.72 | 9.7 | 41 | 26.9 | 667 |
| 100 | 20.0 | 6.15 | 6.29 | 8.44 | 12.37 | 21.7 | 56 | 50.9 | 740 |
| 200 | 20.0 | 17.69 | 18.32 | 23.65 | 31.61 | 39.6 | 89 | 88.4 | 765 |

### build

| Bots | TPS | Mean ms | p50 | p95 | p99 | Worst | Process MB | KiB/s per bot | Chunks held |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 20.0 | 0.39 | 0.35 | 0.46 | 0.77 | 13.6 | 20 | 2.4 | 526 |
| 10 | 20.0 | 0.85 | 0.82 | 1.08 | 1.45 | 3.2 | 25 | 7.1 | 592 |
| 25 | 20.0 | 1.75 | 1.38 | 4.49 | 8.32 | 10.8 | 31 | 14.5 | 616 |
| 50 | 20.0 | 4.38 | 3.14 | 9.56 | 19.67 | 38.4 | 38 | 27.1 | 617 |
| 100 | 20.0 | 7.07 | 7.15 | 11.43 | 17.82 | 52.0 | 59 | 50.7 | 689 |
| 200 | 20.0 | 18.25 | 17.97 | 30.80 | 38.60 | 46.8 | 89 | 86.7 | 716 |

### explore

| Bots | TPS | Mean ms | p50 | p95 | p99 | Worst | Process MB | KiB/s per bot | Chunks held |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 20.0 | 0.47 | 0.34 | 0.58 | 1.49 | 28.7 | 20 | 1.8 | 441 |
| 10 | 20.0 | 2.15 | 1.65 | 4.93 | 10.96 | 26.7 | 42 | 4.9 | 1,551 |
| 25 | 20.0 | 3.02 | 2.21 | 5.47 | 22.17 | 83.3 | 54 | 10.1 | 2,006 |
| 50 | 20.0 | 10.08 | 8.85 | 26.14 | 46.79 | 79.5 | 65 | 14.7 | 2,224 |
| 100 | 20.0 | 29.01 | 25.02 | 60.30 | 82.82 | 165.8 | 79 | 30.8 | 2,553 |
| 200 | 12.4 | 80.71 | 73.66 | 156.47 | 191.27 | 228.1 | 100 | 33.2 | 2,301 |

The server keeps full speed with 200 bots walking or building, at under 20 ms a tick on average. Exploring is the hard
case, because every bot keeps asking for terrain nobody has loaded: 100 explorers still get 20 TPS, though some ticks
run long, and 200 bring it down to 12.4.

The bots run in the same process as the server and take some of its CPU, which a real player's client would not. The
numbers here err on the slow side for that reason.

## Against Horizon: why these do not compare

Horizon publishes its own server measurements. On its equal-work run, both Horizon and vanilla keep 20 TPS up to 50
bots, and at 100 bots Horizon runs at 9 to 11 TPS while vanilla's watchdog stops it (Horizon's `docs/server.md`, line
99 and section 9). Zenith's tables above show more bots at full speed, but **that does not mean Zenith's server is
faster at the same job**. Too much differs:

- **The work is different.** Horizon simulates all of Minecraft for each player: villagers, redstone, every mob's AI
  and more. Zenith simulates far less.
- **The protocol is different.** Horizon has to send every chunk a player sees, and its own profiling found chunk
  sending to be its largest cost. Zenith sends only changed chunks, by design, so most of that work does not exist.
  This is a real advantage of the design, but only for a game that is free to have it.
- **The bots are different.** Horizon's bots behave like vanilla clients, which acknowledge chunk batches and wait for
  the chunk they stand in. Zenith's are its own.
- **The machines are different.** Horizon ran its server on a ThinkPad, with the bots on a separate Mac mini.

Running both on equal work would need Minecraft, which this project does not use, so it was not done.
