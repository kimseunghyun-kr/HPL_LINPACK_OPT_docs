
# Solutions & Workarounds

Based on the diagnosis, three distinct configurations were developed.

## 1. The Robust Baseline (TCP)
*Use when stability is paramount and performance is secondary.*

This bypasses the high-speed fabric optimization (PSM3) and uses standard TCP/IP.

```bash
# Slurm snippet
export FI_PROVIDER=tcp
export FI_TCP_IFACE=enp131s0f0 # Explicitly bind to the active interface
srun --mpi=pmi2 ...
```

## 2. The High-Performance Fix (Pinned PSM3)
*The chosen solution for the entrance test.*

To solve the "different subnet" error without requiring root access to change fabric routing, we forced PSM3 to bind to a **single logical interface** and disabled its internal routing logic.

### Environment Exports
We constructed a wrapper to ensure these variables survive `--export=NONE`:

```bash
# Force PSM3 to use the specific high-speed interface
export FI_PROVIDER=psm3
export PSM3_NIC=enp131s0f0 

# PINNING: Force usage of only one IPv4 subnet
export PSM3_SUBNETS=192.168.48.0/21 

# Disallow internal routing attempts
export PSM3_ALLOW_ROUTERS=0 

# Bind source to ensure return traffic matches
export PSM3_TCP_BIND_SRC=1
```

## 3. Configuration Hygiene

To prevent "Environment Stripping," the final submission script used a whitelist approach:

```bash
# Define essential variables
COMMON_EXPORT="PATH,LD_LIBRARY_PATH,OMP_NUM_THREADS,OPENBLAS_NUM_THREADS"
FABRIC_EXPORT="FI_PROVIDER,PSM3_NIC,PSM3_SUBNETS,PSM3_ALLOW_ROUTERS"

# Submit
srun --export=$COMMON_EXPORT,$FABRIC_EXPORT ...
```

