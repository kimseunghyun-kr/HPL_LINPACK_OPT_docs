# Recommendations & Future Work

## For System Administrators
1.  **Unify Subnets:** Reconfigure the HFI settings so both VLANs are routed or unified. This would eliminate the need for strict pinning and allow PSM3 to stripe bandwidth effectively.
2.  **Open MPI Build:** Rebuild the global Open MPI module against `external-pmix` (v5) to match the Slurm controller version.

## For Users (Runbook)
Until admin fixes are applied, use the following profile for high-performance runs:

1.  **MPI:** MPICH 4.2.x
2.  **Launcher:** `srun --mpi=pmi2`
3.  **Fabric:** PSM3 with explicit pinning:
    *   `PSM3_SUBNETS=192.168.48.0/21`
    *   `PSM3_ALLOW_ROUTERS=0`
4.  **Tuning:** Prefer $4 \times 64$ process grids over $16 \times 16$.

## Future Tuning
Further gains could be realized by:
*   **CPU Binding:** Experimenting with `--cpu-bind=map_cpu:...` to align MPI ranks specifically with L3 cache boundaries on the EPYC CCDs.
*   **BLAS Swap:** comparing OpenBLAS vs. AMD AOCL (BLIS).
```