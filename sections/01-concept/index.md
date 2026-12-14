---
title: Concept
has_children: false
nav_order: 2
---

# Chapter 1: System Concept, Digital Transformation Economics & Domain Ontology

---

## 1.1 Executive Vision & Product Taxonomy

The pervasive deployment of connected sensing, refrigeration, and actuation nodes across industrial Operational Technology (OT), healthcare supply chains, smart grid infrastructures, and transportation networks has substantially expanded the cyber-physical attack surface. At the foundation of this modernization lies an acute structural vulnerability: while organizations connect field apparatus to IP networks and fieldbuses, resource-constrained field controllers rarely receive software updates, creating a persistent brownfield exposure gap.

At the physical perimeter of these operational networks, microcontrollers (such as ARM Cortex-M and ultra-low-power RISC-V devices) run bare-metal control loops or lightweight Real-Time Operating Systems (RTOS). These units execute time-critical physical tasks, thermal regulation, and protocol conversions without hardware Memory Management Units (MMUs) or onboard intrusion detection primitives.

**MicroShield** introduces an inline security architecture tailored to these constrained execution environments through a **Deterministic Ultra-Low-Power Embedded C Intrusion Detection System (IDS)**. Rather than attempting to scale down heavyweight enterprise detection frameworks or deploying resource-intensive neural networks, MicroShield is structured as a **hardware-agnostic, ANSI C99 static library (`libmicroshield`)** engineered for direct firmware integration.

To preserve the operational integrity of the microcontroller without burdening the physical device with model training, telemetry storage, or high-level governance, the core embedded engine operates in symbiosis with **`Dashield`**, an **auxiliary pure-Python Fleet Supervision, Shadow Auditing, and MLOps Suite**. Together, these components establish an **Asymmetric Dual-Tier Cyber-Physical Security Architecture**:

1. **Primary Artifact — Core Embedded C99 Detection Library (`libmicroshield`):** A zero-dependency, statically allocated frame inspection and autonomous containment library deployed on the target MCU. It operates within deterministic execution bounds governed by tree depth (`O(tree_depth)`), relies on fixed-point integer arithmetic (`Q8`), and enforces a zero dynamic heap allocation model (`malloc`-free) to avoid runtime fragmentation and latency nondeterminism.
2. **Auxiliary Artifact — MLOps Pipeline & C Transpilation Toolkit:** An analytical processing pipeline that harmonizes industrial benchmark corpora (**Bot-IoT** and **Edge-IIoTset**), versioned threat snapshots collected through an external low-interaction IIoT Honeypot campaign, and machine-readable national cybersecurity agency descriptors. It performs feature selection, depth-constrained optimization, and source-to-source transpilation of validated Decision Tree models into immutable, branch-predictable C99 node arrays (`ms_tree_node_t[]`).
3. **Auxiliary Artifact — `Dashield` Fleet Telemetry Daemon, Shadow Auditor & Console:** An out-of-band supervision service that ingests real-time diagnostic alerts and stratified traffic samples over dedicated serial channels (UART) or virtualized sockets. It surfaces silent False Negatives through higher-capacity reference verification, monitors statistical concept drift, models industrial threat profiles, and coordinates retraining cycles.

| Architectural Dimension | Enterprise Network IDS (Snort, Suricata, Zeek) | Deep Edge TinyML Frameworks (TFLite Micro) | Host-Based OS Security Agents | **MicroShield Core (`libmicroshield`) + `Dashield`** |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Form Factor** | Monolithic server application / daemon | Quantized neural runtime interpreter | OS-level kernel/user daemon | **Zero-dependency C99 static library + Python MLOps suite** |
| **Target Hardware Tier** | Multi-core x86/ARM64 servers (Gigabytes RAM) | High-end microcontrollers (Hundreds KB SRAM) | Embedded Linux Gateways (Cortex-A, MMU) | **Resource-constrained MCUs (Cortex-M4F, Bare-Metal/RTOS)** |
| **Memory Allocation** | Dynamic heap allocation & garbage collection | Static tensor arena + execution scratchpad | Virtual memory paging & dynamic heap | **Strictly static compile-time footprint (`0 Bytes` heap `malloc`)** |
| **Worst-Case Latency** | Non-deterministic state-table parsing | High execution latency (Matrix operations) | Preemptible OS scheduling jitter | **Deterministic `O(tree_depth)` integer comparisons** |
| **Model Interpretability** | Rule-signature matching (rigid thresholds) | Black-box weights (post-hoc explanation required) | System-call trace heuristics | **Intrinsic Ante-Hoc Glass-Box Decision Paths (Rudin, 2019)** |
| **False Negative Handling** | Signature updates pushed post-breach | Periodic offline retraining | Central threat-intel synchronizations | **Asymmetric Shadow Auditing & Threat-Driven CI/CD Verification** |

*Table 1.1: Comparative architectural classification of MicroShield against conventional detection approaches.*

---

## 1.2 Cyber-Physical Threat Landscape, The November 2026 Crisis & Continuous Threat-Driven Integration

