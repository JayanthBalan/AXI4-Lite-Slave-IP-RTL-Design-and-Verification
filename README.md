# AXI4-Lite Slave IP – RTL Design and Verification

A 32-bit AXI4-Lite slave written in Verilog. The design implements a small memory-mapped register bank with four 32-bit registers, independent read and write state machines, byte strobes and response signalling.

## Features

- 32-bit data bus and 4-bit address bus
- Four 32-bit memory-mapped registers
- Separate write and read FSMs
- Simultaneous and separate write-address/write-data handling
- Byte-lane writes using `WSTRB`
- `OKAY` and `SLVERR` response generation
- Active-low synchronous reset
- SystemVerilog testbench with directed transaction scenarios

## Register Map

| Address | Register | Reset value |
|---|---|---|
| `0x0` | `regx[0]` | `0x00000000` |
| `0x4` | `regx[1]` | `0x00000000` |
| `0x8` | `regx[2]` | `0x00000000` |
| `0xC` | `regx[3]` | `0x00000000` |

The address is decoded using `AWADDR[3:2]` / `ARADDR[3:2]`. Unaligned addresses and addresses above `0xC` receive a `SLVERR` response.

## Architecture

The write and read paths use separate FSMs and operate in parallel.

**Write path**

```text
WIDLE → WDATA → WRESP → WIDLE
```

- `WIDLE` accepts the write address. If address and data are presented together, the design handles them in the same state; otherwise it stores the address and waits for write data.
- `WDATA` waits for `WVALID` and updates the selected register according to `WSTRB`.
- `WRESP` generates the write response and waits for `BREADY`.

**Read path**

```text
RIDLE → RDATA → RIDLE
```

- `RIDLE` accepts and stores the read address.
- `RDATA` drives the selected register value and asserts `RVALID` until the response is accepted.

## Verification

The testbench (`testbench.sv`) uses reusable tasks for simultaneous writes, separate address/data writes and reads.

Directed scenarios include:

- Basic write and readback
- Writes and readbacks across all four registers
- Separate write-address and write-data transfers
- Individual and non-contiguous byte strobes
- Unaligned and out-of-range address accesses
- Zero-strobe writes
- Back-to-back transactions
- Reset followed by register readback
- Interleaved read and write transactions

The testbench reports a pass/fail summary and generates `axi_lite_slave_tb.vcd` for waveform inspection. A waveform capture is included in `Waveform.jpg`.

## Simulation

Requires Icarus Verilog and GTKWave for waveform viewing.

```bash
iverilog -g2012 -o sim.out design.v testbench.sv
vvp sim.out
gtkwave axi_lite_slave_tb.vcd
```

## Project Structure

```text
.
├── design.v               # AXI4-Lite slave RTL
├── testbench.sv            # SystemVerilog testbench
├── axi_lite_slave_tb.vcd   # Simulation waveform dump
├── Waveform.jpg            # Waveform capture
└── run.sh                  # Simulation runner
```

## Limitations

- The address bus is 4 bits wide and the register bank contains only four locations.
- `AWPROT` and `ARPROT` are not implemented.
- The design handles one write transaction and one read transaction at a time.
- The testbench uses directed tests; it is not a complete AXI4-Lite protocol-compliance or formal verification suite.
- Invalid write addresses currently return `SLVERR`, but the RTL does not prevent the decoded register from being updated. This behaviour needs to be corrected before relying on error responses to protect register contents.
- The write response-state logic does not explicitly deassert `AWREADY`. Review and verify the write-channel handshake behaviour before treating the design as protocol-compliant.
