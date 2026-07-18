# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Four-axis robot control system using GOWIN FPGA. The FPGA handles real-time motor control (4 axes), likely with Loongson as the host processor for high-level logic and communication.

## Toolchain

- **FPGA IDE**: GOWIN EDA (Gowin Synthesis / Place & Route)
- **FPGA Device**: TBD (check project `.gprj` or constraint files)
- **Simulation**: GOWIN自带仿真 或 ModelSim
- **Host Processor**: Loongson (龙芯) — reference docs mounted at `Loongson/`

## Directory Convention

```
.
├── rtl/            # FPGA RTL (Verilog/VHDL)
├── sim/            # Simulation testbenches
├── constraints/    # Pin constraints (.cst), timing constraints (.sdc)
├── software/       # Host-side software (Loongson)
├── docs/           # Project documentation
└── Loongson/       # → P:\Docs\Loongson (junction, gitignored) — Loongson reference docs
```

## Key Commands

```bash
# Open GOWIN EDA project
gowin_ide *.gprj

# Synthesize from CLI
gw_sh synth.tcl
```

## Loongson Reference

The `Loongson/` directory is a Windows junction to `P:\Docs\Loongson`. It contains Loongson processor documentation (e.g., 2K1000LA chip manual, ATL138 FPGA datasheet). Use these when developing the host-side interface between Loongson and GOWIN FPGA.