### 1.2.1 Physical Layer Vulnerabilities & Cyber-Physical Threat Dynamics
Industrial Internet of Things (IIoT), healthcare cold-chain logistics, and transport automation topologies connect edge microcontrollers directly to physical actuators (compressors, switches, valves) while routing operational data over serial fieldbuses (RS-485, Modbus) or lightweight network stacks. As established in the cyber-physical security literature by Cárdenas et al. (2011) and Urbina et al. (2016), once an attacker gains ingress to an industrial network perimeter, edge devices become exposed to four primary attack classes:

* **Volumetric & Protocol Denial of Service (DoS/DDoS):** High-throughput frame floods targeted at saturating Interrupt Service Routines (ISRs) and exhausting real-time scheduling allocations.
* **Network Reconnaissance & Lateral Sweeping:** Systematic bus probing and Modbus/TCP register scans designed to enumerate field controllers and locate unauthenticated interfaces.
* **Command Injection & Semantic Setpoint Tampering:** Arbitrary payload injection or manipulation of physical setpoint thresholds within control commands, altering process behavior without disrupting basic framing integrity.
* **Induced Alert Storms & Evasion Dynamics:** Exploiting naive threshold monitors by generating synthetic boundary traffic to provoke self-lockdowns, or pacing attacks slowly to slip under edge heuristics.

### 1.2.2 The November 2026 European Cyber-Physical Incidents
The operational vulnerability of connected brownfield controllers transitioned from theoretical modeling to widespread disruption during the incidents across Europe in early November 2026:

1. **Refrigeration & Healthcare Cold-Chain Sabotage (November 2–5, 2026):**  
   Automated campaigns targeted connected commercial refrigeration systems and biological storage centers across France (affecting regional distribution hubs of the *Établissement Français du Sang* — EFS) and commercial networks in Italy, Belgium, and Sweden. Attackers targeted exposed industrial refrigeration units (specifically Danfoss AK-SM 800A and Dixell platforms vulnerable to authentication bypass and remote command injection under `CVE-2025-41450` and `CVE-2025-41451`). By overriding temperature setpoints—attempting shifts from critical storage temperatures of `-30 °C` up to extreme positive values—the campaign demonstrated the acute exposure of physical inventory to unauthorized remote commands. Following these disruptions, national cybersecurity authorities, including the Italian National Cybersecurity Agency (ACN / CSIRT Italia), issued urgent advisories stressing that unpatched industrial controllers exposed on tele-maintenance interfaces represent an active systemic hazard.
2. **Alpine Transport Infrastructure Perimeter Defense (November 7, 2026):**  
   The Austro-Italian joint entity BBT SE, overseeing the construction and engineering of the Brenner Base Tunnel, reported a cyber intrusion targeting administrative systems, necessitating immediate network isolation of engineering perimeters to ensure that operational systems managing worksite ventilation and drainage remained physically segregated and protected.
3. **Induced Operational Paralysis via Spoofed Warning Waves (November 4–6, 2026):**  
   Dozens of commercial flights across European airspace were diverted or grounded due to coordinated false threat alerts. In systems engineering terms, this campaign illustrates an asymmetric Denial of Service driven by forced false positives: inducing security monitors to execute safety quarantines and shutdowns without introducing a functional kinetic payload.

[![November 2026 European Threat Matrix](../../puml/crisis-nov2026-threat-matrix.svg)](../../puml/crisis-nov2026-threat-matrix.svg)  
*(Click on the diagram to open the full-resolution vector graphic)*  
*Figure 1.1: Structural mapping of the early November 2026 cyber-physical incidents and agency advisories to the MicroShield dual-tier countermeasure pipeline.*

| Operational Incident | Target Profile & Exploit Vector | Failure Mode in Legacy Deployments | MicroShield Defense Strategy |
| :--- | :--- | :--- | :--- |
| **Cold-Chain & Biological Storage** *(Nov 2–5, 2026)* | Industrial cooling controllers; Command Injection (`CVE-2025-41451`) altering thermal setpoints. | **The Unpatched Edge Gap:** Legacy controllers remain unpatched due to operational uptime requirements and lack of runtime inspection. | **Zero-CapEx Inline Inspection & Shadow Auditing:** High-entropy payloads are halted inline (`O(depth)`), while stealthy tampering attempts are captured via out-of-band ensemble auditing. |
| **Strategic Transport Infrastructure** *(Nov 7, 2026)* | Reconnaissance sweeps and risk of lateral movement into critical control networks (BBT SE). | **Lateral Movement Propagation:** Peripheral network breaches threaten operational technology when gateways lack local quarantine. | **Deterministic Escalation FSM:** Sustained scanning probes trigger local hardware interface isolation (`LOCKDOWN_L3`), severing lateral infiltration. |
| **Civil Transport Alert Storms** *(Nov 4–6, 2026)* | Coordinated spoofed threat notifications designed to trigger precautionary shutoffs. | **Induced Operational Stoppage:** Binary detection triggers cause costly self-inflicted shutdowns upon encountering transient anomalies. | **5-State Leaky Bucket Filtering:** Sporadic anomalies drop individual frames without closing interfaces, backed by glass-box decision path transparency. |

*Table 1.2: Technical categorization of the November 2026 cyber-physical disruptions and corresponding architectural defenses.*

### 1.2.3 European Regulatory Directives & Threat-Driven CI/CD Integration
European regulatory standards mandate formal technical controls for connected operational technology:

