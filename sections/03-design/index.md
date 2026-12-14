---
title: Design
has_children: false
nav_order: 4
---

# Chapter 3: Architectural Design, Distributed Protocols & Micro-Engine Specification

---

## 3.1 Architectural Philosophy: Nominal Market Propositions vs. Effective Hard Real-Time Bounds

The architectural design of **MicroShield** bridges high-level industrial governance and bare-metal cyber-physical execution. Translating the system requirements established in Chapter 2 (`FR-01..13`, `NFR-01..08`, `IR-01..06`) into a verifiable software blueprint requires a disciplined structure that prevents architectural drift while preserving deterministic hardware execution.

### 3.1.1 Top-Down Hierarchical Decomposition (C4 & DDD Synthesis)

To establish full structural traceability from human stakeholder interactions down to microcontroller register operations, the design specification follows a **Top-Down Hierarchical Zoom-In** combining the **C4 Modelling Approach** (Context, Containers, Components, Code) with **Domain-Driven Design (DDD)**:

1. **Level 1 — System Context & Bounded Contexts (Section 3.2):** Partitioning the problem space into three internal DDD Bounded Contexts (*Edge Inspection & Containment*, *Fleet Supervision & Shadow Audit*, and *MLOps, Data Fusion & Code Generation*) fed off-runtime by upstream academic corpora, ACN advisories, and the vendor's internal honeypot campaign, governed by formal model integrity patterns (*Shared Kernel*, *Anti-Corruption Layer*, *Customer-Supplier*, and *Conformist*).
2. **Level 2 — Distributed Infrastructure & Deployment Topology (Section 3.3):** Mapping logical containers onto physical Hardware-in-the-Loop microcontrollers (**STM32F407RE**), orchestrated **Docker Compose** verification clusters, and the segregated **Off-Runtime Vendor Cloud VPS** hosting the Low-Interaction IIoT Honeypot, unified through multi-artifact ANSI C99 compilation (`libmicroshield.a`, `libmicroshield.so`, and `ms_edge_node_daemon`).
3. **Level 3 — Inter-Tier Telecommunications & Interaction Patterns (Section 3.4):** Specifying the 32-bit aligned, **24-Byte binary framing protocol** (`CRC-16-CCITT`), asynchronous handshake sequences, message flow graphs, and fault-tolerant distributed mechanisms (*Heart-beats*, *Timeouts*, *Atomic Rollback*, and *Authenticated Downlink Commands*).
4. **Level 4A — Host Tier Bifurcation: `Dashield` Hexagonal & OOP Architecture (Section 3.5):** Zooming into the pure-Python supervisory suite, detailing the **Hexagonal (Ports & Adapters)** layering, **Event Sourcing / CQRS** telemetry persistence, the **5-Tab Object-Oriented MVC Console**, the **Gang-of-Four (GoF) Design Patterns**, the vendor snapshot validation gate (`FR-13`), and the mathematical formulation of multi-corpus Exploratory Data Analysis (EDA) and Hybrid Concept Drift detection.
5. **Level 4B — Edge Tier Bifurcation: `libmicroshield` ANSI C99 Micro-Architecture (Section 3.6):** Zooming down to the silicon boundary, justifying natural 12-byte struct alignment, **Fixed-Point Integer (`Q8`) arithmetic** via Flash Look-Up Tables (empirically benchmarked against hardware FPU execution in **Appendix A**), flat static node-array tree representation (`ms_tree_node_t[]`), and the **5-State Leaky-Bucket Mitigation Finite-State Machine (FSM)**.

---

### 3.1.2 The Nominal-vs-Effective Dichotomy: Translating Market "Zero" into Hard Real-Time Worst-Case Bounds

In industrial Digital Transformation initiatives—particularly when retrofitting brownfield Operational Technology (OT), healthcare cold-chain controllers, and critical transport infrastructures—technology adoption faces a strict operational constraint: plant directors and firmware engineers reject security retrofits that threaten control-loop stability or require hardware capital expenditure (CapEx). In executive and commercial value propositions, this expectation is framed as nominal **"Zero" impact mandates**: *Zero Latency*, *Zero Memory Expansion*, and *Ultra-Low-Power Drain*.

In physical systems engineering and hard real-time computer science, absolute zero does not exist—except for dynamic heap allocation (`0 Bytes` via `malloc`), which can be structurally avoided. Every instruction executed by a CPU consumes finite clock cycles, occupies finite static memory bytes, and dissipates finite electrical energy ($E = \int V_{\text{DD}} \cdot I_{\text{DD}}(t)\,dt$).

MicroShield resolves this tension through a formal **Nominal-vs-Effective Engineering Dichotomy**: each nominal "Zero" market proposition is translated into a **strict, verifiable Worst-Case Engineering Bound** enforced across all valid and adversarial input loads. Table 3.1 formalizes this translation across all critical system dimensions.

| Dimension | Nominal Market Value Proposition (Executive / Retrofit Mandate) | Effective Hard Real-Time Engineering Bound (Worst-Case Target) | Architectural Mechanism & Hardware Verification |
| :--- | :--- | :--- | :--- |
| **Execution Latency** | **"Zero-Latency" Inline Inspection**<br>*(No perceptible delay on physical actuator control loops)* | **Deterministic Micro-Latency Bound:**<br>$\text{WCET} \le 1,500\text{ CPU clock cycles}$ per frame ($\le 8.9\,\mu\text{s}$ on STM32F407RE @ $168\text{ MHz}$), with execution jitter $< 20\text{ cycles}$. | Bounded $O(1)$ sliding-window feature extraction + $O(D)$ integer tree traversal ($D \le 8$) + $256\text{-Byte}$ Flash LUT. Empirically verified via hardware `DWT->CYCCNT` (**Appendix A**). |
| **Dynamic Heap Memory** | **"Zero-Memory" Heap Footprint**<br>*(Immunity to memory leaks and fragmentation over multi-year uptime)* | **Zero Dynamic Allocation:**<br>$\text{Heap Usage} = 0\text{ Bytes}$ (`0` calls to `malloc`, `calloc`, `realloc`, or `free` across the edge codebase). | Freestanding ANSI C99 compilation (`-std=c99 -pedantic`); caller-allocated static context structures (`ms_context_t`). Verified via ELF symbol-table inspection (`nm` / `objdump`). |
| **Static RAM & Stack** | **"Zero-Expansion" Hardware Retrofit**<br>*(Deployable within spare SRAM margins of legacy brownfield MCUs)* | **Micro-Static RAM Budget:**<br>`.bss`/`.data` $\le 128\text{ Bytes}$ per interface context; worst-case call stack $\le 96\text{ Bytes}$ ($< 0.12\%$ of STM32F407RE $192\text{ KB}$ SRAM). | Naturally aligned 12-byte feature vector (`ms_feature_vec_t`), non-recursive iterative loops, and avoidance of FPU register-stacking overhead (`S0..S31` untouched). |
| **Non-Volatile Flash** | **Minimal Firmware Footprint**<br>*(Coexists with existing RTOS and PLC application binaries)* | **Compact `.text` & `.rodata` Budget:**<br>$\text{Total Flash} \le 4.0\text{ KB}$ ($< 0.8\%$ of STM32F407RE $512\text{ KB}$ Flash), including engine code, LUT, and tree nodes. | Zero external C library dependencies (`IR-02`); compact 8-byte tree node struct (`ms_tree_node_t`) requiring $\le 2,040\text{ Bytes}$ for a full depth-8 binary tree. |
| **Energy Consumption** | **"Ultra-Low-Power" Operation**<br>*(Negligible thermal and battery impact on field sensor nodes)* | **Sub-Microjoule Inspection & Sleep Duty-Cycling:**<br>$\Delta E \le 1.2\,\mu\text{J}$ per inspected frame; rapid return to low-power state between frames. | Event-driven execution avoiding busy-wait polling; autonomous peripheral RX interrupt masking (`USART_CR1_RXNEIE`) during `LOCKDOWN_L3` and CPU sleep entry via `__WFI` (Wait-For-Interrupt). |
| **Telemetry Bandwidth** | **"Zero-Contention" Supervision**<br>*(Out-of-band monitoring never starves primary fieldbus traffic)* | **Strict Serial Link Cap:**<br>$\text{UART Load} \le 2.0\%$ of a standard $115,200\text{ bps}$ diagnostic link ($\le 230\text{ Bytes/s}$ nominal). | Fixed **24-Byte binary frame** (vs. $> 250\text{ Bytes}$ for verbose JSON) combined with asymmetric stratified benign sampling ($1:K$ and $\epsilon$-boundary filtering). |

*Table 3.1: Formal engineering translation between Nominal Market Value Propositions and Effective Hard Real-Time Worst-Case Bounds.*

---

### 3.1.3 Algorithmic Paradigm Defense: Why a Single Depth-Constrained CART Decision Tree ($D \le 8$)

A foundational design decision in MicroShield is the exclusive adoption of the **Classification and Regression Tree (CART)** paradigm (Breiman et al., 1984) across its detection architecture, deliberately rejecting multi-algorithmic model bloat (such as Deep Neural Networks, Recurrent Neural Networks, Support Vector Machines, or opaque multi-tree forests) on the detection path. Rather than treating the Decision Tree as a compromise dictated by hardware scarcity, architectural analysis demonstrates that a depth-constrained CART model ($D \le 8$) represents a **Pareto-optimal choice** across accuracy, determinism, memory safety, and regulatory auditability:

1. **Empirical Parity on Reference IIoT Benchmarks (Minimal Accuracy Trade-Off):**  
   Empirical evidence from the foundational cybersecurity literature refutes the assumption that deep learning is required to classify structured network flow and packet telemetry:
   * In the **Edge-IIoTset** benchmark study (Ferrag et al., 2022, Section VI.A, Fig. 5), the authors evaluate Decision Trees (DT), Random Forests (RF), Support Vector Machines (SVM), K-Nearest Neighbors (KNN), and Deep Neural Networks (DNN) across $20.9\text{ million}$ IoT/IIoT records. In binary intrusion detection, **the Decision Tree achieves $99.98\%$ accuracy**, virtually matching the $99.99\%$ achieved by computationally intensive DNN and SVM models.
   * Furthermore, as reported by Ferrag et al. (2022, Section II.E, Table I) on the industrial **X-IIoTID** corpus, **the Decision Tree achieves the highest classification performance of all evaluated algorithms ($99.54\%$ binary accuracy and $99.49\%$ multi-class accuracy)**, outperforming both Deep Neural Networks and Gated Recurrent Units (GRUs).
   * Conversely, in the **Bot-IoT** benchmark (Koroniotis et al., 2019, Table 13), training recurrent neural architectures (RNN and LSTM) on flow features requires between **$6,636\text{ s}$ ($1.8\text{ hours}$) and $14,073\text{ s}$ ($3.9\text{ hours}$)** of compute time while still suffering from elevated fall-out rates ($9.8\%\text{–}20.5\%$) on full feature sets. Deploying such models onto a microcontroller sacrifices determinism and memory safety for a negligible ($0.01\%$) theoretical margin.

2. **Strict $O(D)$ Worst-Case Execution Determinism vs. Matrix Multiplication Latency:**  
   In a neural network (MLP/CNN/LSTM) or linear-kernel SVM, inference requires evaluating dense dot products ($\mathbf{W}\mathbf{x} + \mathbf{b}$) and non-linear activation functions ($\tanh$, $\text{sigmoid}$, $\text{softmax}$) across all input dimensions and hidden layers. Even when quantized to `int8`, a small 3-layer MLP with 32 hidden neurons executes over $1,300$ Multiply-Accumulate (MAC) operations per frame. By contrast, a binary Decision Tree of maximum depth $D \le 8$ evaluates **at most $8$ scalar integer comparisons (`if (vec[feat_idx] <= threshold)`)** along a single root-to-leaf path. Unvisited subtrees are never evaluated, enforcing a strict, data-independent upper bound of $O(D)$ operations.

