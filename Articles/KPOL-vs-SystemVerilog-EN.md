# KPOL and SystemVerilog: How to Describe a Rule, Implement It in Hardware, and Verify It

* **Version:** 1.4.0
* **Date:** 2026-11-20
* **WP Type:** Article
* **Author:** Mykola Martynovych Fedchyk (Mykola Fedchyk)

This material is intended for digital circuit designers, FPGA/ASIC engineers, compiler developers, and formal hardware verification engineers (Formal Verification / SVA). Its goal is to provide a rigorous comparison between the theoretical Kuzmin Machine (KM) model, its domain-specific languages **KPOL / EKPOL**, and the industrial standard for digital IC design and verification **SystemVerilog / SystemVerilog Assertions (IEEE 1800)**.

## 1. Three Events for One Counter

A counter currently shows `10`. It does not sum sensor readings; rather, it counts **accepted events**: it increments by one if the reading is valid and less than `20`. Let us feed three consecutive events:

| Incoming Input | What the VMK Executor Decides | State After Event |
|---|---|---:|
| `5` | Valid reading, `5 < 20`. Write new value (`COMMIT`). | `11` |
| `25` | Valid reading, but guard condition is false (`REJECT_GUARD`). | `11` |
| `_` | Event arrived, but no reading is present. Nothing to compare against threshold (`REJECT_FAULT`). | `11` |

The last two display outcomes are identical, yet their causes differ. This example cleanly separates three tasks: **EKPOL describes when to change the value; RTL defines how the circuit changes it; SVA verifies whether the circuit behaves as agreed.**

### The Rule: What Should Happen

*Verbatim from [`increase.ekpol`](../Engineering/sw/vmk-go/examples/increase.ekpol):*

```ekpol
module Increase;

@stdin
@stdout
concept Counter: i32 = 10 [>= 0] {
    <- Pulse(param) :: param < 20 => Counter += 1 .
}
```

`Counter` is a **concept**, i.e., a reactive memory cell: together with its value, it declares which event it reacts to. Read the last line from left to right: on write `Pulse(param)`, check `param < 20`; if yes, increment the counter by one. This yes/no check is called a **predicate**. The constraint `[>= 0]` applies not to the sensor, but to the counter itself: the new state must be non-negative. This is its **invariant**.

*Equivalent expression of the same rule using EKPOL keywords, not a separate program:*

```ekpol
on Pulse(param) when param < 20 => Counter += 1 commit;
```

This is the engineering notation of [EKPOL](../Engineering/specifications/kpol/ekpol-specification.md), not a quotation from M. Yu. Kuzmin's slides. [The same counter in the KPOL-CME-1 profile](../Engineering/hw/tests/kpol_bram_pipeline_increase.kpol) separates the invariant declaration (`Problem`) from the transition rule (`Solution`). [Compiler tests](../Engineering/sw/tests/test_ekpol_278.py) compare memory images for reference programs; [VMK tests](../Engineering/sw/vmk-go/internal/vmk/vmk_test.go) check, among others, the three decisions above. This is not an equivalence test for an arbitrary SystemVerilog module.

### Implementation: Who Permits Register Writes

*Hand-written educational circuit.* Here `pulse` means "an event arrived", and `param_valid` means "the value can be trusted". Without the first signal, the circuit could not distinguish absence of an event from an event without a reading. For brevity, the module outputs only the state, not the VMK diagnostic code.