* **EU Cyber Resilience Act (CRA — Regulation (EU) 2024/2847):** Mandates cybersecurity by design across digital products (Annex I, Part I), requiring resilience against Denial of Service, internal health monitoring, minimal third-party software dependencies, and verified update pathways.
* **NIS 2 Directive (Directive (EU) 2022/2555) & National Transposition:** Establishes rigorous monitoring and 24-hour early-warning reporting obligations for critical infrastructure operators across healthcare, essential food distribution, and transport sectors.
* **IEC 62443-4-2:** Specifies industrial component-level criteria, including Resource Availability (CR 7.1) and continuous boundary event monitoring (CR 6.2).
* **Continuous Threat-Driven Integration:** MicroShield integrates published vulnerability bulletins directly into its software quality assurance lifecycle. Threat descriptors derived from agency advisories are versioned as structured regression suites. On every automated build, test pipelines evaluate the C99 library and Python Shadow Auditor against these attack models, ensuring that detection performance and deterministic execution bounds are maintained before deploying updated decision trees.

---

## 1.3 Digital Transformation Economics, Market Positioning & Open-Core Business Model

### 1.3.1 Breaking the Digitalization-vs-Security Deadlock
From a **Digital Transformation Management (DTM)** perspective, industrial modernization is frequently stalled not by the absence of sensors or cloud analytics, but by a structural economic deadlock—the **Brownfield Digitalization Paradox**. Connecting legacy field controllers (HVAC units, cold-chain compressors, pumping stations, telemetry nodes) to IP networks unlocks high-value digital services such as remote diagnostics, predictive maintenance, and automated energy optimization. Yet, as demonstrated in Section 1.2, connecting unhardened bare-metal microcontrollers exposes physical operations to catastrophic remote tampering.

Faced with this trade-off, executive decision-makers are typically cornered between two value-destroying alternatives:
1. **Halting OT-to-IT Convergence:** Keeping field assets air-gapped forfeits the productivity gains of Industry 4.0 and leaves the enterprise unable to compete on operational efficiency.
2. **Hardware Rip-and-Replace (CapEx Shock):** Physically replacing thousands of already-amortized controllers with modern secure-boot silicon or Linux-capable gateways requires prohibitive upfront Capital Expenditure (CapEx), multi-month technician rollouts, and costly plant downtime.

MicroShield resolves this deadlock by exploiting a defining economic property of software: **near-zero marginal replication cost**. Because most engineering expenditure is concentrated in software conception, verification, and maintenance rather than per-unit manufacturing, deploying `libmicroshield` as a firmware retrofit decouples cyber resilience from hardware replacement cycles. MicroShield therefore functions as a **Digital Transformation Accelerator**: it converts an insurmountable upfront CapEx barrier into a predictable, scalable Operational Expenditure (OpEx) model, safely enabling legacy OT connectivity while preserving the Return on Investment (ROI) of deployed physical assets.

### 1.3.2 Competitive White Space: Bridging Silicon Root-of-Trust and Embedded Linux
An analysis of the current embedded cybersecurity market reveals a distinct architectural gap between hardware-layer initiatives and operating-system-layer security agents, summarized in Table 1.3:

* **Silicon-Level Root-of-Trust (e.g., OpenTitan):** Open-source hardware security initiatives provide strong cryptographic foundations at the chip level. However, because they require fabricating or purchasing new silicon, they primarily address *greenfield* product lines and cannot protect the massive installed base of legacy microcontrollers already operating in the field.
* **Embedded Linux Runtime Security (e.g., Exein):** Commercial embedded security platforms typically leverage Linux kernel hooks, eBPF tracing, or user-space daemons to monitor device behavior. While effective on application-class processors (ARM Cortex-A gateways with MMUs and tens to hundreds of megabytes of RAM), these architectures cannot execute on bare-metal or lightweight RTOS microcontrollers (ARM Cortex-M / compact RISC-V) constrained to 64–256 KB of SRAM.
* **The MicroShield White Space:** MicroShield explicitly targets this underserved bare-metal/RTOS microcontroller tier, delivering inline, deterministic network anomaly detection and centralized fleet governance strictly within spare firmware margins.

| Dimension | Silicon Root-of-Trust *(e.g., OpenTitan)* | Embedded Linux Runtime Agents *(e.g., Exein)* | **MicroShield (`libmicroshield` + `Dashield`)** |
| :--- | :--- | :--- | :--- |
| **Target Lifecycle** | Greenfield (new ASIC / SoC hardware designs) | Modern Linux-based IoT Gateways & Edge Servers | **Brownfield & Greenfield Bare-Metal / RTOS MCUs** |
| **Minimum Hardware Class** | Dedicated hardware security chip / enclave | ARM Cortex-A / x86 with MMU & $\ge 64\text{ MB}$ RAM | **ARM Cortex-M / RISC-V, no MMU, $\le 192\text{ KB}$ SRAM** |
| **Deployment Mechanism** | Physical board redesign & hardware swap | Linux kernel module / eBPF / systemd daemon | **Drop-in ANSI C99 static library (`#include "microshield.h"`)** |
| **Retrofit CapEx Impact** | High (full hardware replacement required) | Medium-High (requires gateway hardware upgrade) | **Minimal (firmware-level retrofit on existing MCUs)** |
| **Core Economic Value** | Hardware-backed cryptographic identity | OS-level runtime behavior monitoring | **Software-defined DT acceleration & CRA/NIS 2 readiness** |

