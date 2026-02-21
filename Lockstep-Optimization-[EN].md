# Lockstep Core Technical Summary
**NVIDIA Orin / Renesas R-Car V4H — ISO 26262 Functional Safety · Cortex-R52 · TCM · WCET**

---

## 1. What Is a Lockstep Core?

Dual Core Lock-Step (DCLS) is an architecture in which two cores execute identical instructions on the same clock cycle, with a comparator circuit checking their outputs every cycle. Any mismatch is immediately treated as an error.

> **Purpose:** Detect Random Hardware Faults at the cycle level, achieving the Diagnostic Coverage (DC) required for ISO 26262 ASIL D.

From the outside it appears as a single core, but internally two cores run redundantly. Throughput is halved, but fault detectability improves significantly.

---

## 2. Performance Differences: Main CPU vs. Lockstep Core

### 2-1. Architecture Comparison

| Aspect | Main CPU (Standard Core) | Lockstep Core (DCLS) |
|--------|--------------------------|----------------------|
| Execution model | Out-of-order (speculative execution) | In-order (deterministic execution) |
| Core efficiency | N cores process N threads in parallel | 2 cores execute 1 thread (effective core count halved) |
| Throughput | High (all cores utilized) | Low (half the work for the same die area) |
| Latency | Fast on average, worst case unpredictable | Slower on average, worst case predictable |
| Power consumption | Low (1 core per task) | High (2 cores per task → ~2× dynamic power) |
| WCET analysis | Difficult (out-of-order, speculation effects) | Easy (deterministic pipeline) |
| Cache / memory | Large L1/L2/L3, cache-coherent | Small L1 + TCM-centric, no coherency (FSI) |
| Primary use | ADAS compute, AI inference, OS execution | Safety monitoring, fail-safe control, watchdog |

### 2-2. NVIDIA Orin Configuration

Orin has two distinct lockstep configurations.

| Item | Main CPU (Cortex-A78AE) | FSI (Cortex-R52 DCLS) |
|------|-------------------------|------------------------|
| Core count | 12 cores (Split Mode) | 4 DCLS R52 cores |
| Clock frequency | 2.2 GHz | ~600 MHz |
| Performance | SPEC CPU2017: ~39.36 (12-core, estimated) | ~10K ASIL D DMIPS |
| TCM | None (L1/L2/L3 cache) | 512 KB each (ATCM 256 + BTCM 128 + CTCM 128) |
| Power / clock domain | Shared with main SoC | Independent voltage rail + independent XTAL |
| Peripherals | Rich (PCIe, USB, Ethernet, etc.) | CAN×2, SPI×1 |
| ASIL | ASIL-B (whole SoC) | ASIL-D (FSI standalone) |
| OS support | Linux / QNX | Bare-metal or SafeRTOS |

**Note: Cortex-A78AE Split / Lock-Step switching**

The A78AE supports hardware-level switching between Split Mode (all 12 cores independent) and Lock-Step Mode (used as 6 safe cores). On Jetson AGX Orin this is configured via the device tree parameters `num_clusters_1core_pair_lockstep` etc.

### 2-3. Renesas R-Car V4H Configuration

| Item | Main CPU (Cortex-A76) | Safety Core (Cortex-R52 DCLS) |
|------|-----------------------|-------------------------------|
| Core count | 4 cores | 3 clusters (each cluster is DCLS) |
| Clock frequency | 1.8 GHz | 1.4 GHz |
| Performance | 49K DMIPS | Up to 25K DMIPS (latest revision) |
| ASIL | ASIL-B | ASIL-D |
| External MCU replacement | Not possible | Yes (integrates CAN/FlexRay handling) |
| OS | Linux / Hypervisor | Bare-metal or RTOS |

A key feature of the V4H is that the embedded R52 DCLS cores eliminate the need for an external MCU, reducing BOM cost and PCB footprint.

---

## 3. TCM (Tightly Coupled Memory)

### 3-1. Overview

TCM (Tightly Coupled Memory) is a dedicated SRAM region directly connected to the processor core. Unlike a cache, it is fixed-mapped in the address space: every access is **guaranteed to return in 0 wait cycles (1 clock)**.

