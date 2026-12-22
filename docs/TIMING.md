# Timing

Gate 9 (synthesis/route baseline) is open. Target: ULX3S-85F reference
(LFE5U-85F-6BG381C, board revision unconfirmed), `clk_sys` objective
60 MHz. No bitstream or hardware result is claimed.

Recorded routes (static placer, router1, seed 1):

| Variant | clk_sys | vs 60 MHz | Disposition |
|---|---:|---:|---|
| D-041 three-stage triangle setup (active) | 52.829 MHz | -2.263 ns slack | Active baseline |
| D-042 AREA pipeline stage | 51.159 MHz | -2.881 ns slack | Rejected |
| D-041 AREA-width mapping trial | 50.713 MHz | -3.053 ns slack | Rejected |

D-041 synthesis: 7,579 LUT4, 7,277 FF, 156 DP16KD, 19 MULT18X18D.
The D-042 worst-path report pointed at the framebuffer-reader to
pinned-Sobel arithmetic path; other `clk_sys` paths were not ranked.

Reproduce:

```bash
git submodule update --init
make synth-ecp5   # OSS_CAD_ENV=/path/to/oss-cad-suite/environment if needed
make route-ecp5
```

If the OSS CAD Suite environment file does not exist, the Makefile
and scripts use tools already on `PATH`.