*Table 1.3: Market positioning of MicroShield relative to silicon-level and Embedded Linux security ecosystems.*

### 1.3.3 Open-Core Venture Model & Software Licensing Rationale
To align technical adoption with commercial viability in a startup trajectory, MicroShield adopts an **Open-Core Business Model** whose legal architecture is grounded in software licensing principles (Apache Software Foundation, 2004):

1. **Permissive Open-Source Edge Core (`libmicroshield` — Apache License 2.0):**  
   Industrial Original Equipment Manufacturers (OEMs) and firmware engineers rarely adopt third-party C libraries licensed under **GNU GPLv3** (whose strong copyleft prohibits static linking with proprietary firmware) or **GNU LGPLv3** (which requires combined works to permit user modification of the linked library and reverse engineering/debugging—conditions usually rejected by industrial control vendors). Releasing `libmicroshield` under the permissive **Apache License 2.0** removes copyleft adoption friction while providing explicit **trademark protection** and **patent claim grants**, and delivering full source-code auditability for the **Software Bill of Materials (SBOM)** mandated by the EU Cyber Resilience Act.
2. **Commercial Enterprise Supervision Plane (`Dashield` Enterprise — SaaS / On-Premise Subscription):**  
   While the C99 runtime is *free as in speech* (and zero-cost to embed) to drive rapid developer adoption across OEMs, sustainable recurring revenue is generated at the fleet-governance tier. Enterprise operators subscribe to `Dashield` on a per-node annual OpEx basis to access multi-node fleet orchestration ($1 \dots N$ devices), out-of-band Shadow Auditing, curated threat-intelligence updates derived from MicroShield's external honeypot network, automated C99 OTA tree transpilation, and one-click **NIS 2 / EU CRA** forensic compliance reporting.

### 1.3.4 Illustrative Digital Transformation Unit Economics (CapEx vs. OpEx)
To ground the economic value proposition quantitatively, Table 1.4 presents an **illustrative 3-year modeled scenario** comparing a traditional hardware rip-and-replace project against a MicroShield Open-Core retrofit for a mid-sized European cold-chain or grocery retail operator managing **$N = 500$ legacy refrigeration controllers** (mirroring the operational scale exposed during the November 2026 incidents). All monetary figures represent indicative market ranges based on typical European industrial field-service rates and illustrative SaaS pricing tiers rather than fixed vendor quotes.

| Cost / Value Component *(3-Year Horizon, $N = 500$ Legacy Nodes)* | Scenario A: Hardware Rip-and-Replace *(CapEx-Heavy)* | Scenario B: MicroShield Open-Core Retrofit *(OpEx-Driven DT)* | Digital Transformation Impact |
| :--- | :--- | :--- | :--- |
| **Replacement Hardware & Secure Gateways** | €200,000 – €350,000 *(est. €400–€700/unit)* | **€0** *(runs on existing STM32 / Cortex-M fleet)* | Preserves existing physical asset ROI; avoids electronic waste. |
| **Field Installation / Firmware Integration (NRE)** | €75,000 – €125,000 *(on-site technician labor & rewiring)* | **€15,000 – €30,000** *(one-time C99 firmware integration & QA)* | Cuts rollout effort by avoiding physical cabinet disassembly. |
| **Operational Downtime & Transition Friction** | €50,000 – €150,000 *(scheduled cooling interruption risk)* | **Minimal** *(rolling firmware update window)* | Maintains cold-chain continuity and service-level agreements. |
| **3-Year Supervision & Threat-Intel Subscription** | €30,000 – €60,000 *(vendor portal / maintenance fees)* | **€27,000 – €45,000** *(illustrative €18–€30/node/year)* | Predictable OpEx scaling linearly with fleet size. |
| **Estimated 3-Year Total Outlay** | **~€355,000 – €685,000** | **~€42,000 – €75,000** | **Indicative 80%–90% TCO reduction**, accelerating DT payback. |
| **Time-to-Protection & Compliance Readiness** | Typically 12 – 24 months *(procurement + field rollout)* | **Weeks to ~2 months** *(CI/CD build + firmware retrofit)* | Rapid alignment with NIS 2 24-hour reporting & CRA Annex I. |
| **Avoided Downside Risk (ROSI Driver)** | High residual exposure during multi-quarter rollout | Early mitigation of spoilage events & regulatory fine exposure | Protects perishable food/medical plasma stock and brand equity. |

*Table 1.4: Illustrative 3-year modeled TCO and Digital Transformation comparison between legacy hardware replacement and MicroShield Open-Core retrofitting ($N = 500$ controllers; figures are indicative estimates for scenario analysis).*

---

## 1.4 Static Dataset Obsolescence, Privacy/GDPR Constraints & External Honeypot Strategy

### 1.4.1 Structural Limits of Static Academic Corpora
Any machine-learning-based intrusion detection system is fundamentally bounded by the ecological validity and freshness of its training data. A rigorous audit of the cybersecurity literature reveals a structural bottleneck that undermines products trained exclusively on publicly available academic datasets:

1. **Corporate Secrecy & Data Scarcity:** As explicitly documented by both Koroniotis et al. (2019) and Ferrag et al. (2022), the vast majority of real-world industrial network captures remain strictly confidential. Enterprises are strongly discouraged from publishing operational `.pcap` traces because raw traffic exposes internal plant topologies, proprietary production schedules, unpatched firmware versions, and sensitive network architecture.
2. **European Legal & Regulatory Barriers (GDPR & Critical Infrastructure NDAs):** Under the **General Data Protection Regulation (GDPR — Regulation (EU) 2016/679)**, network identifiers such as IP addresses and device-linked metadata can qualify as personal data requiring strict lawful basis and anonymization before sharing. Combined with critical-infrastructure secrecy mandates and non-disclosure agreements (NDAs), raw operational data from hospitals, utilities, and factories cannot legally circulate as open-source training sets.
3. **Temporal Obsolescence & Laboratory Artifacts:** While **Bot-IoT** (Koroniotis et al., 2019) and **Edge-IIoTset** (Ferrag et al., 2022) represent gold-standard academic benchmarks, both exhibit unavoidable historical and environmental boundaries:
   * *Bot-IoT (2018)* was recorded in a fully virtualized smart-home testbed lacking industrial IIoT protocols (such as Modbus/TCP), and its authors explicitly noted that virtualization precluded launching attacks against real physical IoT firmware and hardware.
   * *Edge-IIoTset (2022)* bridges the IIoT gap with Modbus/TCP and 14 attack vectors, yet its capture window closed on **January 10, 2022**. Emerging cyber-physical vectors—such as the 2025–2026 semantic setpoint tampering campaigns (`CVE-2025-41450/41451`)—cannot appear in static CSV files frozen years earlier.

### 1.4.2 Two-Stage Data Lifecycle: Cold-Start Baseline + External Low-Interaction IIoT Honeypot
To overcome static dataset obsolescence without violating corporate privacy or compromising software reproducibility, MicroShield adopts a **Two-Stage Data Acquisition & Consolidation Lifecycle**:

* **Stage 1 — Cold-Start Baseline (Day-0 Bootstrap):** The harmonized union of **Bot-IoT (2018)** and **Edge-IIoTset (2022)** provides the immutable Day-0 baseline required to train the initial edge CART model prior to field deployment and to benchmark classification fidelity against published literature.
* **Stage 2 — Real-World Attack Consolidation via External Low-Interaction IIoT Honeypot:** Building upon the network-forensics honeypot taxonomy discussed by Koroniotis et al. (2019), Provos & Holz (2007), Rieck et al. (2008), and Wang et al. (2016), MicroShield complements its baseline with an **external, containerized Low-Interaction IIoT Honeypot** deployed on an isolated public cloud VPS.
  * *Why Low-Interaction & Isolated:* Rather than exposing a vulnerable full operating system (*High-Interaction*), the honeypot runs a lightweight, read-only Docker container that emulates industrial/IoT protocol endpoints (e.g., Modbus/TCP `502`, MQTT `1883`, and a decoy refrigeration controller HTTP interface `8080`) behind a strict **default-deny egress firewall (`OUTPUT DROP`)** so the host cannot be abused as an attack pivot.
  * *Zero-Legitimate-Traffic Assumption:* Because the decoy serves no legitimate users or real factory sensors, unsolicited connections initiated by global Internet scanners, IoT botnets, and automated exploit scripts carry inherently high adversarial signal, drastically reducing manual labeling cost.
  * *GDPR Sanitization, Anti-Poisoning & Class Rebalancing:* Captured raw sessions are never fed blindly into production training. An offline sanitization pipeline strips source IP addresses (enforcing GDPR data minimization), filters benign research scanners and potential adversarial *data poisoning* probes, projects payloads into the canonical 8-feature `Q8` integer space, and rebalances the newly acquired attack records against benign baseline traffic before freezing them into an **immutable, versioned CSV snapshot** (e.g., `microshield-honeypot-v1.0.csv`). The full real-world deployment configuration, captured attack logs, and empirical consolidation metrics are documented in **Appendix B**.

### 1.4.3 Software Engineering Rationale: Harmonizing Evolvability, Reproducibility & Separation of Concerns
Treating the honeypot as an **off-runtime, upstream data-consolidation campaign** rather than an embedded runtime component directly enforces three core Software Engineering quality attributes:

| Software Engineering Principle | Architectural Conflict Without Decoupling | How MicroShield's External Honeypot Strategy Resolves It |
| :--- | :--- | :--- |
| **Evolvability vs. Reproducibility** | Static CSVs are reproducible but become obsolete; live Internet feeds are fresh but cause non-deterministic, *flaky* CI/CD tests. | Real threats are captured externally on an isolated VPS, sanitized, and frozen into **versioned immutable CSV snapshots**. CI/CD and `Dashield` tests execute deterministically against versioned snapshots while models evolve across releases. |
| **DDD Context Isolation & ACL** | Exposing untrusted Internet noise directly to the MLOps or supervision core risks model corruption and *data poisoning*. | The honeypot resides in an external upstream boundary strictly decoupled from both the MCU runtime and customer networks; every snapshot crosses an **Anti-Corruption Layer (ACL)** with schema and anti-poisoning validation gates. |
| **Security-by-Design & Zero Runtime Blast Radius** | Running decoy listeners inside customer OT networks or developer workstations introduces lateral-movement risk. | Containerized encapsulation (`--read-only`, non-root user, cgroups limits) on a segregated cloud VPS with `egress DROP` ensures complete operational isolation from production fleets. |

