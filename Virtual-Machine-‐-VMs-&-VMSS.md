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
  

# Azure VM Details

* VMs are categorized based on the following 

  * General Purpose
  * Compute Optimized
  * Memory Optimized
  * Storage Optimized
  * High Performance Compute
  * GPU

* not all regions have all families and options
* many cases one cannot resize a VM if it is running state, it has to be shutdown resized and brought it back again
* Pricing : 
  * Standard plans , VMs are charged based on secs of usage. to stop charging VMs needs to be shut down and deallocated. 
  * But it is still charged for associated resources like NICs , public IPs, VM disks, subscription limit
* Network : 
  * the VM can run only on a vNet which runs in the same region, does not need to be in the same resource group
  * a VM can have one or more NIC each associated in the separate subnet. THE NIC themselves can have static or dynamic public or private ip addresses. a NIC can also have multiple addresses based on the ipconfigs associated 
* Storage : 
  * The OS for a given VM is in the OS Disks, which comes from the market place. You cannot install or upgrade OS on your own and also OS disks cannot be added or detached, only it can be swapped. Usually C drive in Win
  * Along with the OS Disks, the VM can be connected to other Data Disks, which can be used for extra storage, files , application data, etc. These disks are permanent and are not deleted when VM gets stopped and deallocated
  * Data disks can be detached added without any downtime to VM. Usually D drive in Win
  * There are temp disks that can get lost, which are ephemeral which are provided by the hypervisor. Usually X drive in Win. Not all VM SKUs support temp disks
  * All the disks (except temp) are backed by Blob Storage , i.e internally managed by by Microsoft storage services . temp disks are managed by hypervisor  
  * All the Disks can be 
    * HHD - hard drive for low performance needs, like back up storage
    * Std SSD - low use enterprise apps, web servers, dev or test
    * Premium SSD - prod workload , high IOPS and throughput
    * Ultra disk - High transaction , IO intensive like databases 
  * again the disks connected to VM should be in same region.
* other than market place images, it is Also easy to create own VM Images, using _Set -AzVm_ commands. Steps are easy to first create a VM with all the necessary config, OS, Softwares, Firewalls etc, then Generalize it by removing all a particular VM specific details, and finally versioning it  



## VM naming Conventions and Sizing Series

[Family][Series][Size][Optional Features]

### 🔢 1. Family / Series (`D`, `E`, `F`, etc.)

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

## High Availability

### Availability Sets

One can as Azure to setup an application which is highly available, i.e the app cannot go down when an datacenter or a fault domain goes down, for that we have to create an availability set (AVS) first , you cannot create an AVS later after the VMs are created

* Fault domain - are logical separation of resources may be network, physical drives and storage or physical machines
* update domain - logical separating Microsoft hypervisors or other underlying infra , so hat any Microsoft updates does not bring systems down

<img width="1273" height="592" alt="Screenshot 2025-09-14 at 8 20 11 AM" src="https://github.com/user-attachments/assets/a4d6beab-7987-470a-ba5f-77354d6939b4" />

<img width="1239" height="541" alt="Screenshot 2025-09-14 at 8 20 26 AM" src="https://github.com/user-attachments/assets/03f8e7bd-dc4a-4792-b1bb-3cb31aadb37e" />

### Availability Zones

we have apps split across availability zones 

### Proximity Placement Groups 

We have placement groups where apps can be close to each other but in different fault and update domains. this is helpful in the case of low latency , high though put use cases. you can specify which AZ the placement group would be 

## Only Child

* **VM in a single host**. The VM and the underlying host has the same specs i.e vCPU=host CPU and vMemory= host memory. You pay for the VM. there can be only one VM inside the host
* **Dedicated host**: you buy a host based on specs. There can be many vis inside the dedicated host but not multi-tenant. But series of the VM should match the series of the host. Regulatory requirements
* **Azure Local** - Running Azure VMs and other services in your infra, probably on prem service
* **Azure Arc** - Running Azure control pane and services anywhere, in any CNCF compatible Kubernetes infra

# 🏠 Azure Arc vs Azure Local (Azure Stack)

| Feature                        | **Azure Arc**                                             | **Azure Local (Azure Stack)**                             |
|-------------------------------|-----------------------------------------------------------|-----------------------------------------------------------|
| **Definition**                | Extends Azure management and services to any infrastructure | On-prem deployment of Azure services in your datacenter   |
| **Infrastructure Ownership**   | Runs on your existing/on-prem or multi-cloud infrastructure | Dedicated hardware provided by Microsoft partners         |
| **Azure Services**            | Control plane only (governance, policies, monitoring, etc.) | Run actual Azure services locally (VMs, App Services, AKS) |
| **Connectivity Requirement**  | Needs connection to Azure for full functionality          | Can run disconnected (depending on Azure Stack type)       |
| **Use Case**                  | Manage and govern hybrid and multi-cloud environments     | Run cloud-native services where cloud isn't an option      |
| **Examples of Use**           | Apply policies to on-prem servers or AWS VMs from Azure   | Run Azure VMs, Kubernetes, Functions on-prem              |
| **Supported Services**        | Azure Policy, Monitor, Defender for Cloud, SQL, Kubernetes | IaaS, PaaS services depending on Azure Stack flavor         |
| **Types / Variants**          | N/A                                                       | Azure Stack Hub, Azure Stack HCI, Azure Stack Edge         |
| **Billing**                   | Based on connected services usage                         | Appliance purchase + Azure-consistent billing              |
| **Key Benefit**               | Unified management for hybrid environments                | Local Azure capabilities for edge, compliance, or latency  |

## VM Scale Sets

VMSS are of 2 types 

* Uniform Orchestration - involves creating a uniform VMSS model (image, scripts, upgrade policy), VMSS instances, all access to instances goes to VMSS resource and not directly and lastly auto scaling rules. in uniform all VMs match the same config as the parent VMSS

<img width="1300" height="670" alt="Screenshot 2025-09-14 at 7 38 19 AM" src="https://github.com/user-attachments/assets/f587c7be-c40a-44a7-b85f-2892e83a3033" />

* Flexible scaleset - difference is you can also create individual VMs with different image, rules, config etc and associate with the VMSS. all need to be in same region n resource group .

* Autoscaling Rules - based o metrics or scheduled time as shown below

<img width="1297" height="677" alt="Screenshot 2025-09-14 at 7 52 39 AM" src="https://github.com/user-attachments/assets/7abfa4cc-dd06-435a-b718-3af3ba35d7f2" />

* VMSS by default uses availability sets by using 5 fault domains and 5 update domains

 