3. **Intrinsic Ante-Hoc Glass-Box Interpretability vs. Post-Hoc Black-Box Approximations:**  
   As established by Rudin (2019), high-stakes safety and security domains should avoid *post-hoc explanations* (such as SHAP or LIME applied to neural networks or multi-tree ensembles), which compute local approximations that can be unfaithful to the underlying model and are unfeasible at microsecond line rates. A CART Decision Tree is **intrinsically interpretable (*ante-hoc Glass-Box*) by mathematical construction**: every leaf node (`matched_rule_id`) corresponds to a unique, deterministic conjunction of physical threshold predicates:
   $$\text{Path}(\text{Leaf}_k) = \bigwedge_{j=1}^{d_k} \Big( x_{f_j} \;\bowtie_j\; \theta_j \Big), \quad \bowtie_j \in \{\le, >\}, \; d_k \le D$$
   When an anomaly is flagged during an incident (such as a suspected Danfoss `CVE-2025-41451` command injection or a BBT SE port scan), the edge node emits the 16-bit `rule_id`, allowing the `Dashield` console to reconstruct the exact physical cause of the alert in $O(1)$ lookup time without approximation error.

4. **Asymmetric Dual-Depth CART Unification (Shallow Edge CART vs. Unconstrained Host CART):**  
   To address the **Silent False Negative (FN)** problem (`FR-09`) without abandoning Glass-Box interpretability by introducing an opaque forest or neural network on the server, MicroShield employs an **Asymmetric Dual-Depth CART Architecture**:
   * **On the Edge (`libmicroshield`):** The transpiled classifier is a **Depth-Bounded Quantized CART Tree ($D \le 8$)** optimized for wire-speed execution ($\le 1,500\text{ cycles}$) and static Flash storage. Because pruning to $D \le 8$ coarsens decision boundaries near split thresholds, stealthy attacks crafted close to threshold boundaries may evade detection.
   * **On the Host (`Dashield` Shadow Auditor):** The `ShadowAuditVerifierService` evaluates the stratified benign sample stream (`msg_type = 0x04`) using an **Unconstrained Host CART Verifier** (an unpruned CART model operating in 64-bit floating-point precision with deeper split granularity, e.g., $D_{\text{host}} \in [16, 25]$, and full historical context). Because the host verifier remains a single CART tree, whenever it unmasks a stealthy False Negative (`UNMASKED_FN`) inside an edge-approved benign frame, it simultaneously provides the analyst with an exact, human-readable **Host Glass-Box Boolean Path** explaining which fine-grained split the shallow edge tree lacked.

| Architectural Criterion | Support Vector Machine (SVM) | Deep / Recurrent Neural Net (DNN / LSTM) | Multi-Tree Ensemble (Random Forest) | **MicroShield Dual-Depth CART ($D_{\text{edge}} \le 8$ / $D_{\text{host}}$ Unconstrained)** |
| :--- | :--- | :--- | :--- | :--- |
| **Edge Inference Complexity** | $O(N_{\text{SV}} \cdot d)$ dot products | $O(\sum_{l} n_{l-1} \cdot n_l)$ MACs + activations | $O(T \cdot D)$ across $T$ trees ($T \approx 100$) | **Strictly $O(D)$ scalar comparisons ($\le 8$ integer branches)** |
| **Execution Time Jitter** | High (FPU pipeline & SV count) | High (activation LUTs, cache misses) | Moderate-High (multi-tree pointer chasing) | **Minimal ($< 20\text{ clock cycles}$ across all input paths)** |
| **Edge Runtime Arithmetic** | `float32` or scaled `int16` | `float32` or `int8` tensor quantization | Integer or `float32` voting | **Native Fixed-Point Integer (`uint8_t` / `uint16_t` / `uint32_t`)** |
| **Edge Memory Allocation** | Large static SV matrix in Flash | Static `tensor_arena` SRAM ($\ge 16\text{ KB}$) | Large multi-tree Flash footprint ($\ge 64\text{ KB}$) | **Zero scratchpad RAM; $\le 2\text{ KB}$ static array in `.rodata`** |
| **Explainability Paradigm** | Opaque hyperplane (post-hoc SHAP) | Black-Box (post-hoc LIME/SHAP) | Grey-Box (aggregated voting across $T$ trees) | **Intrinsic Ante-Hoc Glass-Box on both Edge and Host** |
| **Edge-IIoTset Binary Acc.** *(Ferrag et al., 2022)* | $99.99\%$ | $99.99\%$ | $99.99\%$ | **$99.98\%$ (Pareto-optimal accuracy-to-resource ratio)** |
| **Boundary Margin Inspection** | Full hyperplane distance division | Softmax entropy approximation | Vote-fraction variance across $T$ trees | **Native $O(1)$ check: `abs(x[i] - node.threshold) <= eps`** |

*Table 3.2: Multi-criteria architectural justification of the Asymmetric Dual-Depth CART architecture against alternative classification paradigms.*

---

### 3.1.4 Data Freshness vs. Reproducibility: Off-Runtime Vendor Honeypot Consolidation

A sound software architecture must reconcile two competing engineering forces in cybersecurity ML: **Evolvability** (the ability to adapt to real-world attacks emerging after static academic corpora were frozen) and **Reproducibility** (the requirement that automated tests and CI/CD pipelines yield deterministic, non-flaky outcomes).

As analyzed in Section 1.4, **Bot-IoT (2018)** and **Edge-IIoTset (2022)** provide rigorous Day-0 baselines, yet corporate secrecy, **GDPR** personal-data restrictions on raw IP traces, and **NDA** constraints over critical infrastructures prevent continuous public release of fresh operational `.pcap` files. Conversely, wiring a live Internet-facing threat collector directly into customer production networks or CI/CD runners would introduce severe security risks and non-deterministic test behavior.

MicroShield resolves this conflict by designing threat-intelligence acquisition as a **strictly decoupled, off-runtime internal vendor lifecycle** (`VS-01`, `FR-13`):
* Operated exclusively by the vendor's internal maintenance team on a segregated cloud VPS—with **zero operational involvement by customer personas** (**Taddeo**, **Lentina**, **Zanni**)—a containerized Low-Interaction IIoT Honeypot captures real unsolicited attack traffic (**Appendix B**).
* An internal consolidation pipeline strips source IP identifiers (GDPR data minimization), filters scanner noise and potential *data poisoning* probes, projects valid payloads into the canonical 8-feature `Q8` integer space, rebalances classes against benign baseline traffic, and freezes the output into an **immutable, versioned CSV snapshot** (`microshield-honeypot-vX.Y.csv`).
* `Dashield` and the automated CI/CD verification matrix exclusively consume these versioned, hash-verified snapshots, preserving deterministic reproducibility while enabling continuous real-world dataset evolution.

---

## 3.2 Domain-Driven Design (DDD), Bounded Contexts & Global Component Architecture

Descending from system-level invariants to the first level of structural decomposition (**Level 1 Zoom-In**), MicroShield is structured through **Domain-Driven Design (DDD)** (Evans, 2003). In a heterogeneous cyber-physical ecosystem spanning bare-metal ANSI C99 firmware and high-level Python MLOps orchestration, enforcing a single monolithic data model across all tiers would cause severe architectural friction: embedded real-time invariants (static memory, fixed-width registers, zero heap) conflict directly with analytical workflows (vectorized dataframes, persistent audit logs, interactive web views).

### 3.2.1 Bounded Contexts & Polysemic Ubiquitous Language

To preserve model cohesion and adhere to the Single Responsibility Principle (SRP), the internal software architecture is partitioned into **three explicit Bounded Contexts**, fed off-runtime by upstream baseline and internal vendor honeypot sources. Within each Bounded Context, the **Ubiquitous Language** assigns a unique, unambiguous software type to core domain concepts, explicitly resolving **polysemy** across boundaries:

1. **Bounded Context 1 — Edge Inspection & Containment Context (`libmicroshield` in ANSI C99, Apache 2.0):**  
   Encompasses the synchronous wire-speed execution domain on the microcontroller. Every concept is reified as a fixed-width, statically allocated C99 type (`stdint.h`). A *Network Frame* is a transient, zero-copy memory pointer (`ms_frame_t`); a *Feature Vector* is a 12-byte register-aligned struct (`ms_feature_vec_t`); and a *Decision Tree* is an immutable, flat array of 8-byte nodes (`ms_tree_node_t[]`) stored in Flash `.rodata`.
2. **Bounded Context 2 — Fleet Supervision & Shadow Audit Context (`Dashield` Operational Plane in Python):**  
   Encompasses out-of-band telemetry ingestion, real-time fleet health monitoring, asymmetric False Negative hunting, and regulatory reporting. Within this boundary, a *Telemetry Frame* is an immutable, timestamped `TelemetryEvent` value object; an *Alert* is a stateful `AnomalyIncident` aggregate root persisted in an append-only SQLite Write-Ahead Log (WAL); and the *Decision Tree* is represented both as a human-auditable boolean rule dictionary (`GlassBoxRuleMap`) and as an **Unconstrained Host CART Verifier** (`ShadowAuditVerifierService`).
3. **Bounded Context 3 — MLOps, Data Fusion & Code Generation Context (`Dashield` Analytical Plane in Python):**  
   Encompasses offline and drift-triggered statistical processing, multi-corpus dataset harmonization (**Bot-IoT** + **Edge-IIoTset** + **ACN Advisories** + frozen vendor honeypot snapshots), Exploratory Data Analysis (EDA), depth-constrained CART training ($D \le 8$), and C99 source-to-source transpilation. Network traffic is modeled as a vectorized `FeatureMatrix` (`numpy`/`pandas`), concept drift as probability distribution divergence (`DriftMetrics` via PSI and Kolmogorov-Smirnov statistics), and the *Decision Tree* as a trainable Scikit-Learn estimator (`DecisionTreeClassifier`) paired with an Abstract Syntax Tree (`C99TreeAST`) for code generation.

[![MicroShield DDD Context Map](../../puml/des-00-ddd-context-map.svg)](../../puml/des-00-ddd-context-map.svg)  
*(Click on the diagram to open the full-resolution vector graphic)*  
*Figure 3.1: Domain-Driven Design (DDD) Context Map illustrating the three internal Bounded Contexts, the off-runtime upstream sources (public corpora and internal vendor honeypot snapshots), the Shared Kernel, and Model Integrity Patterns.*

Table 3.3 formalizes the **Ubiquitous Language** across the three Bounded Contexts, showing how polysemic domain concepts map onto context-specific software types without semantic leakage.

| Ubiquitous Domain Concept | Bounded Context 1: Edge Inspection & Containment (ANSI C99) | Bounded Context 2: Fleet Supervision & Shadow Audit (Python Operational) | Bounded Context 3: MLOps, Data Fusion & Code Gen (Python Analytical) |
| :--- | :--- | :--- | :--- |
| **Network Traffic Unit** | `ms_frame_t` (*Zero-copy pointer to raw ISR buffer + arrival timestamp*) | `TelemetryEvent` (*Immutable domain event unpacked from 24B serial frame*) | `CorpusRecord` / `NDArray` (*Row vector in harmonized training matrix*) |
| **8-D Feature Vector** | `ms_feature_vec_t` (*12-Byte naturally aligned C99 struct in `Q8` integer math*) | `FeatureSnapshot` (*Immutable Value Object attached to incident logs*) | `FeatureDistribution` (*Statistical series for Pearson CC, Entropy & PSI*) |
| **Classification Model** | `ms_tree_node_t[]` (*Flat 8-Byte/node `const` array in `.rodata` Flash*) | `GlassBoxRuleMap` & `ShadowAuditVerifierService` (*Rule lookup + Unconstrained CART*) | `ConstrainedCARTModel` & `C99TreeAST` (*Trained $D \le 8$ estimator + C99 builder*) |
| **Containment State** | `ms_fsm_state_t` (*5-state Leaky-Bucket register controlling MCU RX IRQ*) | `NodeHealthState` (*Entity state tracking fleet quarantine & downlink ACK*) | `ThreatScenarioProfile` (*Simulation descriptor for CI/CD regression gates*) |
| **Detection Discrepancy** | `is_boundary_sample` (*1-bit flag set when $\|x_i - \theta_i\| \le \epsilon$ during traversal*) | `UnmaskedFNAlert` & `VerifiedFPOverride` (*Audited discrepancy entities*) | `FeedbackSampleWeight` (*Up-weighted training instances for drift adaptation*) |

