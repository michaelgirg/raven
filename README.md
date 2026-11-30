# RAVEN

**RISC-V-Controlled Programmable FPGA Neural Processing Unit**

RAVEN is a senior capstone project developing a programmable INT8 neural processing unit for the AMD/Avnet Ultra96-V2. A RISC-V soft processor will schedule neural-network operations on a shared compute engine, with DMA moving tensors between external LPDDR4 and on-chip BRAM.

The goal is to execute multiple supported model graphs using one FPGA bitstream and one runtime binary. Intended applications include audio anomaly detection, keyword spotting, and visual wake-word person detection, with inference performed locally on the board.

**Current status: M2 physical FPGA design prototype successfully demonstrated on the Ultra96-V2.** The integrated RAVEN datapath executes one resident INT8 GEMM tile using preloaded BRAM operands, command control, an 8×8 compute array, requantization and buffered INT8 result storage. The board wrapper connects the NPU backing-bank ports to physical BRAM banks and exposes command registers and OUT0 readback through AXI4-Lite.

Physical board validation at 50 MHz passed all 14 AXI smoke checks and produced 64/64 matching INT8 output bytes against an independent golden reference. Dynamic operand loading, DMA, RISC-V firmware, multi-tile execution, full-model inference and optimization toward the final 100 MHz target remain future work.

## M2 physical prototype results

| Check | Verified result |
|---|---|
| Platform | Ultra96-V2 |
| Operating frequency | 50 MHz |
| GEMM dimensions | M=8, K=16, N=8 |
| AXI smoke checks | 14/14 passed |
| Command completion | DONE_SEQ=1 matched the issued GEMM |
| INT8 output | 64/64 bytes matched; zero mismatches |
| Output integrity | Golden and captured SHA-256 hashes matched |
| Routed setup slack | +7.202 ns |
| Routed hold slack | +0.007 ns |

Vivado generates the MEMORY bitstream with preloaded ACT, WGT and PARAM BRAM images. XSDB programs the FPGA, initializes the processing system and releases fabric reset. The host stages the command registers over JTAG, issues START, polls completion and reads 16 aligned 32-bit words from OUT0 after DONE. The captured 64-byte tile is compared against the independent INT8 golden reference. See [hardware setup and build instructions](hw/README.md) and the [physical board evidence directory](evidence/vivado/board-prototype/live-gemm/).

The initial physical image stalled while waiting for ACT0. Diagnostic tracing identified invalid activation addressing and subsequently an out-of-range OUT0 write address. The fixes registered activation row/block addresses, separated writeback address additions from the DSP multiplier and checked the full AXI address before local decode. A corrected physical run and repeat run produced the matching output. SOFT_RESET recovered the stalled controller.

These results establish functional feasibility for one fixed resident GEMM, not production throughput or full-model inference.

## Implemented M2 architecture

```mermaid
flowchart TD
    HOST["Host PC / Tcl / XSDB"] <-->|"USB / JTAG"| AXI["AXI4-Lite bridge"]
    AXI <-->|"Registers and status"| CTRL["Command control"]
    CTRL -->|"START"| GEMM["8x8 GEMM core"]
    BRAM["Preloaded ACT/WGT/PARAM BRAM"] --> BUF["Native staging buffers / adapters"]
    BUF --> GEMM
    BUF -->|"Quantization parameters"| RQ["Requantization / clamp"]
    GEMM -->|"INT32 results and tags"| RQ
    RQ -->|"INT8 results"| WR["Result writer / output buffer"]
    WR -->|"Byte-strobed writes"| OUT["OUT0 BRAM"]
    WR -->|"Final accepted write"| CTRL
    OUT -->|"Read-only output window"| AXI
```

Internal bank ports exchange aligned 128-bit words using ready/valid. The writer commits INT8 results with byte strobes, and command retirement follows successful final writeback. The host observes status and pass/fail feedback through the Tcl console. The RISC-V runtime and DMA are not part of this demonstrated configuration.

## Pre-alpha verification results

The runtime-integrity build passes the connected regression, RTL fault/
recovery tests, compute/operator regressions and FPGA block synthesis. The
earlier [merged-build sweep](evidence/questa/final-prealpha/results.json) records
the standalone golden matrix on the unchanged native buffers and compute RTL.

