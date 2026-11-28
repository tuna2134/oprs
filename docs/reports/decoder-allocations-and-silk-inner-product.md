# Decoder per-frame allocations + the SILK float inner product

Status: implemented, measured, kept. All changes are bit-exact (identical
packets **and** identical decoded PCM). Files touched: `src/opus/decoder.rs`,
`src/silk/{dec_api,decode_core,decode_frame}.rs`,
`src/silk/float/inner_product_flp.rs`, plus this report. Second round of the
same session as `celt-postfilter-and-scratch.md`; the same method and the same
harness are used.

Date/host: Xeon E5-2690 v4 (2.60 GHz), rustc 1.99.1, default release profile,
`taskset -c 3`.

---

## 0. Verdict

| change | effect |
|---|---|
| **1. SILK + Opus decoder per-frame allocations → stack** (C `VARDECL`/`ALLOC`) | **14 → 1 allocations per decoded frame**; `dec 8k/mono/voip` **−10.2 %**, `dec 48k/mono/voip` **−12.2 %** |
| **2. `silk_inner_product_FLP_avx2` transcribed with `__m256d`** (it was compiling to scalar `vfmadd*sd`, no `ymm`) | kernel **5.1×** at n=160…640; `enc 16k/mono/voip` **−8.3 %**, `enc 8k/mono/voip` **−4.8 %** |

Both are bit-exact by construction and confirmed by the 13-row fingerprint (§4).

## 1. Bottleneck — 14 heap allocations per decoded SILK frame

An allocation tracer (global allocator hook, one captured `Backtrace` per
allocation inside one measured `Decoder::decode` call) showed **14
allocations/frame** on `8k/mono/voip/12k/20ms`, all small (160–1280 B), all of
them `VARDECL`/`ALLOC` stack arrays in the C:

```
 640 B  <OpusDecoder>::decode          (opus_decoder.c: ALLOC(out, frame_size*channels, float))
  22 B  celt::entdec::ec_dec_init      (ec_ctx::buf = buf.to_vec(); the packet copy — kept)
 160 B  opus_decode_frame ×3           (pcm_transition_celt/silk, redundant_audio)
 320 B  opus_decode_frame              (pcm_silk)
 480 B  opus_decode_frame              (mode.window.clone() → per-frame Vec!)
 324 B  silk_Decode ×2                 (samplesOut1_tmp, samplesOut2_tmp)
 320 B  silk_decode_frame              (pulses)
1280 B  silk_decode_core ×4            (sLTP, sLTP_Q15, res_Q14, sLPC_Q14)
```

The SIGPROF profile of the same row put **19.8 %** of the 8.5 µs frame in libc,
10.0 % of it with a libc caller (allocator internals) — i.e. the malloc/free
pairs were ~10 % of that frame. Each site is now a fixed-size stack array with
the same bounds the C relies on (`MAX_FRAME_LENGTH`, `MAX_SUB_FRAME_LENGTH`,
`MAX_LPC_ORDER`, `2*channels`, `MAX_OVERLAP`), the used prefix is still zeroed
exactly as `vec![0; n]` was, and out-of-domain sizes (only reachable by driving
the internal functions directly) fall back to the heap. The one remaining
allocation is `ec_dec_init`'s owned packet copy (22 B), which is a data-structure
decision (`ec_ctx.buf: Vec<u8>`) rather than a VARDECL.

`examples/alloc_count.rs` after the change:

```
row                          encode                 decode
48k/stereo/audio/96k/20ms    10.01 -> 10.01    8.00 -> 3.00
48k/stereo/voip/32k/20ms     12.07 -> 12.07    8.95 -> 3.35
48k/stereo/ld/64k/2.5ms      11.01 -> 11.01    8.00 -> 3.00
16k/mono/voip/16k/20ms       22.00 -> 22.00   14.00 -> 1.00
8k/mono/voip/12k/20ms        20.00 -> 20.00   14.00 -> 1.00
```