```
Normal memory access (with cache):
  Core → L1 cache → [Hit: a few cycles]
                  → [Miss: L2 → DRAM → tens to hundreds of cycles]
                     ↑ probabilistic, unpredictable worst case

TCM access:
  Core → TCM → always 1 cycle (guaranteed)
               ↑ structurally impossible to miss
```

### 3-2. Cache vs. TCM: The Key Difference

| Aspect | Cache | TCM |
|--------|-------|-----|
| Access time | Hit: a few cycles / Miss: tens–hundreds of cycles | Always 1 cycle (guaranteed) |
| Determinism | Probabilistic (depends on hit/miss) | Fully deterministic |
| WCET analysis | Difficult (miss penalties must be modelled) | Easy (fixed latency) |
| Management | Hardware-controlled automatically | Software-controlled explicitly via addresses |
| Capacity | Relatively large (L1: 32–64 KB, L2: 256 KB–1 MB) | Small (hundreds of KB) |
| Use case | General-purpose code/data acceleration | Safety-critical code and data only |

### 3-3. Cortex-R52 TCM Layout

| TCM Type | Primary Use | Orin FSI Size | Bus Connection |
|----------|-------------|--------------|----------------|
| ATCM (A-TCM) | Code (instructions) | 256 KB | Directly on instruction fetch bus |
| BTCM (B-TCM) | Data and stack | 128 KB | Directly on data bus |
| CTCM (C-TCM) | Additional data | 128 KB | Directly on data bus |

ATCM connects directly to the instruction fetch bus while BTCM/CTCM connect to the data bus, allowing simultaneous code and data access and minimizing pipeline stalls.

### 3-4. Why TCM Is Essential for Safety Systems

When analysing WCET (Worst Case Execution Time) as required by ISO 26262 and AUTOSAR, caches make worst-case calculation extremely difficult. Because TCM access time is completely fixed, timing analysis is straightforward and it becomes possible to guarantee "this function completes within X ms in the absolute worst case."

---

## 4. Implementation Guidelines for Maximum Throughput on Lockstep Cores

> **Core principle:** The goal is not to "raise average speed" as with a normal core. On a lockstep core the goal is to **"minimise and bound the worst case."**

### 4-1. Top Priority: Place Critical Code and Data in TCM

The single highest-impact optimisation for a lockstep core is correct TCM usage.

- Critical-path code → place in **ATCM** (assign `.itcm` section in the linker script)
- State variables, ring buffers, stack → place in **BTCM/DTCM**
- Interrupt vector table → place at the start of ATCM (fixes interrupt entry latency)
- Design data structures to fit in TCM (reduce struct padding, pre-compute lookup tables)

```c
// Placing code and data in TCM via GCC attributes
__attribute__((section(".itcm"))) void safety_handler(void) { ... }
__attribute__((section(".dtcm"))) static uint32_t ctrl_state[N];
```

### 4-2. Explicitly Enable the FPU

Without the correct compiler flags, floating-point operations fall back to software emulation and become 10–100× slower.

- Always specify `-mfpu=fpv5-d16 -mfloat-abi=hard`
- Be careful about floating-point use inside interrupt handlers—FPU context save/restore adds overhead

### 4-3. Branch and Loop Optimisation

- Reduce conditional branches on the critical path; use conditional-move instructions (`CSEL` etc.)
- Unroll small loops with `#pragma GCC unroll`
- Use NEON (SIMD) instructions or rely on compiler auto-vectorisation for array processing

```c
// Reduce branching — compiler can emit CSEL
int result = (x > 0) ? a : b;

// Loop unrolling hint
#pragma GCC unroll 4
for (int i = 0; i < N; i++) { ... }
```

### 4-4. Correct Memory Barrier Insertion

Even though R52 is in-order, compiler reordering and bus ordering issues remain.

- Insert `DMB` / `DSB` appropriately around shared memory accesses
- Use `volatile` correctly for register and hardware peripheral accesses
- **Orin FSI specific:** After accessing the inter-core shared SRAM, explicit cache flush/invalidate is required (no hardware coherency between FSI cores)

### 4-5. Schedulability Analysis

- Beware of TCM exhaustion as the task count grows—set a hard TCM budget at design time
- Use Priority Inheritance Protocol or lock-free designs to prevent priority inversion
- Use RTA (Response Time Analysis) to guarantee WCRT (Worst Case Response Time) before deployment

