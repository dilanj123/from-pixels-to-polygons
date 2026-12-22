# From Pixels to Polygons

Fixed-function FPGA 3D graphics accelerator in SystemVerilog,
targeting ECP5 (ULX3S-85F reference board, revision unconfirmed).

Command FIFO and decoder feed triangle setup, raster walk,
fragment/Z, framebuffer and scanout, with a Sobel path, readback
engine and performance counters. A Python reference renderer and
host tool sit alongside the RTL.

## Status

Gate 9 (synthesis/route baseline) is open. The active triangle
setup is the three-stage D-041 design; a D-042 variant was tried
and rejected on the measured evidence.

- D-041 route (historical, seed 1): 52.829 MHz vs 60 MHz
  objective. No bitstream or hardware result is claimed.
- Verified: renderer/Sobel/readback/command regressions, 160
  triangle vectors, selected Gate-8 formal, 31 Python reference
  tests.

## Layout

- `rtl/` — graphics core, triangle setup, raster, framebuffer,
  scanout, Sobel, board tops
- `sw/reference/` — Python reference renderer and primitives
- `sw/host/` — host tool
- `tb/`, `formal/` — cocotb tests and formal checks
- `docs/` — design notes, state and evidence index

## Run

```bash
make doctor   # check the local environment
make help     # list test/lint/formal targets
```

See `docs/PROJECT_STATE.md` for the current state in detail.
