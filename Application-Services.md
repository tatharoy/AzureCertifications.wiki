# Containers

* A VM virtualizes the hardware, Container virtualizes the operating system
* On a typical Machine which has its own CPU, Memory, Disk Network, an hypervisor (hyper-V in case of Azure) creates isolation and on top of that lies VMs. VMs has their own vCPU, vMemory , OS, network etc. Which has the advantage of isolation, no resources are shared between VMs but they are expensive for many uses where you pay for all the resources
* To take advantage of isolation provided by VM, we can build containers on top of that which uses the VM OS and some common libraries. All containers in the same VM uses the shared kernel of the VM
* Much less wastage of resources. Creating new instances of containers is much faster, in few secs as compared to VMs
* the container images should be compatible with the underlying VM OS. We cannot run container windows image on top of a linux VM
* Containers are built on top of immutable image
* Though containers share the same kerner of the host machine, there is hyper-V containers now that makes one container run on only on VM however small config so that all the processes are isolated
* Docker is the tool/platforms which made containers generally available, it standardizes building and running images easily with provided runtimes  * * containerd is the runtime/daemon thread that docker relies on to manage container lifecycle. containerd handles tasks like pulling images, creating containers, and managing storage and networking.  
* runc is the low level runtime that containerd uses to run containers
* Azure Container Registry - private repositories , can be geo replicated (useful when container applications are in different geo locations) / zone redundant for HA and resiliency
* All the below services will uses containers        
 
# Azure Container Instances

* It is the Azure container as a service. Equivalent to ECS of AWS
* Azure Container Instances enables exposing your container groups directly to the internet with an IP address and a fully qualified domain name (FQDN) 
* Linux is predominantly the main OS, max containers are based on. There following are available only for linux containers
1. Multiple Containers per container group
2. Volume Mounting - Azure Files, emptyDir, secret, GitRepo
3. Resource usage with Azure Monitor
4. GPU Resources 
* Container groups are groups of coontainers scheduled on the same host machine, they share life cycle, local network, etc. Similar to pod in AKS

# AKS - Azure Kubernetes Services

* AKS is Azure Managed Service for impl of kubernetes
* K8s contains the following components - The Control Pane a) the API Service, the key-value pair storage - etcd, controllers for each kind of objects, the scheduler. Each node contains the kubelets, that the API Server interacts with, kube-proxy for all networking needs , containerd  - the container runtime
* Aks has concept of Node Pools NP. each AKS instance has one default NP to include all system pods
* AKS does auto scaling by

    1. Horizontal Pod AutoScaling HPA- when pods needs to be started but not enough Nodes available, new node pools are added to the cluster
    2. K8s Event Driven Auto scaling - KEDA -  as the name suggests it triggers auto scaling based on events other than memory or cpu usage only. KEDA is designed to scale applications in response to events from various sources, such as Azure Event Hubs, Azure Storage Queues, Kafka, AWS SQS and many others.  
* AKS networking has different levels
    * the API server is the first manjor component that needs network access. by default is public endpoint, in AKS private cluster, this is  available within the vnet, behind a load balancer   
 

***

# Azure Container Apps
# Azure Spring Apps
# App Services
# Azure Functions
# Azure Logic Apps
# Azure Static Web Apps