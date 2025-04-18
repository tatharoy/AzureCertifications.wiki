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


### AKS Networking

* AKS networking has different levels
    * K8s nodes are connected to vnet 
    * the API server is the first manjor component that needs network access. by default is public endpoint, in AKS private cluster, this is  available within the vnet, behind a load balancer
    * Load Balancer - distributes network traffic evenly across various resources
    * Ingress Controller - layer 7 routing for directing application traffic
    * Egress - for outbound traffic from nodes
    * Network policies - These policies enable security measures and filtering for network traffic in pods.
* K8s Nodes follows 2 networking models 
    a) overlay - most common where the pods are assigned separate ip addresses from their VNET subnets. This allows for simpler and often better 
    scalability than the flat network model.

    In overlay networks, pods can communicate with each other directly. Traffic leaving the cluster is Source Network Address Translated (SNAT'd) to 
    the node's IP address, and inbound Pod IP traffic is routed through some service, such as a load balancer. This means that the pod IP address is 
    "hidden" behind the node's IP address. This approach reduces the number of VNet IP addresses required for your clusters. 
    b) flat - pods are assigned ip from the CIDR subnet range
* the above is facilated by Container Network Interface i.e CNI. CNIs are responsible for assigning IP addresses to pods, network routing between pods, Kubernetes Service routing 

### AKS Services 
Kubernetes Services logically group pods and provide network connectivity by allowing direct access to them through a specific IP address or DNS name on a designated port. This allows you to expose your application workloads to other services within the cluster or to external clients without having to manually manage the network configuration for each pod hosting a workload.

The following Cluster types are allowed

1. ClusterIp : Internal Ip to be used within the Cluster . Used for internal only applications within the AKS cluster. This is default sservice  
2. NodePort : Creates a port mapping on the underlying node that allows the application to be accessed directly with the node IP address and port.
3. Loadbalancer : creates an Azure load balancer resource, configures an external IP address, and connects the requested pods to the load balancer backend pool. load balancing rules are created on the desired ports. For HTTP load balancing of inbound traffic, you can also use an Ingress Controller
4. Externalname : creates a specific DNS entry for easier application access. You can dynamically assign the load balancers and service IP address, or you can specify an existing static IP address. You can assign both internal and external static IP addresses. Existing static IP addresses are often tied to a DNS entry.

### Pricing

| Feature/Aspect                     | AKS Free Tier                                      | AKS Standard Tier                                  | AKS Premium Tier                                   |
|------------------------------------|---------------------------------------------------|---------------------------------------------------|---------------------------------------------------|
| **Description**                    | Basic managed Kubernetes service with essential features. | Fully managed Kubernetes service with enhanced features and support. | Advanced managed Kubernetes service with premium features and support. |
| **Target Use Case**                | Small-scale, development, or test environments.    | Production workloads with standard requirements.  | Large-scale, mission-critical production workloads. |
| **Cluster Management**             | Basic cluster management                           | Full cluster management                           | Full cluster management with advanced capabilities |
| **Node Scaling**                   | Manual scaling                                     | Auto-scaling                                      | Auto-scaling with advanced options                |
| **Availability**                   | Single-region                                      | Multi-region                                      | Multi-region with enhanced availability           |
| **Support**                        | Community support                                  | Standard Azure support                            | Premium Azure support with faster response times  |
| **Security Features**              | Basic security features                            | Enhanced security features                        | Advanced security features                        |
| **Monitoring and Logging**         | Basic monitoring and logging                       | Integrated monitoring and logging with Azure Monitor | Advanced monitoring and logging with additional insights |
| **Network Features**               | Basic networking                                   | Advanced networking (e.g., Azure CNI, VNET integration) | Advanced networking with additional options       |
| **Compliance**                     | Basic compliance                                   | Standard compliance (e.g., HIPAA, SOC 2)          | Advanced compliance (e.g., PCI DSS, ISO 27001)    |
| **Service Level Agreement (SLA)**  | No SLA                                            | Standard SLA (e.g., 99.9% availability)           | Premium SLA (e.g., 99.95% availability)           |
| **Pricing**                        | Free for the control plane; pay for underlying resources | Pay for control plane and underlying resources    | Higher cost for control plane and underlying resources with premium features |
    
 

***

# Azure Container Apps and Azure Spring Apps

# App Services

* The original PaaS for Azure. Service for hosting web apps.
* Huge number of runtimes and languages
* Includes containerized Windows or Linux images, or directly code , any major language or it can have static web pages too
* can be auto scaled can AKS or any other service
* **App Service Plans** - An Azure App Service plan defines a set of compute resources for a web app to run. So they spread across multiple VMs
![image](https://github.com/user-attachments/assets/a36d451e-9499-4ae5-94a9-2c9196b52a1e). It can auto scale based on load
  Azure functions also can use Service plans. Many applications can be part of the same App Service plan
* App Services follow the naming convention `<app-name>-<random-hash>.<region>.azurewebsites.net` 
* It has the concepts of deployment slots which can be for prod/ preprod which can support canary deployment 
* Connection with other services/ application in vnet. 
    * for apps in vnet trying to connect to App Service, there needs to be a **private endpoint** in the vnet for each endpoint it is trying to connect
    * for app services trying to connect to vnet, there has to be a delegated subnet in the vnet which the app services is connected to and any other services that allows connection to and from the delegated subnet.
* When you delegate a subnet to an Azure service, you allow that service to establish basic network configuration rules for the subnet, which helps the service operate its instances stably. T 
* App Service Environment V3- a service introduced in V3 where the app service plan it self is running in a subnet. So not endpoints or delegated subnet is required 

# Azure Functions

* Serverless offering

# Azure Logic Apps
# Azure Static Web Apps