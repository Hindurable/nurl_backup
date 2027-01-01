# Benchmark results — NURL vs C vs Rust vs Node vs Python

Generated `2027-01-01T09:55:29Z` by `bench/bench.sh`. **Do not edit by hand** — the next
run overwrites it. The machine-readable form of this same run is
[`results/latest.json`](results/latest.json), which is what the landing
page renders its table from.

## Environment

| Item | Value |
|---|---|
| Host | `GitHub Actions ubuntu-latest runner` |
| Kernel | `Linux 7.0.0-1024-azure x86_64` |
| CPU | Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz (4 logical cores) |
| Memory | 16365584 KiB |
| Commit | `4552f6ad982e31f9db33123a99195aabb27dff14` |
| CI run | https://github.com/Hindurable/nurl_backup/actions/runs/53121291827 |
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
| _(floor: empty program)_ | _3.121_ | _3.138_ | _3.254_ | _29.988_ | _15.088_ |
| `lcg` | 39.579 | **39.424** | 39.614 | 1811.361 | 5019.364 |
| `packet_classifier` | 55.315 | **55.223** | 55.359 | 163.262 | 4301.768 |
| `ring_write` | **42.656** | 42.759 | 43.231 | 76.713 | 6472.426 |
| `histogram_bins` | **42.894** | 43.363 | 43.276 | 74.508 | 5904.817 |
| `prefix_scan` | 22.744 | **22.592** | 22.868 | 70.611 | 4078.838 |
| `binary_search` | **30.030** | 37.222 | 37.762 | 112.682 | 6358.535 |
| `sort_window` | 37.924 | **37.238** | 37.860 | 191.183 | 10844.127 |
| `bloom_filter` | 16.018 | **15.898** | 16.209 | 2824.840 | 7200.013 |
| `hash_join` | 26.081 | **25.920** | 29.141 | 3506.239 | 7261.987 |
| `sieve` | 42.612 | 44.037 | **38.255** | 93.597 | 3383.707 |
| `fib` | **27.579** | 28.805 | 28.552 | 128.511 | 961.433 |
| `collatz` | 15.199 | **14.814** | 15.186 | 64.117 | 637.329 |
| `matmul` | **19.306** | 19.317 | 19.447 | 75.413 | 2767.418 |
| `json_parse` | **7.439** | 11.328 | 15.309 | 40.074 | 35.205 |
| `nbody` | **23.836** | 38.262 | 23.871 | 94.380 | 2459.857 |
| `safe_record_array` | 62.922 | **57.752** | 61.923 | n/a | n/a |
| `payload_state_machine` | 80.512 | **78.922** | 80.158 | n/a | n/a |
| `captured_closure_queue` | 90.636 | **82.808** | 100.209 | n/a | n/a |
| `dynamic_method_mix` | 113.895 | **108.041** | 109.275 | n/a | n/a |
| `csv_table_pipeline` | **83.803** | 98.133 | 90.515 | n/a | n/a |
| `chacha20` | **6.395** | 36.021 | 35.453 | n/a | n/a |
| `poly1305` | **11.892** | 27.400 | 27.641 | n/a | n/a |
| `blake2b` | **45.821** | 57.089 | 68.219 | n/a | n/a |
| `sha512` | 49.470 | **46.597** | 51.042 | n/a | n/a |
| `x25519` | **32.232** | 52.322 | 51.052 | n/a | n/a |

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
| _(floor: empty program)_ | _4.955_ | _83.906_ | _**88.861**_ | _26.946_ | _36.342_ | _54.936_ |
| `lcg` | 5.323 | 90.685 | **96.008** | 27.757 | 43.199 | 59.943 |
| `packet_classifier` | 5.235 | 89.069 | **94.304** | 27.530 | 43.482 | 58.508 |
| `ring_write` | 8.643 | 105.478 | **114.121** | 30.944 | 43.886 | 59.572 |
| `histogram_bins` | 8.692 | 102.171 | **110.863** | 30.759 | 66.160 | 66.540 |
| `prefix_scan` | 8.591 | 92.869 | **101.460** | 30.943 | 47.023 | 63.135 |
| `binary_search` | 9.091 | 108.883 | **117.974** | 31.701 | 45.663 | 65.644 |
| `sort_window` | 9.009 | 107.008 | **116.017** | 30.788 | 50.954 | 69.596 |
| `bloom_filter` | 9.544 | 105.639 | **115.183** | 31.725 | 49.523 | 67.337 |
| `hash_join` | 12.476 | 140.325 | **152.801** | 34.458 | 109.838 | 112.874 |
| `sieve` | 9.050 | 109.079 | **118.129** | 31.135 | 51.334 | 69.853 |
| `fib` | 5.262 | 89.970 | **95.232** | 27.066 | 42.548 | 59.028 |
| `collatz` | 5.549 | 93.126 | **98.675** | 28.200 | 43.897 | 59.802 |
| `matmul` | 9.443 | 108.243 | **117.686** | 31.930 | 54.686 | 78.791 |
| `json_parse` | 52.157 | 340.888 | **393.045** | 75.594 | 86.665 | 164.344 |
| `nbody` | 10.356 | 108.711 | **119.067** | 32.449 | 66.474 | 94.883 |
| `safe_record_array` | 14.567 | 234.370 | **248.937** | 37.268 | 53.072 | 84.770 |
| `payload_state_machine` | 19.890 | 200.772 | **220.662** | 43.410 | 57.440 | 88.933 |
| `captured_closure_queue` | 18.413 | 253.346 | **271.759** | 41.227 | 65.437 | 115.609 |
| `dynamic_method_mix` | 16.693 | 249.171 | **265.864** | 39.318 | 61.197 | 105.681 |
| `csv_table_pipeline` | 61.994 | 509.374 | **571.368** | 84.992 | 178.367 | 261.007 |
| `chacha20` | 58.628 | 432.235 | **490.863** | 81.213 | 74.342 | 107.426 |
| `poly1305` | 48.574 | 263.641 | **312.215** | 71.187 | 79.614 | 122.192 |
| `blake2b` | 26.049 | 254.295 | **280.344** | 48.184 | 75.196 | 116.525 |
| `sha512` | 25.815 | 286.821 | **312.636** | 47.862 | 74.589 | 103.689 |
| `x25519` | 42.332 | 1167.989 | **1210.321** | 65.403 | 930.894 | 497.844 |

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
