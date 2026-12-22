# From Pixels to Polygons

Fixed-function FPGA 3D graphics accelerator in SystemVerilog,
targeting ECP5 (ULX3S-85F reference board, revision unconfirmed).

Command FIFO and decoder feed triangle setup, raster walk,
fragment/Z, framebuffer and scanout, with a Sobel path, readback
engine and performance counters. A Python reference renderer and
host tool sit alongside the RTL.

## RTL diagram

Blue = datapath, orange = control, green = memory/state, purple = output, grey = external.

```mermaid
flowchart LR
    HOST["host / UART"]:::ext --> FIFO["command FIFO"]:::mem
    FIFO --> DEC["command decoder"]:::ctrl
    DEC --> SETUP["triangle setup"]:::data
    SETUP --> RAST["raster walk"]:::data
    RAST --> FRAG["fragment + Z"]:::data
    FRAG --> FB["framebuffer"]:::mem
    FB --> SCAN["scanout"]:::out
    FB --> SOB["Sobel path"]:::data
    SOB --> FB
    FB --> RB["readback engine"]:::out
    DEC -.-> CLR["clear engine"]:::ctrl
    CLR --> FB
    classDef data fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef ctrl fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    classDef mem fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef out fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef ext fill:#f3f4f6,stroke:#6b7280,color:#111827
```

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