*Table 1.5: Software Engineering justification of the decoupled external honeypot data-consolidation strategy.*

---

## 1.5 Domain Ontology & Operational Mechanics

The MicroShield domain ontology is structured into two core internal Bounded Contexts—the **Physical Field Domain** and the **Fleet Supervision & MLOps Domain**—fed off-runtime by **External Threat-Intelligence & Baseline Sources**.

[![MicroShield Domain Concept Ontology](../../puml/domain-concept.svg)](../../puml/domain-concept.svg)  
*(Click on the diagram to open the full-resolution vector graphic)*  
*Figure 1.2: Domain-Driven Design (DDD) ontology of MicroShield, illustrating the deterministic inspection boundary, closed-loop telemetry lifecycle, and upstream baseline/honeypot snapshot sources.*

### 1.5.1 Physical Field Domain (Constrained Cyber-Physical Node)
The Physical Field Domain models the runtime execution environment on the target microcontroller. Ingress network data is handled as discrete `IngressFrame` entities comprising raw payload references, frame lengths, arrival timestamps, and interface identifiers.

1. **Constant-Time Feature Extraction (`FeatureExtractor`):** To avoid buffering multi-frame sessions in memory, the engine updates a fixed-size `NormalizedVector` in constant time (`O(1)`) using sliding accumulators and fixed-point integer arithmetic (`Q8`). The extracted vector encodes eight physical and statistical dimensions:
   * *Structural Header Fields:* `payload_size`, `protocol_id`, and `transport_flags`.
   * *Temporal Dynamics:* `iat_delta` (inter-arrival time), sliding-window packet throughput, and arrival jitter variance.
   * *Information-Theoretic Attributes:* source connection cardinality (`conn_fan_in`) and normalized Shannon byte entropy (`payload_entropy_q8`), computed via a Flash Look-Up Table to capture binary injections and high-entropy exploits.
2. **Deterministic Glass-Box Tree Inference (`EdgeInferenceEngine`):** Extracted vectors are evaluated by a transpiled Decision Tree. In contrast to opaque models, shallow Decision Trees are intrinsically interpretable by design (Rudin, 2019). Traversal of a tree with maximum depth `D <= 8` executes at most `D` integer comparison operations, establishing a strict worst-case bound of `O(tree_depth)`.
3. **Autonomous Multi-Stage Mitigation (`EdgeMitigationController`):** The output `ClassificationVerdict` drives a deterministic Finite-State Machine (FSM). Rather than relying on simple binary drop logic, the FSM provides proportional escalation across five operational levels: absorptive drops (`SUSPICIOUS`), micro-throttling (`THROTTLED_L1`), exponential backoff (`QUARANTINED_L2`), and complete hardware receiver lockdown (`LOCKDOWN_L3`).

### 1.5.2 Epistemology of Detection Errors: False Positives, False Negatives & Shadow Auditing
Edge-deployed security models exhibit fundamentally asymmetric error visibility:

* **Observable False Positives:** When legitimate industrial telemetry is misclassified as anomalous, operations are impacted immediately. In `Dashield`, analysts inspect the exact boolean path triggered (`matched_rule_id`), verify operational context, and execute an operator override that unblocks the node and records the vector for future model adjustment.
* **Silent False Negatives:** Conversely, when stealthy manipulation commands or low-rate probes bypass edge thresholds, the edge system takes no action. Left unchecked, evasive payloads remain undetected until physical operational disruption occurs.
* **Resolution via Asymmetric Shadow Auditing:** To intercept stealthy evasions without saturating communication links, the edge controller periodically extracts a lightweight, stratified sample (`1:K` frames plus boundary-adjacent frames that evaluated close to threshold splits) of traffic marked as benign. The `ShadowAuditAnalyzer` in `Dashield` evaluates these samples against a higher-capacity reference verifier. If the reference verifier classifies a sampled frame as malicious, an unmasked discrepancy alert (`UNMASKED_FN`) is raised, alerting operators and queueing the vector for retraining.

### 1.5.3 Concept Drift Monitoring & Model Retraining
Operational conditions in industrial networks evolve due to software updates, operational load changes, and modified threat tooling, inducing statistical drift in the underlying feature distribution.

The `DriftRetrainingOrchestrator` tracks model stability through a composite Retraining Readiness Index synthesizing three signals:
1. Accumulated operator-confirmed False Positive overrides.
2. Intercepted False Negative discrepancies identified via Shadow Auditing.
3. Distributional divergence quantified through the Population Stability Index (PSI) and Kolmogorov-Smirnov statistics computed against baseline distributions.

When the readiness index crosses its target threshold—or when a new sanitized snapshot arrives from the external honeypot campaign—the retraining engine merges verified operational telemetry with the baseline corpora, trains a depth-bounded Decision Tree, verifies classification invariants, and transpiles an updated static C99 node array for deployment.

---