(Encode-side allocations were left alone: 10–22 per frame on 150–330 µs frames
is ≤1.3 %, below this host's noise floor; the sites are recorded in §5.)

## 2. Bottleneck — the SILK float inner product was scalar

`silk_inner_product_FLP_avx2_hw` existed to compile the portable four-lane body
under `#[target_feature(enable = "avx2,fma")]`, on the assumption that the
`[f64; 4]` lane arrays would vectorise. They do not: `objdump` of the previous
build showed **25 scalar `vfmadd*sd`, zero `ymm` operands** — four times the
instructions of the C's `_mm256_fmadd_pd` sequence.

The kernel is now transcribed with the actual intrinsics (load four `silk_float`,
`_mm256_cvtps_pd`, `_mm256_fmadd_pd`, two accumulators, then
`+ permute2f128` / `hadd_pd` and the one-at-a-time remainder). Lane assignment,
accumulator split, reduction tree and the non-fused remainder are unchanged, so
the result is bit-identical to the portable body — which is what the
`probe_silkfloat` oracle was already validating against the C.

Isolated kernel A/B (`prof-scratch/kbench/src/bin/innerprod_ab.rs`,
300 000 calls, min of 7, median of three alternating rounds):

| n | before | after | speed-up |
|---|---|---|---|
| 80 | 114.6 ns | 35.0 ns | 3.3× |
| 160 | 220.4 ns | 43.3 ns | **5.1×** |
| 240 | 340.1 ns | 62.5 ns | **5.4×** |
| 320 | 436.9 ns | 88.8 ns | **4.9×** |
| 640 | 908.4 ns | 177.3 ns | **5.1×** |

This is the third instance of the same defect class in this port (see
`docs/progress.md`: the CELT `celt_pitch_xcorr_avx2` body and the libm `rintf`
call): *writing the lane emulation is not the same as getting the packed
instruction.* The check is always the same — count `ymm` operands in `objdump`.

## 3. Row-level results (same-session paired A/B)

`prof-scratch/sampler`, ns per 20 ms frame, 6 s per sample, 4 alternating
rounds, `taskset -c 3`; `base` = `git stash`ed HEAD, `v3` = this tree.

| row | base (median) | final (median) | change |
|---|---|---|---|
| `dec 8k/mono/voip/12k/20ms` | 8 377 | 7 522 | **−10.2 %** |
| `dec 48k/mono/voip/32k/20ms` | 49 711 | 43 631 | **−12.2 %** |
| `dec 16k/mono/voip/16k/20ms` | 15 894 | 15 853 | −0.3 % (noise) |
| `dec 48k/st/audio/96k/20ms` | 96 235 | 79 090 | −17.8 % (cumulative, see round 1) |
| `enc 16k/mono/voip/16k/20ms` | 319 349 | 292 857 | **−8.3 %** |
| `enc 8k/mono/voip/12k/20ms` | 154 663 | 147 313 | **−4.8 %** |
| `enc 48k/mono/voip/32k/20ms` | 180 226 | 180 811 | +0.3 % (noise) |
| `enc 12k/mono/audio/20k/20ms` | 112 402 | 111 364 | −0.9 % (noise) |
| `enc 48k/st/audio/96k/20ms` | 349 328 | 352 813 | +1.0 % (noise) |

The 16 kHz decode row does not move although it dropped 14 → 1 allocations: its
frame is 15.9 µs, so 13 malloc/free pairs are only ~0.8 µs and the frame is
dominated by `silk_decode_core` + `silk_LPC_inverse_pred_gain_c`. The 8 kHz row
(8.4 µs) is where the allocations actually were ~10 % of the work.

## 4. Correctness

| gate | result |
|---|---|
| `cargo build --release` / `cargo build` (debug) | ok, **no new warnings** (57 pre-existing; the warning *set* is identical to HEAD) |
| `cargo test --lib --release` | **315 passed, 0 failed** |
| `cargo test --lib` (debug, `debug_assert!` live) | 314 passed, 0 failed |
| `cargo test --lib --release --features fast` | 315 passed |
| 13-row bit-exactness fingerprint (packets **and** decoded i16 PCM, 200 frames each) | **identical to HEAD** |
| `examples/alloc_count.rs` | decode 14 → 1 (SILK), 8 → 3 (CELT) allocations/frame |

Every change replaces storage only: the same arithmetic, the same read/write
order, the same zeroing of the used prefix. The only new code that could change
a result is the inner-product transcription, and it is pinned by the portable
body's lane layout plus the fingerprint (the packets themselves depend on it
through the SILK analysis).

**Limitation (unchanged from round 1):** `compat/` and `reference/` are absent in
this sandbox, so the 25 C↔Rust probes and the 16-configuration oracle cannot be
run here; the fingerprint is a same-crate before/after comparison. It proves "no
behaviour changed", and the inner-product body is bit-identical to the emulation
that the probes previously verified — but `run-acceptance.sh` should be re-run
where the reference build exists.

## 5. Remaining encode-side allocations (measured, not changed)

`8k/mono/voip` encode, 20 allocations/frame, all `VARDECL` equivalents
(`ec_enc_init` 1499 B, two `ec_ctx::clone` 1499 B each, `silk_VAD_GetSA_Q8_c` 3,
`silk_NLSF_encode` 4, `silk_NSQ_del_dec_avx2` 4, `silk_encode_pulses` 3,
`opus_encode_frame_native` 2). On a 150–330 µs frame this is ≤1.3 % — below the
host's noise floor — so it was not claimed as a win. The `ec_ctx` clones are the
largest single item (2 × 1.5 KiB copy + free) and would need the `theta_rdo`
path's clone removed rather than a stack array.

## 6. Next opportunities (unchanged ranking)

* `silk_LPC_inverse_pred_gain_c` — 16.7 % of an 8 kHz decode frame; ~4× the C's
  per-call cost (427 ns at order 10). Instruction-level work, not storage.
* `silk_warped_autocorrelation_FLP` — 17.2 % of an 8 kHz encode frame; a faithful
  transcription of a C function with no SIMD variant, latency-bound by design.
* `silk_NSQ_del_dec_avx2` — 33.6 % of an 8 kHz encode frame; already
  intrinsic-transcribed, at the C's shape.
