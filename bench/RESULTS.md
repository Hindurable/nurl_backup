# Benchmark results — NURL vs C vs Rust vs Node vs Python

Generated `2026-12-27T08:58:01Z` by `bench/bench.sh`. **Do not edit by hand** — the next
run overwrites it. The machine-readable form of this same run is
[`results/latest.json`](results/latest.json), which is what the landing
page renders its table from.

## Environment

| Item | Value |
|---|---|
| Host | `GitHub Actions ubuntu-latest runner` |
| Kernel | `Linux 7.0.0-1024-azure x86_64` |
| CPU | INTEL(R) XEON(R) PLATINUM 8573C (4 logical cores) |
| Memory | 16365588 KiB |
| Commit | `4552f6ad982e31f9db33123a99195aabb27dff14` |
| CI run | https://github.com/Hindurable/nurl_backup/actions/runs/52083833406 |
| NURL | `v0.105.0` |
| C | clang version 23.1.5 (https://github.com/llvm/llvm-project 392dfff97d29b59d77e5cac6d4b6ef2585fe7117) |
| Rust | rustc 1.101.0 (4fe83d837 2026-12-22) |
| Node | v24.24.0 |
| Python | Python 3.14.4 |

| Setting | Value |
|---|---|
| NURL flags | `nurlc` → LLVM IR; `clang -O2 -flto=thin -c`; link `clang -O2 -flto=thin -Wl,-plugin-opt,O3` (ThinLTO backend at O3 — the standard `nurl.sh` release pipeline) |
| C flags | `clang -O2 -flto=thin -c`; link `clang -O2 -flto=thin -Wl,-plugin-opt,O3` — the identical pipeline, so neither column gets a backend the other lacks |
| Rust flags | `rustc -C opt-level=3` — rustc has no prelink/backend split; opt-level 3 is the `cargo build --release` default |
| Node / Python | `node` / `python3`, no flags |
| Timed runs per cell | up to 5, adaptive: as many as fit in 8000 ms |
| Timed compiles per cell | 3 (median) |
| Per-run timeout | 300 s |
| Workload scale | ×1 — the published contract (`--scale N` / `BENCH_SCALE=N` multiplies it) |

## 1. Run time (median wall clock, ms — lower is better)

Whole-process wall clock, start-up included. Every implementation of a
row prints the same line (section 3), so a row's cells are timings of the
same computation. **Bold** is the fastest cell in the row; `n/a` is a
language the row is not implemented in (bench/manifest.tsv).

| Benchmark | NURL | C | Rust | Node | Python |
|---|---:|---:|---:|---:|---:|
| _(floor: empty program)_ | _2.862_ | _2.704_ | _2.878_ | _25.282_ | _13.162_ |
| `lcg` | 41.957 | **41.633** | 42.127 | 1414.771 | 4188.080 |
| `packet_classifier` | **70.004** | 72.806 | 72.018 | 174.207 | 3242.329 |
| `ring_write` | 46.108 | **45.157** | 45.839 | 70.896 | 4940.779 |
| `histogram_bins` | **42.419** | 43.160 | 42.839 | 75.371 | 4602.708 |
| `prefix_scan` | 24.315 | **23.882** | 24.284 | 66.825 | 3271.582 |
| `binary_search` | **27.919** | 40.590 | 41.360 | 116.475 | 5339.816 |
| `sort_window` | 41.845 | **41.082** | 42.338 | 181.494 | 9899.413 |
| `bloom_filter` | 15.767 | **15.172** | 16.000 | 2407.379 | 6215.733 |
| `hash_join` | **25.030** | 25.037 | 27.019 | 3034.508 | 6604.630 |
| `sieve` | 41.969 | 43.692 | **41.463** | 92.784 | 2548.914 |
| `fib` | **27.219** | 30.750 | 30.376 | 117.119 | 839.746 |
| `collatz` | **17.039** | 17.103 | 17.347 | 64.691 | 555.942 |
| `matmul` | 21.768 | **21.347** | 21.669 | 70.319 | 2270.378 |
| `json_parse` | **6.646** | 10.479 | 13.716 | 35.280 | 30.805 |
| `nbody` | **24.017** | 37.765 | 24.062 | 84.942 | 2187.538 |
| `safe_record_array` | 65.510 | **61.629** | 65.682 | n/a | n/a |
| `payload_state_machine` | 86.817 | **83.289** | 84.205 | n/a | n/a |
| `captured_closure_queue` | 96.853 | **91.235** | 103.981 | n/a | n/a |
| `dynamic_method_mix` | 126.332 | **120.232** | 121.022 | n/a | n/a |
| `csv_table_pipeline` | **83.417** | 92.312 | 86.131 | n/a | n/a |
| `chacha20` | **5.861** | 35.285 | 33.018 | n/a | n/a |
| `poly1305` | **11.161** | 23.552 | 23.731 | n/a | n/a |
| `blake2b` | **41.721** | 47.361 | 53.982 | n/a | n/a |
| `sha512` | 45.045 | **42.165** | 46.907 | n/a | n/a |
| `x25519` | **30.504** | 44.033 | 44.293 | n/a | n/a |

## 2. Compile time (median, ms)

NURL's compile is two stages: `nurlc` emits LLVM IR, then `clang`
lowers and links it against `stdlib/runtime.o`. **NURL total** is the
number comparable to the C and Rust columns: a cold compile, measured
against a wiped cache exactly as C and Rust pay their full cost every
time. **NURL rebuild** is the same compile again with the ThinLTO
cache warm — `nurl.sh`'s default on Linux (docs/BUILDING.md → The
ThinLTO cache) — which is what every build after the first costs; C
and Rust have no default equivalent (`ccache`/`sccache` are opt-in
add-ons). The floor row is what each toolchain costs for a program
that does nothing — for NURL that is dominated by the LTO link every
NURL binary pays for, so subtract it to read the marginal cost of the
benchmark itself. Node and Python have no column here: they compile
at run time, inside their own cells above.

