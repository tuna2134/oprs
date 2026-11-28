# CELT postfilter tail + per-call scratch zeroing: three bit-exact wins

Status: implemented, measured, kept. All three changes are bit-exact (identical
packets **and** identical decoded PCM). Files touched:
`src/celt/celt.rs`, `src/celt/kernels.rs`, `src/celt/mdct.rs`, plus this report.

Date/host: Xeon E5-2690 v4 (2.60 GHz, 8 vCPU), Linux, rustc 1.99.1, default
release profile (`cargo build --release`, no `RUSTFLAGS`), everything below run
pinned with `taskset -c 3`.

---

## 0. Verdict

| change | where | effect (measured) |
|---|---|---|
| **1. Aliased postfilter tail** — replace the 12-sample-chunk window copies with one aliased `comb_filter_const` pass | `src/celt/celt.rs`, `src/celt/kernels.rs` | **−12.3 pp of a 48 kHz stereo decode frame** (the memcpy alone); decode rows **−15 % … −19 %** |
| **2. No zero-fill of the MDCT scratch** (`f`, `f2`) | `src/celt/mdct.rs` | MDCT kernel **−14 % forward / −12 % backward** (7.6 KiB / 3.8 KiB less zeroing per call) |
| **3. No zero-fill of the encoder `comb_filter` scratch buffer** | `src/celt/celt.rs` | 11.8 KiB less memset per prefilter call (4 calls per 48 kHz stereo frame) |

Cumulative, same-session paired A/B (5 alternating rounds, 8 s each):
**48 kHz stereo CELT decode 101.4 µs → 82.1 µs per 20 ms frame (−19.0 %,
median)**. Encode is neutral within the host's noise floor (§5).

## 1. Method

The reference A/B harness used by earlier rounds (`compat/bench`, the 25 C↔Rust
bit-exactness probes and `run-oracle.sh`) is **not present in this sandbox**
(`compat/` and `reference/` are git-ignored and absent, and `perf` is blocked by
`perf_event_paranoid=4`), so this round used:

1. **RIP sampling profiler** (`prof-scratch/sampler`, SIGPROF/`ITIMER_PROF` at
   1 ms, `SA_SIGINFO` ucontext → RIP/RBP, `-C force-frame-pointers=yes`), with
   symbols from `nm --defined-only -S` extents (not DWARF — DWARF `--inline`
   mis-attributes as soon as a leaf libc function is involved) and the object
   base taken from the **file-offset-0 mapping** (the `p +off` vs `p_vaddr`
   one-page skew documented in `docs/progress.md` CORRECTION #2 costs an entire
   profile if ignored).
2. **Row-level A/B** (`prof-scratch/rowbench`): deterministic PCM, 300 or 2000
   frames per row, min-of-5 reps, reporting absolute ns/frame **and** a
   bit-exactness fingerprint (FNV over every packet byte and every decoded i16
   sample).
3. **Steady-state per-frame timing** (`prof-scratch/sampler <enc|dec> <row>`):
   ns/frame over ≥6 s of continuous encode/decode, used for the final A/B
   because it is the least noisy of the three.

Every A/B below is a **base↔change pair of binaries run alternately in the same
session** (the base side is `git stash`ed and rebuilt), never two files produced
at different times.

## 2. Bottleneck 1 — the decoder's aliased postfilter tail (biggest single item)

The profiler attributed **22.3 %** of a 48 kHz stereo decode frame to libc
(`__memcpy_avx_unaligned_erms_rtm` / `rep stos`) and the frame-pointer unwind put
**14.0 %** of it in one place: `comb_filter_in_place` (`src/celt/celt.rs:566`),
i.e. the decoder's postfilter.

Root cause: the in-place (`x == y`) call is expressed as a single backing buffer,
and the constant-tail part (`comb_filter_const(y+i, x+i, T1, N-i, …)`) is
emulated by **copying a `T1+14`-sample window out of the buffer for every
12-sample chunk** (the copy exists because the C's tail reads samples the call
has already written — feedback — which a `&mut y`/`&x` pair cannot express).
With `T1` up to 1024 and `N = 960` that is 80 chunks × ~4 KiB ≈ **320 KiB of
`memcpy` per call**, twice per frame at 48 kHz stereo.