*Table 3.3: Ubiquitous Language dictionary and polysemic type mapping across the three Bounded Contexts.*

---

### 3.2.2 Model Integrity Patterns & Boundary Governance

Because Bounded Contexts exchange artifacts across technology and trust boundaries, changes in one context or malformed data from external environments risk corrupting adjacent models. Following Evans (2003), MicroShield enforces four explicit **Model Integrity Patterns**:

1. **Shared Kernel (`ms_types.h` $\leftrightarrow$ `dashield/domain/shared_kernel.py`):**  
   Bounded Contexts 1, 2, and 3 share a minimal, strictly locked **Shared Kernel** defining the cross-platform binary contract: (i) the exact field ordering, bit-width, and `Q8` scaling of the 8-feature vector (`12 Bytes`), (ii) the **24-Byte binary telemetry/command frame layout** (`0xAA55` magic header + `CRC-16-CCITT`), and (iii) the enumerated constants for verdicts (`ms_class_t`) and FSM states (`ms_fsm_state_t`). Keeping this kernel minimal ensures internal refactoring in Python or C99 does not break wire compatibility.
2. **Anti-Corruption Layer (`ACL`) at Untrusted Boundaries:**  
   Two dedicated ACL adapters shield internal domain models from untrusted input formats:
   * *`BinaryStreamACLAdapter` (Protecting Context 2):* Raw serial UART lines (`/dev/ttyACM0`) and TCP sockets are vulnerable to byte truncation, electromagnetic noise, and framing desynchronization. This ACL hunts for the `0xAA55` sync word, verifies the `CRC-16-CCITT` polynomial (`0x1021`), enforces little-endian unpacking, and discards malformed frames before instantiating clean `TelemetryEvent` objects.
   * *`MultiCorpusHarmonizerACL` & `VendorSnapshotValidator` (Protecting Context 3):* Public datasets (**Bot-IoT** 2018 Argus flow tables and **Edge-IIoTset** 2022 Zeek/TShark CSVs), national bulletins (**ACN / CSIRT Italia**), and vendor honeypot captures (**Appendix B**) use heterogeneous schemas. This ACL enforces `FR-13` (confirming absence of raw IP fields for GDPR, rejecting poisoned/duplicate records, verifying class balance) and maps all valid records into the canonical 8-feature `Q8` integer space.
3. **Customer-Supplier (`Context 3 [Upstream]` $\rightarrow$ `Context 1 [Downstream]` & `Vendor Honeypot` $\rightarrow$ `Context 3`):**  
   In model delivery, the Python transpiler (`Context 3`) acts as Upstream Supplier to the C99 runtime (`Context 1`), which enforces strict downstream acceptance invariants: $D \le 8$, freestanding C99 fixed-width types, zero `malloc`, Apache 2.0 copyright header (`IR-06`), and zero warnings under `-Wall -Wextra -Werror -pedantic`. Similarly, the internal vendor honeypot campaign acts as an off-runtime Supplier delivering schema-compliant frozen CSV snapshots to Context 3.
4. **Conformist (`External Public Corpora & ACN Bulletins [Upstream]` $\rightarrow$ `Context 3 [Downstream]`):**  
   Because external academic institutions (UNSW Canberra, Guelma University) and agencies (ACN, CISA) publish datasets and CVE advisories unilaterally, Context 3 adopts a **Conformist** posture toward their raw file formats, confining all translation logic inside `MultiCorpusHarmonizerACL`.

| Junction / Boundary | Upstream Context (`U`) | Downstream Context (`D`) | DDD Integrity Pattern | Technical Enforcement & Verification Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **Cross-Tier Binary Contract** | Peer Relationship (`Ctx 1` $\leftrightarrow$ `Ctx 2` $\leftrightarrow$ `Ctx 3`) | Peer Relationship (`Ctx 1` $\leftrightarrow$ `Ctx 2` $\leftrightarrow$ `Ctx 3`) | **Shared Kernel** | Cross-language unit tests asserting `sizeof(ms_telemetry_frame_t) == 24` in C99 and `struct.calcsize() == 24` in Python. |
| **Serial / Socket Telemetry Ingress** | `Ctx 1` (Edge UART / Socket Stream) | `Ctx 2` (Fleet Supervision Domain) | **Anti-Corruption Layer (`ACL`)** | `BinaryStreamACLAdapter` enforces `0xAA55` sliding sync, `CRC-16-CCITT` verification, and strict type validation against fuzz streams. |
| **Public Corpus & ACN Ingestion** | External Academic Corpora & ACN Bulletins | `Ctx 3` (MLOps & EDA Pipeline) | **Conformist + ACL** | `MultiCorpusHarmonizerACL` translates heterogeneous flow/packet columns and SI units into the canonical 8-feature `Q8` domain. |
| **Vendor Honeypot Snapshot Intake** | Off-Runtime Internal Vendor Honeypot (`VS-01`) | `Ctx 3` (MLOps & EDA Pipeline) | **Customer-Supplier + ACL** | `VendorSnapshotValidator` enforces `FR-13` (GDPR IP-strip check, anti-poisoning bounds, deduplication, and class-balance ratio). |
| **Transpiled C99 Model Delivery** | `Ctx 3` (`C99TreeTranspilerFactory`) | `Ctx 1` (`libmicroshield` C99 Engine) | **Customer-Supplier** | CI/CD gate compiles `ms_tree_model.h` with `gcc -std=c99 -Werror -pedantic`, verifies Apache 2.0 header (`IR-06`), and checks bit-identity. |
| **Closed-Loop Drift Feedback** | `Ctx 2` (Verified FPs & Unmasked FNs) | `Ctx 3` (Drift Retraining Orchestrator) | **Customer-Supplier** | `SQLiteWALRepository` exports schema-validated discrepancy batches (`VERIFIED_FP`, `UNMASKED_FN`) directly into the retraining buffer. |

*Table 3.4: Summary of DDD Model Integrity Patterns governing internal and upstream context boundaries.*

---

### 3.2.3 Global Component Architecture & Architectural Styles Synthesis

Zooming into the component level (**C4 Level 2/3 Synthesis**), MicroShield combines two distinct **Architectural Styles** tailored to the physical constraints of each tier, as illustrated in Figure 3.2:

1. **Tier 1 (Edge Node) — Event-Driven Pipelined Filter Architecture:**  
   Inside the microcontroller, `libmicroshield` is structured as a synchronous, zero-copy **Pipe-and-Filter** pipeline triggered by hardware network ingress events (Interrupt Service Routines or RTOS DMA callbacks). Each stage is a bounded-state C99 function operating on caller-allocated stack/static structures:
   $$\texttt{Raw Frame} \xrightarrow{\texttt{ms\_extract\_features()}} \texttt{12B Vector} \xrightarrow{\texttt{ms\_evaluate\_tree()}} \texttt{Verdict + RuleID} \xrightarrow{\texttt{ms\_update\_fsm()}} \texttt{HW Action + 24B Frame}$$
   This style avoids thread-synchronization locks, dynamic queues, and context-switch overhead on the critical path.
2. **Tier 2 (Host Orchestrator) — Hexagonal Architecture (Ports & Adapters) with Internal Event Bus:**  
   Inside `Dashield`, Bounded Contexts 2 and 3 are unified under a **Hexagonal Architecture** (Cockburn, 2005; Evans, 2003). All dependencies point strictly **inwards** toward the pure-Python Domain & Application Core (`DashieldOrchestratorFacade`, `ShadowAuditVerifierService`, `ConceptDriftAndGaugeService`, `C99TreeTranspilerFactory`). External technologies—physical UART serial ports (`PySerial`), virtual Docker TCP sockets, C99 FFI bindings, SQLite WAL persistence, and the 5-Tab interactive web console—are isolated as pluggable **Inbound and Outbound Adapters** implementing abstract **Ports**. Internally, asynchronous decoupling between the ingestion adapter and the analytical services is achieved via an in-memory **Publish-Subscribe Event Bus (`TelemetryEventBus`)**, ensuring that shadow auditing or drift calculations do not block serial packet reception.

[![Global Component Architecture](../../puml/des-01-architecture-components.svg)](../../puml/des-01-architecture-components.svg)  
*(Click on the diagram to open the full-resolution vector graphic)*  
*Figure 3.2: Global Component Architecture illustrating the Event-Driven Pipelined C99 Library (`Apache 2.0`) on Tier 1 and the Hexagonal (Ports & Adapters) Python Orchestrator on Tier 2.*

---

## 3.3 Distributed Infrastructure, Containerization & Hardware-in-the-Loop Deployment

Descending from logical components to physical and virtualized infrastructure (**Level 2 Zoom-In**), MicroShield spans three strictly separated deployment zones: (1) the **Physical Hardware-in-the-Loop (HIL) MCU**, (2) the **Customer / CI Docker Compose Verification Cluster**, and (3) the **Off-Runtime Vendor Cloud VPS** hosting the isolated Low-Interaction IIoT Honeypot. Decoupling these environments ensures build reproducibility (`NFR-07`), automated continuous integration (`IR-05`), and zero blast-radius spillover between Internet-facing threat capture and industrial OT operations.

[![MicroShield Deployment Topology](../../puml/des-02-deployment-topology.svg)](../../puml/des-02-deployment-topology.svg)  
*(Click on the diagram to open the full-resolution vector graphic)*  
*Figure 3.3: UML Deployment Diagram illustrating the physical HIL target (`STM32F407RE`), the containerized Docker Compose cluster (`172.28.0.0/16`), and the segregated off-runtime vendor Honeypot VPS.*

---

### 3.3.1 Dual-Target Execution Model: Physical HIL Tier vs. Virtualized Edge Fleet

As depicted in Figure 3.3, the runtime edge architecture supports two protocol-compatible execution environments converging onto the same `Dashield` instance:

1. **Physical Hardware-in-the-Loop (HIL) Tier (`STM32F407RE Nucleo-64`):**  
   Represents the primary cyber-physical field target. Powered by an **STMicroelectronics STM32F407RET6** microcontroller featuring a 32-bit **ARM Cortex-M4F** core running at $168\text{ MHz}$, $512\text{ KB}$ Flash, $192\text{ KB}$ SRAM ($128\text{ KB}$ system SRAM + $64\text{ KB}$ Core Coupled Memory), and a hardware Data Watchpoint and Trace (`DWT`) unit providing single-cycle execution profiling via `DWT->CYCCNT`. The board communicates out-of-band with the host over its ST-LINK V2-1 Virtual COM Port (`/dev/ttyACM0`) at **$115,200\text{ bps}$ (`8N1`)**, streaming 24-byte `CRC-16-CCITT` telemetry frames and receiving authenticated downlink commands.
2. **Virtualized Edge Fleet Tier (`Container 1..N: edge-node-01 .. edge-node-0N`):**  
   To support deterministic system testing, automated CI/CD verification on cloud runners, and multi-node fleet orchestration without wiring $N$ physical boards to a workstation, the exact same ANSI C99 library runs inside lightweight containers orchestrated via **Docker Compose**. Each `edge-node` container runs a native C99 daemon (`ms_edge_node_daemon`) coupled with a configurable **Synthetic Workload & Stress Thread** (reproducing idle conditions as well as concurrent heavy CPU matrix multiplication and Nov 2026 attack vectors), streaming 24-byte binary frames over a virtual serial-over-TCP socket (`dashield-orchestrator:9999`) inside the isolated Docker bridge network (`172.28.0.0/16`).

---

### 3.3.2 Multi-Artifact C99 Compilation Strategy: Static Archive (`.a`), Shared Object (`.so`) & Edge Daemon

To maintain strict cross-platform fidelity (`IR-01`, `NFR-07`), packet inspections across physical MCUs, virtualized Docker edge nodes, and automated Python test suites execute the genuine compiled ANSI C99 code of `libmicroshield`, avoiding mock re-implementations of the detection logic in Python. Without source-code forks (`0` `#ifdef` algorithmic branches), the build pipeline compiles the C99 source tree into three binary artifacts (Table 3.5):

