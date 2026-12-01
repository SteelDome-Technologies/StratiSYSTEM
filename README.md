# StratiSYSTEM™ OS

## The Universal Infrastructure Operating System

**One operating system. Infinite possibilities.**

**StratiSYSTEM OS** is SteelDome Technologies’ full-stack infrastructure operating system for building enterprise storage, virtualization, hyper-converged infrastructure (HCI), private cloud, Kubernetes, AI, high-performance computing (HPC), and edge platforms using industry-standard hardware.

Rather than requiring organizations to assemble independent storage systems, hypervisors, container platforms, cloud management stacks, networking tools, and operational frameworks, StratiSYSTEM provides a common software foundation across the infrastructure stack.

Deploy **StratiSTOR** for software-defined storage, **StratiSERV** for software-defined compute and virtualization, or **HyperSERV** for integrated hyper-converged infrastructure. Extend any of these architectures with cloud orchestration, accelerated computing, data protection, high-performance data services, and infrastructure automation as requirements evolve.

From compact industrial systems and remote offices to enterprise data centers, multi-petabyte storage environments, private clouds, and rack-scale AI infrastructure, the architectural principles remain consistent.

> **The intelligence is in the software. The hardware is your choice.**

[Official Documentation](https://wiki.steeldome.com/) · [Platform Overview](https://wiki.steeldome.com/en/stratisystem-os-overview) · [Features and Specifications](https://wiki.steeldome.com/en/features-and-specifications) · [REST API](https://wiki.steeldome.com/en/stratisystem-api-guide) · [Video Demonstrations](https://www.youtube.com/@SteelDomeTechnologies)

<img width="3075" height="1722" alt="StratiSYSTEM infrastructure operating system architecture" src="https://github.com/user-attachments/assets/9c06ae6a-0624-41ae-bfbe-71e9666ec771" />

---

## Table of Contents

- [Overview](#overview)
- [Platform Architecture](#platform-architecture)
- [Platform Components](#platform-components)
  - [StratiSTOR](#stratistor)
  - [StratiSERV](#stratiserv)
  - [HyperSERV HCI](#hyperserv-hci)
- [Storage Independence and Hardware Flexibility](#storage-independence-and-hardware-flexibility)
- [Storage and Data Services](#storage-and-data-services)
- [External Storage Connectivity and SCFS](#external-storage-connectivity-and-scfs)
- [SDCache Storage Acceleration](#sdcache-storage-acceleration)
- [High-Performance SMB, NFS, and S3](#high-performance-smb-nfs-and-s3)
- [Lustre and HPC Storage](#lustre-and-hpc-storage)
- [Enterprise Virtualization](#enterprise-virtualization)
- [Virtual Machine Protection and Disaster Recovery](#virtual-machine-protection-and-disaster-recovery)
- [Containers and Kubernetes](#containers-and-kubernetes)
- [OpenStack and Private Cloud](#openstack-and-private-cloud)
- [GPU and Accelerated Computing](#gpu-and-accelerated-computing)
- [Networking and Infrastructure Connectivity](#networking-and-infrastructure-connectivity)
- [High Availability and Clustering](#high-availability-and-clustering)
- [Management and Infrastructure Lifecycle](#management-and-infrastructure-lifecycle)
- [REST API and Infrastructure Automation](#rest-api-and-infrastructure-automation)
- [Monitoring and Hardware Visibility](#monitoring-and-hardware-visibility)
- [Security and Compliance Enablement](#security-and-compliance-enablement)
- [Technology Ecosystem](#technology-ecosystem)
- [Deployment Models](#deployment-models)
- [Common Use Cases](#common-use-cases)
- [Getting Started](#getting-started)
- [Documentation](#documentation)
- [Who It Is For](#who-it-is-for)
- [Why StratiSYSTEM](#why-stratisystem)
- [Support](#support)

---

## Overview

Infrastructure should evolve with the needs of the organization, not be constrained by the architecture of the product originally purchased.

A storage platform deployed today may need to support virtual machines, Kubernetes, or AI datasets tomorrow. A virtualization cluster may later need GPUs, external SAN storage, private cloud services, or high-performance file access. A private cloud may need to span dedicated storage, hyper-converged nodes, and specialized compute infrastructure.

StratiSYSTEM brings these requirements together through a modular infrastructure operating system that allows organizations to select the services they need without committing to a single physical topology or workload model.

| Infrastructure domain | StratiSYSTEM capabilities |
| --- | --- |
| Software-defined storage | Distributed block, file, and object storage; replication; erasure coding; snapshots; capacity and performance scaling |
| Software-defined compute | KVM-based virtualization, VM lifecycle management, live migration, high availability, backup, replication, and external storage integration |
| Hyper-converged infrastructure | Integrated StratiSTOR and StratiSERV on a common node architecture |
| External storage | Fibre Channel, iSCSI, NVMe over Fabrics, SAS, compatible shared storage, multipathing, and clustered filesystem services |
| Storage acceleration | SDCache memory and device-based acceleration, configurable caching policies, and storage device lifecycle management |
| Cloud-native infrastructure | Kubernetes deployment, persistent storage, container workloads, and GPU integration |
| Private cloud | OpenStack deployment, cloud compute, image services, virtual networking, block storage, identity, and usage visibility |
| High-performance data services | SMB, NFS, S3-compatible object access, and Lustre parallel filesystems |
| Accelerated computing | GPU passthrough, supported vGPU configurations, SR-IOV, accelerator monitoring, and thermal management |
| Resilience and recovery | Cluster-aware operations, storage redundancy, VM recovery, snapshots, backups, and replication |
| Management and automation | Web UI, command-line operations, REST API, service deployment tools, diagnostics, and lifecycle management |
| Security | Access controls, workload isolation, Secure Boot, vTPM, FIPS mode, and security service integration |

These capabilities can be combined to match application requirements, infrastructure budgets, performance objectives, and operational constraints.

Availability of individual capabilities depends on the StratiSYSTEM release, deployed services, hardware compatibility, licensing, and configuration. Specialized integrations may require additional software, drivers, or validation.

---

## Platform Architecture

StratiSYSTEM separates the **infrastructure operating model** from the **physical infrastructure architecture**.

The common foundation provides host management, networking, distributed configuration and state, cluster coordination, service deployment, monitoring, security controls, lifecycle operations, and programmatic access.

StratiSTOR and StratiSERV are independent peers within this architecture. Neither requires the other to fulfill its primary role.

```text
                         StratiSYSTEM OS
        +--------------------------------------------------+
        | Web UI | REST API | Automation | Monitoring      |
        | Distributed State | Cluster and Host Management  |
        +-------------------------+------------------------+
                                  |
               +------------------+------------------+
               |                                     |
        +------v-------+                      +------v-------+
        |  StratiSERV  |<-------------------->|  StratiSTOR  |
        |   Compute    |    Native Storage    |   Storage    |
        |  VMs / K8s   |                      | Block/File/S3|
        +------+-------+                      +------+-------+
               |                                     |
        +------v-------+                      +------v-------+
        | SCFS / SAN / |                      | Server and   |
        | External     |                      | Storage      |
        | Storage      |                      | Hardware     |
        +--------------+                      +--------------+
```

The diagram illustrates logical relationships, not mandatory component placement. StratiSERV can use native StratiSTOR storage, compatible external storage, or both. StratiSTOR can provide data services directly to physical systems, other virtualization platforms, applications, Kubernetes clusters, and external clients.

When both components operate on the same physical nodes, the architecture becomes **HyperSERV HCI**. The underlying platform capabilities and management model remain the same.

The platform can also host or integrate specialized services such as OpenStack, Lustre, GPU compute, and security tooling. Those services retain their appropriate workload-specific management interfaces while benefiting from a common infrastructure foundation.

This architecture allows organizations to introduce new capabilities incrementally rather than replace an entire infrastructure stack at once.

---

## Platform Components

### StratiSTOR

**StratiSTOR** is SteelDome’s software-defined storage platform for enterprise applications, virtualization, cloud-native infrastructure, databases, AI, analytics, media, research, backup, and archive.

StratiSTOR transforms standard server and storage resources into a distributed storage platform with enterprise data services. Storage functionality is delivered in software rather than being bound to a specific storage appliance or array controller.

Core capabilities include:

- Distributed scale-out block, file, and object storage.
- Replicated and erasure-coded storage architectures.
- Storage pools, device groups, and policy-driven data placement.
- Capacity-oriented, performance-oriented, and all-NVMe configurations.
- Storage snapshots, replication, resilience, and automated recovery.
- Cluster-aware capacity expansion and storage device lifecycle operations.
- SMB, NFS, S3-compatible object services, and enterprise block connectivity through appropriate gateways.
- SDCache storage acceleration using RAM and high-performance storage devices.
- Data services for StratiSERV, third-party hypervisors, Kubernetes, OpenStack, physical servers, and external applications.
- Multi-node and multi-site infrastructure designs.

Capacity and performance can be scaled by adding devices, cache resources, network bandwidth, storage nodes, or service endpoints. Storage design can be adapted to the workload instead of requiring every application to consume the same storage tier.

StratiSTOR can operate as dedicated storage infrastructure without deploying StratiSERV or HyperSERV.

[Introduction to StratiSTOR](https://wiki.steeldome.com/en/introduction-to-stratistor)

### StratiSERV

**StratiSERV** is SteelDome’s software-defined compute and virtualization platform for operating virtual machines, containers, Kubernetes, GPU workloads, and supporting infrastructure services.

Based on KVM virtualization, StratiSERV integrates compute lifecycle management, storage connectivity, networking, high availability, data protection, and infrastructure administration into StratiSYSTEM.

Core capabilities include:

- Centralized virtual machine creation, configuration, placement, and lifecycle operations.
- Live and offline migration, cluster-aware recovery, and host maintenance workflows.
- Disk-only and memory-inclusive VM snapshots, as supported by the VM configuration.
- VM cloning, virtual disk management, backup, restore, and scheduled replication.
- UEFI, Secure Boot, virtual TPM, and modern virtual hardware configurations.
- Native StratiSTOR storage, local storage, and compatible third-party shared storage.
- External storage connectivity, multipathing, and SCFS clustered filesystem services.
- GPU passthrough, supported virtual GPU configurations, and SR-IOV networking.
- Container and Kubernetes infrastructure, API management, and centralized operations.

StratiSERV is not dependent on the purchase or deployment of StratiSTOR. Organizations can retain existing enterprise storage investments while modernizing the compute layer, then introduce StratiSTOR or HyperSERV independently when appropriate.

[Introduction to StratiSERV](https://wiki.steeldome.com/en/introduction-to-stratiserv)

### HyperSERV HCI

**HyperSERV** is SteelDome’s hyper-converged infrastructure architecture, combining StratiSTOR and StratiSERV on the same physical systems.

HyperSERV delivers integrated compute, distributed storage, virtualization, containers, networking, data protection, and infrastructure management through a common node architecture.

This model is particularly useful for organizations seeking to consolidate infrastructure, reduce physical footprint, simplify deployment, or build a scalable private cloud and edge platform.

HyperSERV is not a separate hypervisor or storage stack. It uses the same StratiSYSTEM foundation and software-defined services available in dedicated compute and storage architectures.

Organizations can combine HyperSERV with dedicated StratiSTOR storage, dedicated StratiSERV compute, existing third-party storage arrays, or specialized GPU nodes. HCI is a deployment option, not an architectural restriction.

[Introduction to HyperSERV](https://wiki.steeldome.com/en/introduction-to-hyperserv)

---

## Storage Independence and Hardware Flexibility

Storage independence is a fundamental architectural principle of StratiSYSTEM.

The platform allows compute and storage to evolve independently, supports native and external storage within the same infrastructure, and avoids requiring customers to replace otherwise suitable hardware simply to adopt a new operational model.

### Preserve existing investments

StratiSERV can be deployed using compatible existing SAN and shared storage systems. StratiSTOR can provide storage to existing virtualization platforms and physical workloads. Either component can be introduced first.

A typical evolution may begin with a dedicated storage cluster, add virtualization later, and subsequently introduce Kubernetes, OpenStack, GPU infrastructure, or HCI. Existing services can continue to operate while new capabilities are introduced in planned phases.

### Choose hardware for the workload

StratiSYSTEM is designed for industry-standard Intel and AMD x86 server architectures. Hardware selection can be driven by performance, capacity, PCIe topology, density, power consumption, accelerator requirements, and economics.

| Hardware resource | Deployment considerations |
| --- | --- |
| Processors | Intel or AMD x86 server CPUs; core density, clock speed, and NUMA topology |
| Memory | Capacity, bandwidth, caching requirements, and workload consolidation |
| Storage | HDDs, enterprise SSDs, NVMe devices, and compatible external arrays |
| Networking | Management and data networks, high-speed Ethernet, redundancy, and storage connectivity |
| Accelerators | Supported NVIDIA and AMD GPUs and other compatible PCIe devices |
| Physical systems | Compact edge systems, rack servers, high-density storage, and GPU servers |

Heterogeneous hardware can participate within a broader StratiSYSTEM estate, subject to service-specific compatibility requirements. Live migration between hosts, for example, requires compatible CPU features and virtual hardware configurations; hardware independence does not eliminate those requirements.

This approach supports infrastructure sourcing flexibility, avoids unnecessary hardware replacement, and allows the software platform to remain consistent as server generations evolve.

---

## Storage and Data Services

StratiSTOR provides a common storage foundation for different application data access models. An environment can combine multiple storage services without requiring a separate infrastructure operating system for every protocol.

| Data access model | Typical applications |
| --- | --- |
| Block storage | Virtual machines, databases, application volumes, Kubernetes persistent volumes, cloud block storage |
| SMB | Enterprise file services, Windows clients, media production, collaborative workflows |
| NFS | Linux and Unix workloads, application data, AI pipelines, research and shared datasets |
| S3-compatible object | Backup, archive, analytics, application repositories, AI datasets |
| Fibre Channel gateway | Enterprise SAN access through compatible gateway and fabric configurations |
| Lustre parallel filesystem | HPC, scientific computing, simulation, and large-scale AI data access |
| Local and direct-attached storage | Scratch, staging, dedicated application data, and acceleration devices |
| External shared block storage | Existing SAN infrastructure, clustered VM storage, and compute/storage separation |

### Distributed storage and data placement

Distributed storage architectures can spread data across devices and nodes, with placement and protection policies selected for the workload. Replication provides redundant copies; erasure coding can improve usable-capacity efficiency while maintaining resilience against defined failures.

Protection policies, fault domains, storage media, and network architecture must be selected together. A capacity-oriented archive environment has different requirements from a latency-sensitive database or a GPU training platform.

### Storage lifecycle

StratiSTOR integrates storage administration into the broader platform management model, including device discovery, storage pool configuration, device group management, capacity expansion, health monitoring, and supported device addition, removal, and replacement workflows.

Storage maintenance can be coordinated with cluster health and protection state to help administrators plan changes without compromising the availability of dependent services.

---

## External Storage Connectivity and SCFS

StratiSYSTEM supports external enterprise storage as a first-class infrastructure architecture, rather than treating third-party storage solely as a migration source.

### Enterprise storage connectivity

Depending on host hardware and storage target compatibility, external connectivity can include:

- Fibre Channel SAN fabrics.
- iSCSI targets and sessions.
- NVMe over Fabrics, including supported NVMe/TCP configurations.
- SAS and compatible direct-attached or shared storage devices.
- Native NVMe and other local block devices.
- Compatible network filesystem services for applicable workloads.

Management workflows support discovering available storage, viewing connectivity, selecting participating hosts, and configuring supported target connections. Administrators can manage storage access in the context of the entire compute or storage cluster rather than relying exclusively on isolated host-level configuration.

### Multipath storage

Multipathing provides multiple access paths to compatible external block storage. It can improve path resilience and, where the storage architecture permits, distribute I/O across available paths.

StratiSYSTEM management capabilities include visibility into multipath devices, underlying paths, path states, cluster configuration consistency, and supported policy or device-specific settings.

Path redundancy depends on the actual storage array, fabric, network, host configuration, and failure-domain design.

### SCFS clustered filesystem services

**SCFS** provides clustered filesystem services for compatible shared block storage used by StratiSERV.

A shared block device presented to multiple hosts is not, by itself, a safe shared filesystem. SCFS coordinates access to shared storage across participating systems using cluster-aware locking, quorum, and fencing mechanisms.

This architecture allows compatible external storage to support shared VM storage, coordinated virtual machine access, live migration, and high-availability workflows without requiring the external array to provide a proprietary hypervisor-specific integration.

StratiSERV can use SCFS-backed external storage and native StratiSTOR storage within the same infrastructure. Administrators can select placement according to performance, capacity, existing investments, and application requirements.

---

## SDCache Storage Acceleration

**SDCache** is SteelDome’s native storage acceleration technology, using system memory and high-performance storage devices to accelerate read and write operations.

Rather than requiring all persistent data to reside on the most expensive storage media, SDCache provides configurable acceleration layers that can be aligned with the I/O characteristics of the workload and the underlying storage architecture.

Capabilities and deployment options include:

- RAM-based caching and high-performance device-based caching.
- NVMe and SSD acceleration resources.
- Independently configurable caching policies and supported cache operating modes.
- I/O classification and cache admission policies for different workload characteristics.
- Cache utilization, hit-rate, and performance statistics.
- Cache and device group creation, addition, removal, and replacement workflows.
- Redundant acceleration device configurations where appropriate.
- Integration with StratiSTOR and standalone acceleration configurations.

Cache policies can distinguish between I/O patterns that benefit from acceleration and large streaming operations that may be better served by the underlying storage directly. This helps preserve acceleration resources for workloads where caching delivers the greatest benefit.

SDCache can assist with reducing I/O latency, increasing effective throughput, improving utilization of underlying storage media, and adapting performance to changing workload requirements.

Actual performance improvements depend on workload characteristics, cache sizing, operating mode, storage media, and the complete I/O path. Write-back caching requires an appropriate resilience and power-loss protection design.

---

## High-Performance SMB, NFS, and S3

StratiSYSTEM provides high-performance file and object service architectures designed to take advantage of modern CPU, memory, NVMe, and high-speed networking resources.

The objective is not simply to expose a protocol. It is to design the entire data path around the throughput, latency, concurrency, and availability requirements of the application.

### SMB

SMB services support enterprise file sharing, Windows environments, media and entertainment, editing workstations, digital asset management, and collaborative workflows.

Depending on the configuration, architectures can incorporate SMB multichannel, multiple network paths, clustered service endpoints, and high-performance underlying storage.

### NFS

NFS services support Linux and Unix environments, shared application data, Kubernetes workloads, research, AI pipelines, backup repositories, and high-throughput data access.

NFS can be deployed with appropriate backend storage, network bandwidth, endpoint configuration, and client access controls to meet the needs of the application.

### S3-compatible object services

S3-compatible services provide object access for cloud-native applications, backup software, analytics, AI data repositories, and long-term data storage.

Object services can operate alongside native block and file services, enabling organizations to choose the data access model best suited to each application.

### Performance architecture

High-performance deployments can combine parallel processing, multiple service endpoints, concurrent clients, large-memory systems, NVMe storage, SDCache, distributed backends, and high-speed Ethernet.

Network bandwidth alone does not determine delivered application throughput. Storage media, data placement, CPU resources, protocol behavior, client concurrency, and application I/O patterns must be considered as an integrated architecture.

---

## Lustre and HPC Storage

StratiSYSTEM incorporates support for deploying **Lustre**, a parallel filesystem designed for high-throughput access to large datasets across multiple compute clients.

Lustre complements StratiSTOR enterprise storage rather than replacing the broader block, file, and object storage architecture. Organizations can combine parallel HPC storage with traditional infrastructure services within the same StratiSYSTEM environment.

A Lustre architecture can include:

- Management services and management targets (MGS/MGT).
- Metadata servers and metadata targets (MDS/MDT).
- Object storage servers and object storage targets (OSS/OST).
- LNet networking and dedicated high-performance data paths.
- Multiple storage targets distributed across participating systems.
- Native Lustre client access for parallel application I/O.
- SMB and NFS gateway architectures for applicable non-native client workflows.
- Dedicated NVMe scratch or staging resources alongside persistent storage.

StratiSYSTEM deployment tooling is designed to coordinate the participating nodes, storage target layout, network configuration, and supporting services. This reduces the need to assemble the environment manually on each system.

The evolving Lustre management experience includes guided configuration of nodes and storage targets, structured configuration import, deployment validation, operational output, and controlled teardown and redeployment workflows. Availability of these management features depends on the installed release; destructive reset and redeployment operations require explicit administrative authorization.

Deployment architecture, client access, service availability, and workload performance should be validated for the intended environment. Native Lustre client access and gateway-based access have different performance and operational characteristics.

Typical applications include HPC, scientific research, simulation, modeling, genomics, rendering, computational analytics, and AI training at scale.

---

## Enterprise Virtualization

StratiSERV provides an enterprise KVM-based virtualization platform designed for organizations modernizing traditional hypervisor environments, consolidating workloads, or building new private infrastructure.

Virtualization is an independent infrastructure service. It does not require a specific storage vendor, a dedicated HCI appliance, or conversion of existing applications into containers.

### Virtual machine lifecycle

| Capability | Description |
| --- | --- |
| Provisioning | Create, configure, clone, and administer virtual machines through centralized management workflows. |
| Lifecycle operations | Start, stop, restart, suspend, resume, and manage virtual machine configurations. |
| Resource configuration | Configure virtual CPUs, memory, virtual disks, network interfaces, and supported hardware devices. |
| Virtual firmware | BIOS or UEFI configurations, including supported Secure Boot and virtual TPM options. |
| Virtual disks | Create, attach, expand, and manage virtual storage resources across supported storage types. |
| Console access | Browser-based virtual machine console and guest interaction. |
| Configuration changes | Manage supported online changes and identify configuration changes requiring a VM restart. |
| Snapshots | Disk-only and memory-inclusive snapshot workflows, with supported restore and revert operations. |
| Migration | Live and offline VM migration across compatible hosts and storage configurations. |
| High availability | Cluster-coordinated recovery and restart of eligible VMs following host failure. |
| Data protection | VM backups, complete and alternate-VM restores, file-level recovery, and replication. |
| Hardware acceleration | Supported GPU passthrough, vGPU, and SR-IOV device assignment. |
| Automation | REST API and command-line integration for supported virtual machine operations. |

### Cluster-aware orchestration

StratiSERV uses a coordinated infrastructure orchestration model to manage virtual machine placement, host ownership, lifecycle operations, migration, high availability, backup, and replication.

Distributed configuration and state management allow participating hosts to coordinate operations rather than treating each hypervisor as an isolated administrative domain. VM ownership and shared storage access are coordinated to help prevent conflicting operations and unsafe simultaneous access to VM resources.

Virtual firmware and virtual TPM state can be maintained as part of the managed infrastructure, supporting continuity across applicable migration and recovery operations.

### Storage for virtual machines

Virtual machines can use supported local storage, native StratiSTOR block and shared filesystem services, or compatible external shared storage using SCFS and other supported connectivity configurations.

Different VMs can use different storage architectures in the same StratiSERV environment. Storage placement can therefore reflect application-specific performance, availability, capacity, and data protection requirements.

### Migration and host maintenance

Live migration allows eligible running virtual machines to move between compatible hosts without a planned guest shutdown. Offline migration supports workloads and configuration changes that require the VM to be stopped.

Host maintenance workflows coordinate workload evacuation, cluster health, storage availability, and service dependencies. Migration and recovery eligibility depend on storage accessibility, CPU and device compatibility, cluster state, and workload configuration.

Directly assigned hardware may restrict live migration. Local-only storage does not automatically provide the same failover characteristics as shared storage.

---

## Virtual Machine Protection and Disaster Recovery

Data protection is integrated into StratiSERV and StratiSTOR infrastructure operations. The objective is to make recovery a coordinated part of the workload lifecycle rather than an isolated administrative process.

| Protection mechanism | Primary purpose |
| --- | --- |
| Storage redundancy | Maintain data availability through configured device or node failure scenarios. |
| Storage snapshots | Preserve point-in-time storage state for supported recovery workflows. |
| VM snapshots | Capture VM disk state or eligible disk and memory state. |
| VM backups | Maintain recoverable copies of virtual machine data and configuration. |
| Full VM restore | Recover a protected virtual machine from a backup. |
| Alternate-VM restore | Recover protected data into a separate virtual machine. |
| File-level recovery | Recover individual files from supported VM backup configurations. |
| VM replication | Maintain recovery copies of eligible workloads at another configured location. |
| Storage replication | Protect supported datasets or volumes across configured storage environments. |
| High availability | Restart eligible workloads following a host failure when cluster and storage conditions permit. |

### Snapshot and backup workflows

StratiSERV supports snapshot operations appropriate to the VM state and configured storage. Memory-inclusive snapshots can preserve execution state in eligible configurations, while disk-only snapshots preserve virtual disk state. Restore operations apply the appropriate VM state and consistency requirements.

Backup workflows provide recoverable copies separate from the active VM lifecycle. Administrators can configure backup destinations and use supported recovery workflows to restore an entire VM, restore to an alternate VM, or recover individual files.

Application consistency depends on the guest, workload, and protection method. Snapshots are not a substitute for independent backups.

### Replication and multi-site recovery

StratiSYSTEM supports storage and virtual machine replication architectures for organizations operating secondary data centers, remote infrastructure, or disaster recovery environments.

Synchronous storage replication can be designed for a zero recovery point objective (RPO) within the defined failure model, where the selected topology, connectivity, quorum, and acknowledgment behavior support it. Asynchronous replication and scheduled VM replication address different distance, bandwidth, latency, and recovery requirements.

A disaster recovery design should define the recovery point objective (RPO), recovery time objective (RTO), failure domains, recovery dependencies, network reconfiguration requirements, and procedures for failover and return to normal operation.

High availability, replication, snapshots, and backups serve different purposes and should be combined according to the business continuity requirements of the organization.

---

## Containers and Kubernetes

StratiSYSTEM supports Kubernetes infrastructure alongside virtual machines, distributed storage, networking, and supporting platform services.

Organizations can operate existing virtualized applications while independently introducing cloud-native workloads. Applications do not need to be converted to containers simply because the underlying infrastructure platform changes.

Capabilities include Kubernetes cluster deployment, multi-node control-plane configurations, container runtime integration, persistent storage integration, infrastructure monitoring, network configuration, and supported GPU-enabled workloads.

StratiSTOR can provide persistent block and file storage through compatible Kubernetes storage integrations. Storage services can be placed on dedicated storage systems or integrated into HyperSERV environments.

Kubernetes can also be used as the infrastructure foundation for additional application and cloud services, including supported OpenStack deployments.

The specific Kubernetes distribution, version, networking, storage integration, and workload requirements determine the appropriate deployment architecture.

---

## OpenStack and Private Cloud

StratiSYSTEM extends beyond traditional virtualization with deployment support for **OpenStack**, enabling organizations to build privately operated infrastructure-as-a-service environments on a common infrastructure foundation.

OpenStack is a complementary cloud orchestration layer. It provides a cloud-oriented resource model for projects, users, instances, images, volumes, virtual networks, and APIs. StratiSERV remains available as an independent virtualization platform for infrastructure managed directly through StratiSYSTEM.

### OpenStack infrastructure services

| Service area | OpenStack capabilities |
| --- | --- |
| Identity | Keystone identity, authentication, projects, and service access. |
| Compute | Nova instance lifecycle and KVM-based compute infrastructure. |
| Resource placement | Placement service for tracking and allocating compute resources. |
| Networking | Neutron virtual networks, subnets, routing, security groups, and external connectivity. |
| Images | Glance image catalog and instance image services. |
| Block storage | Cinder volumes and supported StratiSTOR-backed storage integration. |
| Secret management | Barbican secret and key management services where configured. |
| Telemetry | Gnocchi metrics and associated telemetry services where deployed. |
| Cloud interface | Skyline web interface for cloud resource administration and consumption. |
| Programmatic access | OpenStack APIs and compatible client tooling. |

### Deployment and integration

StratiSYSTEM provides automation for establishing the Kubernetes-hosted OpenStack service environment, configuring supported storage backends, preparing compute and networking services, and checking the readiness of the deployed cloud.

Private cloud architectures can incorporate multi-node control planes, dedicated provider networks, overlay tenant networking, external network access, persistent StratiSTOR storage, and configurable service endpoints.

The OpenStack 2026.2 Hibiscus deployment has been exercised in a multi-node StratiSYSTEM environment. Release-specific compatibility and optional service availability should be confirmed before production deployment. Cloud health checks do not, by themselves, qualify every tenant workload, failure scenario, or scale target.

### Private and sovereign cloud

The architecture enables organizations to retain control over infrastructure location, data placement, identity, network access, resource allocation, and the operational lifecycle of their cloud.

Potential use cases include enterprise private cloud, sovereign infrastructure, managed cloud services, internal developer platforms, research computing, and service-provider infrastructure-as-a-service.

---

## GPU and Accelerated Computing

StratiSYSTEM supports accelerator-enabled infrastructure for artificial intelligence, machine learning, inference, analytics, rendering, engineering, scientific computing, and virtualized graphics workloads.

GPU resources can be incorporated into dedicated compute nodes, StratiSERV virtualization, Kubernetes, HyperSERV, and specialized AI or HPC environments.

### GPU assignment and virtualization

| Technology | Purpose |
| --- | --- |
| PCIe GPU passthrough | Assign a supported physical GPU directly to a virtual machine. |
| Virtual GPU (vGPU) | Allocate supported virtual GPU resources using compatible GPU hardware, drivers, profiles, and licensing. |
| GPU-enabled containers | Make accelerator resources available to supported containerized applications. |
| SR-IOV | Assign virtual functions from compatible PCIe devices, including network adapters, to eligible workloads. |
| Dedicated accelerator nodes | Operate bare-metal or specialized GPU compute infrastructure alongside shared storage and other services. |

StratiSYSTEM incorporates management visibility for GPU resources and supported assignment configurations, including NVIDIA and AMD accelerator technologies where the required hardware and software stack is available.

GPU partitioning, passthrough, vGPU, and SR-IOV are distinct mechanisms with different hardware, driver, firmware, isolation, licensing, and migration requirements.

### GPU monitoring and thermal management

High-density accelerator platforms introduce power and thermal requirements beyond those of conventional virtualization environments.

StratiSYSTEM incorporates GPU inventory and health visibility, utilization and temperature monitoring, and supported thermal management capabilities. These functions help administrators understand the operating conditions of accelerators and identify potential resource, cooling, or workload issues.

GPU infrastructure design must consider power delivery, cooling, PCIe connectivity, memory bandwidth, interconnects, CPU resources, and sustained utilization. Platform monitoring complements rather than replaces the server manufacturer's environmental protections.

### AI and HPC infrastructure

An AI platform requires more than accelerator capacity. The storage and network architecture must supply data to the compute layer at the rate required by the workload.

StratiSYSTEM can combine GPU and CPU compute with high-speed networking, NVMe, SDCache, StratiSTOR, S3, NFS, SMB, Lustre, virtualization, and Kubernetes. This allows data preparation, training, inference, model storage, and supporting enterprise services to use appropriate infrastructure resources without requiring separate operating platforms for every workload.

---

## Networking and Infrastructure Connectivity

StratiSYSTEM provides the networking foundation for storage, virtualization, container services, private cloud, clustering, and management.

Supported infrastructure designs can incorporate:

- Physical network interfaces, bonding, and LACP.
- VLANs, tagged networks, virtual bridges, and workload network segmentation.
- Jumbo frames where supported end to end.
- High-speed Ethernet and dedicated storage or application data paths.
- Redundant management, storage, cluster, and workload networks.
- Dedicated virtual machine migration networks.
- Multipath storage connectivity and independent storage fabrics.
- SR-IOV physical function and virtual function management on compatible adapters.
- OpenStack provider and overlay tenant networking in supported deployments.
- Kubernetes networking using the selected cluster networking architecture.

Traffic separation can be designed around management, cluster coordination, storage, VM workloads, migration, cloud tenant traffic, external connectivity, AI data pipelines, and HPC applications.

The appropriate network architecture depends on workload performance, security requirements, redundancy objectives, switch capabilities, adapter compatibility, and the overall failure-domain design.

---

## High Availability and Clustering

StratiSYSTEM is designed around coordinated infrastructure services and clustered operations rather than isolated server management.

High availability is implemented at the appropriate layer of the architecture. Storage protection, compute recovery, shared filesystem coordination, service availability, and network redundancy are complementary capabilities, not interchangeable terms.

| Layer | Resilience mechanisms |
| --- | --- |
| Storage devices | Appropriate redundancy, data placement, monitoring, and controlled replacement workflows. |
| Distributed storage | Replication or erasure coding, cluster health monitoring, recovery, and defined failure domains. |
| Shared external storage | Multipath access, clustered locking, quorum, and fencing where configured. |
| Compute | Cluster-aware VM ownership, live migration, host failure detection, and eligible VM restart. |
| Platform state | Distributed configuration and coordinated service operations. |
| Network | Redundant interfaces, fabrics, bonds, and multiple data paths. |
| Application services | Service-specific clustering, endpoint redundancy, or recovery architectures. |
| Site | Replication and disaster recovery designs appropriate to the supported topology. |

Quorum and fencing mechanisms help establish safe ownership of shared resources during failures and network partitions. A host that becomes unreachable cannot simply be assumed to have stopped accessing shared data.

Maintenance operations can incorporate cluster-health checks and workload dependencies before hosts or services are taken offline. Recovery behavior must reflect actual storage accessibility, service health, resource capacity, and the configured protection model.

A properly designed architecture can tolerate defined device, network, node, rack, or site failures. The level of availability delivered depends on the topology, workload, redundancy, and failure scenarios for which it has been designed and validated.

---

## Management and Infrastructure Lifecycle

StratiSYSTEM provides a common management experience across storage, compute, networking, infrastructure services, and cluster operations.

### Web UI

The integrated Web UI provides centralized operational access to supported platform services, including storage management, VM administration, cluster visibility, hardware inventory, connectivity, performance, auxiliary services, and infrastructure lifecycle operations.

Management workflows are designed to expose the context of an operation, including participating hosts, configuration state, validation results, and relevant command output or operational logs.

Guided configuration workflows, structured configuration inputs, prerequisite checks, and explicit confirmation of destructive actions are part of the platform's approach to reducing operational complexity.

### Lifecycle and maintenance

Infrastructure lifecycle capabilities include system updates, background operation visibility, storage device lifecycle management, cluster maintenance, workload relocation, diagnostics, and supported service deployment workflows.

Cluster-aware checks help prevent incompatible or overlapping administrative operations. Update availability and active background operations can be reflected in the management interface to help avoid unnecessary or concurrent updates. Updates and maintenance should still be planned according to the installed release, current health, workload requirements, and applicable release guidance.

### Operational consistency

The same administrative principles apply whether StratiSYSTEM is operating on a dedicated storage node, a virtualization cluster, an HCI environment, or a specialized infrastructure platform.

Some applications, including OpenStack, Kubernetes, and security platforms, also provide their own service-specific interfaces. These interfaces complement the StratiSYSTEM infrastructure management layer.

---

## REST API and Infrastructure Automation

The **StratiSYSTEM REST API** enables external systems and automation workflows to interact with supported infrastructure services programmatically.

API-driven operations span compute, virtual machines, storage, networking, cluster services, infrastructure state, hardware information, monitoring, and supported lifecycle workflows.

The API is designed to support integration with infrastructure-as-code workflows, internal provisioning systems, service-provider portals, cloud management platforms, CI/CD pipelines, monitoring systems, and custom administrative tooling.

The Web UI, command-line tooling, and API provide complementary methods of interacting with the platform. Administrators can use interactive management for day-to-day operations while incorporating repeatable infrastructure tasks into automated workflows.

OpenStack and Kubernetes deployments additionally expose their respective service APIs for cloud and container resource management.

See the [StratiSYSTEM API and SDK reference](https://wiki.steeldome.com/en/stratisystem-api-guide) for current API operations, authentication requirements, request formats, and supported integrations.

---

## Monitoring and Hardware Visibility

StratiSYSTEM incorporates infrastructure telemetry to help administrators understand performance, capacity, hardware condition, cluster health, and service availability.

| Domain | Examples of monitored information |
| --- | --- |
| Compute | CPU utilization, memory consumption, host state, and virtual machine resources. |
| Storage | Capacity, utilization, throughput, device health, storage pool and cluster status. |
| Acceleration | Cache activity, utilization, hit rates, and supported performance counters. |
| Networking | Interface state, traffic rates, throughput, and connectivity information. |
| External storage | Multipath topology, path availability, device identity, and connection status. |
| GPU | Inventory, utilization, temperature, and available health information. |
| Hardware | Manufacturer, model, serial number, device inventory, and supported environmental information. |
| Platform services | Service state, cluster membership, workload health, and operational status. |

Monitoring information supports capacity planning, performance analysis, fault investigation, maintenance planning, and hardware lifecycle management. Availability of metrics depends on the underlying hardware, drivers, and deployed services.

Operational logging and diagnostic collection provide additional context for troubleshooting infrastructure events. Telemetry and diagnostics can be incorporated into broader enterprise monitoring and security workflows.

---

## Security and Compliance Enablement

StratiSYSTEM is designed to support enterprise infrastructure environments where administrative access, workload isolation, data protection, security monitoring, and operational accountability are important.

### Infrastructure security

Platform capabilities include:

- Role-based administrative access and supported multi-factor authentication workflows.
- Authentication and access controls for management interfaces and APIs.
- Administrative separation and service-specific access controls.
- Network segmentation through VLANs and supported virtual networking architectures.
- Storage access controls and supported encrypted-volume workflows.
- UEFI Secure Boot and virtual TPM support for eligible virtual machines.
- Cluster authentication and coordinated ownership of shared resources.
- System diagnostics, operational logging, and security monitoring integration.
- Infrastructure update and maintenance workflows.

Security depends on the deployment architecture and configuration. These capabilities should be combined with appropriate identity management, least-privilege administration, network controls, patch management, backup policies, and organizational security procedures.

### FIPS mode

StratiSYSTEM OS supports enabling FIPS mode for deployments that require a FIPS-oriented cryptographic operating environment.

FIPS mode is a configuration capability. It does not, by itself, establish that every cryptographic module, application, service, or complete StratiSYSTEM deployment is independently validated under FIPS 140-2 or FIPS 140-3. Regulated deployments must verify the applicable cryptographic module certificates, versions, approved operating environments, and service configurations.

### Security monitoring and Wazuh

StratiSYSTEM supports Wazuh deployment as an auxiliary security service, complementing infrastructure monitoring with centralized security event analysis and endpoint visibility.

Depending on the deployed Wazuh configuration and enrolled endpoints, capabilities can include security event collection, file integrity monitoring, vulnerability detection, configuration assessment, and security alerting.

Wazuh is a complementary security platform, not a replacement for the organization's broader security operations, incident response, endpoint controls, or compliance program.

### Compliance-oriented infrastructure

StratiSYSTEM can provide technical capabilities that support an organization's information security management and control objectives, including those associated with ISO/IEC 27001.

Examples include access management, infrastructure segmentation, asset visibility, operational monitoring, configuration management, resilience, backup and recovery, and security event integration.

Formal compliance, certification, and regulatory applicability depend on the organization's scope, policies, procedures, implementation, evidence, and independent assessment. Product capabilities do not automatically establish organizational certification or regulatory compliance.

---

## Technology Ecosystem

StratiSYSTEM is designed to work with industry-standard technologies and application platforms. Organizations can extend the infrastructure with specialized services instead of requiring every workload to be implemented by a single vendor.

Examples of technologies and solutions that can operate within or alongside StratiSYSTEM architectures include:

| Technology | Role within the infrastructure ecosystem |
| --- | --- |
| Kubernetes | Container orchestration and cloud-native application infrastructure. |
| OpenStack | Private cloud orchestration and infrastructure-as-a-service. |
| Lustre | Parallel filesystem services for HPC and data-intensive workloads. |
| Wazuh | Security monitoring and endpoint security visibility. |
| Kasm Workspaces | Containerized workspaces, browser-based applications, and remote access environments. |
| Talos Linux | Kubernetes-focused operating system for specialized cloud-native deployments. |
| ProphetStor | Complementary infrastructure analytics and resource optimization solutions. |
| Nextcloud | Enterprise file collaboration and productivity workloads. |
| LogicalDOC | Document management and information management workloads. |

Ecosystem solutions have their own deployment requirements, licensing, support arrangements, and compatibility considerations. Inclusion describes complementary architectural use cases and does not imply a formal partnership, universal compatibility, or bundled licensing.

---

## Deployment Models

StratiSYSTEM allows organizations to select a physical infrastructure model based on workload requirements while retaining a consistent operating foundation.

### Dedicated storage

Deploy StratiSTOR independently to deliver block, file, and object services to physical systems, third-party hypervisors, containers, databases, cloud platforms, and other applications.

```text
       Physical Servers | Hypervisors | Kubernetes | Applications
                              |
                    Enterprise Data Networks
                              |
                 +-------------------------+
                 |       StratiSTOR        |
                 |  Block | File | Object  |
                 +-------------------------+
```

This architecture is useful for independent storage scaling, infrastructure modernization, shared enterprise data services, and high-capacity or high-performance storage environments.

### Dedicated virtualization with external storage

Deploy StratiSERV independently while retaining compatible existing enterprise storage systems.

```text
                 +-------------------------+
                 |       StratiSERV        |
                 |   VMs | Compute | K8s   |
                 +------------+------------+
                              |
                 Storage Connectivity / SCFS
                              |
                 +-------------------------+
                 | Compatible External SAN |
                 |     or Shared Storage   |
                 +-------------------------+
```

This model is suited to virtualization modernization where existing storage infrastructure remains appropriate for the workload.

### Tiered StratiSTOR and StratiSERV

Operate compute and storage on separate physical systems while using the same StratiSYSTEM operating foundation.

```text
                 +-------------------------+
                 |       StratiSERV        |
                 |   VMs | Compute | K8s   |
                 +------------+------------+
                              |
                      Storage Network
                              |
                 +------------+------------+
                 |       StratiSTOR        |
                 |  Block | File | Object  |
                 +-------------------------+
```

Tiered deployments enable independent scaling of compute and storage, separate hardware selection, and workload-specific performance or failure-domain designs.

### HyperSERV HCI

Combine storage and compute on the same physical nodes.

```text
       +----------------+  +----------------+  +----------------+
       | HyperSERV Node |  | HyperSERV Node |  | HyperSERV Node |
       |----------------|  |----------------|  |----------------|
       | StratiSERV     |  | StratiSERV     |  | StratiSERV     |
       | StratiSTOR     |  | StratiSTOR     |  | StratiSTOR     |
       +-------+--------+  +-------+--------+  +-------+--------+
               |                   |                   |
       +-------+-------------------+-------------------+--------+
       |              Cluster and Data Networks                |
       +--------------------------------------------------------+
```

The node count is illustrative; the required topology depends on capacity, protection policies, and availability requirements. HCI can be useful for consolidation, private cloud, remote offices, edge infrastructure, and service-provider platforms.

### Hybrid and specialized infrastructure

Combine dedicated compute, dedicated storage, HCI, external storage, cloud services, and specialized infrastructure within a broader StratiSYSTEM environment.

```text
                         StratiSYSTEM OS
                                |
       +----------------+-------+-------+----------------+
       |                |               |                |
   HyperSERV HCI    StratiSERV      StratiSTOR      Specialized Nodes
   Compute+Storage  Dedicated       Dedicated       GPU / HPC / AI
                    Compute         Storage         Lustre / K8s
```

The platform supports architectural evolution without forcing all workloads into the same physical model. Specialized nodes can be designed around the resources required by their applications.

### Distributed and multi-site infrastructure

StratiSYSTEM can provide a consistent operating foundation across data centers, remote sites, edge environments, and disaster recovery locations.

Multi-site designs can combine independent clusters, replication, local services, centralized operational practices, and appropriate site-specific hardware. Stretched or synchronous architectures require specific latency, connectivity, quorum, and failure-domain validation; multi-site operation does not imply that every service can be stretched across arbitrary distances.

---

## Common Use Cases

### Virtualization modernization

Replace or modernize traditional hypervisor infrastructure using StratiSERV while preserving compatible existing storage and server investments. Applications can remain virtual machines while containers, automation, or new storage services are introduced independently.

### Enterprise software-defined storage

Deliver distributed block, file, and object services to physical applications, third-party hypervisors, StratiSERV, Kubernetes, databases, backup platforms, and data-intensive workloads. Scale capacity and performance according to application requirements.

### Hyper-converged infrastructure

Consolidate compute, storage, networking, virtualization, and infrastructure operations into HyperSERV nodes. Extend the environment with dedicated storage, external arrays, specialized compute, or cloud orchestration where appropriate.

### Private and sovereign cloud

Combine StratiSYSTEM infrastructure with Kubernetes, OpenStack, StratiSTOR, networking, and automation to build privately operated cloud services. Maintain control over physical infrastructure location, data placement, identity, and access policies according to organizational and jurisdictional requirements.

### Artificial intelligence and machine learning

Combine GPU compute, high-speed networking, NVMe, SDCache, StratiSTOR, Lustre, S3, NFS, Kubernetes, and supporting virtualization services for data preparation, training, inference, retrieval workloads, MLOps, and AI application infrastructure.

### HPC and supercomputing

Operate CPU and GPU compute nodes with Lustre parallel storage, high-speed data networks, local NVMe scratch, and complementary enterprise storage and virtualization services. Support simulation, scientific computing, research, and other data-intensive parallel workloads.

### Media and entertainment

Support video editing, post-production, rendering, transcoding, visual effects, digital asset management, collaborative production, and archive workflows using high-performance SMB, NFS, NVMe, GPU compute, and scalable storage.

### Scientific research

Support genomics, bioinformatics, large-scale analysis, modeling, simulation, collaborative research, AI-assisted analysis, and shared datasets using a combination of HPC storage, accelerated compute, and conventional enterprise data services.

### Healthcare

Provide infrastructure for EHR/EMR systems, PACS, medical imaging, databases, virtual desktops, secure remote applications, backup, and AI-assisted workflows. Applicable privacy, security, and regulatory requirements must be addressed as part of the complete deployment.

### Legal and professional services

Support document management, secure application access, collaboration, virtual desktops, data retention, backup, and business continuity infrastructure using appropriately configured storage, virtualization, and security services.

### Managed service providers

Build managed virtualization, hosted applications, private cloud, storage, backup, disaster recovery, container platforms, and infrastructure-as-a-service offerings. Use APIs and automation to integrate infrastructure services into provider-specific operational workflows.

### Edge and industrial infrastructure

Deploy compact or distributed infrastructure for manufacturing, industrial applications, retail, telecommunications, remote offices, IoT, and operational technology environments. Select appropriate local hardware, resilience, and connectivity while retaining the common StratiSYSTEM operating model.

### Business continuity and disaster recovery

Combine storage protection, VM high availability, backups, file-level recovery, VM replication, storage replication, and secondary-site infrastructure to address defined recovery objectives and operational dependencies.

---

## Getting Started

StratiSYSTEM is installed as an infrastructure operating system on participating servers. The required services are then selected according to the intended architecture.

### Plan the environment

Before deployment, identify:

1. The workloads and required infrastructure services.
2. Hardware, firmware, network, and storage compatibility.
3. The intended topology: standalone, dedicated storage, dedicated compute, HCI, private cloud, HPC, or hybrid.
4. Capacity, performance, availability, and recovery requirements.
5. Management, storage, cluster, workload, and external network design.
6. Security, access control, licensing, and integration requirements.

### High-level installation workflow

1. Obtain the appropriate StratiSYSTEM OS installation ISO through SteelDome's distribution or support channels.
2. Mount the ISO locally or through a supported server out-of-band management controller, then boot the server from the installation media.
3. Install StratiSYSTEM OS and configure the system identity, management network, and prerequisites.
4. Prepare the participating hosts and establish the required cluster architecture.
5. Deploy StratiSTOR, StratiSERV, HyperSERV, or the specialized services required by the environment.
6. Configure storage pools, external connectivity, networking, protection policies, and workload services as appropriate.
7. Validate cluster health, service readiness, workload access, and recovery procedures before production use.
8. Use the Web UI, command-line tooling, or REST API for ongoing infrastructure operations.

Supported deployment workflows can incorporate server management interfaces such as Supermicro IPMI/BMC, Dell iDRAC, HPE iLO, and other compatible out-of-band management systems. Larger environments can incorporate image-based or automated provisioning workflows where appropriate.

The installation media, deployment requirements, and individual service configuration procedures are release-dependent. Refer to the official installation guide and applicable product documentation.

---

## Documentation

Official technical documentation is available through the [SteelDome Technologies Wiki](https://wiki.steeldome.com/).

### Core documentation

| Resource | Description |
| --- | --- |
| [Wiki Home](https://wiki.steeldome.com/) | Central access to product and technical documentation. |
| [StratiSYSTEM OS Overview](https://wiki.steeldome.com/en/stratisystem-os-overview) | Infrastructure operating system and platform architecture. |
| [StratiSYSTEM Installation Guide](https://wiki.steeldome.com/en/stratisystem-installation-guide) | Installation and initial infrastructure configuration. |
| [Features and Specifications](https://wiki.steeldome.com/en/features-and-specifications) | Platform functionality and technical capabilities. |
| [StratiSYSTEM API and SDK Reference](https://wiki.steeldome.com/en/stratisystem-api-guide) | Programmatic infrastructure access and API documentation. |

### Product overviews

- [Introduction to StratiSTOR](https://wiki.steeldome.com/en/introduction-to-stratistor)
- [Introduction to StratiSERV](https://wiki.steeldome.com/en/introduction-to-stratiserv)
- [Introduction to HyperSERV](https://wiki.steeldome.com/en/introduction-to-hyperserv)

### Industry and workload use cases

- [HPC and Supercomputing](https://wiki.steeldome.com/en/use-case-hpc-sc)
- [Artificial Intelligence](https://wiki.steeldome.com/en/use-case-ai)
- [Managed Service Providers](https://wiki.steeldome.com/en/use-case-msp)
- [Healthcare](https://wiki.steeldome.com/en/use-case-healthcare)
- [Scientific Research](https://wiki.steeldome.com/en/use-case-research)
- [Media and Entertainment](https://wiki.steeldome.com/en/use-case-media)
- [Legal](https://wiki.steeldome.com/en/use-case-legal)

### Video demonstrations

Visit the [SteelDome Technologies YouTube channel](https://www.youtube.com/@SteelDomeTechnologies) for infrastructure demonstrations, product walkthroughs, architecture discussions, deployment examples, and advanced use cases.

---

## Who It Is For

StratiSYSTEM is designed for organizations that need infrastructure to remain adaptable as hardware, applications, and operational requirements evolve.

- Enterprise infrastructure and platform engineering teams.
- Storage, virtualization, networking, and cloud administrators.
- Kubernetes and DevOps teams.
- Private and sovereign cloud architects.
- AI, GPU, HPC, and research computing teams.
- Managed service providers and hosting providers.
- Systems integrators, technology partners, and solution architects.
- Media, healthcare, legal, manufacturing, and industrial organizations.
- Edge infrastructure operators and distributed enterprises.
- Organizations seeking alternatives to proprietary infrastructure stacks.

---

## Why StratiSYSTEM

StratiSYSTEM is designed around the principle that infrastructure should be defined by software and shaped by the requirements of the workload, not dictated by the limitations of a hardware appliance or a predetermined deployment topology.

| Architectural principle | What it means for the organization |
| --- | --- |
| One operating foundation | Consistent infrastructure management across multiple deployment architectures. |
| Independent storage and compute | Introduce or scale either service without requiring the other. |
| Native and external storage | Preserve existing investments while introducing software-defined storage at the appropriate time. |
| Hardware flexibility | Select compatible servers, processors, storage, networking, and accelerators according to the workload. |
| Multiple workload models | Operate virtual machines, containers, private cloud, AI, HPC, and conventional enterprise applications. |
| Multiple data access models | Use block, file, object, and parallel filesystem services where appropriate. |
| Integrated operational capabilities | Manage resilience, data protection, maintenance, monitoring, and automation within the infrastructure lifecycle. |
| Incremental infrastructure evolution | Begin with the services required today and introduce additional capabilities as requirements change. |

A storage platform does not have to remain only a storage platform. A virtualization platform does not have to dictate which storage an organization uses. A hyper-converged deployment does not have to define the architecture of the entire data center. An AI platform does not have to exist apart from the infrastructure that supports the rest of the organization.

The workload can change. The hardware can change. The physical architecture can change.

**The operational foundation remains consistent.**

---

## Support

For product information, deployment guidance, technical documentation, and architecture resources:

- [SteelDome Technologies Documentation](https://wiki.steeldome.com/)
- [SteelDome Technologies Video Demonstrations](https://www.youtube.com/@SteelDomeTechnologies)

For release-specific capabilities, supported configurations, licensing, installation media, and production deployment guidance, consult the applicable documentation or contact SteelDome through your established support or authorized partner channel.

---

## StratiSYSTEM™ OS

### One operating system. Infinite possibilities.
