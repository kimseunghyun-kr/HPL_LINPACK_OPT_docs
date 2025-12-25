# Executive Summary

> **Context.** Multi-node HPL runs intermittently failed on the EPYC 7763 nodes due to fabric/launcher inconsistencies and environment isolation side effects.  
> This write-up documents the debugging process, the automated tuning methodology used to resolve it, and the final optimized results.
> Full runbook not provided as this is entrance test to TEAM KENT RIDGE.

---

## Symptom (What was happening)

Multi-node HPL jobs would sometimes abort with:

- `psm3_ep_connect` timeouts  
- “**different subnet**” warnings from libfabric/PSM3  
- fragile behavior when launched via Slurm with `--export=NONE`

The failures appeared only **under scale** (more ranks, more endpoints), making small-scale tests misleading.

---

## ✔ Validated Causes (Why it happened)

### 1. Launcher / PMIx mismatch
- Open MPI on the login node was built against **PMIx v2**.
- Slurm on compute nodes exposed **PMIx v5**.
- **Result:** Unreliable `--mpi=pmix` launches during wire-up.
- **Fix:** Switch to **MPICH + `--mpi=pmi2`**.

### 2. PSM3 cross-subnet connections
- The EPYC nodes expose **two VLANs** on the same HFI hardware.
- Under scale, PSM3 opened endpoints **across** both subnets.
- **Result:** Cross-subnet handshakes timed out due to lack of routing.
- **Workaround:** Strictly **pin PSM3** to one logical interface and one subnet.

### 3. Environment export pitfalls
- Jobs launched with `#SBATCH --export=NONE` stripped essential environment variables.
- **Result:** Fallback to the wrong MPI/fabric stack.
- **Fix:** Explicitly whitelist `PATH`, `LD_LIBRARY_PATH`, and `FI_*` variables.

---

## 🛠 Working Configurations

| Mode | Stack | Behavior |
|------|-------|----------|
| **Baseline (Robust)** | MPICH + PMI2 + **TCP** | Very stable, but network bound (~0.21 TFLOPS). |
| **Stable (Workaround)** | MPICH + PMI2 + **PSM3 (Pinned)** | Stable; significantly faster (~2.5 TFLOPS). |
| **Optimized (Tuned)** | **PSM3 (Pinned) + 4x64 Grid** | **Peak performance (~4.8 TFLOPS).** |

---

## Performance Headline (Double Precision)

After stabilizing the fabric, a custom **Python Automation Harness** was used to sweep parameters ($N$, $NB$, $P \times Q$).

- **Single node**, OpenBLAS, N ≈ 80k → **≈ 1.06 TFLOPS**  
- **4 nodes**, RefBLAS over TCP → **≈ 0.21 TFLOPS** (Communication overhead dominates)  
- **4 nodes**, OpenBLAS + PSM3 (Untuned) → **≈ 2.50 TFLOPS**  
- **4 nodes**, OpenBLAS + PSM3 (Tuned $4 \times 64$ Grid) → **≈ 4.80 TFLOPS**

> **Key Engineering Insight:** Standard "square" process grids ($16 \times 16$) underperformed on this specific fabric topology. Flattening the grid to **$4 \times 64$** (minimizing row communication) yielded a **~36% improvement** over the square baseline.

---

## Short Recommendations

### Admin-Level
- **Unify subnets** on the HFI or enable routing to prevent "split-brain" fabric issues.
- Provide a standard Open MPI build that matches the Slurm controller's PMIx version.

### User-Level (Runbook)
- Keep **MPICH + PMI2** as the reliable launcher fallback.
- **Always** explicitly export environment variables when using `--export=NONE`.
- **Pin the fabric:** `PSM3_SUBNETS=192.168.x.x/21` and `PSM3_ALLOW_ROUTERS=0`.
- **Tune Topology:** Prefer flat process grids (low $P$, high $Q$) over square grids on this partition.

---

_This report focuses on reproducible reasoning, automation logic, and safe configurations — not site-specific internals._