## 1.6 Operational Environments, Topologies & Data Lifecycle

MicroShield partitions operational responsibilities across discrete physical tiers to balance deterministic edge execution with central auditability and isolated external threat collection.

| Operational Tier | Deployment Environment | Interacting Entities | Operating Cadence | Data Persistence & Boundary Policies |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Real-Time Edge Runtime** | Field controllers, automation cabinets, telemetry interfaces (ARM Cortex-M4F). | Network interfaces, RTOS tasks, interrupt controllers. | **Synchronous Wire-Speed (Microseconds):** Frame inspection within deterministic bounds (`O(tree_depth)`). | **Volatile Static Memory:** Sliding-window registers (`<= 128 Bytes`) and immutable Flash structures (`<= 4 KB`). Zero dynamic heap. |
| **Tier 2: Out-of-Band Telemetry Link** | Dedicated serial links (UART) or virtual container sockets. | `EdgeMitigationController` and host `TelemetryCollector`. | **Event-Driven & Periodic (Milliseconds to Seconds):** Continuous incident alerts and stratified audit samples. | **Transient Buffering:** Fixed-size 24-byte binary frames protected by CRC-16 checksums. |
| **Tier 3: Supervision & SOC Console** | Plant operations rooms and central monitoring consoles. | Security analysts, operational engineers, plant supervisors. | **Interactive / Real-Time (Seconds to Hours):** Telemetry visualization, glass-box rule inspection, and manual override. | **Persistent Storage (SQLite WAL):** Structured audit logs, discrepancy records, and compliance artifacts. |
| **Tier 4: MLOps & Verification Pipeline** | Automated CI/CD runners and local training environments. | Firmware maintainers, data engineers, automated testing tools. | **Triggered on Events / Periodic:** Executed on threat bulletin updates, new honeypot snapshots, or detected drift. | **Versioned Artifacts:** Curated reference corpora, regression suites, and compiled C99 header files. |
| **Off-Runtime Feeder: External Honeypot** | Segregated public cloud VPS (Docker container with `egress DROP` firewall). | Unsolicited Internet scanners, botnets, and exploit probes. | **Continuous Acquisition -> Periodic Batch Freeze:** Real-world capture windows consolidated into versioned snapshots. | **GDPR-Sanitized Snapshots:** Source IPs stripped; anti-poisoning filtered CSV artifacts archived for offline ingestion (**Appendix B**). |

*Table 1.6: Distributed operational environment boundaries, off-runtime threat acquisition feeder, and data retention characteristics.*

---

## 1.7 Stakeholder Taxonomy & Engineering Personas

MicroShield is engineered to address the specific technical requirements and operational constraints of three core industrial stakeholder roles:

### 1.7.1 Persona 1: Taddeo Pallabà — *Senior Embedded Firmware & RTOS Engineer*
* **Profile:** Experienced engineer managing bare-metal and RTOS firmware across industrial controllers and fieldbus interfaces.
* **Operational Context:** Responsible for maintaining real-time control loops where available memory and interrupt response windows are tightly constrained. Avoids external dependencies, dynamic memory allocation, restrictive copyleft licenses, or non-deterministic loops that could jeopardize critical task deadlines.
* **System Requirements:**
  * Clean ANSI C99 library interfaces under permissive Apache 2.0 licensing with zero external OS dependencies.
  * Deterministic worst-case execution time (`WCET <= 1,500 clock cycles`) verified on target hardware.
  * Static memory layout enforcing a strict zero-malloc model with bounded stack utilization.

### 1.7.2 Persona 2: Lentina Gigi — *Industrial IoT Security Operations Analyst*
* **Profile:** Security analyst monitoring telemetry across distributed industrial plants, utilities, and logistics networks.
* **Operational Context:** Seeks to avoid alert fatigue caused by opaque statistical scoring while maintaining visibility into stealthy threats that attempt to bypass perimeter controls or evolve beyond static academic datasets.
* **System Requirements:**
  * Transparent, ante-hoc explainable decision paths detailing the exact feature conditions that triggered each alert.
  * Rapid manual override mechanisms for operator-verified benign traffic bursts.
  * Out-of-band shadow auditing to unmask evasive False Negatives, paired with continuous concept drift tracking and sanitized threat-intelligence updates.

### 1.7.3 Persona 3: Zanni Giorgioni — *Chief Digital Officer & Industrial Operations Director*
* **Profile:** Operations executive responsible for plant availability, digital transformation roadmaps, CapEx/OpEx budgets, and regulatory alignment.
* **Operational Context:** Faces regulatory deadlines under European cybersecurity frameworks while needing to unlock Industry 4.0 connectivity across existing brownfield assets without triggering prohibitive hardware replacement expenditures.
* **System Requirements:**
  * Firmware-level retrofitting of legacy hardware platforms under a predictable OpEx model, avoiding physical board redesign.
  * Autonomous local fault containment that isolates compromised interfaces before lateral propagation occurs.
  * Automated compliance reporting supporting 24-hour incident documentation under NIS 2 and CRA guidelines.

