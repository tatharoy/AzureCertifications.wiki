# Containers

* A VM virtualizes the hardware, Container virtualizes the operating system
* On a typical Machine which has its own CPU, Memory, Disk Network, an hypervisor (hyper-V in case of Azure) creates isolation and on top of that lies VMs. VMs has their own vCPU, vMemory , OS, network etc. Which has the advantage of isolation, no resources are shared between VMs but they are expensive for many uses where you pay for all the resources
* To take advantage of isolation provided by VM, we can build containers on top of that which uses the VM OS and some common libraries. All containers in the same VM uses the shared kernel of the VM
* Much less wastage of resources. Creating new instances of containers is much faster, in few secs as compared to VMs
* the container images should be compatible with the underlying VM OS. We cannot run container windows image on top of a linux VM
* Containers are built on top of immutable image   
 
# Azure Container Instances
# AKS - Azure Kubernetes Services
# Azure Container Apps
# Azure Spring Apps
# App Services
# Azure Functions
# Azure Logic Apps
# Azure Static Web Apps