1. **Static Library Archive (`libmicroshield.a`):**  
   Cross-compiled via `arm-none-eabi-gcc` (ARM Cortex-M4 bare-metal, both locally and inside automated GitHub Actions build matrices) and native `gcc` (POSIX). On bare-metal/RTOS MCUs lacking a dynamic OS loader, the linker binds `libmicroshield.a` directly into the `.elf`/`.bin` firmware image, mapping executable code into `.text`, the Shannon entropy LUT and tree node array into Flash `.rodata`, and per-interface contexts into `.bss`.
2. **Position-Independent Shared Object (`libmicroshield.so`):**  
   Compiled with `-fPIC -shared` on POSIX hosts so Python's `ctypes` Foreign Function Interface can load the genuine C99 symbols in-memory for bit-exact cross-tier verification (`AC-FR-03`) and sub-second live hot-reloading after CART transpilation (`FR-11`).
3. **Standalone C99 Edge Node Daemon (`ms_edge_node_daemon`):**  
   Statically linked against `libmicroshield.a` and deployed as `PID 1` inside each `edge-node-01..0N` Docker container to emulate physical MCU ingress loops and serial framing over TCP sockets.

| Binary Artifact | Compiler & Flags | Target Runtime Environment | Linkage & Memory Binding | Primary Engineering Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **`libmicroshield.a`** *(ARM Bare-Metal)* | `arm-none-eabi-gcc -std=c99 -O2 -mcpu=cortex-m4 -Wall -Wextra -Werror -pedantic` | Physical **STM32F407RE** MCU (Bare-Metal / FreeRTOS) | Static compile-time linkage into `.elf` firmware (`Flash` `.text`/`.rodata`, `SRAM` `.bss`) | Wire-speed inline packet inspection and hardware `DWT->CYCCNT` profiling (**Appendix A**). |
| **`libmicroshield.a`** *(POSIX Static)* | `gcc -std=c99 -O2 -Wall -Wextra -Werror -pedantic` | Linux Host / CI Runners / C99 Unit Test Binaries | Static linkage into C test executables and `ms_edge_node_daemon` | Native C99 unit testing, `ASan`/`UBSan` fuzzing (`10M` frames), and local benchmarks. |
| **`libmicroshield.so`** *(POSIX Shared)* | `gcc -std=c99 -O2 -fPIC -shared -Wall -Wextra -Werror -pedantic` | `dashield-orchestrator` Container (`ctypes` FFI Bridge) | Dynamic runtime loading into Python process memory via `ctypes.CDLL` | In-memory C99 execution from Python, bit-identity tests, and live tree hot-reloading. |
| **`ms_edge_node_daemon`** *(Container Binary)* | `gcc -std=c99 -O2` + static link with `libmicroshield.a` | Docker Containers `edge-node-01 .. edge-node-0N` | Standalone ELF executable (`PID 1` inside container) | Multi-node fleet simulation streaming 24-byte `CRC-16` telemetry over virtual TCP serial links. |

*Table 3.5: Multi-artifact compilation matrix ensuring genuine ANSI C99 execution across physical hardware, virtualized containers, and Python FFI test harnesses.*

---

### 3.3.3 Container Orchestration, Poetry Runtime Isolation & SQLite WAL Concurrency

Within the customer/CI deployment stack, environment reproducibility (`IR-03`, `IR-05`) is enforced by combining **Poetry** (`pyproject.toml` + cryptographically pinned `poetry.lock`, `virtualenvs.in-project = true`) with **Docker Compose**. Inside `dashield-orchestrator`, two OS processes—`dashield-collector` (high-frequency writer daemon on `/dev/ttyACM0` and `9999/tcp`) and `dashield-web` (interactive 5-Tab MVC server on `:8501`)—share `dashield_audit.db` using **SQLite Write-Ahead Logging (`PRAGMA journal_mode=WAL;`)**, preventing `SQLITE_BUSY` lock contention between concurrent readers and writers without requiring a heavyweight external RDBMS container.

---

### 3.3.4 Off-Runtime Vendor Honeypot VPS Deployment & Network Hardening

To execute the real-world threat acquisition campaign (`VS-01`, `FR-13`, documented empirically in **Appendix B**) without endangering customer industrial networks, developer residential LANs, or CI/CD reproducibility, the Low-Interaction IIoT Honeypot (`dashield-honeypot`) is deployed on a **dedicated, segregated public cloud VPS** owned and operated solely by the vendor:

1. **Public Reachability via Static IPv4 & Docker Port Mapping:** The cloud provider assigns a dedicated static public IPv4 address to the VPS. Docker Engine runs `dashield-honeypot` with explicit port publishing (`-p 502:502 -p 1883:1883 -p 8080:8080`), exposing lightweight Python protocol emulators for Modbus/TCP, MQTT, and a decoy refrigeration controller web interface directly to unsolicited Internet scanners, botnets, and exploit crawlers.
2. **Container Sandboxing & Egress Firewall Hardening (`OUTPUT DROP`):** Because an Internet-facing decoy is intentionally probed by hostile actors, defense-in-depth containment is enforced at two layers:
   * *Container Layer:* The image runs as an unprivileged non-root UID, with a read-only root filesystem (`--read-only`), dropped Linux capabilities (`--cap-drop=ALL`), and strict CPU/memory quotas via Linux *cgroups*, mounting only a bounded append-only log volume.
   * *Host Firewall Layer (`ufw`/`iptables`):* Inbound rules admit traffic exclusively on decoy ports (`502`, `1883`, `8080`) plus key-authenticated administrative SSH restricted to the maintainer's IP. Crucially, **outbound traffic defaults to `OUTPUT DROP`**, preventing the VPS from ever being abused as a stepping stone or DDoS amplifier against third parties.
3. **Off-Runtime Snapshot Hand-Off:** At the end of each capture window, the vendor maintainer retrieves the raw logs over an encrypted administrative channel, executes the offline GDPR IP-stripping, anti-poisoning, and class-rebalancing script (`FR-13`), and commits only the resulting immutable, anonymized CSV snapshot into the versioned training artifact store.

| Service / Resource Name | Deployment Zone | Container Image / Driver | Network & Port Policy | Storage & Orchestration Policy |
| :--- | :--- | :--- | :--- | :--- |
| **`dashield-orchestrator`** *(Supervisor & MLOps)* | Customer / CI Docker Host | Multi-stage (`python:3.11-slim` + `gcc` + `poetry`) | Host `8501:8501/tcp` (Web UI)<br>Internal `9999/tcp` (Fleet Bridge) | Named volume `dashield_data:/app/data`; optional HIL `/dev/ttyACM0`; HTTP healthcheck (`15s`). |
| **`edge-node-01 .. 0N`** *(Virtual C99 Fleet)* | Customer / CI Docker Host | Custom C99 build (`ubuntu:22.04` + `ms_edge_node_daemon`) | Outbound TCP $\rightarrow$ `dashield-orchestrator:9999` on `microshield-net` | Read-only config mount for `ms_tree_model.h`; scales via `--scale edge-node=N`. |
| **`microshield-net` & `dashield_data`** | Customer / CI Docker Host | Docker `bridge` (`172.28.0.0/16`) & `local` named volume | Internal DNS isolation for customer/CI verification stack | Persists `dashield_audit.db` (SQLite WAL), harmonized CSVs, and exported NIS 2 / CRA dossiers. |
| **`dashield-honeypot`** *(Off-Runtime Decoy)* | **Segregated Vendor Cloud VPS** *(Not in Customer Compose)* | Hardened Python decoy (`--read-only`, non-root, `--cap-drop=ALL`) | Public IPv4 ingress on `:502`, `:1883`, `:8080`; **Host `OUTPUT DROP` egress firewall** | Bounded capture log volume; offline GDPR sanitization into frozen CSV snapshots (**Appendix B**). |

*Table 3.6: Deployment orchestration specification separating the Customer/CI Docker Compose stack from the off-runtime Vendor Honeypot VPS.*

---

## 3.4 Inter-Tier Telecom Protocol, 24-Byte Binary Framing & Distributed Interaction Patterns

Descending to **Level 3** of the architectural hierarchy, this section specifies the telecommunications protocol governing the out-of-band link between the constrained C99 edge tier (`libmicroshield`) and the Python supervision tier (`Dashield`). In distributed systems engineering, networked components coordinate their actions exclusively by passing messages across potentially noisy or bandwidth-limited channels. Designing this communication substrate requires formalizing three orthogonal dimensions: (1) **In-Transit Data Representation & Wire Efficiency**, (2) **Interaction Patterns & Message Flow Graphs**, and (3) **Distributed Fault-Tolerance, Heart-Beats & Security Mechanisms**.

### 3.4.1 Wire-Efficiency Trade-Off Analysis: Why a Fixed 24-Byte Binary Frame (`192 Bits`)

Selecting the wire serialization format directly constrains both real-time determinism (`NFR-01`) and out-of-band serial bandwidth (`NFR-05`). On a bare-metal microcontroller connected via an out-of-band diagnostic UART ($115,200\text{ bps}$, `8N1` framing), text-based encodings such as JSON or XML prove unsuitable:

1. **Avoidance of Formatting Latency & Heap Risks:**  
   Formatting a JSON alert string in C requires invoking `snprintf()`, which performs base-10 integer-to-ASCII conversions, typically consumes $> 5,000\text{ CPU clock cycles}$, and—in several embedded standard library implementations (`newlib`)—can trigger hidden dynamic heap allocations (`malloc`), violating `IR-02` and `NFR-02`. Populating a fixed 24-byte C99 structure requires only direct register-to-memory store instructions (`STR`/`STRH`/`STRB`), completing in under $45\text{ clock cycles}$.
2. **Mathematical Proof of UART Bandwidth Compliance (`NFR-05`):**  
   On a standard `8N1` asynchronous serial interface ($1\text{ start bit} + 8\text{ data bits} + 0\text{ parity} + 1\text{ stop bit} = 10\text{ physical line bits per byte}$), transmitting a frame of $L_{\text{bytes}} = 24\text{ Bytes}$ requires $L_{\text{bits}} = 240\text{ line bits}$. At a baud rate of $B = 115,200\text{ bps}$ ($11,520\text{ Bytes/s}$), the wire transmission time $T_{\text{tx}}$ of a single MicroShield frame is:
   $$T_{\text{tx}} = \frac{24\text{ Bytes} \times 10\text{ bits/Byte}}{115,200\text{ bits/s}} = 2.083\text{ ms}$$
   Under a nominal industrial workload of $100\text{ frames/s}$ with a stratified benign shadow-sampling ratio of $1:K = 1:20$ ($5\text{ audit frames/s}$) plus $1\text{ periodic heartbeat every } 5\text{ s}$, steady-state telemetry throughput is:
   $$R_{\text{telemetry}} = (5.2\text{ frames/s}) \times 24\text{ Bytes/frame} = 124.8\text{ Bytes/s} \implies \text{Channel Load} = \frac{124.8}{11,520} = 1.08\% \le 2.0\% \text{ (`NFR-05`)}$$
   By comparison, an equivalent 260-byte JSON payload would consume $1,352\text{ Bytes/s}$ ($11.7\%$ link load) and over $22.5\text{ ms}$ of transmission blocking per alert.

