# Benchmark results — NURL vs C vs Rust vs Node vs Python

Generated `2027-01-02T09:18:18Z` by `bench/bench.sh`. **Do not edit by hand** — the next
run overwrites it. The machine-readable form of this same run is
[`results/latest.json`](results/latest.json), which is what the landing
page renders its table from.

## Environment

| Item | Value |
|---|---|
| Host | `GitHub Actions ubuntu-latest runner` |
| Kernel | `Linux 7.0.0-1024-azure x86_64` |
| CPU | AMD EPYC 7763 64-Core Processor (4 logical cores) |
| Memory | 16366600 KiB |
| Commit | `4552f6ad982e31f9db33123a99195aabb27dff14` |
| CI run | https://github.com/Hindurable/nurl_backup/actions/runs/53276454962 |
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
| _(floor: empty program)_ | _3.398_ | _3.395_ | _3.609_ | _28.747_ | _15.345_ |
| `lcg` | 41.408 | **41.322** | 41.454 | 1803.731 | 4798.765 |
| `packet_classifier` | 58.648 | **58.461** | 58.720 | 168.489 | 4029.544 |
| `ring_write` | 44.569 | **44.492** | 44.742 | 70.437 | 6082.532 |
| `histogram_bins` | **41.973** | 43.025 | 43.141 | 70.815 | 5644.427 |
| `prefix_scan` | 23.983 | **23.696** | 24.146 | 73.651 | 4151.849 |
| `binary_search` | **38.193** | 41.812 | 41.825 | 110.732 | 5981.714 |
| `sort_window` | 28.766 | **28.696** | 28.941 | 197.233 | 11963.034 |
| `bloom_filter` | **18.792** | 19.540 | 20.534 | 2820.410 | 7211.508 |
| `hash_join` | **28.073** | 28.683 | 31.691 | 3476.688 | 7758.772 |
| `sieve` | 24.701 | 28.266 | **24.356** | 75.662 | 3229.403 |
| `fib` | **30.420** | 32.066 | 32.246 | 136.150 | 1120.711 |
| `collatz` | 14.417 | **14.309** | 14.512 | 54.721 | 692.628 |
| `matmul` | 35.939 | **35.592** | 35.834 | 74.030 | 2950.899 |
| `json_parse` | **8.030** | 13.355 | 18.545 | 39.255 | 36.421 |
| `nbody` | **26.418** | 49.110 | 27.573 | 103.852 | 3044.088 |
| `safe_record_array` | 59.074 | **57.417** | 66.007 | n/a | n/a |
| `payload_state_machine` | 76.588 | **73.177** | 76.123 | n/a | n/a |
| `captured_closure_queue` | 90.720 | **87.436** | 97.689 | n/a | n/a |
| `dynamic_method_mix` | 120.697 | 119.425 | **116.596** | n/a | n/a |
| `csv_table_pipeline` | **83.327** | 96.251 | 85.253 | n/a | n/a |
| `chacha20` | **9.686** | 41.306 | 33.810 | n/a | n/a |
| `poly1305` | **13.632** | 23.094 | 23.312 | n/a | n/a |
| `blake2b` | **44.288** | 66.896 | 71.264 | n/a | n/a |
| `sha512` | **48.578** | 49.158 | 51.715 | n/a | n/a |
| `x25519` | **34.041** | 51.081 | 51.608 | n/a | n/a |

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
| _(floor: empty program)_ | _5.761_ | _90.075_ | _**95.836**_ | _32.420_ | _41.413_ | _56.283_ |
| `lcg` | 5.759 | 93.958 | **99.717** | 30.470 | 47.469 | 61.414 |
| `packet_classifier` | 5.807 | 93.949 | **99.756** | 30.630 | 48.994 | 62.118 |
| `ring_write` | 9.458 | 106.685 | **116.143** | 34.490 | 49.790 | 63.198 |
| `histogram_bins` | 9.448 | 106.584 | **116.032** | 34.522 | 71.962 | 70.751 |
| `prefix_scan` | 9.930 | 97.443 | **107.373** | 35.135 | 52.807 | 67.120 |
| `binary_search` | 9.676 | 111.980 | **121.656** | 35.331 | 50.146 | 67.907 |
| `sort_window` | 9.815 | 112.039 | **121.854** | 35.143 | 56.583 | 73.304 |
| `bloom_filter` | 10.709 | 109.521 | **120.230** | 36.026 | 54.641 | 69.568 |
| `hash_join` | 13.508 | 146.801 | **160.309** | 38.956 | 117.195 | 114.501 |
| `sieve` | 9.650 | 111.642 | **121.292** | 35.261 | 57.615 | 74.814 |
| `fib` | 6.001 | 94.434 | **100.435** | 31.093 | 47.826 | 62.453 |
| `collatz` | 6.066 | 95.389 | **101.455** | 31.063 | 48.995 | 63.112 |
| `matmul` | 9.888 | 112.817 | **122.705** | 35.062 | 59.611 | 83.713 |
| `json_parse` | 55.956 | 329.438 | **385.394** | 82.186 | 90.869 | 162.754 |
| `nbody` | 11.241 | 113.346 | **124.587** | 36.248 | 72.994 | 98.400 |
| `safe_record_array` | 15.518 | 226.821 | **242.339** | 41.437 | 59.583 | 87.197 |
| `payload_state_machine` | 21.354 | 198.530 | **219.884** | 47.134 | 62.963 | 91.157 |
| `captured_closure_queue` | 19.663 | 247.435 | **267.098** | 44.744 | 70.636 | 117.211 |
| `dynamic_method_mix` | 18.154 | 242.275 | **260.429** | 44.404 | 68.152 | 108.656 |
| `csv_table_pipeline` | 67.615 | 494.533 | **562.148** | 94.051 | 183.515 | 257.981 |
| `chacha20` | 65.546 | 427.465 | **493.011** | 91.612 | 80.478 | 110.382 |
| `poly1305` | 54.190 | 259.741 | **313.931** | 79.426 | 84.754 | 124.710 |
| `blake2b` | 29.006 | 250.941 | **279.947** | 54.915 | 80.699 | 120.326 |
| `sha512` | 28.321 | 291.891 | **320.212** | 54.543 | 80.182 | 106.371 |
| `x25519` | 45.629 | 1170.367 | **1215.996** | 71.079 | 951.950 | 497.724 |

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
