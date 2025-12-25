# Environment & Node Inventory

To understand the debugging constraints, we first cataloged the available hardware and software stack. The target partition `xcnf` consists of AMD EPYC 7763 nodes, which differ significantly in network topology from the Intel nodes in the cluster.

## Hardware Specifications

| Node Type | Model | Sockets | Cores/Socket | Total Threads | Memory |
|-----------|-------|---------|--------------|---------------|--------|
| **Target (xcnf)** | **AMD EPYC 7763** | **2** | **64** | **256** | **995 GiB** |
| Login Node | Intel Xeon E5-2620 | 2 | 6 | 24 | 62 GiB |

## Software & Fabric Stack

- **OS:** Rocky Linux / CentOS Stream (Inferred)
- **Workload Manager:** Slurm (PMIx v5 plugin on compute nodes)
- **Default MPI:** Open MPI (Linked against PMIx v2 on login nodes)
- **Fabric:** Cornelis Networks (Intel) Omni-Path / PSM3
- **Network Topology:** Nodes expose **two VLANs** (subnets) on the same HFI hardware.

> **Key Constraint:** The mismatch between the Login node MPI (PMIx v2) and the Compute node Slurm (PMIx v5) created the initial launch friction.