| Serialization Criterion | Verbose Text (JSON / XML) | Schema-Based Binary (Protobuf / CBOR) | **MicroShield 24-Byte Fixed Binary Frame** |
| :--- | :--- | :--- | :--- |
| **Wire Payload Size** | $240\text{–}320\text{ Bytes}$ per message | $38\text{–}56\text{ Bytes}$ (Varint tags & length prefixes) | **Fixed at $24\text{ Bytes}$ ($192\text{ bits}$ / $6 \times 32\text{-bit words}$)** |
| **UART Wire Time (@ 115.2 kbps)** | $20.8\text{–}27.7\text{ ms}$ per frame | $3.3\text{–}4.9\text{ ms}$ per frame | **Exactly $2.083\text{ ms}$ per frame** |
| **Nominal Link Utilization** | $11.7\%\text{–}15.6\%$ (*Violates `NFR-05`*) | $2.1\%\text{–}3.0\%$ (*Marginal*) | **$1.08\%$ steady-state (*Satisfies $\le 2.0\%$ `NFR-05`*)** |
| **C99 Serialization Complexity** | $O(N)$ ASCII formatting (`snprintf` $> 5,000\text{ cycles}$) | $O(N)$ Varint bit-shifting + third-party `nanopb` dep | **$O(1)$ direct struct copy + LUT CRC-16 ($< 180\text{ cycles}$)** |
| **Memory Alignment & Padding** | Unaligned variable-length string buffer | Unaligned variable-length byte stream | **Natural 32-bit & 64-bit word alignment ($0\text{ padding bytes}$)** |
| **Bit-Error Detection** | None native (relies on fragile syntax parsing) | None native (corrupt Varint breaks parser state) | **Built-in 16-bit ITU-T `CRC-16-CCITT` (`0x1021`) trailer** |

*Table 3.7: Quantitative trade-off comparison between wire serialization formats for constrained out-of-band telemetry.*

---

### 3.4.2 Structural Anatomy of the 24-Byte Binary Frame (Metadata, Payload & CRC-16)

In accordance with distributed message-passing theory, every inter-tier frame is partitioned into three logical segments—**Distributed Metadata (`8 Bytes`)**, **Domain Payload (`14 Bytes`)**, and **Transport Integrity Trailer (`2 Bytes`)**—arranged across six naturally aligned 32-bit words (`Word 0` .. `Word 5`), as illustrated in Figure 3.4 and detailed in Table 3.8.

[![MicroShield 24-Byte Binary Frame Layout](../../puml/des-04-binary-frame-layout.svg)](../../puml/des-04-binary-frame-layout.svg)  
*(Click on the diagram to open the full-resolution vector graphic)*  
*Figure 3.4: Structural layout of the 24-byte (192-bit) binary telemetry and command frame aligned across six 32-bit words.*

| Word | Byte Offset | Field Identifier | C99 Type | Segment Role | Bit-Level Semantics & Engineering Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Word 0** | `0x00 - 0x01` | `sync_word` | `uint16_t` | **Metadata** *(Framing)* | Magic synchronization header (`0xAA55` = `10101010 01010101` in binary). Alternating bit pattern maximizes clock transitions and allows the receiver ACL to re-lock frame boundaries after line noise. |
| **Word 0** | `0x02` | `msg_type` | `uint8_t` | **Metadata** *(Routing)* | Discriminates protocol message classes: `0x00`=Sync Ping, `0x01`=Node Descriptor, `0x02`=Heartbeat, `0x03`=Anomaly Alert, `0x04`=Shadow Audit Sample, `0x10`=Reset FSM Cmd, `0x11`=OTA Tree Push, `0x20`=ACK, `0x21`=NACK. |
| **Word 0** | `0x03` | `node_id` | `uint8_t` | **Metadata** *(Identity)* | Unique identifier of the edge node (`0x01..0xFE`, with `0xFF` reserved for fleet-wide broadcast). Enables a single `Dashield` instance to supervise up to $254$ nodes per gateway. |
| **Word 1** | `0x04 - 0x07` | `seq_ts` | `uint32_t` | **Metadata** *(Ordering)* | Monotonic millisecond timestamp / frame sequence number. Supports idempotency, detects dropped frames on the serial link, and provides causal ordering for Event Sourcing. |
| **Word 2** | `0x08` | `verdict` | `uint8_t` | **Payload** *(Decision)* | Edge CART classification output: `0`=`BENIGN_TRAFFIC`, `1`=`ANOMALY_DOS_FLOOD`, `2`=`ANOMALY_SCAN_PROBE`, `3`=`ANOMALY_INJECTION`. |
| **Word 2** | `0x09` | `fsm_state` | `uint8_t` | **Payload** *(Containment)* | Current state of the 5-stage mitigation FSM: `0`=`NORMAL`, `1`=`SUSPICIOUS`, `2`=`THROTTLED_L1`, `3`=`QUARANTINED_L2`, `4`=`LOCKDOWN_L3`. |
| **Word 2** | `0x0A - 0x0B` | `rule_id` | `uint16_t` | **Payload** *(Glass-Box)* | Unique identifier of the matched decision-tree leaf node (`matched_rule_id`), enabling $O(1)$ reconstruction of the exact ante-hoc boolean rule path on the host console. |
| **Word 3** | `0x0C - 0x0F` | `feat_iat` | `uint32_t` | **Payload** *(Vector Pt. 1)* | Extracted Inter-Arrival Time delta (`iat_delta_us`) in microseconds. Primary discriminator for volumetric floods and high-rate scanning sweeps. |
| **Word 4** | `0x10 - 0x11` | `feat_len` | `uint16_t` | **Payload** *(Vector Pt. 2)* | Raw ingress frame payload length in bytes (`0..65,535`). Essential for distinguishing tiny probe packets from oversized buffer-overflow payloads. |
| **Word 4** | `0x12` | `feat_ent` | `uint8_t` | **Payload** *(Vector Pt. 3)* | Normalized Shannon byte entropy in `Q8` fixed-point format (`0..255` mapping $[0.0, 8.0]\text{ bits/byte}$). Primary discriminator for command injections (`CVE-2025-41451`). |
| **Word 4** | `0x13` | `feat_rate` | `uint8_t` | **Payload** *(Vector Pt. 4)* | Sliding-window packet rate accumulator (`pkt_rate_win`). Captures sustained burst intensity across the circular observation window. |
| **Word 5** | `0x14 - 0x15` | `aux_meta` | `uint16_t` | **Payload** *(Context/Auth)* | Dual-purpose field: in Uplink (`0x03`/`0x04`), packs the remaining compact feature flags (`proto_id`, `jitter_win`, `conn_fan_in`, and the `is_boundary_sample` bit); in Downlink (`0x10`/`0x11`), carries the 16-bit HMAC/token authentication tag. |
| **Word 5** | `0x16 - 0x17` | `crc16` | `uint16_t` | **Trailer** *(Integrity)* | **ITU-T CRC-16-CCITT** checksum computed over bytes `0x00..0x15` using generator polynomial $G(x) = x^{16} + x^{12} + x^5 + 1$ (`0x1021`, initial value `0xFFFF`). |

*Table 3.8: Byte-by-byte specification of the 24-byte MicroShield binary protocol frame.*

---

### 3.4.3 Complementary Protocol Modeling: Sequence Diagram & Message Flow Graph

To specify dynamic protocol behavior unambiguously, MicroShield combines **three complementary formal representations**:
1. **Temporal Interaction Sequence (`Figure 3.5`):** Captures chronological lifelines, synchronous inline inspection, asynchronous uplink streaming (all anomaly alerts `0x03` vs. stratified/boundary benign shadow samples `0x04`), host verification against the **Unconstrained Host CART Verifier**, and authenticated downlink override commands (`0x10`).
2. **Protocol Message Flow Graph (`Figure 3.6`):** Models the protocol as a directed graph where nodes represent distinct message types (`msg_type`) colored by role (*Initiator* vs. *Responder*) and directed edges define the sole admissible replies, including periodic liveness cycles and NACK retry loops.
3. **Participant State Machine (`Figure 3.11` in Section 3.6):** Models internal state transitions of the edge mitigation controller driven by incoming frames and downlink commands.

[![UART Handshake and Telemetry Sequence](../../puml/des-05-uart-handshake-sequence.svg)](../../puml/des-05-uart-handshake-sequence.svg)  
*(Click on the diagram to open the full-resolution vector graphic)*  
*Figure 3.5: UML Sequence Diagram detailing link initialization, zero-copy inline inspection, asymmetric telemetry streaming (`0x03` Alert vs. `0x04` Shadow Audit verified by Unconstrained Host CART), and authenticated downlink reset (`0x10`).*

[![Protocol Message Flow Graph](../../puml/des-09-protocol-message-graph.svg)](../../puml/des-09-protocol-message-graph.svg)  
*(Click on the diagram to open the full-resolution vector graphic)*  
*Figure 3.6: Directed Message Flow Graph specifying admissible message transitions, role responsibilities, periodic heartbeat loops, and NACK retry paths.*

---

### 3.4.4 Distributed Fault-Tolerance, Heart-Beats, Rollback Recovery & Downlink Authentication

Industrial deployments are subject to serial cable disconnects, electromagnetic interference (EMI), and spoofing attempts on diagnostic links. To provide distributed resilience, the protocol implements five core reliability patterns:

1. **Periodic Heart-Beats & Dead-Node Detection (`MSG_HEARTBEAT_BEACON = 0x02`):**  
   During quiet periods with zero anomalies, a silent node would be indistinguishable from a crashed or disconnected MCU. Every edge node therefore emits a 24-byte `MSG_HEARTBEAT_BEACON` every $T_{\text{hb}} = 5,000\text{ ms}$, carrying its current `fsm_state` and cumulative benign packet counter. If `dashield-collector` receives no valid frame from `node_id` within $T_{\text{dead}} = 3 \times T_{\text{hb}} = 15.0\text{ s}$, the node is marked `UNREACHABLE / OFFLINE` and an infrastructure alert is logged.
2. **Timeouts & Bounded Exponential Backoff Retries on Downlink Commands:**  
   When `Dashield` issues a critical downlink command (`CMD_RESET_FSM = 0x10` or `CMD_OTA_TREE_PUSH = 0x11`), it starts a $T_{\text{timeout}} = 500\text{ ms}$ acknowledgment timer. Upon receiving `MSG_CMD_NACK_ROLLBACK (0x21)` or timer expiry without `MSG_CMD_ACK (0x20)`, the transport adapter retries up to $N_{\text{max}} = 3\text{ times}$ using **Exponential Backoff** ($T_{\text{retry}, k} = 500\text{ ms} \times 2^{k-1}$, i.e., $500\text{ ms}, 1,000\text{ ms}, 2,000\text{ ms}$) before reporting link failure.
3. **Checkpoints & Atomic Rollback Recovery on OTA Tree Updates (`CMD_OTA_TREE_PUSH`):**  
   When broadcasting an updated Decision Tree (`ms_tree_node_t[]`, up to $64\text{ nodes} \times 8\text{ Bytes} = 512\text{ Bytes}$) over the serial link, a mid-transmission power drop or serial error must never leave the edge classifier in a half-written state. The C99 engine maintains a **Dual-Bank Shadow Table (Checkpoint Pattern)**: incoming OTA nodes write into an inactive staging buffer while live packet inspection continues uninterrupted on `ms_active_tree_ptr`. Only after the final frame passes `CRC-16-CCITT` validation and structural depth verification ($D \le 8$, cycle-free) does the MCU perform an **atomic pointer swap** (`ms_active_tree_ptr = ms_staging_tree_buf`) and emit `MSG_CMD_ACK`. Any failure discards the staging buffer (automatic rollback to the last known-good checkpoint) and returns `MSG_CMD_NACK_ROLLBACK`.
4. **Downlink Command Authentication & Replay Prevention:**  
   To prevent an attacker with serial-bus access from unlocking a quarantined node via spoofed `CMD_RESET_FSM` frames, every downlink command requires a monotonic sequence counter (`seq_ts > last_cmd_ts`, defeating replay attacks) and a 16-bit authentication tag in `aux_meta` computed via a pre-shared lightweight keyed hash over `(sync_word || msg_type || node_id || seq_ts || shared_secret)`.