| Check | Verified result |
|---|---|
| MAC PE and compute | 65,536 signed products, 168 fixtures across four array sizes, and 12 reset/restart scenarios passed. |
| Connected pipeline | T1–T16 passed: 1,162 buffered checks and 875 direct-reference checks, with 36 independent INT8 comparisons per configuration and identical output bytes. |
| Memory and operators | All four standalone buffer benches, 36 buffer/operator golden runs and three supplemental INT32 GEMM fixtures passed. |
| Adapter and error handling | 5,797 adapter checks, including 512 single-bit cases; 14 runtime fault/recovery pairs; 43 single-column checks; fault tests also pass with simulation-only RTL assertions removed. |
| Reproducibility | Regenerated fixtures matched the committed data; all recorded buffered/direct cycle counts were reproduced. |
| FPGA block synthesis | Vivado 2025.2 synthesized the protected NPU for `xczu3eg-sbva484-1-e`: 15,981 LUTs, 15,322 flip-flops, 16 DSPs and estimated internal setup slack of +1.243 ns at a 10 ns constraint. |

See [test coverage and commands](tests/README.md#verified-pre-alpha-results), the
[runtime-integrity validation record](evidence/questa/integrity/results.json) and
[execution log](evidence/questa/integration/verification.log).

## Rubric coverage and runtime integrity

The [criterion-by-criterion mapping](docs/reviews/RAVEN_PREALPHA_RUBRIC_COVERAGE.md)
connects the external interface, data store, processing, communication and integrity/
resilience criteria to the same demonstrated GEMM use case and its test evidence.

Per-byte parity protects the actual native staging/readback path before data is
released or output is committed. A mismatch blocks the bad transfer, reports
`ERR_UNIT` with the command sequence and bank/address, stops the datapath and halts
the command without DONE. T16 verifies soft reset, trusted reload/refill and a
fresh correct result on all seven staging ports, with and without stalls.
See the [fault model, error fields and recovery procedure](docs/interfaces/RAVEN_STAGING_INTEGRITY.md).

This detects odd-bit changes within protected bytes after local reference capture.
It does not correct data, cover all even-bit changes, authenticate inputs, or
protect backing data before capture/after commit. Previously committed output
bytes are not rolled back; the failed destination must be discarded and recomputed.

The integrated datapath has progressed from pre-alpha RTL verification to physical FPGA validation. The M2 board wrapper connects physical BRAM banks to the exposed backing-bank ports of `raven_npu_top`; the standalone NPU block synthesis results above do not include the complete board design. Routed timing and resident GEMM execution have been validated at 50 MHz.

The staging path adds substantial latency: the pre-alpha normal tile takes 786 busy cycles versus 146 on the direct path. These are simulation cycle measurements, not measured physical throughput. Optimized tile reuse, DMA, RISC-V integration, full-model execution and timing optimization remain future work. See the historical [FPGA readiness review](docs/reviews/RAVEN_BOARD_READINESS_REVIEW.md).

## Documentation and ownership

| Area | Owner | Research document |
|---|---|---|
| Compute architecture, MAC datapath, pipeline, and compute verification | Michael | [NPU compute architecture](docs/NPU_ARCHITECTURE.md) |
| Requantization, activation, pooling, element-wise Add, and operator verification | Quan | [NPU operators and datapath support](docs/NPU_Operators_Research.md); [requantization implementation](rtl/operators/README.md) |
| BRAM organization, memory interfaces, DMA, and memory verification | Taylor | [Memory-system research](docs/RAVEN_Memory_System_Research.md); [memory buffers](rtl/memory/README.md) |
| RISC-V integration, MMIO, control, and runtime | Nahjay | [RISC-V integration and runtime](docs/RISCV_Research.md) |
| Model analysis/export, tensor extraction, golden-reference generation, subsystem verification and integration testing | Jackie | [Quantized-model research](docs/Quantized_Models.md); [golden fixtures and GEMM verification](evidence/prealpha/compute/README.md) |

The research documents describe broader proposed behavior and identify implemented subsets. The [shared interface contract](docs/interfaces/RAVEN_INTERFACE_CONTRACT.md) defines the operand, DMA, mailbox, constant-format, and recovery baseline. The [project plan](docs/PROJECT_PLAN.md) holds shared acceptance goals and milestones. Production-system implementation, routed timing at the final target frequency and model-quality evidence remain to be collected; standalone simulation instructions are linked below.

Use [docs/RAVEN_Memory_System_Research.md](docs/RAVEN_Memory_System_Research.md)
for the current memory proposal and [the revised draft sections](docs/drafts/RAVEN_Design_Draft_Revised_Memory_DMA_Sections.md)
for memory/DMA draft wording. Other research copies and existing Word/PDF exports
are review snapshots; their interface and capacity descriptions may be superseded.

## Current subsystem status and integration

The [FPGA readiness review](docs/reviews/RAVEN_BOARD_READINESS_REVIEW.md) records
synthesis estimates, memory-path cycle measurements and remaining board work for
[the buffered integration in PR #4](https://github.com/michaelgirg/raven/pull/4).
Its results apply to the pinned PR revision and do not establish a working board build.

| Area | Implemented and tested | Remaining work |
|---|---|---|
| Compute — Michael | Resident INT8 GEMM microtile; integrated control, buffered operands, INT32 accumulation and physical FPGA execution; reset/backpressure/error tests; board addressing fixes | Larger workloads, convolution, K-chunk continuation and performance optimization |
| Memory — Taylor | Activation, weight, parameter and output buffers; physical BRAM bank aggregate; standalone and integrated tests; board-backed storage | DMA, dynamic operand loading, bank ownership and efficient tile reuse |
| Operators — Quan | One-lane INT32-to-INT8 requantization/clamp; per-channel PARAM delivery, rounding, saturation and integrated physical output storage | Broader operators and output throughput optimization |
| Verification and model tooling — Jackie | Model evaluation, AD01 tensor extraction, independent Python goldens, GEMM/buffer/operator verification, adapter checks and AXI GEMM readback testbench | Layer/model-level fixtures, DMA verification and expanded end-to-end regression coverage |
| Control — Nahjay | Register block, single-command FSM, AXI4-Lite bridge, integrated NPU datapath, Vivado board wrapper and board fixture regression | Command queue, bank-state interlocks, RISC-V firmware and runtime integration |

Compute's operand frontend requests 128-bit words with bank-local byte offsets.
The [memory adapters](rtl/memory/README.md#pre-alpha-pipeline-adapters) refill native
buffer slots from backing memory and gather their read results into those words.
Every output byte passes through the output buffer before its backing write is
accepted. The top applies `local_rst_no` to all adapters and inverts it for the
buffers' active-high asynchronous resets. Backing responders must use the same
reset to discard pending replies.

The operator tail uses the compute column tag to select multiplier and shift
from canonical PARAM records; output zero-point and clamp remain command fields.
Backpressure propagates through the complete path, and DONE follows the final
committed OUT0 write. The small native buffers are transient staging, while the architectural
ACT/WGT/PRM/OUT capacities are backed by synthesizable BRAM banks. The M2 board
wrapper connects those banks to the NPU backing-bank ports and exposes OUT0
readback. Physical operation has been validated for the resident GEMM at 50 MHz.

## Proposed system architecture

```mermaid
flowchart TB
    RV["RISC-V runtime"] -->|"AXI4-Lite"| CTRL["Command staging and queue"]
    CTRL --> MAC["INT8 Conv/GEMM MAC core"]
    CTRL --> OPS["Requantization and output operators"]
    RV -->|"Transfer control"| DMA["AXI DMA and stream adapter"]
    DDR["External LPDDR4"] <--> DMA
    DMA <--> SPAD["Banked BRAM scratchpad"]
    SPAD -->|"Activations and weights"| MAC
    MAC -->|"Completed INT32 results"| OPS
    MAC -->|"Non-final INT32 partial sums"| SPAD
    SPAD -->|"Standalone operator inputs"| OPS
    OPS -->|"INT8 results"| SPAD
```

The proposed compute core is a parameterized output-stationary array. Dense Conv2D maps onto the GEMM datapath through a window frontend; firmware schedules bank-fitting tiles and K-dimension chunks. Partial sums remain INT32 until the reduction finishes, with bias applied once. The proposed final K-chunk path reads an explicitly identified partial-sum context and writes INT8 results to a separate destination bank.

The RISC-V runs the layer schedule, programs transfers, and executes software fallback kernels. The ARM Cortex-A53 is assigned board boot and file staging in the baseline. Depthwise hardware remains an open decision; fallback time and transfers must be included in end-to-end results.

### Control and memory interfaces

The current register and command proposal is in [RISC-V research §§6–7](docs/RISCV_Research.md). It replaces the original `PARAM_DIM` and `ADDR_IN`/`ADDR_WEIGHT`/`ADDR_OUT` sketch. NPU commands use scratchpad bank/offset references; DDR addresses belong to the DMA interface.

Three blocks have separate responsibilities:

- **NPU control:** staging registers, a proposed four-entry command queue, operation fields, completion/error status, and performance counters.
- **AMD AXI DMA:** vendor MM2S/S2MM registers for DDR-to-stream and stream-to-DDR transfers.
- **RAVEN stream adapter:** proposed fill/drain registers, scratchpad selection, byte counts, and bank ownership.

GEMM A stays row-major: two local 8×16-byte buffers turn sequential 128-bit row reads into eight activation lanes. The proposed Conv path adds a bounds-checked window gatherer; it is not part of the current compute RTL.

Input ping-pong banks allow filling a FREE bank while another is in use. A received DMA packet stays DMA_FILLING until firmware checks successful MM2S completion and explicitly commits the bank to READY. Exact byte lengths and final byte masks support short model tensors. Typed READY/FULL rules govern source consumption; retained tensors and unfinished partial sums cannot be overwritten. A drained output bank is released after successful DMA and adapter completion. See the [memory proposal](docs/RAVEN_Memory_System_Research.md) for capacity, bandwidth, and ownership details.

## Compute implementation and tests

The demonstrated use case is **8×16 signed INT8 activations × 16×8 signed INT8
weights + bias → 8×8 signed INT32 results**. The implementation includes the MAC
datapath/array, pipeline, operand frontend, controller and compute verification.

| Design file | What it does |
|---|---|
| [raven_mac_pe.sv](rtl/compute/raven_mac_pe.sv) | Saves a signed INT8 product, adds it to an INT32 seeded sum, handles valid bubbles and detects signed overflow |
| [raven_mac_array.sv](rtl/compute/raven_mac_array.sv) | Connects the PEs into an output-stationary array with row/column broadcasts and masks |
| [raven_gemm_frontend.sv](rtl/compute/raven_gemm_frontend.sv) | Reads row-major A and packed B, buffers their words and pairs operands at the same K position |
| [raven_gemm_core.sv](rtl/compute/raven_gemm_core.sv) | Checks and saves a command, reads corrected bias, sequences the reduction and drains tagged INT32 outputs |

```mermaid
flowchart LR
    DRIVER["TB command driver"] --> CORE["GEMM controller"]
    MEMORY["TB A / B memories"] --> FRONT["Operand frontend"]
    PARAM["TB PARAM memory"] --> CORE
    CORE --> FRONT
    FRONT --> ARRAY["MAC array and pipelined PEs"]
    ARRAY --> CORE
    CORE --> CHECK["TB result consumer / independent scoreboard"]
```

The design top is `raven_gemm_core`. Default ROWS=COLS=8; each physical dimension
supports 1..8. A command is accepted on `cmd_valid_i && cmd_ready_o` and saves M,
N, K, A row pitch and A/B/PARAM starting offsets. M and N must fit the physical
array. There is one command in flight and one complete resident K reduction.

Three separate 128-bit memory request/response interfaces use valid/ready,
16-byte-aligned bank-local byte offsets (24 bits by default) and one outstanding
request per port. Hold a request address stable until it is accepted. The
responder must hold response valid/data until response-ready is asserted;
an early response cannot be a one-clock pulse that disappears before acceptance.
Transfers occur on a rising clock edge with both valid and ready high.
Responses are ordered, with no transaction IDs or memory-error sideband.
Default ACT/WGT/PARAM capacities are 16 KiB / 16 KiB / 4 KiB. A rows have a
16-byte-aligned pitch at least round_up(K,16). B always has eight physical
column lanes per K position. Each PARAM channel record is 16 bytes; compute
reads its signed corrected bias from bytes 0..3. All rounded physical reads
must fit their selected bank. Logical K padding is not accumulated.

The output is one signed INT32 valid/ready lane with row, column, logical
index `row*N+column` and last marker. Data and tags stay fixed during a stall.
Corrected bias is applied once:
`original_bias[j] - input_zero_point * sum(B[k,j])`. The Python reference
independently computes `original_bias[j] + sum((A[i,k]-input_zero_point)*B[k,j])`
with wide integers.

### Run the compute tests

Requires Python 3.9+ and a working Questa installation/license. Add your
simulator's executable directory to PATH, set QUESTA_BIN locally, or use
`--questa-bin "<your-questa-bin-directory>"`. No script assumes a personal
checkout or installation path. TensorFlow, NumPy, Make and a C++ toolchain are
not needed for these synthetic Questa tests.

```sh
python tests/rtl/compute/run_questa.py
python tests/rtl/compute/run_questa.py --demo-only
```

The runner finds the checkout from its own location. Generated fixtures,
libraries, transcripts and waveforms go into a fresh directory under
`build/tests/compute/questa/`; `latest.json` points to the report using a path
relative to its directory. A relative `--build` override is resolved from the
caller's working directory.

For the GUI, change to the generated run directory printed by the runner and
enter `do view_demo.do`. The demo prints the checked matrix and captures VCD/WLF
waveforms. The two testbenches and `sim_read_memory.sv` are under
`tests/rtl/compute/`; `generate_vectors.py` creates the independent fixtures,
and `run_questa.py` / `run_batch.do` enforce the run and failure checks.

Validation used **Questa Intel Starter FPGA Edition-64 2021.2**
with immediate and concurrent assertions enabled. The PE passed 65,536 signed
operand products plus seeded bubbles, both overflow directions, sticky overflow,
reinitialization and in-flight reset checks.
Each of 8×8, 4×4, 2×4 and 1×1 passed 42 fixtures and three reset/restart phases:
**168 fixtures and 12 reset/restart scenarios total**. The short demo checked
all 64 outputs. Separate intentional-failure checks confirmed assertion
execution and rejection of incomplete fixture manifests.

See the [combined execution log](evidence/questa/verification.log),
[source-hash/result report](evidence/questa/results.json),
[waveform preview](evidence/questa/demo_waveform.svg) and
[experiments, failures and difficulties](evidence/questa/experiments/README.md).
The experiment record links the actual failed attempts and their fixes.

### Known bugs, limitations and integration boundaries

No failing case remains in the executed supported suite. The testbench's
Questa declaration-initialization, fixture-name and incomplete-manifest issues
were fixed and are documented in the experiment record. The suite is not an
exhaustive proof of every possible sequence.

- One physical microtile per command, full resident K only and one result lane.
  Conv gathering, larger-tile traversal, saved-PSUM/K-chunk continuation,
  transpose/BLAS modes and four-lane output remain future work.
- The arithmetic uses raw signed INT8 operands, symmetric weights and corrected
  INT32 seeds. Any intermediate signed INT32 overflow rejects the tile after its
  reduction, without successful result beats. Export must validate seed/range
  compatibility. Codes: 0x00 success, 0x02 dimension/pitch, 0x03 alignment/span,
  0x08 accumulation overflow.
- Reset is synchronous active-low. Compute and memory responders must reset/flush
  together. Stale replies after an independent reset are unsupported.
- The core has no autonomous timeout/abort recovery. Missing memory responses or
  a permanently blocked consumer can stall it indefinitely. Simulation watchdogs
  do not implement an on-chip supervisor.
- `compute_done` follows the last product's commitment, including a reduction
  rejected for overflow. `result_done` follows INT32 acceptance or rejection.
  System retirement still requires actual downstream storage and successful
  bank transitions.
- Standalone compute tests use simulated command drivers, memory responders and scoreboards. The integrated M2 board prototype uses physical BRAM-backed storage and host-driven AXI4-Lite control.
- The standalone test results above are simulation evidence; the 10 ns simulation clock is stimulus. Integrated physical GEMM execution and routed timing have separately been validated at 50 MHz. Broader workloads, production-frequency timing closure and full-model inference remain outstanding.

## Control pre-alpha and integration

The pre-alpha control block accepts one command at a time over a small register bus,
validates it, launches it on the compute core and reports completion only after the INT8
results are stored. The pre-alpha simulation top connects control, Michael's GEMM core,
Quan's requantization/clamp block and an INT8 result writer. A testbench command driver
stands in for the RISC-V. The M2 board wrapper adds the AXI4-Lite bridge and physical BRAM backing to this integrated datapath. The original design decisions are in the
[control plan](docs/plans/nahjay_control_integration_prealpha.md).

| Design file | What it does |
|---|---|
| [raven_ctrl_pkg.sv](rtl/control/raven_ctrl_pkg.sv) | Register offsets, opcodes, flags, bank IDs, error codes and FSM state codes |
| [raven_ctrl_regs.sv](rtl/control/raven_ctrl_regs.sv) | Register bus with the [§6.2](docs/RISCV_Research.md) offsets: staging, RO/W1S/W1C behavior and the IRQ line |
| [raven_ctrl.sv](rtl/control/raven_ctrl.sv) | Snapshots staging on START, validates, issues one core command, retires, and keeps errors, sequence numbers and counters |
| [raven_requant.sv](rtl/top/raven_requant.sv) | Loads per-channel multiplier/shift PARAM records through a second PRM read port and feeds [raven_requantize_clamp](rtl/operators/raven_requantize_clamp.sv) |
| [raven_result_writer.sv](rtl/top/raven_result_writer.sv) | Turns INT8 results into byte-strobed OUT0 writes at `dst + row*pitch + col`, and reports when the last byte is stored |
| [raven_read_buffer_adapter.sv](rtl/memory/raven_read_buffer_adapter.sv) | Stages 128-bit ACT/WGT/PRM reads through their native buffers, preserving backing addresses and PARAM record layout |
| [raven_output_buffer_adapter.sv](rtl/memory/raven_output_buffer_adapter.sv) | Stages strobed bytes through the output buffer; acknowledges only when backing storage accepts the write |
| [raven_npu_top.sv](rtl/top/raven_npu_top.sv) | Connects the blocks and native buffers, routes A to ACT0/ACT1 and B to WGT0/WGT1, and exposes backing-bank ports |

```mermaid
flowchart LR
    DRV["TB command driver (RISC-V stand-in)"] -->|"register bus"| REGS["Register block"]
    REGS <--> CTRL["Control FSM"]
    CTRL -->|"one command"| CORE["GEMM core"]
    ACT["TB ACT0 / ACT1 backing"] --> AB["Adapters + activationBuffer"] --> CORE
    WGT["TB WGT0 / WGT1 backing"] --> WB["Adapters + weightBuffer"] --> CORE
    PRM["TB PRM backing (two read ports)"] --> PB["Adapters + parameterBuffer"] --> CORE
    PB --> RQ
    CORE -->|"INT32"| RQ["PARAM loader + requant/clamp"]
    RQ -->|"INT8"| WR["Result writer"]
    WR --> OB["Adapter + outputBuffer"] --> OUT["TB OUT0 backing"]
    WR -->|"last byte stored"| CTRL
```

Implemented behavior:

- Opcodes `0x00 NOP` and `0x02 GEMM` (one resident tile, M and N ≤ 8, full K, flags
  `ACC_INIT|ACC_LAST|REQUANT_EN`, optional `RELU_EN` and `PER_CHANNEL`). Any other opcode
  is `ERR_ILLEGAL_OP`.
- Before launch, control checks reserved bits, flags, bank IDs and types, dimensions and the
  destination span, and reports the first failure with ERR_INFO set to the offending
  register's offset. A rejected command never reaches the core. The core's own pitch, span
  and overflow errors (0x02, 0x03, 0x08) pass through with ERR_INFO 0.
- The independent requant PARAM loader waits until the core begins its first validated
  bias read. Commands rejected during validation issue no operand or parameter reads.
- A command retires only after the core has finished without error **and** the last INT8
  byte has been accepted by OUT0. DONE_SEQ, CMD_COUNT and IRQ DONE update then.
- Any error halts the FSM. CLEAR_ERR clears the diagnostics; only SOFT_RESET returns to
  IDLE. SOFT_RESET also resets the datapath and the bank ports through `local_rst_no`.

Differences from the full [§5–§6 control design](docs/RISCV_Research.md):

- The internal register block uses a plain register bus; the M2 board wrapper exposes it through AXI4-Lite. The generated CSR remains proposed. The offsets and field layouts follow the existing register contract.
- Queue depth 1, so `STATUS.Q_FULL` is set while a command is active. FETCH and WAIT_DEP
  are never entered.
- No bank states. RELEASE flags are accepted and ignored. OUT1 is absent.
- ABORT and ZERO_LOCAL are ignored, and QUIESCENT reads as `!BUSY`.
- START while busy latches ERR_Q_OVERFLOW at once. The in-flight command still finishes
  and retires, and the FSM then halts.
- OUT0 is taken as 8 KiB, the contract's lower bound.

### Run the integration tests

```sh
python tests/rtl/integration/run_questa.py
python tests/rtl/integration/run_questa.py --tests T1,T4
```

Questa is located the same way as for the compute runner (`--questa-bin`, QUESTA_BIN or
PATH). The runner checks that immediate and concurrent assertions execute, compiles the
compute, control, memory, operator and top RTL with the integration testbench, exports fixtures
from `tests/vectors/prealpha/`, and runs the integration suite (T1–T16 in the runtime-integrity validation). It then checks every dumped INT8 result
again with `tools/goldens/compare_prealpha.py`. The default `USE_TILE_BUFFERS=1` path
uses the real native buffers. The direct-reference run also exercises the suite with
`USE_TILE_BUFFERS=0`, compares both configurations byte for byte, and exercises
adapter address reuse, held responses, all output byte lanes, sparse/full strobes
and reset cancellation. Output goes to a fresh directory under
`build/tests/integration/questa/`. `--no-sva-guard` runs on a simulator without
concurrent assertions (for example ModelSim Intel FPGA Edition) and marks the report
`"sva_checked": false`. Such a run is not acceptance evidence.

The tests are T1 reset values, T2 register access, T3 NOP, T4 the six valid fixtures and
a zero-extended K=33 case at the ends of all four bank allocations back
to back, T5 shared multiplier/shift, T6 padded output pitch, T7 bank routing, T8 random
memory and write stalls on every valid case, T9 zero K, T10 ten control-detected errors,
T11 core-detected errors including PARAM alignment/span, T12 START while busy,
T13 halted behavior, T14 hardware and soft reset during RUN and DRAIN, T15 staging
rewrites, and T16 native-staging corruption followed by runtime error reporting,
halt, reset/reload and a successful restart. Every valid result is
compared byte for byte, and every other OUT0 byte must still hold its 0xA5 guard value.

**Verification status:** T1–T16 pass with Questa Intel Starter FPGA Edition-64 2021.2
and both assertion guards enabled: **79 PASS records and 1,162 checks in the buffered
configuration; 65 PASS records and 875 checks in the direct reference; 36 independent
INT8 comparisons each**. Direct T16 replays the recovery GEMMs without claiming parity.
The runner also passes 5,797 adapter checks, `COLS=1` reset/NOP operation (43 checks)
and T16 with `SYNTHESIS` defined (442 checks, 14 matching recovery dumps). The latter
removes simulation-only RTL properties while retaining hardware detection.
See the [source-hash/result report](evidence/questa/integration/results.json),
[combined execution log](evidence/questa/integration/verification.log) and
[validation fixes](docs/plans/nahjay_control_integration_prealpha.md#licensed-questa-validation).

### Control limitations

- Only one command can be active at a time. The proposed multi-entry command queue and bank-state interlocks remain unimplemented.
- The M2 board wrapper exposes the NPU register block through AXI4-Lite. Generated CSR integration, RISC-V firmware and runtime remain future work.
- ABORT/ZERO_LOCAL, multi-tile execution, K-chunk continuation and DMA are not implemented.
- Native buffers stage individual transactions but do not provide optimized tile prefetching or reuse.
- The core has no autonomous timeout, so a memory that never responds hangs the command until SOFT_RESET.
- Control does not range-check Q_SHIFT or Q_MULT. Values outside the TFLM range (`-31 ≤ shift ≤ 30`, multiplier ≥ 0) are caught only by a simulation assertion in `raven_requant`.
- The physical prototype is validated at 50 MHz with preloaded operands. Dynamic loading, broader workloads and timing closure at the final target require further testing.

The original pre-alpha scope and limitations are recorded in the [control plan](docs/plans/nahjay_control_integration_prealpha.md#9-out-of-scope-document-as-known-limitations).

## Initial design targets

| Parameter | Proposed target |
|---|---|
| FPGA platform | Ultra96-V2, Zynq UltraScale+ MPSoC ZU3EG |
| Control processor | RISC-V soft processor; MicroBlaze V proposed, pending integration review |
| Initial compute array | 8×8, or 64 scalar MACs; larger configurations evaluated later |
| Numerical formats | Signed INT8 activations/weights; architectural INT32 accumulation with validated ranges |
| Clock and timing | At least 100 MHz; non-negative routed timing slack (M2 demonstrated 50 MHz) |
| Result interface | One lane for functional bring-up; four lanes as an evaluation configuration; target II=1 |
| Control interface | 32-bit MMIO over AXI4-Lite |
| DMA path | Proposed 128-bit memory-mapped and stream paths at nominal 100 MHz, subject to connectivity and timing |
| Base logical scratchpad allocation | 74–88 KiB |
| Additional parameter/output storage | +4 KiB PRM; optional +8–16 KiB OUT1; total 86–108 KiB with both |
| FPGA resource use | Original planning target below approximately 80%; verify each resource in synthesis/implementation |
| Operator/model goals | Six NPU operators and three selected models, subject to team acceptance decisions |

At 100 MHz and full occupancy, 64 MACs yield a theoretical ceiling of **6.4 GMAC/s**, or **12.8 GOPS** when multiplication and addition count separately. A 128-bit interface at that clock has an ideal payload ceiling of **1.6 GB/s per direction**. Neither figure establishes achieved performance. Utilization, pipeline/drain overhead, local-memory ports, DMA, and fallback work all affect results.

Scratchpad figures are logical allocations, not measured physical BRAM use; the parameter bank and OUT1 are additions to the base budget. See [compute estimates](docs/NPU_ARCHITECTURE.md) and [memory estimates](docs/RAVEN_Memory_System_Research.md) for assumptions.

## Proposed operator set

| Opcode | Operation | Planned role |
|---|---|---|
| `0x01` | Conv2D | Dense and pointwise convolution using the shared compute core |
| `0x02` | GEMM | Matrix multiplication and fully connected layers |
| `0x03` | ReLU | Standalone activation; also fused after final requantization |
| `0x04` | Pooling | Average pool first; max pool as an extension |
| `0x05` | Requantization | INT32-to-INT8 scaling/clamping, standalone or fused after a completed reduction |
| `0x06` | Element-wise Add (EWADD) | Quantized residual addition with input/output rescaling |
| `0x07` | Depthwise Conv | Reserved; hardware mapping undecided, initial RISC-V fallback |

The six-operator goal covers `0x01`–`0x06`; the reserved depthwise opcode does not count as implemented support. Pooling and EWADD follow the initial FC/Conv bring-up. Softmax and metadata operations such as reshape belong to the runtime plan.

Exact arithmetic and field definitions are in the [operator proposal](docs/NPU_Operators_Research.md) and [control proposal](docs/RISCV_Research.md), including the proposed pinned TFLM integer reference, EWADD pre-shift, and widened POOL stride fields.

## Candidate models

| Model | Application | Proposed use |
|---|---|---|
| Deep Autoencoder (AD01) | Audio anomaly detection | First integration candidate: fully connected layers, requantization, and fused ReLU |
| DS-CNN | Keyword spotting | Candidate after AD01; requires depthwise execution and average pooling |
| MobileNetV1 0.25x | Visual wake-word person detection | Third candidate; depthwise fallback and feature-map tiling need measurement |
| ResNet-8 | Image classification | Alternative/extension requiring residual Add |
| Streaming DS-CNN | Streaming wake-word detection | Alternative/extension requiring depthwise execution |

Model files are present under [models/](models/). The [model inventory](docs/Quantized_Models.md) records source provenance, tensor shapes, operator counts, quantization, and parameter storage. The proposed first three are AD01, DS-CNN, and MobileNetV1; their inclusion here does not indicate working FPGA inference.

## Planned deployment and verification

The deployment toolchain will inspect supported graphs, retain original CPU/reference weights and bias, add separately referenced packed NPU weights/corrected-bias records, prepare integer quantization parameters, plan storage/tiling, and generate golden tensors. Tensor scale bits are preserved separately from execution multipliers. The runtime proposal starts with generated C layer tables and progresses to a validated data-driven model blob, allowing model changes without rebuilding the runtime.

Proposed driver entry points include `raven_dma_transfer()`, `raven_set_op()`, and `raven_start()`; these APIs are documented plans, not available code in this checkout.

Verification will compare integer outputs against the agreed reference at PE, tile, operator, layer, and model levels. Tests must cover edge tiles, K-chunk continuation, bias applied once, zero-points, rounding/clamping, backpressure, bank ownership, DMA integrity, and error recovery. Proposed numerical, model-quality and latency targets are in the [shared acceptance table](docs/PROJECT_PLAN.md#functional-and-model-acceptance); they still require measurement against pinned evaluation pipelines.

Benchmarks will report inference latency, useful MAC activity, input/output stalls, transfer bandwidth, FPGA resources, timing, and power where measured. Reports must include CPU fallback and data movement, and distinguish analytical ceilings from measured results.

## Development roadmap

| Phase | Intended outcome |
|---|---|
| Architecture and requirements | Review subsystem contracts, core/tool choices, operator scope, model candidates, and acceptance criteria |
| Independent subsystem development | Implement and verify compute, output operators, memory/DMA, control/runtime, and model tooling |
| Pre-alpha integration — demonstrated | Run synthetic resident GEMM workloads across integrated control, compute and memory paths |
| M2 physical FPGA prototype — demonstrated | Execute one preloaded resident GEMM on Ultra96-V2 with matching INT8 readback |
| Production integration — planned | Add dynamic operand loading, DMA, RISC-V control, bank ownership and broader workload support |
| Real-model execution | Bring up AD01, then evaluate additional models and fallback costs against golden references |
| Beta | Demonstrate the agreed core features and selected models; collect baseline measurements |
| Optimization and handoff | Improve bottlenecks, complete verification, document limits, and test reproducible setup |

Use the [project milestones and acceptance table](docs/PROJECT_PLAN.md) for shared planning and acceptance criteria.

## Planned deliverables and limitations

Planned deliverables are an Ultra96-V2 prototype, SystemVerilog RTL, RISC-V firmware/drivers, model deployment tools, verification assets, benchmark reports, and architecture/interface/build documentation. The handoff proposal includes a tagged release, tested dependency versions, known-input examples, troubleshooting notes, and reproduction by someone other than the author.

FPGA resources, memory ports/bandwidth, timing closure, unsupported operators, quantization behavior, and integration complexity constrain the design. RISC-V fallbacks prioritize correctness and can dominate latency. Final model support, accuracy, throughput, power, and maintainability must be demonstrated through implementation and documented acceptance checks.

## Repository structure

```text
raven/
├── .github/            # Future CI workflow definitions
├── configs/            # Future design, model-export, and simulation presets
├── data/               # Local raw/processed datasets; contents ignored by Git
├── docs/               # Research, decisions, interface contracts, diagrams, and guides
├── evidence/           # Simulation and physical FPGA results, verification notes and screenshots
├── rtl/                # Compute, memory, INT8 tail, control, NPU top and board interfaces
├── hw/                 # Vivado Tcl, constraints, IP configuration and board setup
├── software/           # Future firmware, runtime, drivers, HAL, and host tests
├── tools/              # Golden-fixture tools; future model export and register generation
├── tests/              # Standalone RTL tests, goldens, integration and board tests
├── benchmarks/         # Future workload definitions and measured result summaries
├── models/             # Five original candidate quantized TFLite models
├── third_party/        # Future explicitly vendored upstream dependencies
├── .gitignore
└── README.md
```

See the [full directory map and ownership guide](docs/REPOSITORY_STRUCTURE.md) for where each teammate's work belongs. Area READMEs describe current implementations and planned work; [automation notes](.github/AUTOMATION.md) cover future CI. `.gitkeep` files retain empty implementation folders in Git. The M2 board wrapper integrates physical BRAM banks for the resident GEMM. The command queue, DMA, runtime and production-system integration remain future work.

Generated products belong under the Git-ignored `build/` directory. See the compute and integration run instructions in this README and [hardware build and board setup instructions](hw/README.md).