```systemverilog
module concept_counter (
    input  logic clk, rst_n, pulse, param_valid,
    input  logic signed [31:0] param,
    output logic signed [31:0] counter
);
    localparam logic signed [31:0] MAX_I32 = 32'sh7fff_ffff;
    wire accept = pulse && param_valid && param < 32'sd20 && counter < MAX_I32;

    always_ff @(posedge clk or negedge rst_n) begin
        if (!rst_n)      counter <= 32'sd10;
        else if (accept) counter <= counter + 32'sd1;
    end

`ifdef FORMAL
    // If write is not permitted, state remains unchanged on the next clock edge.
    assert property (@(posedge clk) disable iff (!rst_n)
                     !accept |=> $stable(counter));
    assert property (@(posedge clk) disable iff (!rst_n)
                     accept |=> counter == $past(counter) + 32'sd1);
    assert property (@(posedge clk) disable iff (!rst_n) counter >= 32'sd0);
`endif
endmodule
```

Two details here alter behavior, not merely syntax. First, `param` is **signed**: a valid `−1` satisfies `param < 20`, whereas with the same bits in an unsigned register the comparison would yield "no". Second, at the maximum `Int32`, the circuit does not write the addition result because it no longer fits in a 32-bit signed integer. If `counter` were unsigned, `counter >= 0` would check nothing.

### Verification: Who Catches a Bug

In the module above, `if (accept)` controls the physical write. The `assert property` line does not control it: it states an assertion whose violation a simulator or formal tool can detect. For instance, `|=>` inspects the **next** clock edge, and `$stable(counter)` checks that the value did not change.

Why not write `assume (param < 20)` instead of a comparator? Because in formal verification `assume` restricts the set of inputs the tool considers. If we exclude `25` upfront, we will never verify that the circuit rejects it. Even a valid check "without `accept`, the register does not change" does not prove that `accept` itself is computed correctly.

## 2. Reference: What Exactly We Are Comparing

M. Yu. Kuzmin proposed the model and [author notation KPOL-AUTH](../Engineering/specifications/kpol/kpol-auth-formal-specification.md). KPOL-CME and EKPOL are engineering profiles and the project's language. For example, in Kuzmin's notation `→ • Sum = 0`, we read the **old** sum and only then reset it. The dot `•` defines the order of these actions; it does not specify how many clock cycles separate them.

| Concept | In the Rule | How It Can Be Implemented or Verified |
|---|---|---|
| Concept | Value and reactions to addressing it | Register `counter` in a simple circuit; rule memory entry in a table-driven executor |
| Write / call | `←` / `\|` in author notation | Strobe or protocol request transfer; the clock edge alone does not constitute an event |
| Read with post-action | `→ • Sum = 0` | Output previous value; tie reset enable to read completion |
| Unknown value | `_` | Value plus validity flag; this is neither `0` nor simulation `X` |
| Guard condition | `::` / `when` in EKPOL | Comparator computes action enable; SVA can verify consequences of permit or reject |
| Invariant | `[>= 0]` | Circuit must prevent illegal transitions; `assert` independently checks the property |
| Ordering / commit | Author's `•` orders actions; `commit;` in EKPOL commits rule action | Writing on an enabled clock edge is one implementation method, not the definition of `•` |
| Change subscription | `~ Cell_Delta_mV` / `on change(Cell_Delta_mV)` | Executor passes event to the next rule. `##1` in SVA describes a 1-cycle delay, not subscriber launch |

## 3. Three Examples Where the Analogy Has a Boundary

### Battery Cascade: Rejecting an Event Is Not Opening a Contactor

In the [executable BMS example](../Engineering/sw/vmk-go/examples/bms_safety_cascade.ekpol), the first rule counts voltage-delta readings in the `50..5000` mV range. A counter change activates the next rule. The chain reaches `Pack_Fault_Latch` — a counter initialized with margin `2` — and model output `Contactor_Interlock`. Let us trace the exact inputs fed by the test at the end of the file:

| Reading, mV | `Cell_Delta_mV` | `Module_Thermal_Guard` | `Pack_Fault_Latch` | `Contactor_Interlock` |
|---:|---:|---:|---:|---:|
| Initial state | 0 | 0 | 2 | 10 |
| 15 | 0 | 0 | 2 | 10 |
| 120 | 1 | 1 | 1 | 1 |
| 180 | 2 | 2 | 0 | 0 |
| 250 | 3 | 3 | 0 | 0 |

On the last row, the first two counters incremented. The third would transition from `0` to `−1`, but its invariant forbids the write. Therefore, there is no **change** to which the last concept is subscribed. Zero is held until reset or re-initialization.

*Educational SVA property for an implementation with such outputs:*

```systemverilog
assert property (@(posedge clk) disable iff (!rst_n)
                 (pack_fault_latch == 0) |-> (contactor_interlock == 0));
```

This assertion relates two states on the same clock edge. It does not say **why** the latch reached zero. If the input gate simply rejects an invalid reading, the previous state is preserved: a sensor fault by itself does not open the contactor. Such a requirement needs a separate fault-reaction rule and a separate check; the name `Interlock` does not replace them.

### AXI4-Lite: Who Promises to Keep Data Stable

On the bus, a transfer occurs on a clock edge when `VALID` and `READY` are simultaneously true for the **same channel**. Suppose the device has already asserted the read result (`RVALID`), but the receiver is not ready (`RREADY = 0`). On the next edge, the receiver must see the same response: presenting new data is premature.

*Verbatim from [testbench `axi64_props.sv`](../Engineering/validation/experiments/AXI-64/scripts/axi64_props.sv), individual lines inside post-reset checks:*

```systemverilog
if (p_arstall) assume (arvalid && araddr == p_araddr && arprot == p_arprot);
```

```systemverilog
P2_r_stable:  assert (!p_rstall || (rvalid && rdata == p_rdata && rresp == p_rresp));
```

The first line is an **environment assumption**: if an address request was stalled, the initiator holds it stable. The second is a **requirement on the module under test**: if the response was stalled, the module preserves both data and response code. `p_` denotes signals registered on the previous edge. These are two sides of a contract, not two ways to enable a register.

### Dual Memory Banks: When New Rules Become Active

In the `CFG-P-HA` core, one bank holds active rules while the other can be prepared for replacement. Switching banks mid-read of a four-word descriptor would mix the start of an old rule with the end of a new one. Thus, the replacement **request** and the **switch instant** are distinct events.

*Verbatim from [dual-bank memory RTL](../Engineering/hw/rtl/core/km_concept_bram_dual_ha.sv):*

```systemverilog
wire swap_commit_w     = (swap_pending_q || swap_req_accept) && seq_at_idle_boundary_i;
```

An accepted request may wait. In state `SYNC_IDLE`, bank selection flips on a clock edge when the sequencer reaches an inter-event boundary. Checking only that the bank bit toggled is insufficient: one must separately verify that all four words of a single event are read consistently.

[The PYNQ-Z1 experiment report](../Research/studies/fpga-gpu-symbiosis/experiments/EXP-GPU-02/report-stage1-2-cfg-p-ha.md) distinguishes formal verification on a reduced model from hardware measurements. In a bench run of **10,003 switches and 40,011 events**, zero torn reads were recorded. This is the result of a concrete run, not a proof for all possible sequences.

## 4. Why "Unknown" Is Not the Same as "No"

Consider the logical AND of two readings: the first is known false, the second is unknown. Under **Kleene's strong three-valued logic**, the result is already known: `0 AND _ = 0`. If the first were true, the answer would depend on the second: `1 AND _ = _`. In Bochvar's strict logic, unknownness propagates in both cases. The presence of literal `_` alone does not dictate which truth table a language chooses for each operation.

*Educational combinational SystemVerilog function for Kleene's boolean AND.* Each operand carries a value bit and a validity bit; when the result is invalid, its value bit is not interpreted.

```systemverilog
function automatic logic [1:0] kleene_and(
    input logic val_a, valid_a, val_b, valid_b
);
    logic known_zero, both_known;
    known_zero = (valid_a && !val_a) || (valid_b && !val_b);
    both_known = valid_a && valid_b;
    return {known_zero || both_known, val_a && val_b};
endfunction
```

An explicit `valid` bit can be transmitted and measured in a real circuit. By contrast, `X` in SystemVerilog simulation means the simulator does not know the signal level. The function above adds no pipeline register; this does not mean zero physical delay. LUT count and path delay are determined for a specific FPGA after synthesis and place-and-route.

## 5. What the Compiler Actually Emits

When a rule threshold changes, the circuit itself need not change. For supported profiles, [the image compiler](../Engineering/hw/scripts/compile_kpol_bram_image.py) encodes a rule as **data** for a pre-designed RTL executor. In these two examples, the output is a 1024-byte `CME-RAW-1` image: the counter matches [profile CME-1](../Engineering/specifications/kpol/kpol-cme-subset.md), and the cascade matches [CME-2](../Engineering/specifications/kpol/kpol-cme2-profile.md).

```mermaid
flowchart TD
    Rules["KPOL or EKPOL Rules"] --> Compiler["Image Compiler"]
    Compiler --> Image["BRAM Rule Image"]
    Image --> Core["Fixed RTL Core Reads Rules"]
    Compiler --> C["C99 Module"]
    Compiler --> Cert["Z3 Verification Certificate"]
```

The utility also provides `--emit-c99` and `--emit-z3-cert` outputs. There is no general `--emit-sv` command in this CLI that translates these programs into arbitrary RTL modules with SVA. Hence the counter module in §1 is marked as educational, not a compiler output. A certificate for rules does not prove correctness of a separate hand-written circuit.

## 6. What to Choose for Your Own Task

If you need to change a **rule** — e.g., accepting readings below `30` instead of `20` — it is easier to read and review in EKPOL. If it matters **on which clock edge** an event is accepted or **which bank** supplies a word, look to RTL. If a requirement reads **"this must never happen"**, formulate it as a verifiable property and state input assumptions. SVA support depends on the tool; writing a property alone does not prove it.

Let us return to reading `25`. A well-formed requirement does not forbid the sensor from sending it. It requires the circuit to **admit the event for evaluation and leave the counter unchanged**. This very distinction makes comparing the languages worthwhile.

## Abbreviations and Glossary

- **KPOL / EKPOL** — project rule-description languages for the Kuzmin Machine; EKPOL stands for *Ergonomic KPOL*. To write a rule and see it run: [KPOL programming guide](../Engineering/guides/kpol-programming-guide.md) or [EKPOL programming guide](../Engineering/guides/ekpol-programming-guide.md). Exact rules are in the [specification catalog](../Engineering/specifications/kpol/README.md).
- **RTL** (*Register-Transfer Level*) — description of registers, combinational logic between them, and write-enable conditions.
- **SVA** (*SystemVerilog Assertions*) — SystemVerilog constructs for specifying and verifying properties, including temporal ones.
- **BRAM** (*Block RAM*) — embedded FPGA block memory.
- **BMS** (*Battery Management System*) — traction/battery pack management system.
- **SMT** (*Satisfiability Modulo Theories*) — satisfiability checking for logical formulas with background theories such as bit-vectors; Z3 is one such solver.
- **Torn read** — a read that mixes parts of different versions of the same record.