| Distributed Feature | Protocol Mechanism in MicroShield | Governing Parameters | Failure Mode Mitigated |
| :--- | :--- | :--- | :--- |
| **Heart-Beats** | Periodic `MSG_HEARTBEAT_BEACON (0x02)` emitted by every edge node | $T_{\text{hb}} = 5.0\text{ s}$; Dead threshold $T_{\text{dead}} = 15.0\text{ s}$ | Silent power loss, severed UART cable, or frozen MCU watchdog. |
| **Timeouts & Retries** | Stop-and-Wait ARQ with Exponential Backoff on Downlink Commands | $T_{\text{timeout}} = 500\text{ ms}$; $N_{\text{max}} = 3\text{ retries}$ ($0.5\text{s}, 1\text{s}, 2\text{s}$) | Transient EMI serial noise dropping a quarantine reset or OTA packet. |
| **Integrity Framing** | Sliding `0xAA55` sync hunter + `CRC-16-CCITT` (`0x1021`) verification | 16-bit sync word + 16-bit CRC trailer per 24B frame | Byte desynchronization, bit flips, and truncated serial buffers. |
| **Checkpoint & Rollback** | Dual-bank staging buffer + atomic pointer swap on `CMD_OTA_TREE_PUSH` | Verifies $D \le 8$ and full-table CRC before swap | Partial/corrupted OTA model update crashing the inline C99 classifier. |
| **Authentication & Anti-Replay** | Monotonic `seq_ts` check + 16-bit keyed authentication tag in `aux_meta` | Rejects any command with $\texttt{seq\_ts} \le \texttt{last\_cmd\_ts}$ | Spoofed `CMD_RESET_FSM` attempting to unlock a node during an active attack. |

*Table 3.9: Summary of distributed systems fault-tolerance, recovery, and security mechanisms implemented in the 24-byte protocol.*


---

## 3.5 Host Tier Design: `Dashield` Hexagonal Architecture, Pure-Python OOP Hierarchy, Multi-Corpus EDA & 5-Tab MVC Console

At **Level 4A** of the architectural decomposition, the system design bifurcates into its two runtime tiers. This section specifies **`Dashield`**, the host-side fleet supervision, exploratory data analysis, shadow auditing, and MLOps transpilation suite.

### 3.5.1 Black-Box Context, Single-Language Stack Unification & Package Structure

Viewed as a black-box subsystem within the distributed topology, `Dashield` ingests three primary input streams: (1) real-time 24-byte binary telemetry frames arriving from the edge fleet over UART or TCP sockets, (2) harmonized reference corpora (**Bot-IoT** 2018, **Edge-IIoTset** 2022), machine-readable **ACN / CSIRT Italia** advisories, and frozen GDPR-sanitized CSV snapshots delivered off-runtime by the vendor's internal honeypot lifecycle (`FR-13`, **Appendix B**), and (3) interactive governance commands from customer personas (**Taddeo Pallabà**, **Lentina Gigi**, and **Zanni Giorgioni**). From these inputs, `Dashield` produces four structured outputs: (i) real-time visual telemetry and ante-hoc Glass-Box rule traces, (ii) unmasked False Negative discrepancy alerts verified by the **Unconstrained Host CART Verifier**, (iii) dependency-free ANSI C99 decision-tree headers (`ms_tree_model.h`, licensed under **Apache License 2.0** per `IR-06`), and (iv) statutory **NIS 2** (< 24h) and **EU CRA** compliance dossiers.

To eliminate polyglot serialization overhead, inter-process communication (IPC) friction, and schema impedance mismatch between statistical/MLOps routines (`scikit-learn`, `scipy`, `numpy`, `pandas`) and the interactive presentation layer, `Dashield` adopts a **Single-Language Stack Unification** strategy: the entire host suite is engineered in statically type-annotated Python (`>= 3.10`) managed via Poetry (`IR-03`).

To prevent the architectural entanglement common in monolithic data-science scripts—where UI rendering, database queries, and analytical pipelines become tightly coupled—the codebase is partitioned into five hierarchical sub-packages enforcing the **Hexagonal (Ports & Adapters)** inward dependency rule:

```text
dashield/
├── __init__.py                   # Package metadata & semantic version (__version__)
├── domain/                       # Innermost Hexagon: Zero external library dependencies
│   ├── __init__.py
│   ├── exceptions.py             # Custom domain exception hierarchy (DashieldError, ...)
│   ├── models.py                 # TelemetryEvent (Value Object), AnomalyIncident (Aggregate Root)
│   ├── shared_kernel.py          # 8-Feature schema, 24B binary layout constants & enums
│   └── utils.py                  # StatisticalAndCryptoUtils (@staticmethod CRC-16, Q8 Entropy, PSI)
├── ports/                        # Abstract Interfaces (Python ABCs)
│   ├── __init__.py
│   ├── observer.py               # TelemetryObserver (ABC for event-driven consumers)
│   └── transport.py              # TelemetryTransportPort (ABC for physical/virtual links)
├── adapters/                     # Outermost Infrastructure & Anti-Corruption Implementations
│   ├── __init__.py
│   ├── acl_stream.py             # BinaryStreamACLAdapter (0xAA55 sync & CRC-16 unpacker)
│   ├── acl_vendor_snapshot.py    # VendorSnapshotValidator (FR-13 GDPR, anti-poisoning & balance)
│   ├── repository_sqlite.py      # SQLiteWALRepository (Event Sourcing + CQRS persistence)
│   └── transports.py             # PhysicalUartTransport, VirtualTcpTransport, NativeC99FfiTransport
├── services/                     # Application & MLOps Core Orchestration
│   ├── __init__.py
│   ├── drift_shadow.py           # ShadowAuditVerifierService (Unconstrained CART & Readiness Gauge)
│   ├── eda_fusion.py             # MultiCorpusEDAEngine (Multi-source harmonization & EDA)
│   ├── facade.py                 # DashieldOrchestratorFacade (Unified entry point for UI/CLI)
│   └── transpiler.py             # C99TreeTranspilerFactory (CART D<=8 & Apache 2.0 C99 builder)
└── ui/                           # Stateful Object-Oriented MVC Presentation Layer
    ├── __init__.py
    ├── base_view.py              # DashboardTabView (Abstract Template Method base class)
    └── tabs.py                   # 5 Concrete Tab View subclasses + Global Readiness Header
```

---

### 3.5.2 Object-Oriented Design Principles, Visibility Encapsulation & Class Hierarchy

The internal architecture of `Dashield` applies core Object-Oriented Programming (OOP) principles—**Encapsulation**, **Information Hiding**, **Inheritance**, **Polymorphism (Liskov Substitution Principle)**, and **Single Responsibility**—as modeled in the UML Class and Package Diagram in Figure 3.7.

[![Dashield Python OOP Class Diagram](../../puml/des-10-python-oop-class-diagram.svg)](../../puml/des-10-python-oop-class-diagram.svg)  
*(Click on the diagram to open the full-resolution vector graphic)*  
*Figure 3.7: UML Class and Package Diagram of the `dashield` Python suite, highlighting DDD Building Blocks, GoF Design Patterns, `VendorSnapshotValidator` (`FR-13`), attribute visibility (`-` private, `#` protected, `+` public), `__slots__`, `@classmethod` constructors, `@staticmethod` utilities, and polymorphic overriding.*

To uphold maintainability, memory discipline, and defect resilience across the host codebase, every class adheres to six structural OOP invariants:

1. **Attribute Visibility Restriction & Memory Bounding (`__private`, `_protected`, `@property`, `__slots__`):**  
   Standard Python objects maintain a dynamic per-instance dictionary (`__dict__`), allowing arbitrary runtime attribute injection and adding memory overhead. High-volume domain types (`TelemetryEvent`, `AnomalyIncident`) declare an explicit **`__slots__` tuple**, disabling `__dict__`, fixing the admissible attribute set at class definition time, and reducing per-event heap overhead during telemetry bursts. Internal state is stored in **private attributes (`__attr`**, triggering Python's name mangling) or **protected attributes (`_attr`** in abstract base classes), exposed solely via read-only **`@property` getters** and invariant-enforcing setters.
2. **Multiple Constructors via Class Method Factories (`@classmethod`):**  
   Because Python permits one `__init__` method per class, object instantiation from heterogeneous sources is encapsulated through `@classmethod` constructors:
   * **`TelemetryEvent` Factories:**  
     (i) `TelemetryEvent.__init__(...)`: canonical constructor validating integer invariants;  
     (ii) `TelemetryEvent.from_raw_bytes(cls, frame: bytes) -> TelemetryEvent`: unpacks a 24-byte wire buffer via `struct.unpack("<HBBIIBBHIHBHH", frame)` after checking `0xAA55` and `CRC-16-CCITT`;  
     (iii) `TelemetryEvent.from_c99_struct(cls, res: MsInspectionResult) -> TelemetryEvent`: builds a domain event directly from an in-memory `ctypes.Structure` returned by `libmicroshield.so`;  
     (iv) `TelemetryEvent.from_csv_record(cls, row: Mapping[str, Any]) -> TelemetryEvent`: constructs an event from a harmonized dataset row during offline verification.
   * **`AnomalyIncident` Factories:**  
     (i) `AnomalyIncident.from_edge_alert(cls, event: TelemetryEvent, rule_path: str) -> AnomalyIncident`: instantiates an incident from an inline C99 alert (`msg_type == 0x03`);  
     (ii) `AnomalyIncident.from_unmasked_fn(cls, event: TelemetryEvent, host_path: str) -> AnomalyIncident`: instantiates a high-priority discrepancy incident when `ShadowAuditVerifierService` catches a silent False Negative (`msg_type == 0x04`), attaching the **Host Glass-Box Boolean Path** generated by the unconstrained host CART model.
3. **Polymorphic Inheritance & Method Overriding (`ABC` & Template Method):**  
   Three class hierarchies leverage inheritance and method overriding to separate stable contracts from concrete implementations:
   * *Transport Strategy Hierarchy (`TelemetryTransportPort`):* Declares abstract methods `open_channel()`, `read_frame()`, `send_command()`, and `close_channel()`, overridden by **`PhysicalUartTransport`** (`pyserial`), **`VirtualTcpTransport`** (non-blocking TCP sockets for Docker edge daemons), and **`NativeC99FfiTransport`** (`ctypes.CDLL("libmicroshield.so")`).
   * *Event Observer Hierarchy (`TelemetryObserver`):* Declares `on_telemetry_event(self, event: TelemetryEvent) -> None`, overridden by **`SQLiteWALRepository`** (Event Sourcing persistence) and **`ShadowAuditVerifierService`** (Unconstrained CART shadow auditing and sliding PSI monitoring).
   * *MVC Presentation Hierarchy (`DashboardTabView`):* Implements the **Template Method Pattern**. The base `render(self, facade: DashieldOrchestratorFacade) -> None` method orchestrates header rendering, executes the overridden **`_validate_user_inputs(self) -> bool`** guard inside a `try...except DashieldError` boundary, and delegates view rendering to the overridden **`_render_tab_content(self, facade)`** hook in each concrete tab subclass.
4. **Stateless Mathematical & Cryptographic Static Methods (`@staticmethod`):**  
   Pure computations without instance or class state are isolated as `@staticmethod` methods inside **`StatisticalAndCryptoUtils`**: `compute_crc16_ccitt()`, `compute_shannon_entropy_q8()`, `compute_psi()`, `compute_joint_entropy()`, and `compute_pearson_matrix()`.
5. **Value Equality, Hashing & String Representation (`__eq__`, `__hash__`, `__repr__`, `__str__`):**  
   Following DDD semantics, `TelemetryEvent` (*Value Object*) overrides `__eq__` and `__hash__` over its immutable attribute tuple, enabling set deduplication and dictionary keying. Conversely, `AnomalyIncident` (*Entity / Aggregate Root*) overrides `__eq__` and `__hash__` strictly on its immutable identifier (`__incident_id`). Both implement unambiguous `__repr__` and readable `__str__` representations.
6. **Defensive Error Handling, Docstrings & Static Type Annotations (`mypy`):**  
   Every public and protected symbol carries PEP 257 docstrings and PEP 484 type annotations verified via static analysis (`mypy`). Malformed serial frames, GDPR/poisoning violations, and invalid UI inputs are intercepted by a custom exception hierarchy rooted at `DashieldError` (`FramingSyncError`, `FramingCRCError`, `SnapshotPrivacyViolationError`, `DataPoisoningRejectionError`, `TranspilationConstraintError`, `UnauthorizedCommandError`).

| Class Name | Module | DDD / GoF Stereotype | Key OOP Features (`__slots__`, `@classmethod`, `@staticmethod`, Overriding) | Primary Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| **`TelemetryEvent`** | `domain.models` | `<<Value Object>>` | `__slots__`, 4 constructors (`__init__` + 3 `@classmethod`), `@property`, `__eq__`, `__hash__`, `__repr__`, `__str__` | Immutable representation of a 24-byte edge telemetry record and its 8-feature vector. |
| **`AnomalyIncident`** | `domain.models` | `<<Aggregate Root>>` | `__slots__`, 3 constructors (`__init__` + 2 `@classmethod`), private `__status`, identity `__eq__`/`__hash__` | Stateful lifecycle management of detected attacks, Verified FPs, and Unmasked FNs. |
| **`StatisticalAndCryptoUtils`** | `domain.utils` | `<<Stateless Utility>>` | 5 `@staticmethod` functions (`compute_crc16_ccitt`, `compute_psi`, `compute_joint_entropy`, etc.) | Pure mathematical utilities for CRC-16 checks, Q8 entropy, PSI, and multivariate EDA. |
| **`TelemetryTransportPort`** | `ports.transport` | `<<Strategy ABC>>` | Protected `_endpoint_uri`, `_is_connected`; 4 `@abstractmethod` signatures | Abstract contract decoupling `Dashield` from physical UART, TCP sockets, or C99 FFI. |
| **`PhysicalUartTransport`** | `adapters.transports` | `<<Concrete Strategy>>` | Inherits `TelemetryTransportPort`; overrides all 4 transport methods via `pyserial` | Communicates with physical **STM32F407RE** over `/dev/ttyACM0` (`115,200 bps`). |
| **`VirtualTcpTransport`** | `adapters.transports` | `<<Concrete Strategy>>` | Inherits `TelemetryTransportPort`; overrides all 4 transport methods over TCP sockets | Connects to containerized C99 edge daemons (`edge-node-01..0N`) in Docker Compose. |
| **`NativeC99FfiTransport`** | `adapters.transports` | `<<Concrete Strategy>>` | Inherits `TelemetryTransportPort`; overrides transport methods via `ctypes.CDLL("libmicroshield.so")` | Executes compiled C99 inspection in-memory for unit tests and local simulation. |
| **`SQLiteWALRepository`** | `adapters.repository_sqlite` | `<<Repository & Observer>>` | Inherits `TelemetryObserver`; overrides `on_telemetry_event`; manages concurrent SQLite WAL queries | Append-only Event Sourcing for incoming frames and CQRS read projections for the UI. |
| **`VendorSnapshotValidator`** | `adapters.acl_vendor_snapshot` | `<<ACL Gate / FR-13>>` | Private `__forbidden_columns`, `__max_attack_ratio`; enforces GDPR & anti-poisoning checks | Validates off-runtime vendor honeypot CSV snapshots before ingestion into MLOps training. |
| **`MultiCorpusEDAEngine`** | `services.eda_fusion` | `<<Domain Service>>` | Composes `VendorSnapshotValidator`; encapsulates univariate/multivariate statistical pipelines | Harmonizes **Bot-IoT**, **Edge-IIoTset**, **ACN**, and honeypot snapshots; computes Pearson CC & Joint Entropy. |
| **`ShadowAuditVerifierService`** | `services.drift_shadow` | `<<Observer & Verifier>>` | Inherits `TelemetryObserver`; overrides `on_telemetry_event`; maintains **Unconstrained Host CART** | Hunts silent False Negatives on benign samples (`0x04`) with Glass-Box rules and computes Readiness Index. |
| **`C99TreeTranspilerFactory`** | `services.transpiler` | `<<Builder / Factory>>` | Private `__max_depth <= 8`, `__license_header` (**Apache 2.0**); builds C99 AST & rule dictionary | Trains depth-bounded CART ($D \le 8$) and transpiles it into freestanding `ms_tree_model.h` (`IR-06`). |
| **`DashieldOrchestratorFacade`** | `services.facade` | `<<Facade Pattern>>` | Composes Transport, Repository, EDA, Shadow/Drift, and Transpiler behind a unified API | Single application entry point invoked by the 5-Tab MVC UI and CLI scripts. |
| **`DashboardTabView`** | `ui.base_view` | `<<Template Method ABC>>` | Concrete template method `render()`; abstract hooks `_validate_user_inputs()` and `_render_tab_content()` | Enforces uniform error boundaries, input validation, and layout across all 5 console tabs. |
| **`TelecomLinkTabView` .. `RedTeamComplianceTabView`** *(5 Classes)* | `ui.tabs` | `<<Concrete MVC Views>>` | 5 subclasses inheriting `DashboardTabView` and overriding validation/rendering hooks | Implement the 5 specialized interactive tabs of the `Dashield` web console. |

*Table 3.10: Specification of the 15 Python classes comprising `Dashield`, detailing OOP invariants, visibility rules, and GoF/DDD design patterns.*

---

### 3.5.3 Multi-Corpus Data Fusion, Vendor Snapshot Validation (`FR-13`) & Exploratory Data Analysis (EDA)

Before training and transpiling a CART model to C99, multi-source telemetry must undergo strict validation, harmonization, and **Exploratory Data Analysis (EDA)** inside `MultiCorpusEDAEngine`. MicroShield consolidates four complementary data sources spanning academic baselines, regulatory threat descriptors, and real-world vendor captures:
1. **Bot-IoT Corpus (Koroniotis et al., 2019):** High-volume smart-home MQTT traces and botnet volumetric/probing attacks (`DoS`, `DDoS`, `Port Scanning`, `OS Fingerprinting`) extracted via Argus flow metrics.
2. **Edge-IIoTset Corpus (Ferrag et al., 2022):** Seven-layer industrial IIoT perception traffic (`Modbus/TCP`, physical sensors) and payload-level `SQL Injection`, `XSS`, `Uploading`, `Backdoor`, and `Ransomware` traces extracted via Zeek and TShark (`ML-EdgeIIoT-dataset.csv`).
3. **ACN / CSIRT November 2026 Crisis Descriptors:** Structured profiles reproducing cold-chain setpoint tampering (`CVE-2025-41450/41451`), tunnel reconnaissance (`BBT SE`), and spoofed alert storms.
4. **Versioned Off-Runtime Vendor Honeypot Snapshots (`microshield-honeypot-vX.Y.csv`, Appendix B):** Real unsolicited Internet attack records captured on the vendor's segregated cloud VPS (`VS-01`), strictly separated from customer runtime networks.

#### Stage 1: Anti-Corruption Validation Gate (`VendorSnapshotValidator`, `FR-13`) & Sanitization
Before any vendor honeypot snapshot enters the training matrix, `VendorSnapshotValidator` enforces three non-negotiable gates:
1. **GDPR Anonymization Assertion (`verify_gdpr_anonymization`):** Scans schema headers and sample values against a forbidden-column set (`ip`, `saddr`, `daddr`, `src_ip`, `dst_ip`, `mac`) and IPv4/IPv6 regular expressions. Any snapshot containing unstripped network identifiers immediately raises `SnapshotPrivacyViolationError` and aborts ingestion.
2. **Anti-Poisoning & Scanner Noise Filter (`filter_anti_poisoning`):** Purges `NaN`/`Inf` values, exact replay duplicates, physically impossible feature tuples (e.g., negative `iat_delta_us` or `payload_entropy_q8 > 255`), and known high-frequency benign research-scanner signatures that could skew threshold splits if mislabeled as attacks.
3. **Class Rebalancing (`rebalance_against_baseline`):** Because an external honeypot collects exclusively unsolicited (attack-skewed) traffic under the *Zero-Legitimate-Traffic Assumption*, ingesting it raw would distort class priors and inflate edge False Positives. `rebalance_against_baseline()` caps the honeypot attack contribution relative to verified benign baseline traffic (`__max_attack_ratio`), maintaining a controlled benign-to-attack ratio across the four canonical MicroShield classes (`0 = BENIGN_TRAFFIC`, `1 = ANOMALY_DOS_FLOOD`, `2 = ANOMALY_SCAN_PROBE`, `3 = ANOMALY_INJECTION`).

#### Stage 2: Univariate & Multivariate Analytical/Visual EDA
On the harmonized, `Q8`-quantized 8-feature matrix, `MultiCorpusEDAEngine` executes both univariate and multivariate diagnostics:
* **Univariate Analysis (`compute_univariate_stats`):** Computes class-stratified parametric moments (mean $\mu_j$, standard deviation $\sigma_j$, skewness $\gamma_{1,j}$, kurtosis $\gamma_{2,j}$) and robust non-parametric quantiles (median $Q_2$, quartiles $Q_1, Q_3$, and $\text{IQR}_j = Q_3 - Q_1$), rendered in Tab 4 as interactive boxplots and histograms.
* **Multivariate Correlation & Joint Entropy Filter (`compute_multivariate_matrices`):** Implements the dual unsupervised evaluation methodology of Koroniotis et al. (2019, Sections 6.1 & 7.2)—computing the $8 \times 8$ **Pairwise Pearson Correlation Matrix** ($r_{jk}$) to verify low inter-feature redundancy and the $8 \times 8$ **Pairwise Shannon Joint Entropy Matrix** ($H(X_j, X_k) = -\sum_{u,v} P(X_{j,u}, X_{k,v}) \log_2 P(X_{j,u}, X_{k,v})$ over $B = 5$ discrete bins) to confirm high joint information richness—paired with supervised **Gini Impurity Feature Importance** ranking (Ferrag et al., 2022, Algorithm 4). Table 3.11 summarizes the cross-corpus feature harmonization mapping and statistical selection criteria; exact empirical matrices computed on the consolidated corpus are reported in Chapter 5 and inspected interactively in Tab 4.

| Index & C99 Field | Size & Type | Bot-IoT (2019) Source Mapping | Edge-IIoTset (2022) & Honeypot Source Mapping | Statistical Selection Criterion (Pearson CC & Joint Entropy) | Primary Threat Class Discriminated |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. `iat_delta_us`** | `4B` (`uint32_t`) | `dur / pkts`, inverse `srate` ($\mu\text{s}$) | `frame.time_delta`, `udp.time_delta`, decoy arrival $\Delta t$ | Low collinearity with payload size; strong positive skewness under flood bursts | **DoS / DDoS Floods** (ultra-short $\Delta t$) |
| **2. `payload_len`** | `2B` (`uint16_t`) | `bytes / pkts`, `sbytes` | `tcp.len`, `mqtt.len`, `mbtcp.len`, `http.content_length` | Collapses redundant byte/packet count columns into one orthogonal size metric | **Buffer Overflows & Empty SYN Probes** |
| **3. `proto_id`** | `1B` (`uint8_t`) | `proto_number` (`TCP`, `UDP`, `ICMP`, `ARP`) | Layer-4/7 protocol (`MQTT`, `Modbus/TCP`, `HTTP`, `DNS`) | Compact 8-bit integer encoding avoiding high-dimensional One-Hot expansion | **Protocol-Specific Exploits & Spoofing** |
| **4. `transport_flags`** | `1B` (`uint8_t`) | `flgs_number`, `state_number` (`RST`, `CON`, `REQ`) | `tcp.flags`, `tcp.connection.syn/rst/fin`, `mqtt.hdrflags` | High discriminative Gini gain for half-open handshakes & malformed flags | **TCP SYN Floods & OS Fingerprinting** |
| **5. `pkt_rate_win`** | `1B` (`uint8_t`) | `rate`, `srate`, `TnP_PSrcIP` (100-conn window) | Sliding-window frame arrival frequency | Captures sustained volumetric bursts orthogonal to single-frame `iat_delta_us` | **Sustained Volumetric Saturation** |
| **6. `jitter_win`** | `1B` (`uint8_t`) | `stddev`, `max - min` duration variance | Inter-arrival time dispersion $\sigma_{\Delta t}$ across window | High baseline joint entropy in Koroniotis et al. (2019, Table 8) | **Automated Botnet Scripts vs. Periodic IIoT** |
| **7. `conn_fan_in_win`** | `1B` (`uint8_t`) | `N_IN_Conn_P_DstIP`, `N_IN_Conn_P_SrcIP` | Distinct source/destination port & host cardinality | Top-10 combined CC/JE feature in Bot-IoT secondary evaluation (Table 9) | **Port Scanning Sweeps & Lateral Movement (BBT SE)** |
| **8. `payload_entropy_q8`** | `1B` (`uint8_t`) | Exfiltration / Keylogging payload randomness | Q8 Shannon entropy of `tcp.payload`, `mqtt.msg`, `mbtcp` & decoy payloads | High information density; orthogonal to rate metrics for low-rate stealthy payloads | **Command Injection & Setpoint Tampering (`CVE-2025-41451`)** |

*Table 3.11: Multi-corpus feature harmonization mapping across Bot-IoT, Edge-IIoTset, and sanitized vendor honeypot captures, alongside multivariate statistical selection rationale.*

---

### 3.5.4 Hybrid Concept Drift Mathematical Formulation & C99 AST Transpilation Engine

Once the baseline CART model is deployed to the edge fleet, `Dashield` continuously monitors whether evolving traffic patterns or newly unmasked evasion vectors require retraining. As shown in the UML Sequence Diagram in Figure 3.8, this lifecycle is coordinated by `ShadowAuditVerifierService` and `C99TreeTranspilerFactory`.

[![MLOps EDA, Drift and C99 Transpilation Sequence](../../puml/des-11-mlops-transpiler-sequence.svg)](../../puml/des-11-mlops-transpiler-sequence.svg)  
*(Click on the diagram to open the full-resolution vector graphic)*  
*Figure 3.8: UML Sequence Diagram of the closed-loop MLOps pipeline: `FR-13` snapshot validation, Multi-Corpus EDA, Hybrid Concept Drift evaluation, constrained CART retraining ($D \le 8$), and Apache 2.0 C99 header transpilation.*

#### Mathematical Formulation of the Hybrid Drift & Retraining Readiness Index
Relying exclusively on unsupervised covariate shift risks unnecessary retraining during benign workload changes, while relying exclusively on operator overrides responds too slowly to silent drift. MicroShield combines both signals into a **Hybrid Concept Drift Detection Model** grounded in two established statistical methods:

1. **Unsupervised Covariate Shift via Population Stability Index (PSI — Siddiqi, 2006):**  
   For each feature $j \in \{1 \dots 8\}$, the baseline training distribution $P_j$ and live sliding-window distribution $Q_j$ are partitioned into $B = 10$ decile bins. The symmetric Population Stability Index is computed as:
   $$\text{PSI}_j = \sum_{b=1}^{B} \left( P_{j,b} - Q_{j,b} \right) \cdot \ln\left( \frac{P_{j,b} + \delta}{Q_{j,b} + \delta} \right), \quad \delta = 10^{-6}$$
   Following Siddiqi's standard thresholds, $\text{PSI}_j < 0.10$ denotes stability, $0.10 \le \text{PSI}_j < 0.20$ indicates moderate shift, and **$\text{PSI}_{\max} = \max_j \text{PSI}_j \ge \tau_{\text{PSI}} = 0.20$** indicates a significant covariate shift warranting retraining. This is cross-checked by the two-sample **Kolmogorov-Smirnov statistic** $D_{\text{KS}, j} = \sup_x |F_{P,j}(x) - F_{Q,j}(x)|$.
2. **Supervised Error-Rate Accumulation (DDM Principle — Gama et al., 2004):**  
   Following the *Drift Detection Method (DDM)* principle, `ShadowAuditVerifierService` tracks operator-confirmed False Positives ($N_{\text{FP}}$) and Shadow-Audited Unmasked False Negatives ($N_{\text{FN}}$) accumulated since the last deployment against calibrated operational tolerances ($\tau_{\text{FP}} = 10$, $\tau_{\text{FN}} = 3$, prioritizing silent evasion).
3. **Composite Retraining Readiness Index ($R_{\text{index}} \in [0\%, 100\%]$):**  
   The three normalized drift signals are aggregated via convex weights ($w_{\text{FN}} = 0.45$, $w_{\text{PSI}} = 0.35$, $w_{\text{FP}} = 0.20$, summing to $1.0$) into the global gauge displayed in the console header:
   $$R_{\text{index}} = \min\!\left( 100.0\%, \; 100 \times \left[ w_{\text{FN}} \frac{N_{\text{FN}}}{\tau_{\text{FN}}} + w_{\text{PSI}} \frac{\text{PSI}_{\max}}{\tau_{\text{PSI}}} + w_{\text{FP}} \frac{N_{\text{FP}}}{\tau_{\text{FP}}} \right] \right)$$
   The gauge transitions across three operational bands: **GREEN ($R_{\text{index}} < 40\%$ — Stable)**, **AMBER ($40\% \le R_{\text{index}} < 80\%$ — Drift Warning)**, and **RED ($R_{\text{index}} \ge 80\%$ — Retraining Required)**.

#### Constrained CART Training & Apache 2.0 C99 Transpilation (`C99TreeTranspilerFactory`)
When $R_{\text{index}} \ge 80\%$ (or upon manual invocation / release of a new validated vendor snapshot), `C99TreeTranspilerFactory` executes a 4-stage pipeline:
1. **Feedback-Weighted CART Fitting:** Confirmed discrepancy vectors (`VERIFIED_FP` and `UNMASKED_FN`) are merged into the harmonized corpus with an up-weighted sample factor ($w_{\text{feedback}} = 5.0$), fitting `DecisionTreeClassifier(criterion="gini", max_depth=D, class_weight="balanced", random_state=42)` with $3 \le D \le 8$.
2. **Quality Gate Assertion:** The trained tree is evaluated on a stratified validation fold (Accuracy, Precision, Recall, Fall-out, Macro $F_1$-Score). If $\text{Macro } F_1 < 0.92$ (`NFR-03`), `TranspilationConstraintError` aborts release.
3. **Ante-Hoc Glass-Box Rule Extraction:** A depth-first traversal of `estimator.tree_` builds the human-readable boolean rule dictionary (`rule_id` $\mapsto$ physical threshold conjunction) for Tab 2 inspection.
4. **Freestanding Apache 2.0 C99 Header Generation (`ms_tree_model.h`):** The internal node arrays are serialized into a static `const` array of 8-byte `ms_tree_node_t` structures (`static const ms_tree_node_t MS_TREE_NODES[N_NODES]`), prepended with the verbatim **Apache License 2.0** copyright notice (`IR-06`), `#ifndef MS_TREE_MODEL_H` include guards, SHA-256 model digest metadata, and compile-time `MS_TREE_MAX_DEPTH` assertions.

---

### 3.5.5 Interactive 5-Tab Web Application Architecture & Human-Computer Interaction (HCI)

To support the distinct operational workflows of all three customer personas (**Taddeo Pallabà**, **Lentina Gigi**, and **Zanni Giorgioni**) without exposing any internal vendor honeypot infrastructure, the presentation layer (`dashield.ui`) is organized into a **Global Persistent Readiness Header** and **5 interactive MVC Tabs**, illustrated in Figure 3.9 and specified in Table 3.12.

[![Dashield 5-Tab UX Architecture](../../puml/des-03-dashield-ux-tabs.svg)](../../puml/des-03-dashield-ux-tabs.svg)  
*(Click on the diagram to open the full-resolution vector graphic)*  
*Figure 3.9: User Experience (UX) and MVC View hierarchy of the 5-Tab `Dashield` console, mapping customer personas to interactive controls and closed-loop MLOps feedback.*

| UI Container / MVC Class | Interactive Elements & Controls | Input Validation & Error Guard (`_validate_user_inputs`) | Visual & Analytical Outputs Rendered | Primary Customer Persona |
| :--- | :--- | :--- | :--- | :--- |
| **Global Persistent Header**<br>*(All Views)* | Target Node & Transport Selector (`STM32 Physical UART` / `Docker Node 1..N` / `C99 FFI`); Auto-Refresh Cadence Toggle (`1s` / `5s` / `Paused`) | Verifies `/dev/ttyACM0` permissions or socket availability; falls back cleanly to `NativeC99FfiTransport` with warning banner if disconnected. | Real-time **Hybrid Drift & Retraining Readiness Gauge ($0\%..100\%$)** (`GREEN`/`AMBER`/`RED`), active node count, and total frames inspected. | **All Customer Personas** |
| **Tab 1: Telecom Link & Edge FSM Monitor**<br>(`TelecomLinkTabView`) | Telemetry Window Horizon Slider ($N \in [50, 1000]$ frames); Feature Stream Selector (`iat_delta_us`, `payload_entropy_q8`, `pkt_rate_win`) | Enforces integer bounds $50 \le N \le 1000$; renders an informative zero-state placeholder when the database is empty. | Live time-series plots of IAT, Packet Rate, and Q8 Entropy; **UART Bandwidth Meter ($\le 2.0\%$ cap)**; 5-State FSM badge (`NORMAL` $\rightarrow$ `LOCKDOWN_L3`); WCET cycle counter. | **Taddeo Pallabà** & **Zanni Giorgioni** |
| **Tab 2: Intrinsic Glass-Box Rule Inspector**<br>(`GlassBoxInspectorTabView`) | Anomaly Incident Selector + Operator Notes Input; `[Flag as False Positive (FP)]` Button; `[Send CMD_RESET_FSM]` Button | Requires non-empty justification notes (`len(notes.strip()) >= 5`); prevents duplicate FP flags on resolved incidents; verifies downlink ACK. | Live anomaly table with 8-feature values; **Ante-Hoc Glass-Box Boolean Decision Path visualization** for the selected `rule_id`; downlink command log. | **Lentina Gigi** *(SecOps Analyst)* |
| **Tab 3: Asymmetric Shadow Audit & FN Hunter**<br>(`ShadowAuditTabView`) | Audit Stream Filter (`All 1:K Samples` vs. `Boundary-Adjacent <= eps Only`); `[Queue Verified FNs into Retraining Buffer]` Button | Ensures at least one `UNMASKED_FN` discrepancy is selected before queuing; checks feature vector bounds. | Side-by-side verdict comparison (**Edge Constrained CART $D \le 8$** vs. **Unconstrained Host CART**); highlights stealthy setpoints (`CVE-2025-41451`) alongside the **Host Glass-Box Rule Path**. | **Lentina Gigi** *(SecOps Analyst)* |
| **Tab 4: Multi-Corpus EDA, Drift & C99 Transpiler**<br>(`EdaDriftTranspilerTabView`) | Corpus/Snapshot Selector (Bot-IoT, Edge-IIoTset, Frozen Vendor Honeypot CSVs); CART Max-Depth Slider ($D \in [3, 8]$) & Boundary $\epsilon$ Slider; `[Retrain & Transpile to C99]` Button | Enforces hard real-time depth invariant $3 \le D \le 8$ (`NFR-01`); blocks release if `VendorSnapshotValidator` (`FR-13`) or Macro $F_1 \ge 0.92$ fails. | **Univariate Boxplots/Histograms**; **Multivariate Pearson Heatmap & Joint Entropy Table**; per-feature **PSI Drift Histograms**; live preview of generated **Apache 2.0 `ms_tree_model.h`**. | **Lentina Gigi** & **Taddeo Pallabà** |
| **Tab 5: Red-Team Injector & CRA/NIS 2 Dossier**<br>(`RedTeamComplianceTabView`) | Crisis Scenario Selector (`Benign`, `DoS Flood`, `BBT Tunnel Scan`, `Danfoss Cold-Chain Hijack`, `Aviation Hoax Storm`); CPU Stress Toggle (`Idle` vs. `Heavy MatMul`); `[Inject & Export Dossier]` Buttons | Rate-limits synthetic burst injection to prevent UI blocking; validates export directory write permissions. | Live simulation telemetry feedback; one-click downloadable **NIS 2 24h Forensic Incident Report** and **EU CRA Static Memory & Apache 2.0 SBOM Certificate**. | **Zanni Giorgioni** *(CDO / Plant Director)* |

*Table 3.12: Specification of the 5 interactive tabs of the `Dashield` web console, detailing input validation guards, analytical outputs, and customer persona workflows.*