| Benchmark | NURL `nurlc` | NURL `clang` | **NURL total** | NURL rebuild | C `clang` | Rust `rustc` |
|---|---:|---:|---:|---:|---:|---:|
| _(floor: empty program)_ | _4.880_ | _82.000_ | _**86.880**_ | _26.197_ | _32.127_ | _50.386_ |
| `lcg` | 5.000 | 83.884 | **88.884** | 25.970 | 39.362 | 56.389 |
| `packet_classifier` | 4.980 | 85.484 | **90.464** | 26.069 | 39.260 | 56.809 |
| `ring_write` | 8.307 | 98.541 | **106.848** | 29.917 | 40.004 | 58.245 |
| `histogram_bins` | 8.521 | 99.275 | **107.796** | 29.692 | 62.616 | 64.932 |
| `prefix_scan` | 8.382 | 89.136 | **97.518** | 29.308 | 42.748 | 60.734 |
| `binary_search` | 8.743 | 101.341 | **110.084** | 29.367 | 40.838 | 61.559 |
| `sort_window` | 8.871 | 105.302 | **114.173** | 30.449 | 48.551 | 66.953 |
| `bloom_filter` | 9.045 | 99.603 | **108.648** | 30.155 | 44.621 | 63.426 |
| `hash_join` | 11.885 | 131.976 | **143.861** | 33.075 | 103.942 | 107.578 |
| `sieve` | 8.934 | 108.969 | **117.903** | 31.800 | 47.597 | 67.553 |
| `fib` | 5.189 | 85.714 | **90.903** | 25.894 | 41.614 | 56.103 |
| `collatz` | 5.214 | 87.330 | **92.544** | 26.092 | 38.726 | 57.921 |
| `matmul` | 8.966 | 102.392 | **111.358** | 29.461 | 48.842 | 76.159 |
| `json_parse` | 49.603 | 327.461 | **377.064** | 71.459 | 81.151 | 158.105 |
| `nbody` | 9.910 | 104.146 | **114.056** | 30.421 | 61.447 | 91.335 |
| `safe_record_array` | 13.687 | 223.975 | **237.662** | 35.323 | 50.588 | 82.378 |
| `payload_state_machine` | 19.199 | 194.268 | **213.467** | 40.947 | 52.835 | 86.133 |
| `captured_closure_queue` | 17.692 | 247.251 | **264.943** | 39.875 | 59.207 | 111.121 |
| `dynamic_method_mix` | 16.288 | 238.698 | **254.986** | 37.717 | 57.242 | 102.425 |
| `csv_table_pipeline` | 59.099 | 485.024 | **544.123** | 80.805 | 171.865 | 252.004 |
| `chacha20` | 53.203 | 402.279 | **455.482** | 75.203 | 70.654 | 101.883 |
| `poly1305` | 44.117 | 253.029 | **297.146** | 65.214 | 71.580 | 114.909 |
| `blake2b` | 24.993 | 243.173 | **268.166** | 46.613 | 70.345 | 113.429 |
| `sha512` | 24.902 | 275.626 | **300.528** | 46.688 | 71.243 | 100.863 |
| `x25519` | 38.898 | 1114.922 | **1153.820** | 60.138 | 892.326 | 494.046 |

## 3. Correctness gate

Each row is timed only when all of its implementations print the same
line. A speed number for a program computing something else is worthless,
so a mismatch drops the row out of the tables above rather than being
reported as a fast cell.

