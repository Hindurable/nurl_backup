# Benchmark results — NURL vs C vs Rust vs Node vs Python

Generated `2026-12-28T09:55:43Z` by `bench/bench.sh`. **Do not edit by hand** — the next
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
| CI run | https://github.com/Hindurable/nurl_backup/actions/runs/52269705698 |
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
| _(floor: empty program)_ | _2.679_ | _2.823_ | _2.877_ | _20.548_ | _10.762_ |
| `lcg` | 30.100 | **29.490** | 31.077 | 1150.697 | 2924.100 |
| `packet_classifier` | 44.019 | 44.678 | **43.888** | 134.916 | 2526.412 |
| `ring_write` | 31.365 | **31.024** | 32.392 | 54.278 | 3436.841 |
| `histogram_bins` | 31.409 | 44.541 | **30.987** | 53.227 | 3437.954 |
| `prefix_scan` | **17.800** | 17.999 | 17.810 | 47.684 | 2291.380 |
| `binary_search` | **16.524** | 16.807 | 17.308 | 78.416 | 3737.981 |
| `sort_window` | 21.353 | **20.911** | 21.237 | 138.392 | 6562.602 |
| `bloom_filter` | 10.954 | **10.751** | 10.910 | 1662.527 | 4189.044 |
| `hash_join` | 17.934 | **17.584** | 19.833 | 1963.671 | 4209.374 |
| `sieve` | 17.545 | 17.247 | **17.130** | 52.893 | 1710.692 |
| `fib` | 22.249 | 20.943 | **20.547** | 75.673 | 553.136 |
| `collatz` | **10.862** | 10.950 | 11.137 | 39.064 | 379.332 |
| `matmul` | **22.469** | 22.708 | 22.894 | 53.651 | 1619.831 |
| `json_parse` | **5.184** | 8.522 | 11.468 | 26.312 | 22.822 |
| `nbody` | **18.112** | 29.731 | 18.854 | 62.992 | 1406.194 |
| `safe_record_array` | 46.297 | **41.548** | 45.426 | n/a | n/a |
| `payload_state_machine` | 64.940 | 65.236 | **64.132** | n/a | n/a |
| `captured_closure_queue` | 86.854 | **81.001** | 84.956 | n/a | n/a |
| `dynamic_method_mix` | 102.407 | 99.628 | **98.981** | n/a | n/a |
| `csv_table_pipeline` | **60.181** | 68.836 | 61.100 | n/a | n/a |
| `chacha20` | **5.092** | 20.334 | 21.043 | n/a | n/a |
| `poly1305` | **8.238** | 17.348 | 17.660 | n/a | n/a |
| `blake2b` | **26.327** | 45.049 | 49.951 | n/a | n/a |
| `sha512` | **30.765** | 32.452 | 34.488 | n/a | n/a |
| `x25519` | **20.949** | 31.832 | 33.091 | n/a | n/a |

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
| _(floor: empty program)_ | _4.473_ | _67.177_ | _**71.650**_ | _24.983_ | _33.546_ | _46.781_ |
| `lcg` | 4.822 | 71.775 | **76.597** | 25.057 | 39.190 | 50.577 |
| `packet_classifier` | 4.810 | 74.417 | **79.227** | 26.098 | 40.780 | 51.068 |
| `ring_write` | 6.977 | 78.449 | **85.426** | 27.338 | 41.457 | 52.161 |
| `histogram_bins` | 7.303 | 82.137 | **89.440** | 28.745 | 55.567 | 57.021 |
| `prefix_scan` | 7.182 | 73.779 | **80.961** | 27.485 | 43.395 | 54.987 |
| `binary_search` | 7.463 | 83.853 | **91.316** | 28.453 | 40.960 | 54.255 |
| `sort_window` | 7.361 | 87.077 | **94.438** | 28.017 | 47.171 | 58.351 |
| `bloom_filter` | 7.685 | 83.288 | **90.973** | 28.712 | 46.253 | 56.599 |
| `hash_join` | 9.870 | 108.265 | **118.135** | 31.283 | 89.856 | 89.641 |
| `sieve` | 7.572 | 87.679 | **95.251** | 29.551 | 49.165 | 61.923 |
| `fib` | 5.185 | 74.399 | **79.584** | 25.923 | 41.453 | 51.513 |
| `collatz` | 4.908 | 73.294 | **78.202** | 25.889 | 41.579 | 51.648 |
| `matmul` | 7.563 | 84.180 | **91.743** | 28.064 | 48.598 | 67.131 |
| `json_parse` | 36.547 | 237.365 | **273.912** | 58.095 | 69.920 | 121.853 |
| `nbody` | 8.293 | 84.657 | **92.950** | 29.042 | 58.777 | 74.866 |
| `safe_record_array` | 10.859 | 168.418 | **179.277** | 31.580 | 49.123 | 73.128 |
| `payload_state_machine` | 15.116 | 151.486 | **166.602** | 35.209 | 52.896 | 73.594 |
| `captured_closure_queue` | 13.665 | 180.765 | **194.430** | 33.706 | 55.995 | 91.714 |
| `dynamic_method_mix` | 13.090 | 181.172 | **194.262** | 34.173 | 54.957 | 84.359 |
| `csv_table_pipeline` | 42.996 | 346.032 | **389.028** | 64.981 | 131.857 | 182.975 |
| `chacha20` | 36.369 | 289.487 | **325.856** | 57.073 | 62.119 | 84.977 |
| `poly1305` | 30.001 | 188.681 | **218.682** | 51.716 | 65.268 | 93.986 |
| `blake2b` | 19.060 | 187.571 | **206.631** | 40.451 | 63.396 | 91.125 |
| `sha512` | 18.999 | 198.441 | **217.440** | 40.712 | 65.537 | 81.631 |
| `x25519` | 26.844 | 688.886 | **715.730** | 47.297 | 570.421 | 333.119 |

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
