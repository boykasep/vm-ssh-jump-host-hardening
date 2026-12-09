# Hardening VM Infrastructure: Isolated Internal Bridge & SSH Jump Host Architecture

This repository documents a **Defense-in-Depth** network segmentation and access control architecture designed to protect production Virtual Machines (VMs) from public scanning, SSH brute-force attacks, and post-exploitation lateral movement.

## 1. Problem Statement
Servers exposed directly to public IP addresses face continuous automated port scanning and credential-stuffing attacks. Relying solely on OS-level hardening leaves a broad attack surface exposed to the public internet.

## 2. Architectural Solution
Enforce **Zero Public Exposure** on target production VMs by decoupling external traffic (WAN) from internal management traffic using an **Isolated Internal Virtual Bridge** at the hypervisor level.

### Topology Diagram
```text
   [ Admin Workstation ]
             |
             |  1. SSH ProxyJump (Private keys remain on local machine)
             v
+-----------------------------------------------------------------------+

|  HYPERVISOR NODE (PHYSICAL HOST)                                      |
|                                                                       |
|   +-----------------------------+                                     |
|   |   Public Bridge (WAN)       |  <-- Publicly routable IP           |
|   +-----------------------------+      (Only exposed entry surface)   |
|                 |                                                     |
|                 v                                                     |
|   +-----------------------------+                                     |
|   |   Bastion / Jump Host VM    |  <-- Single Point of Entry          |
|   |   (2 vNICs: WAN & Internal) |      (Routine Patching & Hardening) |
|   +-----------------------------+                                     |
|                 |                                                     |
|                 |  2. Isolated Private Path (No Public IP)            |
|                 v                                                     |
|   +-----------------------------+                                     |
|   |   Internal Virtual Bridge   |  <-- Virtual Layer 2 Switch         |
|   |   (Isolated Segment)        |      (No physical NIC, no host IP)  |
|   +-----------------------------+                                     |
|                 |                                                     |
|                 |  3. L2/L3 Firewall + Separated SSH Key              |
|                 v                                                     |
|   +-----------------------------+                                     |
|   |   Target Production VM      |  <-- FULLY ISOLATED                 |
|   |   - No Public IP            |      (Accepts SSH strictly from     |
|   |   - Least Privilege App     |       Jump Host internal vNIC)      |
|   |   - Allowlist Egress Rules  |                                     |
|   +-----------------------------+                                     |
+-----------------------------------------------------------------------+
```

## 3. Defense-in-Depth Controls

### A. Hypervisor Network Segmentation
*   **Isolated Virtual Bridge:** Created at the hypervisor level without binding to any physical network interface (`eth0`/`eno1`) and without assigning an IP address on the host node.
*   **Single-Homed Target VM:** The target VM is provisioned with only one virtual NIC attached exclusively to the internal bridge.

### B. Identity & Access Management (IAM)
*   **Separated SSH Key Pairs:** Distinct cryptographic key pairs are used for authenticating to the Jump Host and the Target VM.
*   **SSH `ProxyJump` (`ssh -J`):** Traffic is tunneled directly from the administrator's local workstation, eliminating the need to store private keys or use agent forwarding on the Jump Host.
*   **L2/L3 Firewall Filtering:** Firewall rules (`iptables`/`nftables`) on the Target VM restrict incoming SSH connections strictly to the Jump Host's static private IP and internal vNIC MAC address.

### C. Post-Exploitation Blast Radius Containment
*   **Principle of Least Privilege:** All application services run under dedicated, unprivileged (`non-root`) system accounts.
*   **Strict Egress Filtering (Allowlist-Only):** Outbound firewall rules on the Target VM deny all traffic by default, permitting only specific destinations required by the application to contain potential lateral movement in the event of an application-layer RCE.