Fix: a real aliased kernel. `kernels::comb_filter_const_in_place(buf, y_off, …)`
takes one buffer and does exactly what the C does — `win = buf + y_off − T − 2`
is the C's `x − T − 2`, reads and writes both go through it, the direct term is
loaded before it is stored. The SSE body is the same instruction sequence as
`comb_filter_const` with `x.as_ptr()` → `win` and `y.as_mut_ptr() + i` →
`win + i + T + 2`; the portable `[f32; 4]` emulation is kept for non-x86_64.
The chunked emulation was equivalent to this (a chunk never reads its own
writes, and 12 is a multiple of the 4-sample block), so the change is
bit-exact by construction — confirmed by the fingerprint (§6).

## 3. Bottleneck 2 — MDCT scratch zero-fill

`clt_mdct_forward_c` / `clt_mdct_backward_c` used
`[0.0f32; MAX_CELT_FRAME]` and `[kiss_fft_cpx::default(); MAX_CELT_FRAME/2]`
(3.8 KiB each) as stack scratch, i.e. **7.6 KiB of zeroing per forward call**
(2 calls per 48 kHz stereo encode frame) and **3.8 KiB per backward call**
(2 per decode frame). The C `ALLOC`s are `alloca`: uninitialised, and every
element is written before it is read (the fold fills `f[0..N2]`; the
pre-rotation fills `f2` through the bijective `bitrev` permutation).

Fix: `[MaybeUninit::<_>::uninit(); N]` + `core::slice::from_raw_parts_mut` for
the in-domain case (same idiom the crate already uses for the pitch-search and
`remove_doubling` scratch), heap fallback unchanged.

Isolated kernel A/B (`prof-scratch/kbench/src/bin/mdct_ab.rs`, 20 000 calls,
min of 7, three alternating rounds):

| kernel | base | new | change |
|---|---|---|---|
| forward, N=960, LM=3 | 1263 / 1301 / 1328 ns | 1176 / 1079 / 1113 ns | **−14.4 %** (median 1301 → 1113) |
| backward, N=960, LM=3 | 1256 / 1021 / 1264 ns | 1010 / 1155 / 1109 ns | **−11.6 %** (median 1256 → 1109) |

(The MDCT pair is 16–17 % of a CELT encode frame and ~21 % of a decode frame, so
the row-level expectation is −2…−3 %.)

## 4. Bottleneck 3 — encoder `comb_filter` scratch zeroing

The two-buffer `comb_filter` (encoder prefilter: two calls per channel per
frame) builds an 11.8 KiB stack copy of the C's aliased arrays and
zero-initialised all of it. Only `[0, H+N)` is read before being written (the
copy-in) and the filter writes the rest before reading it, so the zeroing was
dead → `MaybeUninit` with a documented safety argument.

## 5. Row-level results (same-session paired A/B)

`prof-scratch/sampler`, ns per 20 ms frame, `taskset -c 3`, 8 s per sample,
5 alternating rounds (`base` = `git stash`ed HEAD, `final` = this tree):

| row | base (5 runs) | final (5 runs) | median change |
|---|---|---|---|
| `dec 48k/st/audio/96k/20ms` | 104 950 / 101 376 / 99 854 / 92 604 / 108 530 | 79 533 / 92 360 / 82 529 / 79 747 / 82 085 | **101 376 → 82 085 ns = −19.0 %** |
| `enc 48k/st/audio/96k/20ms` | 438 637 / 361 867 / 347 316 / 343 431 / 337 730 | 389 995 / 367 244 / 343 210 / 350 647 / 344 426 | 347 316 → 350 647 ns = +1.0 % (noise) |
| `enc 12k/mono/audio/20k/20ms` | 119 444 / 112 250 / 113 701 / 112 465 / 114 339 | 112 601 / 113 127 / 109 100 / 112 168 / 110 541 | 113 701 → 112 168 ns = −1.3 % |

Further rows (same method, 5 alternating rounds, 6 s each):

| row | base (median) | final (median) | change |
|---|---|---|---|
| `dec 48k/st/ld/64k/2.5ms` (CELT-only) | 19 716 ns | 18 910 ns | −4.1 % |
| `enc 48k/st/ld/64k/2.5ms` (CELT-only, MDCT-heavy) | 48 238 ns | 46 095 ns | −4.5 % |
| `dec 8k/mono/voip/12k` (SILK-only control) | 8 320 ns | 8 800 ns | +5.8 % |

i.e. the wins land on the CELT rows, and the 2.5 ms rows move least on decode
(the per-frame postfilter opportunity is smaller there) and most on encode
(the MDCT is a larger share of a 2.5 ms frame). The SILK-only control row does
not move outside its spread, which is what "the change is where it should be"
means.

Earlier, higher-repetition rounds of the same two rows gave −15.1 % / −15.7 % /
−18.3 % / −19.0 % on `dec 48k/st/audio`, consistent with the −19.0 % above.