### 4-6. Orin FSI-Specific Considerations

- Direct memory sharing between the FSI and the main CPU (A78AE) is not possible; use the SafetyServices API
- Calculate WCET including communication latency to/from the main CPU
- FSI is loaded during the MB2 boot stage—account for initialisation code size and runtime

### 4-7. V4H-Specific Considerations

- When consolidating CAN/FlexRay processing on the R52 to replace an external MCU, verify communication interrupt WCRT in advance
- Clearly identify where memory barrier instructions must be inserted when sharing data with the A76 cluster

### 4-8. Priority Checklist

| Priority | Action | Expected Effect |
|----------|--------|----------------|
| **Critical** | Place critical-path code and data in TCM | WCET improves dramatically (10–100× vs. external DRAM) |
| **High** | Place interrupt vectors and stack in TCM | Interrupt latency becomes deterministic |
| **High** | Explicitly enable the FPU | 10–100× speedup for floating-point operations |
| **Medium** | Use WCET analysis tools to quantify cache effects | Obtain design-level timing guarantees |
| **Medium** | Insert memory barriers correctly | Guarantee data integrity across cores/buses |
| **Medium** | Perform schedulability analysis (RTA) | Guarantee WCRT for all tasks |

---

## 5. Reference Links

### ARM Official Documentation

- [**Cortex-R52 Technical Reference Manual**](https://developer.arm.com/documentation/100026/latest/)  
  Detailed TCM specification, pipeline behaviour, DCLS configuration

- [**Cortex-R52/R52+ Programmer's Guide**](https://documentation-service.arm.com/static/684168dd0e569e6ff14edad1)  
  TCM enable procedure, cache management, boot sequence

- [**Cortex-R52 Product Brief**](https://www.arm.com/-/media/global/products/processors/cortex-r/arm_cortex-r52_datasheet.pdf)  
  ECC-protected TCM/cache, DCLS (Split-Lock) mode overview

### NVIDIA Orin

- [**NVIDIA DriveOS FSI Developer Guide (v7.0.3)**](https://developer.nvidia.com/docs/drive/drive-os/7.0.3/public/drive-os-linux-sdk/embedded-software-components/Functional_Safety_Island_FSI/Functional_Safety_Island.html)  
  FSI architecture (DCLS R52, TCM, SRAM, CAN, SPI) and API reference

- [**NVIDIA Orin SoC — Hot Chips 34 Presentation (2022)**](https://hc34.hotchips.org/assets/program/conference/day2/ADAS%20and%20Grace/HC2022.NVIDIA.Mike_Ditty.v6.pdf)  
  Safety Island detailed specification and performance figures

- [**Cortex-A78AE Split/Lock-Step Configuration (NVIDIA Developer Forum)**](https://forums.developer.nvidia.com/t/enable-dual-core-lock-step-for-arm-cpu-on-orin-chips/221371)  
  How to configure lockstep mode on the main CPU cluster

### Renesas R-Car V4H

- [**R-Car V4H Product Page**](https://www.renesas.com/en/products/r-car-v4h)  
  Cortex-R52 DCLS core specification (25K DMIPS, 1.4 GHz, ASIL-D)

- [**Renesas R-Car V4H Press Release (2022)**](https://www.renesas.com/en/about/newsroom/renesas-unveils-r-car-v4h-automated-driving-level-2-level-3-support-high-volume-vehicle-production)  
  Role split between A76 and R52 DCLS; elimination of external MCU explained

### Implementation References

- [**Cortex-R52 ATCM/BTCM/CTCM Enable Code Example**](https://titron.github.io/2024/01/30/Cortex-R52_enable_ATCM_BTCM_CTCM/)  
  Concrete assembly and C code for enabling TCM, including linker script examples

- [**ARM Cortex-R52 Implementation and Software Design Course**](https://www.ac6-formation.com/en/cours.php/cat_ARM/ref_RR3/arm-cortex-r52-r52-implementation-and-software-design)  
  Structured learning guide covering TCM, cache, MPU, DCLS, and pipeline timing

---

*This document summarises a technical conversation with Claude (Anthropic). For authoritative specifications, always refer to the primary sources linked above.*
