# Problem Statement & Diagnosis

## Observed Symptoms

Initial multi-node HPL runs failed intermittently. Failures were not immediate; "Hello World" tests passed, but high-load HPL runs would abort after initialization.

1.  **Timeouts:** `psm3_ep_connect` errors in logs.
2.  **Subnet Warnings:** Libfabric/PSM3 reported:
    ```text
    endpoint ... is on a different subnet ...
    ```
3.  **Silent Failures:** Using `--export=NONE` (standard hygiene) often resulted in immediate job exits with no output, later traced to missing library paths.

## Hypotheses & Validation

We systematically isolated variables to identify the root causes.

| Hypothesis | Test Method | Outcome |
| :--- | :--- | :--- |
| **1. MPI Version Mismatch** | Switch to MPICH + `pmi2` to bypass PMIx entirely. | **Confirmed.** Smoke tests passed consistently with MPICH. |
| **2. Fabric Routing** | Inspect `ip addr` and force TCP provider. | **Confirmed.** TCP ran stable (slow). PSM3 failed only when spanning specific VLANs. |
| **3. Env Stripping** | Run `ldd` on compute nodes inside a job. | **Confirmed.** Without explicit exports, the wrong MPI libraries were loading. |

## Root Cause Analysis

1.  **Launcher Incompatibility:** The version gap between Login-node Open MPI (PMIx v2) and Compute-node Slurm (PMIx v5) caused the fabric handshake to fail during wire-up.
2.  **Cross-Subnet "Split Brain":** The EPYC nodes broadcast two IP addresses on the same physical HFI. Under load, PSM3 attempted to stripe connections across both subnets (`192.168.48.0/21` and `192.168.56.0/21`). Since routing wasn't enabled between them, the handshake timed out.