The **encode** row is where the host noise lives. An 8-round alternating run of
the same row (`enc 0`, 8 s each) gives base 336.0 / 360.0 / 352.0 / 361.9 /
356.8 / 357.2 / 372.5 / 375.8 µs and final 401.0 / 347.1 / 368.9 / 343.2 /
354.8 / 376.8 / 355.9 / 352.3 µs — median **358.6 → 355.3 µs (−0.9 %)** but
min **336.0 → 343.2 µs (+2.1 %)**, i.e. the two encode-side changes remove
provable work (7.6 KiB + 11.8 KiB of zeroing per call families; both isolated
kernel measurements are unambiguous) while the end-to-end encode effect
(−1…−3 % expected) stays **below this host's ±8 % noise floor**. It is not
claimed as a win; it is claimed as *not a regression* (the same 8-round min
swing is produced by an unchanged build).

## 6. Correctness

| gate | result |
|---|---|
| `cargo build --release` | ok (57 warnings, the pre-existing set) |
| `cargo build` (debug, `debug_assert!` live) | ok |
| `cargo test --lib --release` | **315 passed, 0 failed** |
| `cargo test --lib` (debug) | 314 passed, 0 failed |
| Bit-exactness fingerprint, **13 rows** (48 k st audio/voip/LD, 48 k mono audio/voip, 16 k mono, 12 k mono, 8 k mono, 24 k mono, 16 k mono 32 k, 48 k st audio 10 ms, 48 k mono LD 5 ms, 48 k mono audio 60 ms; packets + decoded i16 PCM) | **identical** between `HEAD` and this tree (`git stash` of `src/`, both binaries run in the same session) |

The changes touch only *how* bytes reach the same arithmetic:

* the aliased tail produces the same reads/writes in the same order as the C
  (and as the previous chunked emulation, which was verified equivalent in the
  comment that was removed with it);
* `MaybeUninit` removes only zero-fills of regions that are fully overwritten
  before being read;
* no floating-point operation, association, or order was changed anywhere.

**Limitation, stated explicitly:** the repository's full acceptance gates
(`compat/scripts/run-acceptance.sh` → 25 C↔Rust probes + 16-configuration
oracle vs libopus) cannot run in this sandbox because `compat/` and
`reference/` are absent. The fingerprint above is a same-crate before/after
comparison, which proves "no behaviour changed", not "still equals libopus".
The changes are bit-exact *by construction* relative to the code they replace,
so the previously verified oracle result carries over — but it should be
re-run with `run-acceptance.sh` in an environment that has the reference build.

## 7. Remaining issues / next opportunities

Post-change profile of `dec 48k/st/audio/96k/20ms` (native code 91 %, libc 9 %):

```
11.7 %  opus_fft_impl            7.7 %  quant_all_bands      5.1 %  quant_partition
 8.5 %  clt_mdct_backward_c      6.0 %  clt_mdct_forward_c    4.5 %  compute_theta
 4.5 %  deemphasis               4.2 %  OpusDecoder::decode   4.0 %  quant_band
 3.3 %  anti_collapse            2.7 %  spreading_decision
```

The 14 % `comb_filter_in_place` memcpy and the 22 % libc total are gone
(9 % remains, spread over many ≤2 % callers: `quant_partition` 2.2 %,
`celt_decode_with_ec_dred` 2.1 %, `opus_decode_frame` 1.1 %, `quant_band` 1.0 %,
all small per-frame `Vec`s / `copy_from_slice`s).

Not pursued here, with the reason:

* **`deemphasis` (4.5 %)** — a per-sample feedback chain
  (`m = coef0·tmp`), already at the dependency-chain limit; the C measures the
  same share.
* **`silk_LPC_inverse_pred_gain_c` (16 % of an 8 kHz decode frame)** — the
  docs' C-side profile puts it at 5.3 %; ours is ~4× slower per call
  (427 ns at order 10 vs ~100 ns expected from 9 `idiv`s). The body is already
  branch-free `cmov` code, so the next step is instruction-level work on
  `LPC_inverse_pred_gain_QA_c`, not a copy/zeroing fix.
* **`silk_warped_autocorrelation_FLP` (17 % of an 8 kHz encode frame)** — the
  port is a faithful transcription of the C (which has no SIMD variant for the
  float build); the cost is the deliberate two-multiply dependency chain.
* **Encoder residual (≈1.1× libopus)** — spread over the FFT/MDCT, the analysis
  layer, `transient_analysis`/`tone_lpc`, pitch search and the PVQ band coder;
  no single item above 5 % with a local defect.
