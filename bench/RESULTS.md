# Benchmark results — NURL vs C vs Rust vs Node vs Python

Generated `2026-12-30T09:26:35Z` by `bench/bench.sh`. **Do not edit by hand** — the next
run overwrites it. The machine-readable form of this same run is
[`results/latest.json`](results/latest.json), which is what the landing
page renders its table from.

## Environment

| Item | Value |
|---|---|
| Host | `GitHub Actions ubuntu-latest runner` |
| Kernel | `Linux 7.0.0-1024-azure x86_64` |
| CPU | AMD EPYC 9V45 96-Core Processor (4 logical cores) |
| Memory | 16366600 KiB |
| Commit | `4552f6ad982e31f9db33123a99195aabb27dff14` |
| CI run | https://github.com/Hindurable/nurl_backup/actions/runs/52720033769 |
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
| _(floor: empty program)_ | _2.992_ | _2.810_ | _3.093_ | _22.467_ | _11.788_ |
| `lcg` | **30.523** | 31.091 | 30.904 | 1103.247 | 2754.471 |
| `packet_classifier` | 43.583 | **42.427** | 43.932 | 133.156 | 2476.350 |
| `ring_write` | 31.674 | 31.174 | **30.412** | 52.714 | 3404.915 |
| `histogram_bins` | 31.212 | **30.274** | 31.661 | 55.210 | 3069.438 |
| `prefix_scan` | 17.087 | **16.971** | 17.130 | 47.753 | 2289.136 |
| `binary_search` | **16.340** | 16.483 | 18.328 | 74.030 | 3637.026 |
| `sort_window` | 21.464 | **21.179** | 21.540 | 139.264 | 6551.149 |
| `bloom_filter` | 11.120 | **10.600** | 10.781 | 1605.117 | 4063.116 |
| `hash_join` | **17.195** | 17.368 | 18.993 | 1901.722 | 4281.217 |
| `sieve` | **17.277** | 17.797 | 17.509 | 53.676 | 1645.310 |
| `fib` | 21.169 | **20.463** | 20.712 | 79.049 | 546.123 |
| `collatz` | **10.705** | 11.676 | 11.028 | 41.103 | 371.523 |
| `matmul` | **22.148** | 22.338 | 23.085 | 56.821 | 1623.078 |
| `json_parse` | **5.572** | 11.850 | 13.569 | 31.263 | 26.590 |
| `nbody` | **18.017** | 29.307 | 18.850 | 64.502 | 1455.896 |
| `safe_record_array` | 48.067 | **42.007** | 45.720 | n/a | n/a |
| `payload_state_machine` | 65.153 | 62.501 | **61.206** | n/a | n/a |
| `captured_closure_queue` | 85.317 | **79.515** | 82.133 | n/a | n/a |
| `dynamic_method_mix` | 100.792 | 98.438 | **97.568** | n/a | n/a |
| `csv_table_pipeline` | 60.117 | 68.305 | **59.923** | n/a | n/a |
| `chacha20` | **5.315** | 20.672 | 22.501 | n/a | n/a |
| `poly1305` | **8.397** | 17.266 | 17.174 | n/a | n/a |
| `blake2b` | **26.038** | 45.286 | 48.543 | n/a | n/a |
| `sha512` | **30.313** | 31.599 | 33.726 | n/a | n/a |
| `x25519` | **20.829** | 31.669 | 33.364 | n/a | n/a |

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
| _(floor: empty program)_ | _5.249_ | _72.261_ | _**77.510**_ | _27.058_ | _35.449_ | _47.820_ |
| `lcg` | 5.046 | 75.778 | **80.824** | 26.018 | 42.948 | 54.335 |
| `packet_classifier` | 4.674 | 70.779 | **75.453** | 25.024 | 40.892 | 50.616 |
| `ring_write` | 7.080 | 78.924 | **86.004** | 27.017 | 40.507 | 52.025 |
| `histogram_bins` | 7.213 | 82.134 | **89.347** | 27.879 | 52.445 | 54.975 |
| `prefix_scan` | 7.152 | 72.905 | **80.057** | 27.741 | 41.316 | 52.903 |
| `binary_search` | 7.166 | 81.798 | **88.964** | 27.198 | 42.155 | 54.345 |
| `sort_window` | 7.711 | 87.791 | **95.502** | 29.381 | 47.490 | 59.257 |
| `bloom_filter` | 8.043 | 88.318 | **96.361** | 28.884 | 47.007 | 56.195 |
| `hash_join` | 9.966 | 112.956 | **122.922** | 32.062 | 85.862 | 88.652 |
| `sieve` | 7.530 | 88.310 | **95.840** | 28.792 | 49.380 | 62.022 |
| `fib` | 5.010 | 74.681 | **79.691** | 25.766 | 39.914 | 50.815 |
| `collatz` | 5.110 | 77.149 | **82.259** | 26.086 | 42.839 | 53.158 |
| `matmul` | 7.622 | 87.215 | **94.837** | 28.775 | 50.409 | 66.289 |
| `json_parse` | 38.484 | 253.019 | **291.503** | 62.433 | 72.848 | 125.278 |
| `nbody` | 8.704 | 92.772 | **101.476** | 30.548 | 60.868 | 76.374 |
| `safe_record_array` | 10.875 | 166.304 | **177.179** | 31.389 | 49.760 | 72.495 |
| `payload_state_machine` | 15.660 | 155.354 | **171.014** | 37.325 | 53.746 | 74.422 |
| `captured_closure_queue` | 13.845 | 191.387 | **205.232** | 34.573 | 56.671 | 89.536 |
| `dynamic_method_mix` | 13.038 | 185.646 | **198.684** | 33.674 | 55.511 | 84.234 |
| `csv_table_pipeline` | 42.877 | 351.144 | **394.021** | 64.674 | 137.681 | 184.376 |
| `chacha20` | 37.130 | 290.623 | **327.753** | 58.474 | 63.556 | 90.346 |
| `poly1305` | 31.823 | 197.010 | **228.833** | 53.311 | 67.191 | 94.386 |
| `blake2b` | 19.478 | 189.183 | **208.661** | 41.016 | 64.892 | 92.403 |
| `sha512` | 19.220 | 211.650 | **230.870** | 41.554 | 64.180 | 82.931 |
| `x25519` | 30.270 | 738.274 | **768.544** | 51.964 | 594.601 | 323.613 |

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
