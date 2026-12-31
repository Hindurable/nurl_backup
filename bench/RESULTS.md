# Benchmark results — NURL vs C vs Rust vs Node vs Python

Generated `2026-12-31T09:33:35Z` by `bench/bench.sh`. **Do not edit by hand** — the next
run overwrites it. The machine-readable form of this same run is
[`results/latest.json`](results/latest.json), which is what the landing
page renders its table from.

## Environment

| Item | Value |
|---|---|
| Host | `GitHub Actions ubuntu-latest runner` |
| Kernel | `Linux 7.0.0-1024-azure x86_64` |
| CPU | AMD EPYC 9V74 80-Core Processor (4 logical cores) |
| Memory | 16366596 KiB |
| Commit | `4552f6ad982e31f9db33123a99195aabb27dff14` |
| CI run | https://github.com/Hindurable/nurl_backup/actions/runs/52939480855 |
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
| _(floor: empty program)_ | _3.000_ | _2.943_ | _3.093_ | _23.948_ | _12.553_ |
| `lcg` | 36.169 | **36.149** | 36.313 | 1460.707 | 4063.051 |
| `packet_classifier` | 51.424 | **51.357** | 51.474 | 128.585 | 3334.988 |
| `ring_write` | **38.883** | 38.897 | 39.194 | 62.225 | 4886.587 |
| `histogram_bins` | 36.618 | **36.406** | 36.550 | 63.336 | 4403.293 |
| `prefix_scan` | **20.796** | 20.807 | 21.250 | 59.228 | 3320.002 |
| `binary_search` | **27.967** | 34.332 | 34.170 | 93.890 | 4790.773 |
| `sort_window` | 25.301 | **25.184** | 25.327 | 129.012 | 8839.503 |
| `bloom_filter` | **15.278** | 16.398 | 17.884 | 2129.490 | 5714.164 |
| `hash_join` | 23.032 | **22.578** | 25.311 | 2615.724 | 5650.771 |
| `sieve` | 21.350 | 24.074 | **20.665** | 63.226 | 2491.539 |
| `fib` | **24.859** | 27.658 | 27.703 | 117.272 | 869.713 |
| `collatz` | 12.495 | **12.372** | 12.657 | 45.151 | 546.948 |
| `matmul` | **37.526** | 38.409 | 37.839 | 64.078 | 2637.101 |
| `json_parse` | **6.495** | 10.845 | 15.383 | 34.091 | 29.022 |
| `nbody` | **22.132** | 41.192 | 22.697 | 78.157 | 2475.772 |
| `safe_record_array` | 50.555 | **48.759** | 56.685 | n/a | n/a |
| `payload_state_machine` | 66.749 | **64.616** | 65.666 | n/a | n/a |
| `captured_closure_queue` | 78.347 | **75.276** | 86.870 | n/a | n/a |
| `dynamic_method_mix` | 107.324 | **101.885** | 102.090 | n/a | n/a |
| `csv_table_pipeline` | **69.778** | 82.019 | 72.158 | n/a | n/a |
| `chacha20` | **6.323** | 34.336 | 29.616 | n/a | n/a |
| `poly1305` | **12.693** | 20.434 | 20.615 | n/a | n/a |
| `blake2b` | **38.306** | 56.819 | 62.698 | n/a | n/a |
| `sha512` | 40.555 | **40.375** | 44.025 | n/a | n/a |
| `x25519` | **30.132** | 44.445 | 45.203 | n/a | n/a |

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
| _(floor: empty program)_ | _4.967_ | _76.055_ | _**81.022**_ | _27.218_ | _36.720_ | _50.770_ |
| `lcg` | 5.029 | 80.609 | **85.638** | 27.144 | 42.119 | 53.844 |
| `packet_classifier` | 5.075 | 80.810 | **85.885** | 27.432 | 43.490 | 54.384 |
| `ring_write` | 8.069 | 92.260 | **100.329** | 30.795 | 44.876 | 55.626 |
| `histogram_bins` | 8.066 | 91.229 | **99.295** | 30.471 | 62.186 | 62.189 |
| `prefix_scan` | 8.260 | 83.195 | **91.455** | 30.672 | 46.744 | 59.382 |
| `binary_search` | 8.203 | 94.178 | **102.381** | 30.712 | 44.848 | 60.069 |
| `sort_window` | 8.474 | 95.250 | **103.724** | 31.175 | 50.214 | 64.576 |
| `bloom_filter` | 8.802 | 94.664 | **103.466** | 31.398 | 48.498 | 60.771 |
| `hash_join` | 11.499 | 122.407 | **133.906** | 33.964 | 97.010 | 96.354 |
| `sieve` | 8.198 | 95.030 | **103.228** | 31.174 | 50.706 | 64.901 |
| `fib` | 5.243 | 80.670 | **85.913** | 27.547 | 44.303 | 55.310 |
| `collatz` | 5.414 | 82.333 | **87.747** | 28.011 | 43.585 | 55.506 |
| `matmul` | 8.625 | 95.409 | **104.034** | 31.917 | 52.929 | 72.338 |
| `json_parse` | 43.880 | 266.854 | **310.734** | 67.190 | 77.473 | 135.627 |
| `nbody` | 9.599 | 94.860 | **104.459** | 31.991 | 63.404 | 92.108 |
| `safe_record_array` | 12.530 | 185.927 | **198.457** | 35.187 | 52.063 | 75.815 |
| `payload_state_machine` | 17.096 | 163.779 | **180.875** | 39.485 | 62.257 | 80.989 |
| `captured_closure_queue` | 16.116 | 202.716 | **218.832** | 39.059 | 60.767 | 98.438 |
| `dynamic_method_mix` | 14.733 | 199.052 | **213.785** | 37.542 | 58.717 | 91.176 |
| `csv_table_pipeline` | 51.823 | 394.123 | **445.946** | 74.941 | 149.343 | 207.860 |
| `chacha20` | 48.027 | 343.180 | **391.207** | 70.848 | 68.815 | 93.233 |
| `poly1305` | 40.530 | 217.794 | **258.324** | 63.718 | 72.647 | 105.267 |
| `blake2b` | 23.438 | 211.941 | **235.379** | 47.539 | 69.146 | 100.924 |
| `sha512` | 22.644 | 233.254 | **255.898** | 45.838 | 69.058 | 89.130 |
| `x25519` | 35.351 | 910.146 | **945.497** | 58.127 | 736.060 | 394.636 |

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
