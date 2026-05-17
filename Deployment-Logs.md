# Operations Audit & Troubleshooting Log: VDI GPU Passthrough

**Document Purpose:**  
To maintain an audit trail of configuration changes, troubleshooting methods, validation steps, and root-cause analysis performed during the provisioning of a hardware-accelerated Windows VDI endpoint within the Enterprise Systems Architecture Lab.

---

### Log 01: OS Platform Pivot & Hardware Compatibility

* **Event:** Initialized the VDI endpoint using a Windows Server 2019 standard ISO.
* **Observation:** After provisioning, the system exhibited severe visual artifacting and critically low frame rates of approximately 2–5 FPS during graphics and compute benchmarking.
* **Root Cause Analysis:** Reviewed driver behavior and observed symptoms consistent with poor compatibility between Windows Server 2019, consumer NVIDIA drivers, and this ESXi PCIe passthrough configuration. The system appeared to fall back to inefficient software rendering rather than fully utilizing the RTX 3080.
* **Resolution:** Rebuilt the VDI endpoint using Windows 11 24H2 to provide better compatibility with the NVIDIA consumer GPU driver stack and the intended virtual desktop workload.
* **Operational Value:** Demonstrated platform troubleshooting, driver compatibility analysis, and the ability to pivot architecture based on observed system behavior.

---

### Log 02: UEFI Boot Timing and Installation Media Capture

* **Event:** Initiated the boot sequence for the newly configured Windows 11 VM.
* **Observation:** The VM initialized faster than the virtual CD/DVD installation media could be selected, resulting in a PXE boot loop through the virtual network adapter.
* **Resolution:** Configured ESXi to boot into the virtual EFI firmware interface on the subsequent restart. Manually adjusted the boot sequence to prioritize the mounted Windows installation media.
* **Result:** Successfully captured the OS installer and proceeded with Windows deployment.
* **Operational Value:** Demonstrated practical troubleshooting of virtual firmware behavior, boot order configuration, and installation workflow recovery.

---

### Log 03: Virtualized Hardware Constraints & OS Installation Prerequisites

* **Event:** Windows 11 installation halted due to hardware prerequisite checks.
* **Observation:** The virtualized hardware profile did not initially satisfy TPM 2.0 and Secure Boot requirements within the current ESXi lab configuration.
* **Resolution:** Used the Windows Preinstallation Environment (WinPE) CLI to apply lab-specific compatibility settings required to complete installation within the existing virtualized hardware constraints.
![WinPE Registry Modification - Key Creation](images/registry-new-key-creation.png)
![WinPE Registry Modification - Bypass Parameters](images/tpm-bypass.png)
* **Architectural Note for Roadmap:** Manual preinstallation configuration is not scalable for enterprise deployment. Future iterations should evaluate vTPM/Secure Boot enablement where supported, along with Microsoft Intune, SCCM, SmartDeploy, or similar tooling for automated enrollment, baseline configuration, and policy enforcement.
* **Operational Value:** Demonstrated awareness of the difference between lab compatibility workarounds and production-ready endpoint provisioning standards.

---

### Log 04: OOBE Network Isolation & Local Account Provisioning

* **Objective:** Establish a controlled local administrator account for initial lab baselining before exposing the system to broader network services or online enrollment dependencies.
* **Execution:**
  1. Verified external routing capability using ICMP testing.
  2. Temporarily disabled the virtual network interface during the OOBE stage to enforce offline provisioning.
  3. Confirmed successful network isolation through failed external ICMP validation.
  4. Completed offline local-account provisioning for initial lab administration.
![ICMP Network Isolation Validation](images/ping-fail.png)
![Offline OOBE Provisioning](images/oobe-offline.png)
* **Result:** Successfully established a controlled local administrator account for baseline configuration and lab management.
* **Security Operations Relevance:** Supports controlled provisioning, reduced external dependency during baseline setup, and clear documentation of administrative account creation.

---

### Log 05: Failsafe Remote Access Integration

* **Event:** The system successfully booted to the Windows desktop. Device Manager recognized both VMware SVGA and the physical NVIDIA RTX 3080 display adapters.
* **Risk Assessment:** Identified the possibility that NVIDIA driver installation could trigger a display handoff from the VMware virtual console to the physical GPU, potentially interrupting administrative access.
* **Mitigation:** Prior to installing the NVIDIA driver package, configured a temporary remote management session to preserve administrative continuity during the display transition.
* **Control Note:** Third-party remote access tooling was used as a lab management failsafe. In a production environment, this function should be replaced or governed by enterprise remote access controls, access logging, MFA, network restrictions, and approved endpoint management policy.
* **Operational Value:** Demonstrated change-risk planning, administrative continuity, and access recovery preparation prior to a high-impact system modification.
![Dual-Monitor Display Handoff & Failsafe Validation](images/dual-monitor-failsafe.png)

---

### Log 06: Driver Initialization & Benchmark Validation

* **Event:** Installed NVIDIA drivers and DirectX dependencies required to support graphics-intensive benchmarking workloads.
* **Observation:** During performance testing, visual and audio artifacts were observed through the remote management stream.
* **Root Cause Analysis:** Performed physical validation through direct HDMI output from the RTX 3080 to determine whether artifacts were caused by hardware failure, driver instability, or remote-stream compression.
* **Resolution:** Confirmed that the artifacts were limited to remote-stream compression. Direct physical output from the RTX 3080 rendered correctly and confirmed successful GPU passthrough operation.
* **Result:** Hardware-accelerated VDI deployment validated successfully.
* **Operational Value:** Demonstrated structured troubleshooting, physical-layer validation, and separation of remote-access display artifacts from actual endpoint performance issues.
![Physical Output Validation - Benchmark Executing via GPU Passthrough](images/physical-output-validation.jpeg)
