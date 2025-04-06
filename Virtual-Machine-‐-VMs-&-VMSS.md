* Virtual Machines or VMs are IaaS, building blocks of many service
* VMs can be broadly classified under 
  *  Generations - Microsoft uses hyper-V as the hypervisor , there is a gen1 and gen2 hyper-V , hence all VMs on top of the type of a certain hyper-V is termed as Gen1 or Gen2 VMs
  *  Processors - Intel , AMDs or ARM- ARM gives a good option on pricing
  *  Performance - depends on the processor types, support ACU (Azure Compute Unit), different SKUs provides different ACUs configs. Burst options, like B series provides burst capabilities
  *  Underlying physical hardware - 
  *  Features - 
    1.  Hyper Threaded (HT) - Hyper-threaded VMs are allowed to use virtual CPUs (vCPUs) that are backed by logical processors (threads) on a physical CPU core.
    1.  HAV (hardware assisted VM) - hypervisor inside a VM ,These VMs rely on virtualization extensions like Intel VT-x or AMD-V.
    1. SGX - software guard extension  Intel SGX provides secure enclaves for code/data isolation.

| Feature                  | Hyper-Threaded VMs       | HAV VMs                        | SGX VMs                             |
|--------------------------|--------------------------|--------------------------------|--------------------------------------|
| **Purpose**              | Boost CPU efficiency     | Efficient virtualization       | Secure computation                  |
| **Tech Involved**        | Intel Hyper-Threading    | Intel VT-x / AMD-V             | Intel SGX                           |
| **Security**             | Medium (depends on use)  | Medium                         | High (hardware-isolated)            |
| **Performance**          | High for multithreaded   | High (low overhead)            | Medium (secure but limited)         |
| **Typical Use Case**     | General workloads         | All virtualized environments   | Secure workloads, confidential apps |

 * Memory - based GiB, more accurate than a GB. GB is 1000 , whereas GiB is true 1024
 * Network - based on bandwidth, network cards
 * Storage - local (performance) or remote (NFS, SMB) plus performance in throughput, IOPs, burst
 * GPUs - high performance


### Differences between Gen 1 and Gen 2 VMs

| Feature                     | Generation 1 VM                  | Generation 2 VM                        |
|-----------------------------|----------------------------------|----------------------------------------|
| **Boot Architecture**       | BIOS (Legacy BIOS)               | UEFI (Unified Extensible Firmware Interface) |
| **Virtual Hardware**        | Emulates legacy hardware (IDE, legacy NICs) | Emulates modern hardware (SCSI, synthetic NICs) |
| **Secure Boot**             | ❌ Not supported                 | ✅ Supported                            |
| **PXE Boot via UEFI**       | ❌ Legacy PXE only               | ✅ PXE over UEFI supported              |
| **Boot Disk Type**          | IDE (default)                    | SCSI (default)                         |
| **OS Support**              | Older and newer OSes             | Newer OSes only (Windows 8+/Server 2012+ and most modern Linux distros) |
| **Performance**             | Standard                         | Better (faster boot, reduced emulation) |
  

## VM naming Conventions and Sizing Series

[Family][Series][Size][Optional Features]

### 🔢 1. Family / Series (`D`, `E`, `F`, `B`, `M`, etc.)

Indicates the **workload type** or **performance profile**.

| Family | Purpose                             |
|--------|-------------------------------------|
| `A`    | Basic/general-purpose               |
| `B`    | Burstable VMs (cost-effective)      |
| `D`    | General-purpose (balanced CPU/mem)  |
| `E`    | Memory-optimized (high RAM)         |
| `F`    | Compute-optimized (high CPU)        |
| `M`    | High memory (SAP, large workloads)  |
| `L`    | Storage-optimized (low latency)     |
| `N`    | GPU-based workloads                 |
| `H`    | High performance compute (HPC)      |

## VM Building Blocks

* in ARM VMs there can be following 
1. VM Spots
2. NICs connected to a subnet 
3. Public IPs linked to the IP configurations of the NIC
4. NSG applied to the VM
5. OS disk , can be ephemerel like local disk or managed disk 
6. metrics 
7. Extensions
8. Automation tasks
9. Availability Zones or Availability Sets or Placement Groups
10. Identity
11. On demand capacity reservation - allows you to reserve compute capacity in a specific Azure region and Availability Zone without actually deploying VMs right away. Same price as on-demand VMs, whether you deploy or not. Azure holds the hardware resources for you — no one else can use them.
12. Reserved Instances - provides discounts for 1 - 3 year commitments    