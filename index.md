---
layout: home
title: MicroShield Report
nav_order: 1
---

# MicroShield

### A Deterministic Ultra-Low-Power Embedded C Intrusion Detection System

---

## Abstract

The relentless expansion of the Internet of Things (IoT) and Industrial Internet of Things (IIoT) into critical cyber-physical domains has markedly widened the threat surface of connected edge systems. Resource-constrained microcontrollers (MCUs) deployed in supervisory control, telecommunications, and field sensing environments are frequently exposed to networked attacks such as volumetric Denial of Service (DoS/DDoS), scanning probes, protocol spoofing, and malicious payload injections. Traditional host-based intrusion prevention systems and Linux-centric runtime monitors are generally unviable for ultra-constrained platforms due to tight memory budgets, the lack of Memory Management Units (MMUs), non-deterministic execution times, and dynamic memory allocation risks (`malloc`).

MicroShield addresses this structural brownfield vulnerability by introducing a hardware-agnostic intrusion detection library (`libmicroshield`) specifically engineered for bare-metal and RTOS-driven embedded targets (such as ARM Cortex-M microcontrollers). The core edge engine is an ultra-low-power, zero-dependency, ANSI C99-compliant packet inspection framework operating within deterministic worst-case execution time bounds (`O(depth)`) and a statically allocated memory footprint, avoiding dynamic heap fragmentation. Network anomaly detection is governed by compact, transpiled CART Decision Trees that evaluate physical protocol headers and payload metrics at line rate, providing intrinsic, ante-hoc Explainable Artificial Intelligence (Glass-Box AI) for every detection event.

To validate and orchestrate the embedded library across its operational lifecycle without burdening the microcontroller, MicroShield is complemented by `Dashield`, a Python-based MLOps pipeline and fleet supervision suite. This companion layer harmonizes industrial network telemetry (bootstrapped from benchmark corpora including Bot-IoT and Edge-IIoTset and continuously evolved against emerging threat profiles), manages offline model training and C99 transpilation, coordinates automated cross-platform verification via CI/CD containerization pipelines, and exposes an interactive supervision dashboard.

Structured around an open-core industrial paradigm—combining an auditable, permissive open-source C99 edge runtime with a centralized enterprise governance and telemetry plane—MicroShield supports proactive cyber resilience at the physical perimeter of brownfield field devices. This architecture facilitates organizational alignment with European regulatory frameworks including the EU Cyber Resilience Act (CRA) and the NIS 2 Directive while avoiding costly legacy hardware replacement (CapEx).

This architectural vision has been directly validated and intensified by the wave of cyber-physical attacks observed across Europe in early November 2026—characterized by remote setpoint hijacking of industrial refrigeration controllers (Danfoss AK-SM / Dixell platforms) across commercial food chains and medical blood banks (EFS France, Italian Coop networks), targeted network intrusions against strategic transport infrastructure (Brenner Base Tunnel / BBT SE), and coordinated spoofed alert storms across civil aviation. In alignment with the urgent bulletins issued by the Italian National Cybersecurity Agency (ACN / CSIRT Italia), MicroShield establishes a threat-driven continuous integration discipline, hardening constrained edge nodes against both stealthy semantic tampering and induced false-positive operational paralysis.

---

## Academic Framework

This project is developed as the final examination for the following academic course:
* **Software Engineering (Prof. Giovanni Ciatto)**  
  Department of Computer Science and Engineering (DISI)  
  Alma Mater Studiorum – Università di Bologna (Cesena Campus)

---

## Disclaimer

During the preparation of this work, the author utilized automated language model tools as interactive thought partners, code formatters, and drafting aids for exploratory technical synthesis. Following generation, the author rigorously verified, independently adapted, and empirically validated all architectural designs, algorithms, source code implementations, and analytical conclusions, assuming sole and full responsibility for the contents of the final report and software artifacts.