| Persona & Role | Primary Technical Domain | Non-Negotiable Invariant | Primary System Interface | Core Performance Indicator |
| :--- | :--- | :--- | :--- | :--- |
| **Taddeo Pallabà** (*Firmware Engineer*) | Embedded C99 / MCU Execution | Zero dynamic allocation, Apache 2.0 license & deterministic cycle bounds | C99 Static Library & generated headers | Worst-case cycle count & static memory footprint |
| **Lentina Gigi** (*SecOps Analyst*) | Supervision Console & Analytics | Ante-hoc rule interpretability & shadow discrepancy discovery | `Dashield` Supervision Dashboard | Detection F1-Score & False Negative interception rate |
| **Zanni Giorgioni** (*Operations Director*) | Plant Governance & DT Economics | Brownfield CapEx avoidance, uptime continuity & regulatory alignment | Executive views & compliance dossiers | TCO savings (CapEx vs. OpEx), uptime & audit readiness |

*Table 1.7: Detailed synthesis of stakeholder roles, technical constraints, and evaluation metrics.*

---

## 1.8 References & Technical Bibliography

1. **Koroniotis, N., Moustafa, N., Sitnikova, E., & Turnbull, B.** (2019). *Towards the development of realistic botnet dataset in the Internet of Things for network forensic analytics: Bot-IoT dataset*. Future Generation Computer Systems, 100, 779–796.
2. **Ferrag, M. A., Friha, O., Hamouda, D., Maglaras, L., & Janicke, H.** (2022). *Edge-IIoTset: A New Comprehensive Realistic Cyber Security Dataset of IoT and IIoT Applications for Centralized and Federated Learning*. IEEE Access, 10, 40281–40306.
3. **European Parliament and Council of the European Union** (2024). *Regulation (EU) 2024/2847 on horizontal cybersecurity requirements for products with digital elements (Cyber Resilience Act)*. Official Journal of the European Union.
4. **European Parliament and Council of the European Union** (2022). *Directive (EU) 2022/2555 on measures for a high common level of cybersecurity across the Union (NIS 2 Directive)*. Official Journal of the European Union.
5. **European Parliament and Council of the European Union** (2016). *Regulation (EU) 2016/679 on the protection of natural persons with regard to the processing of personal data and on the free movement of such data (General Data Protection Regulation — GDPR)*. Official Journal of the European Union.
6. **International Electrotechnical Commission** (2019). *IEC 62443-4-2: Security for industrial automation and control systems — Part 4-2: Technical security requirements for IACS components*.
7. **Breiman, L., Friedman, J., Stone, C. J., & Olshen, R. A.** (1984). *Classification and Regression Trees*. Wadsworth & Brooks/Cole Advanced Books & Software.
8. **Cárdenas, A. A., Amin, S., Lin, Z. S., Huang, Y. L., Huang, C. Y., & Sastry, S.** (2011). *Attacks against process control systems: risk assessment, detection, and response*. Proceedings of the 6th ACM Symposium on Information, Computer and Communications Security (ASIACCS), pp. 355–366.
9. **Urbina, D. I., Giraldo, J. A., Tippenhauer, N. O., Mashima, D., Valente, A., Cárdenas, A. A., & Alvaro, M.** (2016). *Limiting the impact of stealthy attacks on industrial control systems*. Proceedings of the 2016 ACM SIGSAC Conference on Computer and Communications Security (CCS), pp. 1092–1105.
10. **Morris, T., & Gao, W.** (2014). *Industrial Control System Traffic Data Sets for Intrusion Detection Research*. International Conference on Critical Infrastructure Protection, pp. 65–78.
11. **Rudin, C.** (2019). *Stop explaining black box machine learning models for high stakes decisions and use interpretable models instead*. Nature Machine Intelligence, 1(5), 206–215.
12. **Gama, J., Medas, P., Castillo, G., & Rodrigues, P.** (2004). *Learning with drift detection*. Brazilian Symposium on Artificial Intelligence, pp. 286–295.
13. **Siddiqi, N.** (2006). *Credit Risk Scorecards: Developing and Implementing Intelligent Credit Scoring*. John Wiley & Sons.
14. **Cybersecurity and Infrastructure Security Agency (CISA)** (2025). *Advisory ICSA-25-140-03: Vulnerabilities in Industrial Refrigeration Controllers (CVE-2025-41450, CVE-2025-41451)*.
15. **Agenzia per la Cybersicurezza Nazionale (ACN / CSIRT Italia)** (2026). *Bollettino di allerta e indirizzi di mitigazione per apparati industriali e di teleassistenza nella catena del freddo*. Roma, Italia.
16. **Provos, N., & Holz, T.** (2007). *Virtual Honeypots: From Botnet Tracking to Intrusion Detection*. Addison-Wesley Professional.
17. **Rieck, K., Holz, T., Willems, C., Düssel, P., & Laskov, P.** (2008). *Learning and classification of malware behavior*. International Conference on Detection of Intrusions and Malware, and Vulnerability Assessment (DIMVA), Springer, pp. 108–125.
18. **Wang, K., Du, M., Sun, Y., Vinel, A., & Zhang, Y.** (2016). *Attack detection and distributed forensics in machine-to-machine networks*. IEEE Network, 30(6), 49–55.
19. **Evans, E.** (2003). *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley Professional.
20. **Apache Software Foundation** (2004). *Apache License, Version 2.0*. Available at: https://www.apache.org/licenses/LICENSE-2.0.

