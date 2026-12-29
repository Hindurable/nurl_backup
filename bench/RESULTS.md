# Benchmark results — NURL vs C vs Rust vs Node vs Python

Generated `2026-12-29T09:42:10Z` by `bench/bench.sh`. **Do not edit by hand** — the next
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
| CI run | https://github.com/Hindurable/nurl_backup/actions/runs/52492568978 |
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
| _(floor: empty program)_ | _2.894_ | _4.495_ | _2.992_ | _19.129_ | _10.194_ |
| `lcg` | 29.545 | **29.518** | 30.147 | 1093.168 | 2723.711 |
| `packet_classifier` | 41.883 | 41.942 | **41.881** | 129.723 | 2315.626 |
| `ring_write` | 29.796 | **29.748** | 30.578 | 51.770 | 3351.017 |
| `histogram_bins` | 30.394 | 29.850 | **29.846** | 53.658 | 3005.283 |
| `prefix_scan` | 17.131 | **17.084** | 17.235 | 48.104 | 2197.344 |
| `binary_search` | **16.049** | 16.399 | 16.769 | 70.435 | 3618.275 |
| `sort_window` | 21.385 | **21.108** | 21.479 | 132.255 | 6381.548 |
| `bloom_filter` | 10.317 | **10.037** | 10.313 | 1557.297 | 3874.269 |
| `hash_join` | 16.766 | **16.450** | 18.682 | 1860.977 | 4049.284 |
| `sieve` | 15.673 | **15.595** | 15.934 | 48.534 | 1677.380 |
| `fib` | 20.829 | **19.771** | 19.842 | 74.762 | 529.631 |
| `collatz` | **10.410** | 10.461 | 10.513 | 37.011 | 355.915 |
| `matmul` | **20.916** | 21.316 | 21.374 | 51.337 | 1473.773 |
| `json_parse` | **5.390** | 8.558 | 11.303 | 27.005 | 22.395 |
| `nbody` | **17.515** | 28.508 | 17.922 | 57.518 | 1316.885 |
| `safe_record_array` | 44.284 | **39.887** | 43.477 | n/a | n/a |
| `payload_state_machine` | 63.059 | 62.035 | **57.753** | n/a | n/a |
| `captured_closure_queue` | 83.605 | **75.970** | 81.211 | n/a | n/a |
| `dynamic_method_mix` | 95.944 | **93.698** | 94.232 | n/a | n/a |
| `csv_table_pipeline` | 57.218 | 65.025 | **56.722** | n/a | n/a |
| `chacha20` | **4.720** | 18.725 | 19.902 | n/a | n/a |
| `poly1305` | **7.541** | 16.192 | 16.355 | n/a | n/a |
| `blake2b` | **25.035** | 43.159 | 47.161 | n/a | n/a |
| `sha512` | **29.241** | 30.445 | 32.466 | n/a | n/a |
| `x25519` | **20.664** | 31.513 | 32.157 | n/a | n/a |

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
| _(floor: empty program)_ | _4.387_ | _65.014_ | _**69.401**_ | _24.017_ | _31.821_ | _43.059_ |
| `lcg` | 4.486 | 69.080 | **73.566** | 24.873 | 38.327 | 47.827 |
| `packet_classifier` | 4.687 | 70.708 | **75.395** | 24.733 | 40.147 | 49.273 |
| `ring_write` | 7.126 | 80.793 | **87.919** | 27.522 | 41.292 | 50.844 |
| `histogram_bins` | 7.048 | 80.346 | **87.394** | 27.330 | 53.862 | 55.195 |
| `prefix_scan` | 7.106 | 74.012 | **81.118** | 27.225 | 43.064 | 53.244 |
| `binary_search` | 7.245 | 84.020 | **91.265** | 27.394 | 42.137 | 53.890 |
| `sort_window` | 7.436 | 86.337 | **93.773** | 27.979 | 48.521 | 58.868 |
| `bloom_filter` | 7.565 | 80.081 | **87.646** | 27.915 | 44.819 | 54.421 |
| `hash_join` | 8.981 | 97.790 | **106.771** | 28.749 | 80.935 | 81.981 |
| `sieve` | 6.893 | 80.163 | **87.056** | 26.250 | 45.109 | 57.107 |
| `fib` | 4.740 | 68.149 | **72.889** | 24.067 | 38.064 | 47.937 |
| `collatz` | 4.657 | 69.043 | **73.700** | 24.714 | 38.377 | 48.979 |
| `matmul` | 7.193 | 79.872 | **87.065** | 26.817 | 46.519 | 62.663 |
| `json_parse` | 36.860 | 232.454 | **269.314** | 57.877 | 69.454 | 116.605 |
| `nbody` | 7.956 | 83.394 | **91.350** | 28.361 | 57.576 | 73.269 |
| `safe_record_array` | 10.594 | 160.313 | **170.907** | 30.616 | 45.964 | 65.892 |
| `payload_state_machine` | 14.014 | 142.005 | **156.019** | 34.032 | 50.302 | 70.683 |
| `captured_closure_queue` | 13.002 | 171.306 | **184.308** | 32.626 | 53.095 | 85.833 |
| `dynamic_method_mix` | 12.266 | 169.874 | **182.140** | 32.279 | 51.927 | 81.407 |
| `csv_table_pipeline` | 40.327 | 320.343 | **360.670** | 60.297 | 125.054 | 175.237 |
| `chacha20` | 34.447 | 268.154 | **302.601** | 54.131 | 58.948 | 79.055 |
| `poly1305` | 28.928 | 178.318 | **207.246** | 48.987 | 60.782 | 87.835 |
| `blake2b` | 18.184 | 173.703 | **191.887** | 38.037 | 60.307 | 86.232 |
| `sha512` | 17.427 | 186.479 | **203.906** | 37.303 | 60.323 | 77.083 |
| `x25519` | 25.872 | 671.094 | **696.966** | 45.387 | 565.816 | 317.940 |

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
