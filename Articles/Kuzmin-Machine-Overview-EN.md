# The Kuzmin Machine: Consolidated Scientific and Engineering Review (Concept, Visual Model, Formal Analysis, and Hardware Reconstruction)

> **Concept Author:** Mykhailo Yuvenaliiovych Kuzmin (2020–2026)  
> **Author of Formal Analysis, Visual Model, and Engineering Reconstruction:** Mykola Martynovych Fedchyk (Mykola Fedchyk, 2026)  
> **Revision Date:** 2026-12-01  
> **Document Purpose:** A consolidated scientific and engineering monograph that sequentially presents the conceptual model, the author's language, the mathematical formalization and hypothesis verification of the Kuzmin Machine (KM), as well as practical hardware-software reconstruction on microcontrollers, FPGAs, and in a heterogeneous FPGA + GPU loop.

> [!IMPORTANT]
> **Epistemological Disclaimer (Boundaries of Reconstruction):**  
> This review strictly separates **primary materials by M. Yu. Kuzmin** (DOU forum topics 2020–2023 and the November 2026 discussion, the presentation *"Primer dlya AN"*, three presentations on concepts, groups, and syntax from 13.11.2026, and written semantic clarifications from 11–15.11.2026) from **derivative engineering reconstruction by M. Fedchyk (2026)** (Near-Memory BRAM pipeline, transaction gate, many-core crossbar, GPU swarm, and `--emit-c99`). A detailed summary of evidential status and `TRL 3` readiness assessment is provided in the concluding section [§6.2](#62-trl-status-divergence-matrix-and-open-scientific-engineering-problems).

---

## Table of Contents

1. [Concept, Author's Language, and Evolution of the Kuzmin Machine (2020–2026)](#1-concept-authors-language-and-evolution-of-the-kuzmin-machine-20202026)
2. [Mathematical Theory, Formal Semantics, and Paradigm Comparison](#2-mathematical-theory-formal-semantics-and-paradigm-comparison)
3. [Author's Hypotheses and Their Scientific-Experimental Verification](#3-authors-hypotheses-and-their-scientific-experimental-verification)
4. [Execution Architecture: Target Stack VM, Software Stack, and Platform Mapping](#4-execution-architecture-target-stack-vm-software-stack-and-platform-mapping)
5. [FPGA Engineering Reconstruction, Discrete Optimization, GPU Symbiosis, and Trade-off Analysis](#5-fpga-engineering-reconstruction-discrete-optimization-gpu-symbiosis-and-trade-off-analysis)
6. [Promising Application Domains, Divergence Matrix, and Open Problems](#6-promising-application-domains-divergence-matrix-and-open-problems)
7. [Glossary, Abbreviations, and References](#7-glossary-abbreviations-and-references)
8. [Appendix A. Practical Engineering Calculations and Benchmark for PYNQ-Z1 (`XC7Z020`)](#appendix-a-practical-engineering-calculations-and-benchmark-for-pynq-z1-xc7z020)

---

## 1. Concept, Author's Language, and Evolution of the Kuzmin Machine (2020–2026)

This section is dedicated to the core idea and conceptual-linguistic model of the Kuzmin Machine (KM). It sequentially examines the departure from the classical von Neumann architecture, the anatomy of a "smart" concept, the four event sources in the A-scheme topology, the author's opcode system with live program examples, and the evolution of the concept over 2020–2026 — in order to form a coherent mental model before transitioning to mathematical formalization.

### 1.1. From the von Neumann Paradigm to Reactive Concepts

In the classical von Neumann architecture, a central processing unit sequentially fetches instructions from passive memory via a **global Program Counter ($PC$)**. In the Kuzmin Machine (KM), a global $PC$ is absent: a program is represented as a space of structured **concepts** that combine a value (including an explicit uninitialized state `_`), side-effect-free predicate conditions (**events**), and reactions (**subscriptions**). The execution order is defined not by line order in code, but by the graph of events and subscriptions — the **A-scheme (A-rhythm)**.

**Addressing, condition evaluation, and subscription execution are three logically distinct phases.** The `Go` operator addresses a concept for reading, writing, execution, or initialization. Upon addressing, event predicate conditions are evaluated; subscriptions are launched only for true conditions, while the `~` event separately records an actual change in value. On [Slide 5 of *"Primer dlya AN"*](../Research/sources/author/kuzmin-2024-example-for-AN.pdf), two calls increment a counter from 0 to 2, and a write resets it to 0; meanwhile, a read operation can also carry a subscription even if the read value did not change.

Unlike the classical model—where passive memory merely stores words and the CPU sequentially pulls instructions and data across a narrow bus—**the conceptual KM model treats memory as an active space of interacting nodes**. Control flow is decentralized here: instead of a single $PC$, local state events and a subscription graph govern execution *(hardware mapping of this model onto a commercial FPGA is examined in Section 5)*.

**Table 1.1. Conceptual correspondence between classical architecture elements and the Kuzmin Machine model:**

| Classical Architecture (von Neumann / Harvard) | Equivalent in the Kuzmin Machine Model |
| :--- | :--- |
| **Global Program Counter ($PC$)** | **Absent** (local steps inside a node) |
| **Register File ($GPR$)** | **Concept Descriptor Table** |
| **Status Flags ($Flags:\ Z, C, N, V$)** | **Concept State Flags** |
| **ALU ($ALU$)** | **Predictors (Predicate Evaluators) + Stack Units** |
| **Interrupts ($IRQ / ISR$)** | **Events and Addressing Subscriptions** |
| **Imperative Program ($ASM / C$)** | **A-Scheme (Topological Graph)** |

![Conceptual comparison between von Neumann architecture and the Kuzmin Machine model](assets/km-vs-von-neumann.jpg)

> *Fig. 1.1a. Conceptual comparison of the von Neumann architecture and the Kuzmin Machine model:* a conceptual metaphor rather than the synthesized `CFG-P` die layout (on a commercial FPGA, logic resides in the `CME` micro-engine adjacent to passive `BRAM`).

**Comparison of control and event flows:** to formalize the difference between these two approaches, the diagram below (Fig. 1.1b) contrasts two closed-loop processing models:
* **In the classical von Neumann architecture**, execution is strictly governed by the *Fetch–Decode–Execute* cycle: the `Program Counter (PC)` fetches an instruction from passive memory (`RAM/ROM`), the decoder drives the `ALU` and `GPR` registers, and all instructions and data pass through a single narrow bus.
* **In the reactive Kuzmin Machine model**, external stimuli (`I/O`, timers) enter the `Event Crossbar` and directly address concepts (`C1..C3`) that unite data, a `VALID` bit, and local predicate logic; true events trigger A-subscriptions between neighboring nodes or return cascading events back to the crossbar.

```mermaid
flowchart TD
    subgraph VonNeumann["Classical von Neumann Architecture"]
        direction TB
        PC["Program Counter (PC)"] -->|"Instruction Address"| RomRam["Passive Memory (RAM/ROM)"]
        RomRam -->|"Opcode"| Decoder["Instruction Decoder"]
        Decoder -->|"Control Signals"| ALU["ALU + GPR Registers"]
        ALU <-->|"Data Read/Write (Narrow Bus)"| RomRam
    end

    subgraph KuzminArch["Reactive Kuzmin Machine Architecture"]
        direction TB
        ExtEvents["External Physical Stimuli (I/O, Timers)"] --> EvCrossbar["Event Crossbar"]
        subgraph SmartMemory["Active Memory: Network of Smart Concepts"]
            direction LR
            C1["Concept C1<br/>[Data + VALID + Logic]"]
            C2["Concept C2<br/>[Data + VALID + Logic]"]
            C3["Concept C3<br/>[Data + VALID + Logic]"]
            C1 <-->|"A-Subscription"| C2
            C2 <-->|"A-Subscription"| C3
        end
        EvCrossbar -->|"Event Strobes"| SmartMemory
        SmartMemory -->|"Cascading Events"| EvCrossbar
    end
```

> *Fig. 1.1b. Logical block diagram of control and event flow:* left — sequential instruction fetch via `PC` and a narrow memory bus; right — routing of stimuli through the event crossbar to the concept network.

Thus, the KM replaces sequential instruction fetching with decentralized node reactions to events; next, we examine the internal anatomy of an individual concept.

---

### 1.2. Anatomy of a Concept as a "Smart Register"

In the target hardware model, an extended concept descriptor combines six components (in the current `CFG-P`, a compact 16-byte `CME-RAW-1` format is implemented — see §6.2):
1. **Data Payload (`DATA [31:0]`):** useful numeric or symbolic value.
2. **Validity Bit (`VALID`):** encodes the author's uninitialized state `_` (*Top / Unknown*), avoiding magic pseudo-constants such as `0` or `0xFFFFFFFF`.
3. **Busy Interlock Flag (`BUSY`):** signals concept capture during an active processing phase.
4. **Commit Flag (`COMMIT`):** indicator of an accepted write in this hardware scheme; not identical to the author's `•` notation.
5. **Combinational Predicate Comparators (`PRED_MASK`):** side-effect-free comparison of a new value against thresholds (`=`, `≠`, `<`, `>`, `~`).
6. **Subscribers Field (`SUBSCRIBERS`):** bitmask or indices of target lines/nodes (parametric encoding is detailed in §5.2).

![Conceptual diagram of the Concept Smart Register](assets/km-concept-smart-register.jpg)

> *Fig. 1.2a. Architectural model of a concept as a "Smart Register":* combines data storage, control flags, combinational predicate evaluation, a subscriber matrix, and a hardware commit barrier (`•`).

**Bit-field layout (conceptual model, 55 bits):** the diagram below illustrates the logical packing of the six core descriptor fields *(the compact 16-byte `CME-RAW-1` hardware format in `CFG-P` is described separately in §6.2)*.

```mermaid
packet-beta
0-31: "DATA WORD [31:0]"
32: "VALID"
33: "BUSY"
34: "COMMIT"
35-38: "PRED_MASK [3:0]"
39-54: "SUBSCRIBERS [15:0]"
```

> *Fig. 1.2b. Logical bit layout of concept fields:* the first 32-bit word holds data, while the remaining 23 bits hold status flags (`VALID`, `BUSY`, `COMMIT`), the predicate mask, and the subscriber address field.

**Internal signal path within a node:** upon addressing (write strobe `←` or read strobe `→`), control logic updates the cell state, after which the combinational comparator generates output event strobes without side effects:

```mermaid
flowchart LR
    WriteData["Input Data from Stack"] --> MUX["Input Multiplexer"]
    WriteStrobe["Write Strobe (←)"] --> CtrlLogic["Cell Control Logic"]
    ReadStrobe["Read Strobe (→)"] --> CtrlLogic
    subgraph RegisterCell["Concept Register Cell"]
        DataReg["Value Register (DATA)"]
        ValidBit["Validity Bit (VALID)"]
        BusyBit["Busy Flag (BUSY)"]
    end
    MUX --> DataReg
    CtrlLogic --> ValidBit
    CtrlLogic --> BusyBit
    DataReg --> CompEngine["Predicate Comparator (=, <, >, !=)"]
    ValidBit --> CompEngine
    CompEngine --> EvGen["Event Pulse Generator"]
    CtrlLogic --> EvGen
    EvGen --> OutEvents["Output Strobes to Event Bus"]
    DataReg --> ReadOut["Output Data to Stack"]
```

> *Fig. 1.2c. Internal flow of data and control strobes:* simultaneously with pushing data onto the stack (`ReadOut`), the comparator evaluates `DATA` and `VALID`, and the event generator emits output strobes onto the event bus.

Combining data, validity, a comparator, and a subscriber matrix within a single descriptor turns a passive cell into an autonomous node capable of initiating computation in the A-scheme graph.

---

### 1.3. Four Event Sources and A-Scheme Topology

In this **engineering scheme**, we distinguish four request sources that form the event stream in the system (this is a way to depict routing, not an exhaustive author list of events or a requirement of equal priority):

1. **Physical External Stimuli (`GPIO`, timers, sensors, ADCs):** hardware or peripheral signals from outside that trigger reactions without periodic *polling*. On a commercial FPGA (`CFG-P`), such signals pass through two-stage synchronization (`2-FF CDC`) and enter a queue as service requests.
2. **Write / Mutation Strobe (`←`, `A ← stack`):** addressing a concept to update its value. It triggers predicate evaluation over the new state and, if the new value differs from the previous one, activates the actual-change event `~` *(a repeated write of the same value is an addressing access, but not a `~` change)*.
3. **Addressing / Read Strobe (`→`, `A → stack`):** addressing to read a concept's value onto the stack. Reading may have its own pre- and post-subscriptions (e.g., to compute a fresh value before output or to log an audit/reset after reading), even when the value itself has not changed.
4. **Cascading Subscription Waves (A-Rhythm):** internal secondary requests generated by true predicates and passed through the `•` barrier. They turn a local event in one concept into a chain of reactions across other concepts.

```mermaid
flowchart TD
    Src1["1. Physical External Stimuli<br/>(GPIO, timers, sensors)"] --> Crossbar["Event Crossbar / Arbiter"]
    Src2["2. Write / Mutation Strobe (←)<br/>(A ← stack)"] --> Crossbar
    Src3["3. Addressing / Read Strobe (→)<br/>(A → stack)"] --> Crossbar
    Src4["4. Cascading Subscription Waves<br/>(A-Rhythm)"] --> Crossbar
    Crossbar --> Queue1["Core 0 Event Queue"]
    Crossbar --> Queue2["Core 1 Event Queue"]
    Crossbar --> QueueN["Core N Event Queue"]
```

> *Fig. 1.3a. Routing of the four request sources:* the `Event Crossbar / Arbiter` accepts external stimuli, access strobes, and internal cascades and distributes them into the FIFO queues of the corresponding execution units.

**A-Scheme Topology and A-Rhythm Waves.** Unlike an imperative Control Flow Graph where sequence is governed by the Program Counter $PC$, the **A-scheme** describes a static or dynamically loaded **topology of reactive links** between concepts:
* **Nodes (concepts):** store state, a validity flag, and a set of local predicates.
* **Edges (subscription lines):** connect output predicates of one concept to input strobes (`←` or `→`) of other concepts via a `Subscriber Routing Matrix`.
* **A-Rhythm waves:** when an incoming request mutates or addresses a node, true predicates produce a wavefront of new requests that enter `FIFO` queues and propagate across the node network as a reactive wave.
* **Commit Point (`•`):** a post-addressing barrier separates the base operation (read or write) from launching the post-subscription, ensuring that the next link in the cascade starts only after the current addressing completes.

![Conceptual illustration of A-scheme topology and A-rhythm waves](assets/km-a-scheme-reactive-network.jpg)

> *Fig. 1.3b. A-scheme topology, FIFO queues, and subscriber matrix:* visualization of event flow. The label *“(Clockless & Autonomous)”* reflects the absence of a global `PC`; the physical `CFG-P` implementation on FPGA is **synchronous** (`100 MHz`).

**Pressure regulator A-scheme example:** a sensor updates `P_Sensor`; exceeding a threshold activates valve `V_Release`, while an operator read (`P_Sensor →`) records the event in `Audit_Log` without any polling loop:

```mermaid
flowchart TD
    classDef sensor fill:#1f77b4,stroke:#333,stroke-width:2px,color:#fff;
    classDef smart fill:#2ca02c,stroke:#333,stroke-width:2px,color:#fff;
    classDef barrier fill:#d62728,stroke:#333,stroke-width:2px,color:#fff;
    classDef actor fill:#ff7f0e,stroke:#333,stroke-width:2px,color:#fff;

    Sensor["External ADC (Sensor)"]:::sensor -->|"Hardware Strobe"| PSensor["Concept: P_Sensor<br/>[Value, VALID]"]:::smart
    PSensor -->|"Write Strobe (←)<br/>[P_Sensor > 100 bar]"| Dot1["Big Dot •<br/>(Post-Addressing Barrier)"]:::barrier
    Dot1 -->|"Launch Subscription"| VRelease["Actor: V_Release<br/>[Emergency Vent]"]:::actor
    PSensor -->|"Read Strobe (→)"| Dot2["Big Dot •<br/>(Audit Gate)"]:::barrier
    Dot2 -->|"Write Timestamp"| LogAudit["Concept: Audit_Log<br/>[Read Logged]"]:::smart
```

> *Fig. 1.3c. Pressure regulator A-scheme example:* two independent reaction branches on a single `P_Sensor` concept (an emergency trigger when `P_Sensor > 100 bar` and an audit log upon operator read).

According to M. Yu. Kuzmin's explanation (13.11.2026), the KM language has no imperative `for`/`while` constructs. Repeated execution is possible through subscriptions, so the absence of a loop in the source text does not prove termination of the entire cascade.

Thus, the A-scheme replaces imperative polling loops with a network of event-driven transitions, which at the language level is expressed through the author's opcode system and syntactic constructs.

---

### 1.4. Opcode System, Syntax Updates (13.11.2026), and Author Reference Programs

In the internal representation of the KM virtual machine, textual constructs of the author's language are translated into **numeric operation codes (opcodes)** — compact binary identifiers of core primitives executed in a subscription's instruction stream (distinct from textual `Lexeme` tokens in source code). Below is the core opcode set based on the author's materials:

1. **Boolean type (`?`):** `0` $\to$ `!` (`True`), `1` $\to$ `¬` (`False`).
2. **Built-in data-state events (`::`):** `0` (`_`), `1` (`Null`), `2` (`Positive`), `3` (`Negative`), `4` (`Even`), `5` (`Uneven`), `6` (`~` — value change).
3. **Comparisons (`~`):** `0` (`=`), `1` (`>`), `2` (`<`) plus `?` inversion (`<>`, `<=`, `>=`).
4. **Addressing operator (`Go`):** `0` (`|` execute), `1` (`←` write from stack to cell), `2` (`→` read from cell to stack), `3` (`:` initialize).
5. **Computation operator (`Do`):** `+`, `-`, `*`, `/`, `^`, `'` (`+1`), `&`, `Or`, `¬`, `#`, `<`, `>`, `~`.
6. **System directives:** `Define`, `Convert`, `Exit`, `Processor`.

**Updates from the author's presentations of 13.11.2026:** the `#` symbol was freed from unary-minus duty; textual `Lexeme` (`Type/First/Length`) was separated from the 4-bit `Token` in memory; the `Size` field was replaced by an 8-bit component-presence mask `Def` (`0..7`, LSB on the left) and a mandatory `Class`; paired brackets form a context-free structure where `OpenBracket` and `CloseBracket` are executable entities in `Define Static`; for `Token`, subscripts/superscripts set group execution bounds `Min`/`Max` (by the "+1" rule).

**Reference Programs by M. Yu. Kuzmin:**

1. **Euclid's Algorithm (`Nod`) and Factorial:**
   ```text
   U64 Nod | @ U64 ( a_ > b -=b , b_ > a -=a ) =a
   Z = Nod(120, 6)

   U64 Factorial | @ U64 n [ 0 1 ] { Factorial = 1 Exit }
   = Factorial(n - 1) * n
   ```
   Mutual event subscriptions decrement the larger number until $a = b$; in `Factorial`, the mask `[ 0 1 ]` defines the base case.

2. **Integrating Counter (`Class Example`):**
   ```text
   Class Example
   | @ Byte Interval 1 Timer(Interval, Tick |)
   : {
       Float {
           Voltage ← @ Float x +=x
                   → Voltage = 0
           Electricity ← @ Float x +=x
                       → Electricity = 0
           Value 0 ← @ Float x +=x ~ Change |
       }
       Byte Tick 0
           = 10 Value = Voltage * Electricity / Tick^2
           ← Tick += 1
           → Tick = _0
       Void Tick | [Tick = 0 Voltage = "0p1" Electricity = "0p0"] Go Tick → 0 Go Tick ← ;
       ? Change
   }
   ```
   Illustrates auto-resetting accumulators on read (`→`). *Physico-mathematical note:* the formula $`\mathrm{Voltage}\cdot\mathrm{Electricity}/\mathrm{Tick}^2`$ computes the product of averages (power, not energy $`\Delta t \sum U_k I_k`$) and for time-varying $U(t), I(t)$ does not equal mean instantaneous power — the example illustrates a language idiom rather than a metrological algorithm.

3. **Digital Tachometer, Odometer, and Accelerometer** (reconstruction of the author's `Class Example`; see Fig. 1.4a):
   ```text
   Float {
       Distance 0 ← @ Float x 0 Distance += x • { Speed = x * 10 }
       Speed 0    ← @ Float x Accelleration =( x- Speed ) Speed =x
       Accelleration 0
   }
   Byte Tick 0
       | +=1
       → • Revolutions = Tick*600 Tick =_0
   ```
   In `Distance`, the dot follows `Distance += x`: `Speed` is updated in the post-phase. In `Tick`, the dot after `→` places RPM calculation and counter reset into post-read actions. **In the `Speed` line, there is no dot:** the difference `x - Speed` is written before `Speed = x` without an explicit phase separator.

![Reconstruction of the author's Class Example: digital tachometer, odometer, and accelerometer](assets/km-slide11-tachometer.jpg)

> *Fig. 1.4a. Reconstruction of the author's `Class Example` (tachometer, odometer, and accelerometer):* full diagram of attributes (`Tick`, `Revolutions`, `Distance`, `Speed`, `Acceleration`), external triggers (`0x128AF`, `Timer 100 ms`), the `w₁ • w₂` phase-ordering rule, anti-self-trigger suppression, and notation legend.

4. **Range Controller (`Class Control`) and Groups (`Array` / `Collection`):**
   `Float Value ~ [Up Down]` automatically reacts both to changes in the process variable `Value` and to dynamic changes in setpoints `Up`/`Down`. Square brackets `[ ]` specify selection ("OR") with `Min`/`Max` bounds, while parentheses/braces `( )`, `{ }` specify sequential/full execution ("AND").

These examples demonstrate how declarative events and post-addressing barriers `•` operate in the author's notation; next, we trace how this notation and memory model evolved since 2020.

---

### 1.5. Systematization of Concept Evolution (2020–2026)

Because the KM concept evolved over six years across a series of publications and presentations, the table below summarizes the evolution of its key mechanisms — from early DOU formulations to the November 2026 clarifications.

**Table 1.5. Evolution of the Kuzmin Machine concept across author sources (2020–2026):**

| Source / Date | Memory & Structure | Event Definition | Parallelism & Execution Model |
| :--- | :--- | :--- | :--- |
| **DOU #35914** (28.12.2021) | "Finite tape"; cells replaced by concepts. | Concept state change; separate addressing events. | Multiple heads; parallel launch of all subscriptions. Claimed "nondeterminism". |
| **DOU #38994** (09.07.2022) | Countable set of cells; state set $S$. | Finite subset of states; membership check. | Simultaneous evaluation of all concept events and parallel subscription launch. |
| **DOU #43177** (24.04.2023) | Set of current values of concept variables. | Boolean function of variables. | Value change triggers formula evaluation. Early `STM32` mockup mentioned. |
| **Presentation *"Primer dlya AN"*** (2024–2026) | Typed concepts (`_`, `Token`, `Byte`, `Int32`, `Float`). | State set $U$, events $`s_i \subseteq U`$, predicates $`w_i(U) \in \{0,1\}`$. | Stack VM: lines ($O+SR$), parameter stack $SP$, rendezvous (`Go SR2 →`), `•`, self-trigger suppression. |
| **DOU Discussion & Clarifications** (04–15.11.2026) + 3 Presentations (13.11.2026) | Presence mask `Def`, `Class`, unnamed attribute instead of `Size`, 4-bit `Token`, separate validity flag, `→` to stack / `←` from stack, `@`-parameters. | Check upon addressing; comparison and `~` change distinguished; `•` orders phases; `Min`/`Max` apply to groups. | [Kuzmin called computations parallel](../Research/sources/author/dou/dou-35914.md). Queue-full waiting and sequential fallback described; early `STM32` mockup was a C program without a VM or separate language. |

This historical retrospective establishes the starting point for rigorous mathematical formalization in the next section.

---

## 2. Mathematical Theory, Formal Semantics, and Paradigm Comparison

This section formalizes the conceptual description of the Kuzmin Machine in the language of mathematical structures and computability theory. It covers the algebraic tuple of the model, operational semantics ($\Omega$) and zeroth-order event logic, Structural Operational Semantics (SOS) rules, the constructive Turing Machine simulation sketch, and concurrency criteria (Bernstein's conditions and Brent's theorem) compared against related computing paradigms — in order to establish strict boundaries on expressive power and concurrent execution.

### 2.1. Algebraic Model, Operational Semantics ($\Omega$), and Zeroth-Order Event Logic

**Motivation and Subject of Modeling.** Because M. Yu. Kuzmin's primary materials describe the concept through intuitive diagrams, examples, and informal rules, a unified mathematical basis is needed to rigorously verify correctness, parallelism, and hardware realizability. The subject of modeling is a reactive computing system without a global Program Counter $PC$, in which computations are triggered by events over the state of addressed concepts and propagate via a subscription network.

To capture **typed memory with an explicit undefined state (`_`), a boolean success flag (`•`), overlapping predicate events, and separation of the reaction graph from the execution pool**, M. M. Fedchyk formulates an abstract algebraic model $\mathcal{M}_K$ as an eight-component tuple:

**Formula 1. Algebraic model of the Kuzmin Machine:**

$$
\mathcal{M}_K = \langle \mathcal{V}, \mathcal{T}, \Sigma, \mathcal{E}, \mathcal{D}, \mathcal{R}, \mathcal{P}, \Omega \rangle
$$

where:
* $`\mathcal{V} = \{v_0, v_1, \dots\}`$ — countable set of concepts ($`\text{¤} \in \mathcal{V}`$ — currently addressed concept);
* $`\mathcal{T}`$ — type system with admissible state domain $`U_{\tau(v)}`$, including an explicit uninitialized state $`\underline{\hspace{0.4em}} \notin U_{\mathrm{def}}`$;
* $`\Sigma : \mathcal{V} \to \bigcup_v (U_{\tau(v)} \times \{0,1\})`$ — global memory state mapping each concept to a pair $`(\mathrm{val}(v), \bullet(v))`$;
* $`\mathcal{E}`$ — events as state subsets $`s_i \subseteq U`$ with characteristic predicates $`w_i : U \to \{0,1\}`$ *(subsets may overlap: $`s_i \cap s_j \neq \emptyset`$, allowing a single change to activate multiple events)*;
* $`\mathcal{D}`$ — set of subscription lines $`O = \langle o_1, \dots, o_l \rangle`$;
* $`\mathcal{R} \subseteq \mathcal{E} \times \mathcal{D}`$ — subscription relation linking events to reactions;
* $`\mathcal{P}`$ — pool of physical or virtual execution units;
* $\Omega$ — operational semantics (formal state-transition rules of the machine).

**Operational Semantics ($\Omega$).** While the first seven components describe the *static structure* of the machine, $\Omega$ defines its *dynamics* — a transition relation of the form $`\langle \text{operation},\ \Sigma,\ \mathcal{Q} \rangle \longrightarrow \langle \Sigma',\ \mathcal{Q}' \rangle`$, where $\mathcal{Q}$ is the multiset of ready requests. Specifically, $\Omega$ governs:
* **Phase ordering ("Big Dot" `•`):** separation of the pre-subscription (before base operation), the addressing itself (`→` or `←`), and enqueueing the post-subscription into $\mathcal{Q}$;
* **Event activation timing:** evaluation of predicates $w_i$ and generation of new requests from $`\mathcal{R}(s_i)`$;
* **Rejection, interlocking, and dispatch:** behavior upon write rejection ($\Sigma'_{\bullet}(v) = 0$), self-trigger suppression (`LockCtx`), queue backpressure, and *Graceful Serial Fallback* on pool $\mathcal{P}$.

*(A derived SOS formalization of individual transition rules is given in §2.2; a complete $\Omega$ for the full author language, including concurrent write arbitration rules, remains an open problem — see §6.2).*

**Zeroth-Order Event Logic.** In the KM, condition evaluation is restricted to propositional (zeroth-order) logic without quantifiers ($\forall, \exists$) and without arbitrary multi-concept relational joins across all of memory $\mathcal{V}$:

1. **Predicate locality:** each event $s_i \in \mathcal{E}$ is defined by a characteristic predicate $`w_i(x) = 1 \iff x \in s_i`$, evaluated **without side effects** over the state of a specific addressed concept $v$ (and for the actual-change event `~`, over the previous/new value pair $`(x_{\text{prev}}, x_{\text{new}})`$).
2. **Atomic and Boolean conditions:** the base predicate alphabet consists of comparisons of $`\mathrm{val}(v)`$ against thresholds or masks (`=`, `≠`, `<`, `>`, `bitmask`), definedness checks ($`\mathrm{val}(v) \neq \text{\_}`$), and the change event `~` ($`x_{\text{new}} \neq x_{\text{prev}}`$), combinable via propositional connectives ($\land, \lor, \neg$).
3. **Memory-size independence and multi-triggering:** upon addressing $v$ (read `→`, write `←`, initialization), only that concept's predicate vector $`\mathbf{W}(v) = \langle w_1, \dots, w_m \rangle`$ is evaluated. Because $`s_i \cap s_j \neq \emptyset`$ is allowed, a single access can activate multiple subscriptions in $`\mathcal{R}`$ simultaneously. Meanwhile, rewriting the same value or reading is an access that can fire state predicates, but does not trigger `~`.
4. **Architectural rationale:** restricting logic to zeroth order enables combinational evaluation in $O(1)$ time with respect to total concept count $|\mathcal{V}|$ (without scanning memory, unlike general rule engines such as Rete) and allows packing rules into compact `BRAM` descriptors while delegating cross-concept coordination to the subscription graph $\mathcal{R}$.

---

### 2.2. Derived Structural Operational Semantics (SOS) and Boundaries of the "Big Dot" (`•`)

This subsection uses **SOS (*Structural Operational Semantics*)** — a standard formalism in programming language theory that defines execution via inference rules written as fractions (premises above the line, resulting transition of state $\Sigma$ and queue $\mathcal{Q}$ below the line). Applying SOS here unambiguously captures the phase ordering of pre-subscriptions, base addressing (`→`/`←`), and post-subscriptions relative to the "Big Dot" (`•`) barrier without natural-language ambiguity.

> According to the author's written semantic clarifications (13.11.2026), a subscription to the right of the "Big Dot" (`•`) always executes after the base addressing completes: for a read operation — after delivering the value; for a successful write — after committing the new state. On the reconstructed author example (Fig. 1.4a), `•` also acts as a boolean success flag for that base operation; meanwhile, absence of a value (uninitialized state) is denoted separately by `_`.

**Reconstruction assumptions:** $`\mathcal{Q}`$ is a multiset of ready requests, not an execution schedule. For a single access to $v$, the scheme models success via bit $`\Sigma_{\bullet}(v)`$ and places the post-action into $`\mathcal{Q}`$. In the rule below, $`S_v`$ covers other write events with predicates over the new value; for the change event `~`, previous and new values must be compared. This scheme does not define the complete semantics of the author's language.

1. **Write with pre- and post-subscription** ($`\text{Go}\; v \leftarrow x`$ under $`w_1 \mathbin{\bullet} w_2`$, $`\Sigma'_{\bullet}(v)=1`$):

**Formula 2. SOS transition rule for write with pre- and post-subscription:**

$$
\frac{
\left\langle w_1,\ \Sigma\left[v \mapsto \left(\Sigma_{\mathrm{val}}(v), 1\right)\right],\ x \right\rangle
\Downarrow
\left\langle \Sigma', x' \right\rangle
\quad
\Sigma'_{\bullet}(v)=1
\quad
\Sigma''=\Sigma'\left[v \mapsto \left(x', 1\right)\right]
}{
\left\langle
  \text{Go}\; v \leftarrow x,\ \Sigma,\ \mathcal{Q}
\right\rangle
\longrightarrow
\left\langle
  \Sigma'',\
  \mathcal{Q}
  \uplus
  \{w_2\}
  \uplus
  \biguplus_{\substack{
    s_i \in S_v\\
    w_i\left(\Sigma''_{\mathrm{val}}(v)\right)=1
  }}
  \mathcal{R}(s_i)
\right\rangle
}
$$

where:
* $`\text{Go}\; v \leftarrow x`$ — operation writing value $x$ to concept $v$ with phases $`w_1 \mathbin{\bullet} w_2`$;
* $w_1, w_2$ — pre-subscription (before write) and post-subscription (after commit);
* $`\Sigma, \Sigma', \Sigma''`$ — memory states before pre-subscription, after pre-subscription, and after writing $x'$;
* $`\Sigma_{\mathrm{val}}(v), \Sigma'_{\bullet}(v)`$ — current value of concept $v$ and boolean success bit `•` (for a successful write, $`\Sigma'_{\bullet}(v)=1`$);
* $`\mathcal{Q}`$ — multiset of ready requests ($\uplus$ denotes multiset union);
* $S_v$ — set of other write events of concept $v$ with predicates $w_i$ and associated subscriptions $`\mathcal{R}(s_i)`$.

2. **Write rejection by pre-subscription ($`\Sigma'_{\bullet}(v) = 0`$):** the scheme neither performs the target write $x'$ nor enqueues its post-actions. This does not imply rollback of side effects already performed by $`w_1`$.
3. **Read with pre- and post-subscription ($`\text{Go } v \to`$):** pre-subscription $`w_1`$ may update the value before reading, the value is pushed onto stack $SR$, and $`w_2`$ is placed into $`\mathcal{Q}`$ after the read.
4. **Self-trigger suppression:** addressing $`v \in \mathrm{LockCtx}(L)`$ from line $L$ performs the base operation without generating new events from $`S_v`$ *(a full consistency trace with iterative `Nod` requires formalizing the exact release instant of `Busy` in `A • B`)*.

**Ordering does not equal atomicity.** Suppose a read returns 7 and enqueues a reset to 0. Before the reset executes, a second reader may also observe 7. Guaranteeing results `7` then `0` requires a separate mutual-exclusion or indivisible-step rule. Neither `•` phase ordering nor a proof for an isolated hardware gate provides such a rule.

---

### 2.3. Constructive Sketch of Turing Machine Simulation and Relationship to NTM

To demonstrate the computational universality of the Kuzmin Machine, M. Yu. Kuzmin proposed encoding the infinite tape of a Turing Machine (TM) as a linear chain of homogeneous concepts of class `MT`. Instead of a separate central controller scanning the tape, each cell independently stores its current symbol (`A`: working symbol `0`, `1`, or the blank tape symbol `□`) and a head-presence/state marker (`Q`: current state such as `q₀`, `q_H`, or `_` indicating absence of the head in this cell), while the TM transition table becomes local events and subscriptions between adjacent concepts (Fig. 2.3a).

![Reconstructed diagram of the author's Turing Machine sketch (Slide 14)](assets/km-turing-tape-sketch.jpg)

> *Fig. 2.3a. Reconstructed diagram of the author's Turing Machine sketch ([Slide 14 of *"Primer dlya AN"*](../Research/sources/author/kuzmin-2024-example-for-AN.pdf)):* comparison of the initial configuration (1), the literal transition from Slide 14 producing two active heads (2), and the reconstructed step with explicit cleanup `¤.Q ← _` (3).

In the simplified notation of the author's sketch ([Slide 14 of *"Primer dlya AN"*](../Research/sources/author/kuzmin-2024-example-for-AN.pdf)), tape cell $`k \in \mathbb{Z}`$ corresponds to concept $`\mathrm{C}_{k}`$ of class `MT`: $`\mathrm{C}_{k}.\mathrm{A} \in A`$ is the symbol, and $`\mathrm{C}_{k}.\mathrm{Q} \in Q \cup \{\text{\_}\}`$ is the head state or absence marker. For condition $`s_{ij} \iff \left(\mathrm{C}.\mathrm{A}=a_i\right)\land\left(\mathrm{C}.\mathrm{Q}=q_j\right)`$ and transition $`\delta(q_j,a_i)=(q',a',d)`$, the subscription writes two actions:

**Formula 3. Turing Machine step subscription (Slide 14):**

$$
w_{ij}=s_{ij}\left(
  \text{Go}\; \mathrm{C}.A\leftarrow a'
  \quad
  \text{Do}\; (\mathrm{C}+d).Q\leftarrow q'
\right)
$$

where:
* $w_{ij}$ — subscription implementing the transition for pair $(a_i, q_j)$;
* $s_{ij}$ — activation event under $`(\mathrm{C}.\mathrm{A}=a_i)\land(\mathrm{C}.\mathrm{Q}=q_j)`$;
* $\mathrm{C}.\mathrm{A}, \mathrm{C}.\mathrm{Q}$ — attributes of the current concept (tape symbol and head state);
* $a', q'$ — new tape symbol and new head state from $\delta(q_j,a_i)=(q',a',d)$;
* $d \in \{-1, 0, +1\}$ — head shift along the concept chain ($\mathrm{C}+d$).

**Single-step check.** For `δ(q₀,0) = (qH,1,R)`, initial cells `(0,q₀), (□,_)` must become `(1,_), (□,qH)`, where `□` is the blank tape symbol. Instead, the literal formula yields `(1,q₀), (□,qH)`: the old marker remains, so there are now two heads. [The manual trace](../Research/studies/turing-construction/report.md) refutes this specific encoding, not the possibility of simulating a TM on the KM. The diagram below shows where cleanup was added **in the reconstruction**, rather than on the author's slide.

```mermaid
sequenceDiagram
    autonumber
    participant CellLeft as Concept ¤-1
    participant CellCurr as Concept ¤ (A=a_i, Q=q_j)
    participant CellRight as Concept ¤+1

    CellCurr->>CellCurr: Parallel event check -> s_ij true
    CellCurr->>CellCurr: Go ¤.A ← a' and clear ¤.Q ← _ (reconstruction addition)
    alt d = +1
        CellCurr->>CellRight: Go (¤+1).Q ← q'
    else d = -1
        CellCurr->>CellLeft: Go (¤-1).Q ← q'
    else d = 0
        CellCurr->>CellCurr: Go ¤.Q ← q'
    end
```

> *Fig. 2.3b. Sequence of a single Turing Machine simulation step:* reconstruction with mandatory clearing of the old head marker (`¤.Q ← _`) before transferring state `q'`.

**Boundary of the conclusion:** even with cleanup, a logical step protocol is required: intermediate writes must not trigger spurious transitions, a completed step must trigger the next one exactly once, and a terminal state must halt simulation. A rule for $d=0$ and an unboundedly extensible abstract tape are also needed. These are proof conditions, not properties of the finite prototype.

**Why parallel subscriptions do not implement NTM semantics.** A Nondeterministic Turing Machine (NTM) accepts an input if at least one accepting branch exists; this is a mathematical acceptance criterion, not a requirement to physically execute all branches. In the KM, a true event launches **all** its subscriptions, which observe **shared state**. This resembles PRAM, yet without a contract for concurrent reads and writes it does not define a specific PRAM model. Two subscriptions can write different values to the same address.

```mermaid
flowchart TD
    subgraph Classic_NTM ["Classical NTM (Mathematical Choice)"]
        C0["Configuration C0"] --> B1["Branch 1 (Own tape copy)"] --> Rej["Reject"]
        C0 --> B2["Branch 2 (Own tape copy)"] --> Acc["Accept (1 branch suffices)"]
    end
    subgraph Kuzmin_Exec ["Kuzmin Machine (Parallel Fan-out)"]
        K0["Concept ¤ in state S"] --> Act["Event true: launch ALL subscriptions"]
        Act --> S1["Subscription 1 (SR1)"] --> Sh["Shared Concept Memory (potential write conflict)"]
        Act --> S2["Subscription 2 (SR2)"] --> Sh
    end
```

> *Fig. 2.3c. Comparison of classical NTM acceptance vs. KM parallel branching:* isolated choice branches in an NTM versus shared concept state and potential write collisions in the KM.

Thus, for both TM simulation and parallel subscription launch, resolving shared-write coordination and access conflicts is decisive, leading directly to concurrency theory.

---

### 2.4. Concurrency Theory and Comparison with Known Paradigms

For confluent simultaneous execution of two subscription lines $`L_1 \parallel L_2`$, **Bernstein's independence conditions (1966)** — absence of `WAR`, `RAW`, and `WAW` hazards — are sufficient:

**Formula 4. Bernstein's independence conditions:**

$$
\mathcal{R}_{\mathrm{read}}(L_1) \cap \mathcal{W}_{\mathrm{write}}(L_2) = \emptyset, \quad
\mathcal{W}_{\mathrm{write}}(L_1) \cap \mathcal{R}_{\mathrm{read}}(L_2) = \emptyset, \quad
\mathcal{W}_{\mathrm{write}}(L_1) \cap \mathcal{W}_{\mathrm{write}}(L_2) = \emptyset
$$

where:
* $L_1, L_2$ — two concurrent subscription lines executing simultaneously;
* $`\mathcal{R}_{\mathrm{read}}(L_k)`$ — set of concepts that line $L_k$ only reads;
* $`\mathcal{W}_{\mathrm{write}}(L_k)`$ — set of concepts to which line $L_k$ writes (empty intersections guarantee absence of `WAR`, `RAW`, and `WAW` conflicts).

Whereas Bernstein's conditions (Formula 4) determine the *correctness* of parallel execution, **Brent's theorem (1974)** determines its *efficiency* — the practical limit of fine-grained parallelism (e.g., splitting expressions via `Go SR2 →`, see also `Fig. 5.6a`):

**Formula 5. Parallel execution time bound by Brent's theorem (with dispatch overhead):**

$$
T_p \le \frac{W - D}{p} + D + \tau_{\text{sync}}
$$

where:
* $T_p$ — execution time of the operation graph on $p$ cores;
* $W$ — total work (number of elementary operations/steps);
* $D$ — critical path length (longest sequential dependency chain);
* $p$ — number of physical or virtual cores utilized;
* $`\tau_{\text{sync}}`$ — overhead for subscription launch, queuing, and rendezvous synchronization (when $W$ is small relative to $`\tau_{\text{sync}}`$, parallelization loses benefit and *Graceful Serial Fallback* is preferable).

**Table 2.4. Comparison of the Kuzmin Machine with classical computing paradigms:**

| Model / Architecture | Common Features with the Kuzmin Machine | Key Differences |
| :--- | :--- | :--- |
| **Dataflow (Dennis, Arvind)** | Execution triggered by data/event readiness, no global `PC`. | In Dataflow, tokens flow along graph edges; in KM, concepts are addressed (`Go`) and subscriptions read/write operands themselves. |
| **Stack Machines (Forth, Transputer, JVM)** | Arithmetic stack ($SR$) for `Do` operations and parameter passing. | In KM, subscription lines are spawned dynamically by events and include inter-stack rendezvous (`Go SR2 →`). |
| **Actor Model (Hewitt, Erlang)** | Concept as an autonomous unit; addressing resembles messaging. | Actors have isolated state and a mailbox; KM uses open shared attribute memory. |
| **ECA / Active DB / Rete** | *Event–Condition–Action* paradigm. | KM adds the post-addressing barrier `•`, the undefined bit `_`, and `BRAM`-oriented hardware design. |
| **Synchronous Languages (Esterel, Lustre)** | Reaction to external events in logical time. | Esterel enforces a strict *Synchronous Hypothesis* per tick; KM parallel lines are asynchronous without a global barrier. |

*(For a detailed taxonomic comparison with historical precursors, see [`Similar_Machines_to_KM-EN.md`](Similar_Machines_to_KM-EN.md).)*

---

## 3. Author's Hypotheses and Their Scientific-Experimental Verification

This section critically evaluates six core scientific and engineering hypotheses proposed by the concept author ($`\mathcal{H}_1 \dots \mathcal{H}_6`$). Building on the formal apparatus of Section 2, subsections `3.1–3.6` examine each hypothesis individually to clearly distinguish theoretically proven properties, experimentally measured metrics, and open questions.

```mermaid
flowchart TD
    Root["Kuzmin Machine Hypothesis System"]
    Root --> H1["H1: Side-effect-free event evaluation"]
    Root --> H2["H2: Turing completeness (Class MT)"]
    Root --> H3["H3: Physical nondeterminism (NTM)"]
    Root --> H4["H4: Minimal reaction latency"]
    Root --> H5["H5: Dual-stack rendezvous (SR/SP + Fallback)"]
    Root --> H6["H6: Barrier • & anti-looping"]

    H1 --> V1(["CONFIRMED FOR PREDICATES (TRL 3)"])
    H2 --> V2(["CONSTRUCTIVE SKETCH (proof open)"])
    H3 --> V3(["Author: parallel reactions; PRAM is reviewer analogy"])
    H4 --> V4(["Config delays measured; minimality unproven"])
    H5 --> V5(["JUSTIFIED (stack RTL open)"])
    H6 --> V6(["CLARIFIED BY AUTHOR; GATE v2 PROVEN (Z3)"])
```

> *Fig. 3.0a. Verification tree of the six core KM hypotheses ($\mathcal{H}_1 \dots \mathcal{H}_6$):* summary of theoretical claims and formal/bench verification outcomes.

### 3.1. Hypothesis $`\mathcal{H}_1`$: Side-Effect-Free Event Evaluation

* **Author's claim:** evaluating event conditions $`w_i(U)`$ does not mutate memory and can run in parallel across all events of a concept.
* **Scientific-technical assessment and boundaries:** the combinational predicate unit `::` inside `CME` evaluates conditions without mutating memory ($`W(\mathrm{pred}) = \emptyset`$), satisfying Bernstein's independence conditions (§2.4) for the evaluation phase. However, side-effect-free predicate evaluation *does not eliminate potential data races inside subscription bodies* that mutate shared memory.
* **Status:** **Confirmed for predicates (TRL 3)**.

### 3.2. Hypothesis $`\mathcal{H}_2`$: Turing Completeness (`Class MT`)

* **Author's claim:** a chain of concepts can simulate an arbitrary Turing Machine (TM).
* **Scientific-technical assessment and boundaries:** the author's `Class MT` (§2.3) is a conceptual sketch: the literal notation on Slide 14 leaves the old head marker intact, producing two heads in one step. A rigorous Turing-completeness proof requires explicit clearing `¤.Q ← _`, step atomicity, a rule for $d=0$, and unboundedly extensible `:` addressing.
* **Status:** **Constructive sketch (formal proof open)**.

### 3.3. Hypothesis $`\mathcal{H}_3`$: "Nondeterministic Turing Machine (NTM)" and Parallelism Model

* **Author's claim:** the author's early name for the model was "controlled nondeterministic Turing machine" (NTM).
* **Scientific-technical assessment and boundaries:** in a [DOU forum reply](../Research/sources/author/dou/dou-35914.md), M. Yu. Kuzmin clarified that he meant *parallel execution* of reactions. Comparison with `PRAM` via shared memory is the reviewer's analogy (§2.3), not the author's classification. Unlike a theoretical NTM, parallel subscriptions in the KM share memory and do not provide a polynomial-time algorithm for NP-complete problems.
* **Status:** **Clarified: parallelism is not the NTM acceptance criterion**.

### 3.4. Hypothesis $`\mathcal{H}_4`$: Minimal Latency of Event-Driven Addressing

* **Author's claim:** direct event-driven addressing is faster than sequential instruction fetch and condition checking on a CPU.
* **Scientific-technical assessment and boundaries:** on the testbench, `CFG-R` achieved `10..20 ns` pin-to-pin, and `CFG-P` took `8` cycles from service start to decision (`80 ns` at `100 MHz`). `MMIO` bus transfer and `Linux` userspace timings were measured between different endpoints (see [Appendix A.5](#a5-laboratory-latency-benchmark-on-zynq-7000-fclk0--100-mhz)), and in §5.5 a direct batched C99 call on `Cortex-A9` outperforms `CFG-P` on a short cascade without OS scheduling.
* **Status:** **Delays measured for specific configurations; global minimality unproven**.

### 3.5. Hypothesis $`\mathcal{H}_5`$: Adaptive Expression Parallelization (`SR`/`SP` + *Graceful Serial Fallback*)

* **Author's claim:** complex expressions split into parallel stack lines `SR`, and when all cores are busy, the current core executes them locally.
* **Scientific-technical assessment and boundaries:** *Work-First Serial Fallback* (§4.1) is engineering-sound and prevents pool starvation for acyclic expressions, but a full-scale `SR/SP` stack RTL fabric has not yet been synthesized in hardware.
* **Status:** **Engineering-justified (stack RTL open)**.

### 3.6. Hypothesis $`\mathcal{H}_6`$: Phase Ordering (`•`) and Anti-Looping

* **Author's claim:** the "Big Dot" (`•`) enforces phase order, while self-trigger suppression prevents infinite loops.
* **Scientific-technical assessment and boundaries:** on 13.11.2026, the author clarified `•` as a post-addressing barrier (§2.2). In the hardware core, the *Fail-Closed* gate `kpol_txn_gate_v2` is formally proven (`Z3`), yet for full `A • B` semantics the exact `BUSY` release instant is not yet formalized and termination of arbitrary cyclic cascades is not guaranteed.
* **Status:** **Clarified by author; gate v2 proven (TRL 3)**.

This consolidated verification shows that local predicate properties and the hardware gate are confirmed, whereas stack execution and a full TM proof require examining the execution architecture next.

---

## 4. Execution Architecture: Target Stack VM, Software Stack, and Platform Mapping

This section bridges theory and verified hypotheses to practical computation. It examines the target dual-stack virtual machine (`SP`/`SR`, rendezvous, and *Graceful Serial Fallback*) and its current mapping onto hardware and software platforms (microcontrollers, `Dual-Port BRAM` FPGAs, and the `EKPOL`/`VMK` toolchain) — clearly separating what exists as a target VM design from what already runs in hardware and software.

### 4.1. Dual-Stack Descriptor (`SP` / `SR`), Inter-Stack Rendezvous, and *Graceful Serial Fallback* `[Target VM Model]`

Upon event activation, the target VM constructs a **subscription descriptor**: a shared **parameter stack ($SP$)** for `@`-arguments and local concepts, plus one or more **subscription lines** $`L_m = (O_m, SR_m)`$ each with its own instruction stream $`O_m`$ and private arithmetic stack $`SR_m`$.

```mermaid
erDiagram
    CONCEPT ||--o{ EVENT : "holds predicates"
    EVENT ||--o{ SUBSCRIPTION_DESCRIPTOR : "activates"
    SUBSCRIPTION_DESCRIPTOR ||--|| PARAMETER_STACK_SP : "shared stack SP"
    SUBSCRIPTION_DESCRIPTOR ||--|{ SUBSCRIPTION_LINE : "1..k lines"
    SUBSCRIPTION_LINE ||--|| INSTRUCTION_STREAM_O : "stream O"
    SUBSCRIPTION_LINE ||--|| REGISTER_STACK_SR : "stack SR"
    PROCESSOR_CORE |o--o| SUBSCRIPTION_LINE : "executes"
```

> *Fig. 4.1a. ER model of a subscription descriptor in the target VM:* relationship between a concept, event predicates, shared parameter stack `SP`, and private `(O, SR)` lines.

For $`Z = \sqrt{\sin^2(a) + \sin^2(b)}`$, the translator splits evaluation into Line 1 (`SR1`) and Line 2 (`SR2`) with a rendezvous point `Go SR2 →`. Under the author's November 2026 rules:
- **Event queue overflow (*Backpressure*):** *"If the queue is full, we stand and wait until it frees up"* (`ready = 0` for managed sources; in current RTL, a 1-slot `cascade_pending` buffer is also verified in `Z3`).
- **Shortage of free cores (*Graceful Serial Fallback*):** *"Then all are busy and it executes it itself"* — the current core executes `SR2` locally without blocking (an engineering analogy to `ALT` in Tony Hoare's `CSP`, noting that `CSP` has no shared memory):

```mermaid
flowchart TD
    GoCmd["Instruction: Go SR2 →"] --> CheckBusy{"Free core available?"}
    CheckBusy -- "Yes" --> Delegate["Dispatch SR2 to free core queue<br/>(Parallel execution)"]
    CheckBusy -- "No (All BUSY)" --> SelfExec["Graceful Serial Fallback:<br/>Current core executes SR2 locally"]
    Delegate --> SyncDot["Rendezvous Synchronization"]
    SelfExec --> SyncDot
```

> *Fig. 4.1b. Dispatch algorithm for `Go SR2 →` with deterministic fallback (*Graceful Serial Fallback*):* delegation to a free core or local execution when the pool is saturated.

The dual-stack mechanism defines the target VM execution model; the next subsection shows how a reduced profile of this model is already implemented on concrete platforms and in developer tools.

---

### 4.2. Platform Mapping: Harvard MCUs, `Dual-Port BRAM` FPGAs, and the `EKPOL` / `VMK` Stack `[TRL 3 Implementation]`

Practical realization of the KM model spans three tracks: software compilation for microcontrollers, a hardware pipeline in FPGA block RAM, and the developer toolchain.

1. **Microcontrollers:** in software reconstruction, a static A-scheme can reside in `Flash`, with concept states and the queue in `SRAM`. Execution options include an event dispatcher or loop-free C99 generated by `--emit-c99` with an explicit `valid_mask`. Absence of loops does not establish numeric WCET without a target CPU and measurement conditions. Per M. Yu. Kuzmin's historical clarification (11.2026), his early mockup on 2–3 `STM32` boards was a direct C program testing the event-subscription principle without a VM or separate language.
2. **`Dual-Port BRAM` FPGA (`Xilinx Zynq-7000 XC7Z020` / `PYNQ-Z1`, open `OpenXC7` flow):** Port A serves configuration and telemetry over `AXI4-Lite` without bitstream resynthesis; Port B serves the autonomous 8-cycle `CME` micro-engine (`80 ns` at `100 MHz`, `0` cycles of internal jitter).

```mermaid
flowchart LR
    subgraph HostCPU["Host (ARM Cortex-A9)"]
        App["Control Software"] --> AXI_M["AXI Master"]
    end
    subgraph FPGA_Fabric["FPGA (OpenXC7, XC7Z020)"]
        subgraph DualPortBRAM["Dual-Port BRAM (1024 B / 64 concepts)"]
            PortA["Port A (AXI Loader)"]
            PortB["Port B (CME Pipeline)"]
        end
        AXI_M <==>|"AXI4-Lite"| PortA
        PortB <==> CME["CME Micro-Engine + Gate v2<br/>(8 cycles, 80 ns)"]
        InTrig["PMOD JA1"] --> CDC["2-FF CDC"] --> FIFO["FIFO-16"] --> CME --> OutPins["PMOD JA2..JA4 (Commit / Busy / Reject)"]
    end
```

> *Fig. 4.2a. Hardware architecture of an FPGA node (`XC7Z020` / `PYNQ-Z1`):* separation of `Dual-Port BRAM` ports between `AXI4-Lite` configuration (Port A) and the 8-cycle `CME` + `Gate v2` pipeline (Port B).

3. **Project languages and tools.** [`KPOL`](../Engineering/specifications/kpol/kpol-formal-specification.md) and its ASCII notation [`EKPOL 0.1.0`](../Engineering/specifications/kpol/ekpol-formal-specification.md) are not literal transcriptions of Kuzmin's slides. For a first program, see the [practical language guide](../Engineering/guides/README.md#призначення). [`VMK v0.3.1`](../Engineering/guides/vmk-users-guide.md) is a Go emulator and TUI debugger with `conceptual` and `bram64` modes.

   **Translation boundary.** Text export `EKPOL-B64 → KPOL` preserves semantics only within a circumscribed subset: notably, for `bitmask`, [the exporter](../Engineering/sw/kpol-ref/ekpol_frontend.py) substitutes `x != 0`. A least-significant-bit check rejects `x=2`, whereas the substituted condition accepts it. In the reverse direction, there are restrictions on initializers, `step`, `expect`, and `assert` (EKPOL specification, §10). Bit-exact equivalence of direct BRAM images on verified examples is a separate property, not a guarantee of lossless translation for arbitrary source text.

---

## 5. FPGA Engineering Reconstruction, Discrete Optimization, GPU Symbiosis, and Trade-off Analysis

This section is dedicated to practical hardware reconstruction of the Kuzmin Machine on a commercial FPGA (`Xilinx Zynq-7000`) and in a heterogeneous FPGA + GPU loop. It covers spatial many-core scaling, mechanisms for overcoming the *Callback Bottleneck*, the mathematical model of discrete queue and latency optimization, persistent GPU warp experiments, a comparative benchmark against CPU and register RTL, and an engineering trade-off analysis — in order to evaluate the real cost and limits of hardware implementation.

### 5.1. Mapping the Model onto FPGA (`CME` + `BRAM`) and Spatial Many-Core Architecture

In the FPGA reconstruction, reactions are computed by a **shared micro-engine (`CME`) next to passive `BRAM`** (unlike a fixed-behavior peripheral register `MMIO`, the response here is determined by a loaded descriptor table). Below is the correspondence between the theoretical KM model elements and their commercial FPGA realization:

**Table 5.1. Mapping conceptual KM model elements onto FPGA hardware (`CFG-P`):**

| Equivalent in the Kuzmin Machine Model | Commercial FPGA Realization (`CFG-P` / Design Scheme) |
| :--- | :--- |
| **Absent $PC$** (local steps inside a node) | Replaced by an event `FIFO` queue and subscription table (crossbar in a cluster) |
| **Concept Descriptor Table** | Passive `BRAM` (`64 × 16 B` in `CFG-P`) serviced by an 8-cycle `CME` FSM |
| **Concept State Flags** | Target: `VALID` (`_` state), `BUSY`; `CFG-P` enforces local interlock `kpol_txn_gate_v2` |
| **Predictors (Predicate Evaluators) + Stack Units** | Combinational predicate unit `::` in `CME` (`Int32` transitions; `SR/SP` stacks in target VM) |
| **Events and Addressing Subscriptions** | Stimulus becomes a service request; descriptor rule decides whether a reaction fires |
| **A-Scheme (Topological Graph)** | Statically or dynamically configured matrix of subscriptions and reactions |

In the cluster reconstruction, each `CME` services its own `BRAM` bank; banks are interconnected by a pipelined event crossbar. Accesses to distinct banks can be serviced in parallel, whereas multiple requests targeting a single "hot" bank contend for the same queue.

![Conceptual visualization of spatial many-core architecture on FPGA](assets/km-fedchik-manycore-fpga.jpg)

> *Fig. 5.1a. Spatial many-core cluster architecture on FPGA:* in the open `OpenXC7` (`XC7Z020`) P&R flow, clusters $N = 1, 2, 4, 8$ with a 2-stage pipelined crossbar are physically routed: **`133.89 MHz`** ($N=2$, `3 894 SLICE_LUTX`), **`103.73 MHz PASS @ 100.00 MHz`** ($N=4$, `8 225 SLICE_LUTX`), and **`91.89 MHz`** ($N=8$, `18 112 SLICE_LUTX`, `33..38%` area reduction vs. a flat 1-cycle crossbar).

Thus, cluster organization scales throughput by distributing `BRAM` banks, though growing subscriber counts introduce the challenge of bounding cascade load on the crossbar.

---

### 5.2. Overcoming the *Callback Bottleneck* and Parametric `SUBSCRIBERS` Encoding

To prevent cascading subscriptions from choking the system, the engineering reconstruction relies on four mechanisms:
1. **Predicate Gating:** the combinational predicate unit `::` in `CME` blocks false subscriptions before they enter the crossbar or `Bus_out`.
2. **Spatial Fan-out:** in the general scheme, subscriptions can be spread across banks. [The verified `KPOL-CME-2` profile](../Engineering/specifications/kpol/kpol-cme2-profile.md) is narrower: a state has at most one immediate `on change` successor.
3. **Hardware Backpressure + `cascade_pending`:** `valid && ready` handshaking for managed sources and a formally proven 1-slot internal cascade holding buffer *(for unmanaged physical pins without a `ready` channel, a diagnostic counter `events_dropped_count_o` tracks drops)*.
4. **Write Rejection:** the hardware gate enforces invariants; it is not a full implementation of all `•` phases or the proposed stack *fallback*.

**Parametric encoding of the subscribers field** (instead of hardwired 16 bits): given budget $`W_{\text{sub-budget}} = W_{\text{word}} - W_{\text{data}} - W_{\text{flags}}`$, one of three strategies is selected:
- *Direct Multi-Hot Bitmap* ($`W_{\text{sub}} = M_{\text{targets}}`$) when $`M_{\text{targets}} \le \min(W_{\text{sub-budget}}, K_{\text{fanout-max}})`$;
- *k-Slot Sparse Indexing* ($`W_{\text{sub}} = W_{\text{count}} + k_{\text{slots}} \lceil \log_2 M_{\text{targets}} \rceil \le W_{\text{sub-budget}}`$);
- *Indirect Hub Trees* of depth $`H = \lceil \log_{K_{\text{fanout-max}}} M_{\text{targets}} \rceil`$ (where each `BRAM` level adds $`L_{\text{exec}}`$ cycles).

Combining predicate gating, backpressure, and parametric subscriber encoding keeps cascades bounded; next, we formalize these constraints as a queueing and latency model.

---

### 5.3. Mathematical Model of Discrete Optimization and Latency Decomposition

For engineering cluster design, external event frequency, cascade branching factor, core count, and end-to-end path latency must be linked analytically.

1. **Peak throughput:** $`\Phi_{\text{peak}} = N_{\text{cores}} F_{\text{clk}} / II`$, where $II$ is the initiation interval between consecutive services in cycles. At $II=8$ and `100 MHz`, the upper bound is `12.5 MCPS` per node without stalls. It does not dictate external event ingestion rate under load.
2. **Bienaymé–Galton–Watson branching process and subcriticality:** with mean branching factor
   $`m=\mathbb{E}\left[\sum_{j=1}^{K}\mathbf{1}_{\{\mathrm{pred}_j=1\}}\right]`$
   in an infinite homogeneous model, the expected total work per external stimulus is $1+m+m^2+\dots$, which is finite only for **$m < 1$**. Expected processing demand is:

**Formula 6. Effective processing demand (subcritical cascade):**

$$
\lambda_{\text{effective}} = \frac{\lambda_{\text{ext}}}{1-m},\qquad m<1.
$$

   where:
   * $`\lambda_{\text{effective}}`$ — resulting processing demand (total rate of external and cascading requests);
   * $`\lambda_{\text{ext}}`$ — arrival rate of external stimuli;
   * $m < 1$ — mean cascade branching factor (subcriticality condition).

   This is a condition for finite **mean work**, not a completion-time guarantee for an individual cascade. For example, a non-degenerate critical process ($m=1$) goes extinct with probability 1, yet has infinite expected total work. For a matrix $B$ of mean spawned requests by type under $`\rho_{\mathrm{spec}}(B)<1`$, balance gives $`\boldsymbol{\lambda}=\boldsymbol{\alpha}(I-B)^{-1}`$. In a finite DAG with finite fan-out, descendants of one request are finite; even such a graph can overload a bank or fill a FIFO.
3. **Choosing $`N_{\text{cores}}`$ (Dilworth, Brent, queues, and resources):**
   - Antichain width $w(G)$ via Dilworth's theorem bounds parallelism **of a single isolated request**, not of a stream of independent requests.
   - $`N_{\text{min-stable}} = \lfloor \lambda_{\text{effective}} / \mu_{\text{core}} \rfloor + 1`$ is only a lower bound for strict inequality "total demand < total capacity". Stability also requires $`\rho_i=\lambda_i/\mu_i<1`$ in **every** bank. Under Poisson arrivals to a bank, constant service time, and an unbounded $M/D/1$ queue, mean waiting time before service is $`\mathbb{E}[T_{\text{wait},i}] = \frac{T_{\text{exec}}\,\rho_i}{2(1-\rho_i)}`$. Co-spawned requests need not arrive according to a Poisson process.
4. **FPGA latency decomposition:**

**Formula 7. End-to-end FPGA latency decomposition:**

$$
T_{\text{total}} = T_{\text{cdc}} + T_{\text{xbar}} + T_{\text{wait}} + \frac{L_{\text{pipe}}}{F_{\text{clk}}} + T_{\text{pad}}
$$

   where:
   * $`T_{\text{total}}`$ — total request latency from external FPGA input to output;
   * $`T_{\text{cdc}}`$ — two-stage asynchronous input synchronization delay (`2-FF CDC`);
   * $`T_{\text{xbar}}`$ — routing delay through the event crossbar;
   * $`T_{\text{wait}}`$ — waiting time in the target bank's `FIFO` queue;
   * $`L_{\text{pipe}} / F_{\text{clk}}`$ — `CME` pipeline service time ($L_{\text{pipe}}$ cycles at clock frequency $F_{\text{clk}}$);
   * $`T_{\text{pad}}`$ — output I/O buffer (`IOB`) delay.

   *(For a numerical queue-stability and subcriticality example at `10 M events/s`, see [Appendix A.3](#a3-scenario-calculation-of-queue-stability-rho--1)).*

   Inside the synchronous FSM, $`\sigma_{\text{exec-cycles}} = 0`$ cycles, while on an asynchronous `100 MHz` input the phase-quantization RMS is $`\sigma_{\text{cdc}} = \frac{T_{\text{clk}}}{\sqrt{12}} \approx 2.89\text{ ns}`$.

This analytical framework establishes stability criteria for an isolated FPGA cluster; the next subsection extends it to a two-bus system with an external GPU.

---

### 5.4. Two-Bus Heterogeneous Model and FPGA + GPU Symbiosis (`Jetson AGX Orin`)

When the number of compute-heavy subscribers exceeds the FPGA logic budget, the system splits into a fast local reflex loop and an external offload bus to an MCU or GPU (Fig. 5.4a).

```mermaid
flowchart LR
    Sensors["Sensors / ADC"] -->|"Bus_in (λ_in)"| CDC["CDC + Filter"]
    CDC --> Core["Service in CFG-P<br/>(8 cycles = 80 ns @ 100 MHz)"]
    Core -->|"Local Reflex"| Reflex["Actuator Protection / BRAM"]
    Core -->|"Predicate Unit :: (P_filter)"| OutBus["Bus_out (λ_out)"]
    OutBus --> ExtMCU["MCU (WCET_callback)"]
    OutBus --> ExtGPU["GPU (Persistent Warps)<br/>(Up to 1,024 subscribers in 16 SMs)"]
```

> *Fig. 5.4a. Two-bus heterogeneous FPGA + MCU/GPU architecture:* the local `CFG-P` reflex (`80 ns`) is isolated by the `::` predicate filter from the external `Bus_out` path to the `MCU` and persistent `GPU` warps.

**Balance condition and *Network Calculus*:** to avoid saturating the output bus and external MCU, it is necessary that

**Formula 8. Output bus balance condition (*Network Calculus*):**

$$
\lambda_{\mathrm{in}}
\cdot
P_{\mathrm{filter}}
\cdot
P_{\mathrm{route-ext}}
<
\min\left(
  \lambda_{\mathrm{out-cap}},
  \frac{F_{\text{mcu}}}{\text{WCET}_{\text{callback}}}
\right).
$$

where:
* $`\lambda_{\mathrm{in}}`$ — incoming request rate on `Bus_in`;
* $`P_{\mathrm{filter}}`$ — fraction of requests passed by the combinational `::` predicate filter;
* $`P_{\mathrm{route-ext}}`$ — fraction of filtered requests routed to the external executor (`MCU` / `GPU`);
* $`\lambda_{\mathrm{out-cap}}`$ — capacity limit of the output bus `Bus_out`;
* $`F_{\text{mcu}}`$ — clock frequency of the external microcontroller;
* $`\text{WCET}_{\text{callback}}`$ — worst-case execution time of one external handler in MCU cycles.

Here $`\text{WCET}_{\text{callback}}`$ is measured in MCU cycles per call; the product of probabilities captures the fraction of external requests after filtering and routing (at most one call per selected request). Average-rate balance does not guarantee zero loss. If $`\alpha_{\mathrm{out}}(t)=b_{\mathrm{out}}+r_{\mathrm{out}}t`$ is a guaranteed arrival-curve upper bound and $`\beta_{\mathrm{sys}}(t)=R_{\mathrm{sys}}[t-T_{\mathrm{sys}}]^{+} `$ is a service-curve lower bound with $`r_{\mathrm{out}}\le R_{\mathrm{sys}}`$, maximum backlog does not exceed $`b_{\mathrm{out}}+r_{\mathrm{out}}T_{\mathrm{sys}}`$. The buffer must accommodate this backlog; a Poisson mean alone provides no such bound.

**Experimental verification of persistent GPU warps (`NVIDIA Jetson AGX Orin 64GB`, Ampere `SM 8.7`):**
- **Predicated persistent warps (`SEL` / `@P STG.E`):** `0.00%` branch divergence on sparse masks; `32` parallel `Q8` PID controllers execute in exactly `37.00 ± 0.00` cycles (`45.34 ns` at `816.0 MHz`), and within 1 SM for `32..512` subscribers — `44.1..83.6 ns`.
- **Local GPU loop on `1 024` subscribers (`16 SM × 64`):** after moving from a shared 128-byte mailbox to per-block slots in isolated runs, `p50 = 1.57..1.74 μs` and `p99.9 = 1.93..2.04 μs`. During the cross-board experiment, medians from L2 data arrival to GPU acknowledgment were `1.952..2.048 μs` across five runs; in the first run, local `p99.9` reached `1.153 ms`. This excludes inter-board transport time.
- **Warp specialization for 4 heterogeneous operators (`PID`, `Biquad`, `Schmitt`, `EWMA`):** grouping identical operators by warp sped up math by `2.03×` — down to `261.03 ns` (`816 MHz`) and **`163.78 ns`** in `MAXN` mode (`1 300.5 MHz`).
- **Cross-board path over Linux/GbE:** in [EXP-GPU-01, §3.3](../Research/studies/fpga-gpu-symbiosis/experiments/EXP-GPU-01/report-phase1-2-4-crossboard-egress.md), round-trip time from MMIO trigger on PYNQ back to **the same board** was measured: over `5 000` events, `RTT p50 = 675.38 μs`, `p99.9 = 3 143.41 μs`. `344.78 μs` (median) and `2 808.53 μs` (`p99.9`) are **one-way estimates** assuming network symmetry, not an isolated socket contribution. The loop missed the `15 μs` `p99.9` target; a direct OS-bypass hardware channel remains a hypothesis.

---

### 5.5. Comparative Benchmark and Area Crossover Estimate (`XC7Z020`)

In [Study #254](../Research/studies/comparative-baseline-254/report.md), states and counters of an identical cascade $`C_0 \to C_1 \to C_2 \to C_3`$ were cross-checked across four implementations. Timing boundaries differ: batched direct C99 calls on ARM, thread wake-up **plus computation** in Linux, and RTL simulation service cycles on FPGA. Area and $F_{\max}$ for both hardware variants were obtained post-P&R; `CFG-P-HA` is listed separately for reference.

**Table 5.5. Comparative benchmark of a 4-step cascade on CPU (`ARM Cortex-A9`), register RTL, and KM BRAM pipeline (`XC7Z020`):**

| Criterion | 1. `ARM Cortex-A9 @ 650 MHz`, C99 (`-O3`, L1) | 2. Linux `eventfd + poll` (`ARM Cortex-A9`) | 3. Register RTL on FPGA (`K = 4 / 16 / 64`) | 4. KM BRAM Pipeline (`CFG-P` / `CFG-P-HA`, `K = 1..64`) |
| :--- | :--- | :--- | :--- | :--- |
| **Latency (1 step / 4-step cascade)** | `97.96 ns` / **`534.12 ns`** | — / **`28.84..33.33 μs`** | `1` / `4` cycles (`13.8` / `55.2 ns` @ `72.47 MHz`) | `8` (`80 ns`) / **`32` cycles (`320 ns` @ `100 MHz`)** |
| **Latency spread** | Single timer samples: `p99.9 = 1.77 μs`, `max = 40.20 μs` for cascade (`76.76 μs` on reject) | `p99.9 = 55.5..55.7 μs`, `max = 65.8..68.4 μs` | Constant PL cycle count | Constant PL cycle count, zero wait |
| **Post-`nextpnr` resources (`LUT / FF / BRAM`)** | `0` FPGA (CPU PS) | `0` FPGA (CPU PS) | Linear $`\mathcal{O}(K)`$:<br/>`K=4`: `2 209 / 919 / 0`<br/>`K=16`: `2 783 / 2 023 / 0`<br/>`K=64`: `5 543 / 6 439 / 0` | Constant $`\mathcal{O}(1)`$:<br/>`CFG-P`: **`3 351 / 1 399 / 1`**<br/>`CFG-P-HA`: **`5 718 / 1 935 / 2`** |
| **Post-P&R Frequency ($`F_{\max}`$)** | `650 MHz` | `650 MHz` | **`72.47 / 63.52 / 59.29 MHz`** (`FAIL @ 100 MHz`) | **`103.53 MHz`** (`CFG-P`) / **`100.69 MHz PASS`** (`CFG-P-HA`) / `145.94 MHz` (core) |
| **Rule update** | In RAM (`63..482 ns`) | In RAM with sync | `24` AXI cycles when `!busy` | `48` cycles (`CFG-P`) / **live zero-stall (`0` stall, `10 003` switches on hardware)** in `CFG-P-HA` |

**What is known about area.** For register RTL, $K=4,16,64$ were routed; for single-bank `CFG-P`, a fixed 64-slot table was routed. Linear interpolation over `SLICE_LUTX` between register points 16 and 64 gives $16+(3351-2783)(64-16)/(5543-2783)\approx25.88$, i.e., **about 26 slots**. A 26-slot build was not routed. For `SLICE_FFX`, the crossover estimate is 9.22 slots. At the **actually routed point $K=64$**, the single-bank build uses `39.5%` fewer `SLICE_LUTX` and `78.3%` fewer `SLICE_FFX`, at the cost of one extra `RAMB36E1`. This is neither a speed threshold nor a payoff threshold for `CFG-P-HA` or the GPU system.

**What the testbench showed.** Both compared RTL variants have writable rules. For single-bank `CFG-P`, [series S4-07](../Engineering/validation/experiments/S4-07/report.md) demonstrated this on hardware: with an unchanged bitstream and identical stimuli `5, 25`, `Increase` rules produced states `[11, 11]`, while `Decrease` produced `[9, 9]`. The separate `CFG-P-HA` result is switching pre-loaded banks without recorded stall, not an advantage emerging at $K=26$.

---

### 5.6. Engineering Strengths and Vulnerabilities (*Trade-off Analysis*)

Summarizing the practical implementation and benchmark results, below are the key architectural strengths and systemic limitations.

- **Strengths:** application code needs no polling loop; a read can trigger a reset, and a write can trigger a follow-up action. This does not guarantee atomic *read-and-clear* or zero idle power. The prototype separately demonstrates rule updates without resynthesis; `SP/SR` and sequential *fallback* belong to the target VM.
- **Vulnerabilities and trade-offs:** fine-grained parallelism overhead on software CPUs (Brent curve below); lack of a built-in arbitration protocol for conflicting writes (`CRCW data races`); risk of avalanche cascades without static acyclicity checks.

```mermaid
xychart-beta
    title "Speedup S(p) vs. Number of Cores p (Brent's Law)"
    x-axis "Physical CPU Cores (p)" [1, 2, 4, 8, 16, 32]
    y-axis "Speedup S(p) = T1 / Tp" 0 --> 32
    line "Ideal Linear Speedup (S = p)" [1, 2, 4, 8, 16, 32]
    line "Coarse-Grained KM Subscriptions (W >> τ_sync)" [1, 1.9, 3.6, 6.8, 11.5, 17.2]
    line "Fine-Grained Arithmetic Expressions (W ≈ τ_sync)" [1, 1.3, 1.6, 1.7, 1.5, 1.2]
```

> *Fig. 5.6a. Illustrative scaling curve under Brent's law:* comparison of coarse-grained subscriptions ($W \gg \tau_{\text{sync}}$) and fine-grained arithmetic ($W \approx \tau_{\text{sync}}$) on software CPUs.

Thus, the model yields its greatest gains in specialized hardware loops with non-trivial event logic, whereas fine-grained parallelization on CPUs is bounded by synchronization overhead.

---

## 6. Promising Application Domains, Divergence Matrix, and Open Problems

This concluding section synthesizes the theoretical analysis and hardware reconstruction. It examines potential application domains, the current Technology Readiness Level (`TRL 3`), the divergence matrix between the author's design and the implemented profile, and open scientific-engineering tasks — in order to establish honest project boundaries and future research directions.

### 6.1. Five Promising Application Domains for the `ECA + Dataflow/Reduction + PRAM` Hybrid

These are candidate applications rather than bench-proven results in those industries. Below, the prototype property to build upon and what remains unverified are listed separately.

**Table 6.1. Promising application domains and prototype verification boundaries:**

| Domain and System Class | What to Test the Approach For | What Is Known About the Prototype | What Is Not Verified |
| :--- | :--- | :--- | :--- |
| **1. Hardware interlocks in robotics** | Permission checking separated from OS-hosted software. | `80 ns` to decision **inside** `CFG-P` at `100 MHz`, not full device reaction time. | End-to-end latency and failure behavior of a concrete system. |
| **2. Automotive electronics, BMS, and power inverters** | Cascading diagnostics distinguishing zero from missing readings. | `--emit-c99` represents state via value and `valid_mask`; this marks missing readings explicitly, but does not detect physical open circuits by itself. | WCET on target MCU, sensor diagnostics, and system safety assessment. |
| **3. Digital energy (`IEC 61850`) and industrial interlocks** | Updatable threshold rules. | Constant service time inside `CFG-P`; `CFG-P-HA` verified switching **already loaded** banks. | Delay from message arrival to decision under bursty load. |
| **4. Network gateways (*SmartNIC*), Pre-Trade Risk, and physics triggers** | Stream checking under frequently changing rules. | At 64 slots, `CFG-P` used `39.5%` fewer `SLICE_LUTX` than the compared register RTL (§5.5). | Throughput with a real network interface and its queues. |
| **5. Heterogeneous HIL and Sensor Fusion complexes** | Offloading a group of independent computations to GPU. | Local GPU median ~`2 μs` for `1 024` subscribers; measured cross-board RTT median — `675.38 μs` (§5.4). | Latency of a direct OS-bypass hardware channel. |

All listed directions require targeted end-to-end validation under realistic load profiles; next, we record the current readiness status of the prototype and its divergences from the full model.

---

### 6.2. TRL Status, Divergence Matrix, and Open Scientific-Engineering Problems

To avoid conflating the author's concept with the current engineering profile, below are the formal `TRL` readiness assessment, the list of proven versus theoretical elements, and the divergence matrix.

- **Readiness status:** synthesized and verified artifacts correspond to **TRL 3 by self-assessment** (`ISO 16290:2013`); compliance with certification standards (`ISO 26262`, `IEC 61508`, `DO-178C`) is **not claimed** at this stage:
  - **On the testbench:** `CFG-R` recorded `10..20 ns` edge-to-edge on pins. Single-bank `CFG-P` changed reaction after loading another rule table without resynthesis (§5.5); for `CFG-P-HA`, `10 003` stall-free bank switches were recorded across `40 011` events. For `1 024` subscribers, local GPU loop median was ~`2 μs` during the cross-board test, while full `PYNQ → Jetson → PYNQ` round-trip over Linux/GbE had median `675.38 μs` (§5.4).
  - **RTL, formal models, and P&R:** `80 ns` in `CFG-P` is 8 service cycles at `100 MHz`, not latency from an external stimulus. Post-route frequencies reached `103.53 MHz` (single-bank AXI build), `100.69 MHz` (dual-bank), and `133.89 / 103.73 / 91.89 MHz` for 2-, 4-, and 8-core clusters. Formal checks cover isolated properties of `kpol_txn_gate_v2`, `KPOL-CME-2` cascades, and the priority encoder, not the entire KM. `EKPOL`, `VMK`, and the C99 emitter are project software tools.
  - **Theoretical / design elements** remain full-scale dynamic `SR/SP` stacks with hardware *Graceful Serial Fallback*, sparse packing via the 8-bit `Def` mask, clusters $N \ge 8$ at $`\ge 100\text{ MHz}`$, a direct OS-bypass FPGA↔GPU bridge, and a completed formal Turing-completeness proof (§2.3, §3.2).

**Table 6.2. Divergence matrix between M. Yu. Kuzmin's author model and the current engineering profile:**

| Model Aspect | M. Yu. Kuzmin's Author Model (through 13–15.11.2026) | Current Engineering Profile (`KPOL-CME-1` / `CFG-P`) | Status |
| :--- | :--- | :--- | :--- |
| **Concept structure** | Variable-length sparse: 8-bit `Def` mask (`0..7`), `Class`, unnamed attribute instead of `Size`, 4-bit `Token`. | Fixed `CME-RAW-1` table: 64 slots of 16 B (`Int32`, no `Def` and no separate `_` bit in BRAM). | Requirement candidates `KPOL-AUTH-01..02` (*Proposed*). |
| **Operator `•`** | Left action precedes addressing; right executes after read or successful write. | In the classic KPOL parser, prefix `•` is a historical synonym for `not`; hardware gate `kpol_txn_gate_v2` checks writes rather than interpreting this symbol. | Known dialect divergence (`KPOL-AUTH-05`). |
| **Groups, brackets, indices** | Context-free brackets; executable `OpenBracket`/`CloseBracket`; `Min`/`Max` for `Token`. | Scalar `state / event / rule` profile without groups or executable brackets. | Candidates `KPOL-AUTH-03, 07, 08` (*Proposed*). |
| **Event queue** | Blocking wait (*backpressure*) with zero event loss. | `valid && ready` + 1-slot `cascade_pending` (`Z3` proven); unmanaged pins are counted in `events_dropped_count_o`. | Implemented for managed sources and cascades. |
| **Many-core execution** | Dynamic `SR/SP` stacks, `Go SR2 →` rendezvous, and *Graceful Serial Fallback*. | Multi-bank descriptor cluster `N=2, 4, 8` in P&R (`133.89 / 103.73 / 91.89 MHz`), without a stack VM. | Stack fabric is an analytical model. |

**Open problems:**
1. **Completing the author frontend specification (`Q-AUTH-01..07`):** updated delimiter table after freeing `#`, unit of `Name <= 16`, exact release instant of `BUSY` in `A • B`, boolean role of `•`, arithmetic over `_`, distinguishing `Def[i]=0` vs. `_`, unified decoding of `Max=0` out of `15`, and indexing non-token elements in groups.
2. **Hierarchical switching for $N \ge 8$ at $`\ge 100\text{ MHz}`$** and protection against inter-bank cyclic deadlocks under full queues.
3. **Direct OS-bypass FPGA ↔ GPU hardware bridge** (`SN74AVC8T245` or `PCIe GPUDirect RDMA`) and developer usability studies for `KPOL`/`EKPOL`.

Resolving these open tasks is a prerequisite for advancing from a `TRL 3` research prototype toward industrially viable architectural solutions.

---

### 6.3. Final Engineering Identification

In closing, we summarize the project's identification in four theses — cleanly separating the author's concept, software results, language tools, and hardware reconstruction.

1. **Kuzmin's design:** addressing a concept triggers condition checks over its state and launches subscriptions of true events. Subscriptions can run in parallel; the author does not specify universal arbitration for concurrent writes. ECA captures similarity to event–condition–action rules, while PRAM captures the shared-memory analogy; both comparisons are the reviewer's.
2. **Software execution:** on `Cortex-A9`, the same 4-step cascade cost an average of `534 ns` in batched C99 calls and `29..33 μs` including thread wake-up via `eventfd` (§5.5). These are different paths on one testbed, not a universal KM-vs-CPU comparison.
3. **Project languages:** `KPOL` and `EKPOL` express rules of verified profiles. Termination proofs for bounded acyclic `KPOL-CME-2` cascades do not extend to arbitrary author programs; mutual translation boundaries are given in §4.2.
4. **Fedchyk's hardware result:** the same `CFG-P` bitstream changes its reaction after loading new rules. For the two compared RTL implementations on `XC7Z020`, the `SLICE_LUTX` crossover is **estimated** at roughly 26 slots; at 64 slots, single-bank `CFG-P` savings on that counter are **confirmed by P&R**. For the GPU-coupled system, cross-board transport time—not that threshold—proved decisive.

Thus, at the current stage, the Kuzmin Machine is a research event-driven computing model with a verified narrow hardware profile on FPGA, opening room for further formalization and targeted piloting.

---

## 7. Glossary, Abbreviations, and References

This section provides the document's reference apparatus: a glossary of key terms and abbreviations, a list of primary publications and presentations by M. Yu. Kuzmin, as well as classical scientific literature and companion project materials — to ensure terminological clarity and full source traceability.

### Key Terms and Abbreviations

**Table 7.1. Glossary of key terms and abbreviations:**

| Term / Abbreviation | Meaning |
| :--- | :--- |
| **A-Rhythm / A-Scheme** | Event-driven execution organization (activation waves) and topological subscription graph between concepts without a global `PC`. |
| **Big Dot (`•`)** | Post-addressing phase barrier (author clarification 13.11.2026: post-subscription starts after read/successful write completes) and boolean success flag. |
| **Concept** | Fundamental KM unit of memory and logic: typed value, undefined state `_`, event predicates, and subscriptions. |
| **Subscription (`O`, `SR`, `SP`)** | Reactive execution line: instruction stream (`O`), private line arithmetic stack (`SR`), and shared parameter stack (`SP`) in the target VM. |
| **Predicate / Predictor** | **Predicate** — side-effect-free boolean condition $w_i : U \to \{0,1\}$ over concept state; **Predictor** (in `CME` context) — combinational hardware comparator (`::`) evaluating these conditions *(not a CPU branch predictor)*. |
| **BRAM / CME** | FPGA *Block RAM* and compact 8-cycle *Concept Micro-Engine* servicing concept descriptors. |
| **CDC / MMIO / P&R** | *Clock Domain Crossing* (e.g., `2-FF CDC`); *Memory-Mapped I/O*; *Place and Route* of FPGA logic. |
| **CFG-R / CFG-P / CFG-P-HA** | Autonomous reactive gate (`10..20 ns`), single-bank programmable BRAM pipeline (`80 ns`, `103.53 MHz`), and high-availability dual-bank pipeline (`100.69 MHz`, zero-stall hot update). |
| **CPS / MCPS** | *Concepts Per Second* / millions of concept transitions per second. |
| **ECA / PRAM** | *Event–Condition–Action* paradigm; *Parallel Random-Access Machine* (shared-memory parallel computation model). |
| **EKPOL / KPOL / VMK** | Ergonomic ASCII overlay (`0.1.0`), KM domain-specific language, and dual-mode Go emulator/TUI debugger (`v0.3.1`). |
| **Fail-Closed (`kpol_txn_gate_v2`)** | Formally proven invariant gate that blocks unsafe writes while preserving the previous state. |
| **HIL / OpenXC7 / STA** | *Hardware-in-the-Loop*; open-source FPGA synthesis flow (`Yosys + nextpnr-himbaechel`); *Static Timing Analysis*. |
| **LUT / FF (`SLICE_LUTX`, `SLICE_FFX`)** | *Look-Up Table* and *Flip-Flop* — post-route physical FPGA logic resources. |
| **TM / NTM** | Deterministic Turing Machine (`TM`) and Nondeterministic Turing Machine (`NTM`). |
| **Safety IR / TRL / WCET** | Safety intermediate representation; *Technology Readiness Level*; *Worst-Case Execution Time*. |
| **SOS** | *Structural Operational Semantics* — formal state-transition rules written as inference fractions. |
| **Z3 (SMT)** | *Satisfiability Modulo Theories* solver used to formally prove invariants of `kpol_txn_gate_v2` and `KPOL-CME-2` cascades. |

### Primary Materials by the Concept Author (M. Yu. Kuzmin)

1. **Kuzmin M. Yu.** Technical forum topics on DOU (2020–2023) and November 2026 discussion:
   - [*"Obitsiav vyklasty svii proiekt. Robliu"*](https://dou.ua/forums/topic/31011/) (10.07.2020);
   - [*"Nedeterminovana mashyna Tiurinha. Arkhitektura. Mova. Systema. Prohramuvannia"*](https://dou.ua/forums/topic/35601/) (26.11.2021);
   - [*"Mashyna Kuzmina. (Kerovana nedeterminovana mashyna Tiurinha.)"*](https://dou.ua/forums/topic/35914/) (28.12.2021; author replies 04–05.11.2026);
   - [*"Za nedeterminovanu mashynu i za ne-alhorytmy"*](https://dou.ua/forums/topic/36255/) (22.01.2022);
   - [*"Vykonannia hrup u nedeterminovanii mashyni"*](https://dou.ua/forums/topic/36556/) (13.02.2022);
   - [*"Yak zavzhdy pro podii"*](https://dou.ua/forums/topic/38502/) (14.06.2022);
   - [*"Avtomatyka ta prystroi. Ye proiekt, dopomozhit rozibratysia, yak znaity investora"*](https://dou.ua/forums/topic/38994/) (08–11.07.2022);
   - [*"Opys nedeterminovanoi mashyny Kuzmina na paltsiakh"*](https://dou.ua/forums/topic/43177/) (24.04.2023);
   - [*"Zrobyv kanal, na yakomu rozpovidayu za novu arkhitekturu kompiutera, movu ta pryklady"*](https://dou.ua/forums/topic/44552/) (30.07.2023).
2. **Kuzmin M. Yu.** [Author's video on the Kuzmin Machine](https://www.youtube.com/watch?v=qKUoCeGvXnA).
3. **Kuzmin M. Yu.** Presentation *"Primer dlya AN"* (16 slides, 2024–2026), series of presentations on concepts, groups, and syntax from 13.11.2026 (*"Vvedenie"*, *"Vvedenie_1"*, *"Prezentatsiya1"*), and written semantic clarifications (11–15.11.2026).

### Classical Scientific Literature and Companion Project Materials

4. **Turing A. M.** (1936). *On Computable Numbers, with an Application to the Entscheidungsproblem.* Proc. LMS, s2-42(1), 230–265. [DOI](https://doi.org/10.1112/plms/s2-42.1.230).
5. **Dilworth R. P.** (1950). *A Decomposition Theorem for Partially Ordered Sets.* Annals of Mathematics, 51(1), 161–166.
6. **Rabin M. O., Scott D.** (1959). *Finite Automata and Their Decision Problems.* IBM J. Res. Dev., 3(2), 114–125. [DOI](https://doi.org/10.1147/rd.32.0114).
7. **Bernstein A. J.** (1966). *Analysis of Programs for Parallel Processing.* IEEE Trans. Electron. Comput., EC-15(5), 757–763. [DOI](https://doi.org/10.1109/PGEC.1966.264565).
8. **Hewitt C., Bishop P., Steiger R.** (1973). *A Universal Modular ACTOR Formalism for Artificial Intelligence.* IJCAI, 235–245.
9. **Brent R. P.** (1974). *The Parallel Evaluation of General Arithmetic Expressions.* JACM, 21(2), 201–206. [DOI](https://doi.org/10.1145/321812.321815).
10. **Dennis J. B., Misunas D. P.** (1975). *A Preliminary Architecture for a Basic Data-Flow Processor.* ISCA, 126–132.
11. **Hoare C. A. R.** (1978). *Communicating Sequential Processes.* CACM, 21(8), 666–677. [DOI](https://doi.org/10.1145/359576.359585).
12. **Forgy C. L.** (1982). *Rete: A Fast Algorithm for the Many Pattern/Many Object Pattern Match Problem.* Artificial Intelligence, 19(1), 17–37. [DOI](https://doi.org/10.1016/0004-3702(82)90020-0).
13. **Cruz R. L.** (1991). *A Calculus for Network Delay, Part I.* IEEE Trans. Inf. Theory, 37(1), 114–131. [DOI](https://doi.org/10.1109/18.61109); **Le Boudec J.-Y., Thiran P.** (2001). *Network Calculus.* Springer LNCS 2050. [DOI](https://doi.org/10.1007/3-540-45318-0).
14. **Berry G., Gonthier G.** (1992). *The Esterel Synchronous Programming Language.* Sci. Comput. Program., 19(2), 87–152. [DOI](https://doi.org/10.1016/0167-6423(92)90005-v).
15. **Bienaymé I.-J.** (1845); **Watson H. W., Galton F.** (1874). *On the Probability of the Extinction of Families.* [DOI](https://doi.org/10.2307/2841222).
16. **Sipser M.** (2013). *Introduction to the Theory of Computation* (3rd ed.). Cengage Learning.
17. **Fedchyk M.** Companion catalog publications: [comparative survey of related machines (`Similar_Machines_to_KM-EN.md`)](Similar_Machines_to_KM-EN.md), [KPOL vs. SystemVerilog comparison (`KPOL-vs-SystemVerilog-EN.md`)](KPOL-vs-SystemVerilog-EN.md), [full DOU article (`DOU_Article_Kuzmin_Machine_UA.md`)](DOU_Article_Kuzmin_Machine_UA.md), and [popular DOU article (`DOU_Article_Kuzmin_Machine_Popular_UA.md`)](DOU_Article_Kuzmin_Machine_Popular_UA.md).

---

## Appendix A. Practical Engineering Calculations and Benchmark for PYNQ-Z1 (`XC7Z020`)

Below is an end-to-end parametric calculation for the **Digilent PYNQ-Z1** (`Xilinx Zynq-7000 XC7Z020-1CLG400C`) laboratory platform, cleanly separating datasheet constants (`DS190`), synthesized single-core parameters (`Yosys`), and scenario model assumptions (pre-route estimates for $N = 8..23$).

### A.1. Datasheet Resources of `XC7Z020-1CLG400C`

Below are the baseline datasheet limits of the programmable logic (`PL`) and `PYNQ-Z1` board interfaces:
- **PL Logic:** $`\mathrm{LUT}_{\mathrm{total}} = 53\,200`$ (`LUT6`), $`\mathrm{FF}_{\mathrm{total}} = 106\,400`$ *(pre-route `Estimated number of LCs` in `Yosys` is not identical to physical `LUT6` slots after `nextpnr` P&R)*.
- **Block Memory:** $`\mathrm{BRAM}_{\mathrm{total}} = 140`$ `RAMB36E1` blocks ($`4.9\text{ Mbit}`$, 280 ports).
- **DSP:** 220 `DSP48E1` blocks; **board digital I/O:** 16 `PMODA/B` lines + 26 `Arduino/ChipKIT` lines = **42 direct lines** (`LVCMOS33`).
- **PL Clock:** target $`F_{\text{clk}} = 100\text{ MHz}`$ ($`T_{\text{clk}} = 10\text{ ns}`$); the baseline single-core engine reached $`F_{\max} = 145.94\text{ MHz}`$.

These hardware limits set the upper resource budget for cluster synthesis and scaling.

### A.2. Synthesized Single-Core Node and Throughput

Logic synthesis of a single `CFG-P` core yields the following resource usage and service rate:
- **`Yosys` estimate:** standalone sequencer — `1 277 Estimated LCs`, full top with AXI4-Lite — `1 597 Estimated LCs`, 64-bit emission module adds `145 Estimated LCs`. This is not a post-route physical LUT6 count (see §5.5).
- **Memory:** 64 concepts $\times$ 16 B = 1 024 B fit inside **1 `RAMB36E1` block** (22.2% capacity).
- **Throughput:** with an 8-cycle interval between services, the single-node upper bound is $`\mu_{\text{core}} = \frac{100\text{ MHz}}{8} = 12.5\text{ MCPS}`$. This is a zero-stall calculation, not a guaranteed external stream ingestion rate. An $II=1$ variant is not implemented in current RTL.

These single-node parameters serve as inputs for the queue-stability evaluation below.

### A.3. Scenario Calculation of Queue Stability ($\rho < 1$)
Assume 10M external events/s arrive via a Poisson process; in the model, each activation has an average of two potential subscribers and firing probability 0.1 each. This is a general-network scenario, not `KPOL-CME-2`, which allows at most one immediate `on change` successor.
1. Subcriticality: $m = 2 \times 0.1 = 0.2 < 1$.
2. Each external event induces on average $1/(1-0.2)=1.25$ services including the initial one. Demand equals **12.5M services/s**; this is not measured throughput.
3. With one bank, $\rho=1$. Splitting **all** services evenly across two identical banks gives $`\rho_1=\rho_2=0.5`$. Only under additional $M/D/1$ assumptions per bank (Poisson arrivals, constant `80 ns` service, unbounded queue), mean waiting time **before** service is $`80 \times 0.5/[2(1-0.5)]=40\text{ ns}`$.
4. Poisson external events do not make spawned cascades Poisson. If all requests hit one of two banks, utilization becomes `(1; 0)` rather than `(0.5; 0.5)`. Thus, the calculation guarantees neither sufficiency of two cores nor zero loss: when a FIFO fills, a managed source can wait, whereas a pulse on an unmanaged input can be dropped ([queue retention analysis](../Engineering/validation/kpol-cme/queue-retention-151/report.md)).

### A.4. Pre-Route Resource Model Limit and Sensitivity of $N$
Taking `1 597 Estimated LCs` **for estimation** as the nominal node cost, adding nominal crossbar cost $`R_{\mathrm{xbar}}(N) \approx 12.5N^2`$, and budgeting $0.85 \times 53\,200 = 45\,220$ units gives $43\,344$ (`81.5%`) at $N=23$ and $45\,528$ (`85.6%`) at $N=24$. Hence $`N_{\mathrm{model-max}}=23`$ is a formula ceiling, not measured die capacity: `Estimated LCs`, datasheet `LUT6`, and post-route `SLICE_LUTX` are distinct counters.

For a 16-channel scenario $`\lambda_{\text{ext}} = 120\text{ MHz}`$ ($`\lambda_{\text{effective}} = 150\text{ MHz}`$, $`N_{\text{min-stable}} = 13`$) and objective $`J(N) = \frac{N \cdot 1\,597 + 12.5 N^2}{53\,200} + 0.008 \cdot \mathbb{E}[T_{\text{wait}}(N)]`$:
- with an artificial cap $`N_{\text{eff}} = \min(N, 16)`$, the minimum occurs at **$N = 16$** ($J(16) = 1.5005$, $\rho = 0.75$, $`\mathbb{E}[T_{\text{wait}}] = 120\text{ ns}`$);
- for an independent-request stream without a global Dilworth ceiling ($`N_{\text{eff}} = N`$), the minimum shifts to **$N = 22$** ($J(22) = 1.1581$, $\rho = 0.545$, $`\mathbb{E}[T_{\text{wait}}] = 48\text{ ns}`$).

### A.5. Laboratory Latency Benchmark on `Zynq-7000` (`FCLK0 = 100 MHz`)

The table below summarizes measured and calculated latencies across configurations of the `Zynq-7000` testbed (from the `CFG-R` hardware gate to the Linux software loop):

**Table A.5. Laboratory and modeled latency metrics on the `Zynq-7000` platform (`FCLK0 = 100 MHz`):**

| Execution Level | Event Processing Mechanism | Latency | Jitter ($\sigma$) | Throughput / Note |
| :--- | :--- | :---: | :---: | :--- |
| **0a. Autonomous `CFG-R` Gate (HIL)** | Pin-to-pin from `JA1` stimulus edge to PMOD reaction edge, no BRAM read | **`10..20 ns`** (median `20 ns`) | `2.39 ns` | [AV-10](../Engineering/validation/experiments/AV-10/report.md): 100 events, analyzer resolution `10 ns`. |
| **0b. Programmable BRAM Pipeline `CFG-P`** | From service start to decision strobe, excluding queue and CDC | **8 cycles = `80 ns`**; pin-to-pin on idle core — **calculated** `105..115 ns` | `0` internal cycles | Ideal rate `12.5 MCPS` at 8-cycle interval; waiting depends on queue and arbitration (§5.3). |
| **1. Hardware Gate Core (PL STA)** | 1 evaluation cycle in RTL (`100 MHz`) | `10 ns` (critical path `4.514 ns`) | — | $`f_{\max} = 221.53\text{ MHz}`$ (isolated gate). |
| **2. MMIO Bus Transfer (PS–PL)** | 5 MMIO ops per transaction ($N=10\,000$) | **mean `84.941 μs`** (p99 `95.749`, max `204.180`) | `4.109 μs` | `10 588` transactions/s (PS–PL bus bottleneck). |
| **3. Linux userspace (ARM Cortex-A9)** | Predicate checking in OS ($N=10\,000$) | **mean `6.953 μs`** (p99 `7.366`, max `52.696`) | `0.942 μs` | `70 470` iterations/s (OS scheduler tails). |

**Appendix conclusion:** the specific core count is not an architectural constant — it is governed by task dependency profiles and actual physical P&R and STA (`OpenXC7` confirmed $N=2$ at `133.89 MHz`, $N=4$ at `103.73 MHz PASS`, and $N=8$ at `91.89 MHz`).