| Benchmark | Output | Verdict |
|---|---|---|
| `lcg` | `-7585129161289236796` | identical across 5 languages |
| `packet_classifier` | `4205972061` | identical across 5 languages |
| `ring_write` | `8299504528805184357` | identical across 5 languages |
| `histogram_bins` | `1215643728` | identical across 5 languages |
| `prefix_scan` | `492982549` | identical across 5 languages |
| `binary_search` | `805907445` | identical across 5 languages |
| `sort_window` | `2815490238` | identical across 5 languages |
| `bloom_filter` | `2351703` | identical across 5 languages |
| `hash_join` | `6152419568754618368` | identical across 5 languages |
| `sieve` | `664579` | identical across 5 languages |
| `fib` | `9227465` | identical across 5 languages |
| `collatz` | `350` | identical across 5 languages |
| `matmul` | `393199` | identical across 5 languages |
| `json_parse` | `20` | identical across 5 languages |
| `nbody` | `4595260366167553674` | identical across 5 languages |
| `safe_record_array` | `7272179836431339923` | identical across 3 languages |
| `payload_state_machine` | `7410019181044824385` | identical across 3 languages |
| `captured_closure_queue` | `1139091110298229923` | identical across 3 languages |
| `dynamic_method_mix` | `1376727108579200197` | identical across 3 languages |
| `csv_table_pipeline` | `4173891341820504351` | identical across 3 languages |
| `chacha20` | `3720502699256473595` | identical across 3 languages |
| `poly1305` | `2498856793803813402` | identical across 3 languages |
| `blake2b` | `8590291023788228918` | identical across 3 languages |
| `sha512` | `7091519178481951668` | identical across 3 languages |
| `x25519` | `6127485567278337128` | identical across 3 languages |

## 4. Reading the numbers

* A cell near the floor row is mostly process start-up, dynamic linking
  and page faults rather than the benchmark. The rows worth comparing are
  the ones in the tens of milliseconds and up.
* All three compiled back ends are LLVM-based and all three are allowed to
  be clever: LLVM will fold an affine recurrence or unroll a loop by a
  different factor in each language. A cell measures optimised throughput
  of the same algorithm, not the source-level iteration count.
* Nine of the original fifteen benchmarks are defined over 64-bit unsigned integers.
  Python has arbitrary-precision integers and masks; JS has no 64-bit
  integer at all, so those rows use `BigInt` where the algorithm genuinely
  needs 64 bits and Numbers with `Math.imul` where 32 bits suffice. Each
  file says which and why. That gap *is* part of what this table reports.
* `nbody` is the counterweight to the row above, and the only row defined
  over IEEE-754 doubles rather than integers. That is the type JavaScript
  does have — its one numeric type is the double — so Node runs the same
  arithmetic as the compiled backends with no representation tax, and lands
  near 2x C instead of the 30-50x the BigInt rows cost it. It is also the
  only row whose critical path runs through the FPU's long-latency sqrt and
  divide units rather than the integer ALU. All five ports use the same
  operation order and the same struct-of-arrays layout, so the checksum —
  the final energy's bit pattern — is exact across all five.
* `json_parse` is the one row whose gate is "every parser accepted the
  document" rather than a structural checksum: each language uses the
  parser in its own box (Python `json`, Node `JSON.parse`, NURL
  `stdlib/ext/json.nu`), and C and Rust — whose boxes are empty — carry a
  small hand-written recursive-descent parser in the benchmark file.
* `chacha20`, `poly1305`, `blake2b`, `sha512` and `x25519` are NURL / C /
  Rust only. Their NURL file is a driver around the standard library's own
  implementation (stdlib/std/chacha20poly1305.nu, hash_blake2b.nu,
  hash_sha512.nu, x25519.nu) — the row measures the stdlib a NURL program
  actually gets. C and Rust, whose standard libraries have none of the
  five, carry the same formulation written out by hand: Poly1305 at
  radix 2^64 and the donna-c64 X25519 field at radix 2^51, both with
  native 128-bit products. ChaCha20 is the one deliberate difference: C
  and Rust run the scalar RFC rounds, while the stdlib runs it on `v128`
  lanes (`v256` lanes in its x86-64-v3 clone). Each source names its
  RFC/FIPS test vector; x25519 at x1 reproduces RFC 7748's 1000-iteration
  value.
* `safe_record_array`, `payload_state_machine`, `captured_closure_queue`,
  `dynamic_method_mix` and `csv_table_pipeline` are NURL / C / Rust only.
  Each measures one language mechanism — by-value records in a checked
  Vec, payload-bearing enums and results, the closure ABI, trait-object
  dispatch, and the stdlib CSVTable parser with its zero-copy views — and
  is written in safe NURL (no `unsafe`). C spells closures and trait
  objects as the { code, environment } pairs they lower to, and carries
  the CSVTable layout by hand; see bench/README.md for what differs.
* Wall clock on a machine that was not quiesced drifts a few per cent
  between runs, and more on a shared CI runner. Compare deltas between
  runs of the same workflow, not absolutes across machines.
