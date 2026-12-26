# Benchmark results — NURL vs C vs Rust vs Node vs Python

Generated `2026-12-26T08:46:10Z` by `bench/bench.sh`. **Do not edit by hand** — the next
run overwrites it. The machine-readable form of this same run is
[`results/latest.json`](results/latest.json), which is what the landing
page renders its table from.

## Environment

| Item | Value |
|---|---|
| Host | `GitHub Actions ubuntu-latest runner` |
| Kernel | `Linux 7.0.0-1024-azure x86_64` |
| CPU | Intel(R) Xeon(R) 6973P-C (4 logical cores) |
| Memory | 16365588 KiB |
| Commit | `4552f6ad982e31f9db33123a99195aabb27dff14` |
| CI run | https://github.com/Hindurable/nurl_backup/actions/runs/51922989402 |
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
| _(floor: empty program)_ | _2.648_ | _2.440_ | _2.595_ | _22.777_ | _11.442_ |
| `lcg` | **33.436** | 33.585 | 33.834 | 1162.361 | 3394.706 |
| `packet_classifier` | 58.529 | **56.787** | 57.112 | 139.284 | 2546.416 |
| `ring_write` | 40.265 | 40.930 | **35.718** | 58.483 | 3765.428 |
| `histogram_bins` | 33.866 | **33.840** | 34.104 | 59.030 | 3440.885 |
| `prefix_scan` | 19.110 | **18.990** | 19.213 | 56.168 | 2566.820 |
| `binary_search` | **22.160** | 30.155 | 30.685 | 90.433 | 4409.988 |
| `sort_window` | 32.625 | **32.434** | 33.135 | 141.543 | 7040.282 |
| `bloom_filter` | 14.235 | **14.209** | 14.241 | 1914.843 | 4714.887 |
| `hash_join` | **19.548** | 19.603 | 21.340 | 2323.320 | 5004.095 |
| `sieve` | 38.463 | 39.450 | **37.926** | 77.463 | 2066.173 |
| `fib` | **21.604** | 22.696 | 22.804 | 92.698 | 636.837 |
| `collatz` | 13.966 | **13.862** | 14.016 | 52.087 | 423.777 |
| `matmul` | 16.971 | **16.707** | 17.959 | 63.152 | 1856.079 |
| `json_parse` | **5.366** | 8.221 | 10.774 | 29.295 | 24.815 |
| `nbody` | 18.684 | 27.345 | **18.550** | 69.807 | 1741.546 |
| `safe_record_array` | 58.252 | **46.492** | 49.251 | n/a | n/a |
| `payload_state_machine` | 66.112 | 63.393 | **61.839** | n/a | n/a |
| `captured_closure_queue` | 72.930 | **69.238** | 79.913 | n/a | n/a |
| `dynamic_method_mix` | 93.515 | 92.910 | **92.133** | n/a | n/a |
| `csv_table_pipeline` | **72.706** | 83.886 | 73.241 | n/a | n/a |
| `chacha20` | **5.056** | 27.380 | 26.073 | n/a | n/a |
| `poly1305` | **9.844** | 20.514 | 20.741 | n/a | n/a |
| `blake2b` | **33.300** | 39.580 | 44.078 | n/a | n/a |
| `sha512` | **33.845** | 34.753 | 39.101 | n/a | n/a |
| `x25519` | **23.527** | 33.452 | 33.578 | n/a | n/a |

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
| _(floor: empty program)_ | _4.349_ | _71.902_ | _**76.251**_ | _24.710_ | _31.217_ | _47.684_ |
| `lcg` | 4.471 | 73.755 | **78.226** | 24.374 | 36.523 | 52.897 |
| `packet_classifier` | 4.570 | 78.615 | **83.185** | 26.379 | 41.268 | 57.607 |
| `ring_write` | 7.657 | 93.189 | **100.846** | 28.534 | 38.430 | 56.722 |
| `histogram_bins` | 7.042 | 81.595 | **88.637** | 26.020 | 55.207 | 59.612 |
| `prefix_scan` | 7.217 | 75.007 | **82.224** | 26.735 | 38.605 | 55.469 |
| `binary_search` | 7.859 | 95.279 | **103.138** | 29.416 | 41.943 | 62.935 |
| `sort_window` | 7.329 | 89.278 | **96.607** | 27.616 | 44.670 | 62.490 |
| `bloom_filter` | 7.788 | 85.467 | **93.255** | 27.415 | 42.434 | 57.995 |
| `hash_join` | 9.839 | 107.168 | **117.007** | 29.018 | 85.683 | 93.297 |
| `sieve` | 7.237 | 86.859 | **94.096** | 27.317 | 42.727 | 62.360 |
| `fib` | 4.705 | 73.330 | **78.035** | 24.399 | 36.476 | 52.945 |
| `collatz` | 4.834 | 75.844 | **80.678** | 23.678 | 36.437 | 51.966 |
| `matmul` | 7.317 | 85.534 | **92.851** | 26.498 | 43.739 | 67.266 |
| `json_parse` | 40.848 | 263.437 | **304.285** | 60.664 | 79.151 | 141.677 |
| `nbody` | 8.805 | 97.296 | **106.101** | 30.027 | 56.132 | 80.055 |
| `safe_record_array` | 11.155 | 182.298 | **193.453** | 32.327 | 44.489 | 74.019 |
| `payload_state_machine` | 15.268 | 156.389 | **171.657** | 35.086 | 45.694 | 75.240 |
| `captured_closure_queue` | 13.965 | 196.034 | **209.999** | 33.714 | 53.259 | 96.904 |
| `dynamic_method_mix` | 12.853 | 191.454 | **204.307** | 32.494 | 50.001 | 89.223 |
| `csv_table_pipeline` | 45.622 | 387.039 | **432.661** | 65.774 | 139.352 | 210.360 |
| `chacha20` | 40.628 | 336.165 | **376.793** | 61.218 | 61.108 | 89.707 |
| `poly1305` | 33.549 | 205.741 | **239.290** | 52.674 | 63.471 | 98.057 |
| `blake2b` | 19.703 | 197.883 | **217.586** | 39.741 | 60.878 | 97.843 |
| `sha512` | 19.411 | 218.374 | **237.785** | 39.075 | 64.308 | 91.254 |
| `x25519` | 29.560 | 847.063 | **876.623** | 50.577 | 671.432 | 371.085 |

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
