# GPU-Accelerated-VDI-Deployment
# High-Performance VDI Architecture via PCIe Hardware Passthrough

## Executive Summary
Architected and provisioned a high-performance Virtual Desktop Infrastructure (VDI) endpoint utilizing VMware VMDirectPath I/O (PCIe Passthrough). Configured a physical NVIDIA RTX 3080 GPU for dedicated passthrough from the bare-metal ESXi 7.0 host to an isolated Windows 11 virtual machine. This deployment establishes a high-compute baseline workstation for security operations, log review, endpoint telemetry testing, and administrative simulation within the Enterprise Systems Architecture Lab.

## Security Operations Relevance
This deployment supports the broader Enterprise Systems Architecture Lab by providing a high-performance, isolated Windows endpoint for controlled testing and operational validation. The system can be used for security tooling evaluation, log review, endpoint telemetry testing, administrative workflow simulation, and performance-sensitive lab workloads.

The project demonstrates hands-on experience with bare-metal virtualization, isolated lab management, root-cause analysis, hardware compatibility troubleshooting, and the critical practice of maintaining administrative continuity during high-impact infrastructure changes. It reinforces the enterprise principle of separating isolated lab access from production-level management layers.

## Hardware & Software Stack
* **Hypervisor:** VMware vSphere ESXi 7.0U2
* **Virtual Machine:** Windows 11 24H2
* **Compute Allocation:** 8 vCPUs, 16GB RAM, 100% Reserved/Locked
* **Storage:** 100GB Thick Provisioned Disk on NVMe Datastore
* **Hardware Accelerator:** NVIDIA RTX 3080 & NVIDIA HD Audio Controller
* **Remote Management:** RustDesk temporary management failsafe, restricted to lab management subnet

## Deployment Phases

### 1. VM Provisioning & Hardware Allocation
* Provisioned a standard VDI instance on local NVMe storage using thick provisioning to reduce storage allocation overhead during high-I/O workloads.
* Enforced a 100% guest memory reservation policy to satisfy PCIe passthrough requirements and maintain ESXi host stability.
* Configured PCIe passthrough assignment, mapping the physical RTX 3080 directly to the VM hardware profile to enable native hardware acceleration.

### 2. Pre-Boot Configuration & Image Preparation
* Resolved UEFI boot timing issues by configuring virtual BIOS intervention to reliably capture the Windows installation media.
* Used the Windows Preinstallation Environment (WinPE) CLI to apply lab-specific compatibility settings required for the virtualized hardware profile.
* Completed Windows 11 installation within the constraints of the ESXi-based lab environment.

### 3. Offline OOBE and Controlled Account Provisioning
* Temporarily disabled network connectivity via CLI during the Out-of-Box Experience (OOBE) phase to enforce isolated offline provisioning.
* Provisioned a controlled local administrator account for lab management and initial baseline system configuration.
* Restored network connectivity only after baseline setup and remote-management safeguards were in place.

### 4. Driver Initialization & Continuity Failsafes
* Pre-staged remote desktop services over the standard VMware SVGA display output to preserve administrative access before major display-driver changes.
* Installed native NVIDIA drivers and required dependencies, successfully handing off primary display rendering to the physical GPU while maintaining administrative continuity through the failsafe management stream.
* Validated successful hardware acceleration through direct physical output and performance testing.

---

## Engineering Addendum & Operations Audit
For a detailed, step-by-step audit trail of command-line executions, risk assessments, troubleshooting decisions, and root-cause analyses conducted during this deployment, please reference the [Operations Audit & Troubleshooting Logs](Deployment-Logs.md)..
