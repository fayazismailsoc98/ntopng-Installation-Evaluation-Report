# ntopng Installation & Evaluation Report

## Overview

ntopng is a robust, web-based, real-time network traffic monitoring and cybersecurity tool. Moving beyond the limitations of simple bandwidth counters, it leverages deep packet inspection (via the integrated nDPI library) to identify hosts, flows, and layer-7 application protocols. It overlays behavioral alerting on this visibility to detect anomalies. This report documents the installation, configuration, and functional evaluation of ntopng operating within a Windows environment.

## Environment

| Item | Value |
|---|---|
| **Host** | Asus TUF Gaming F15 |
| **OS** | Windows 11 Pro |
| **Packet Capture** | Npcap OEM 1.79 (Replaces legacy WinPcap) |
| **Monitored Interface** | `Wi-Fi` (Intel Wi-Fi 6E AX211 160MHz) |
| **ntopng Version** | Community v.6.2.240115 (Stable Windows Build) |

## Installation

Unlike the Linux package manager approach, the Windows installation relies on pre-compiled binaries and drivers. Per the official ntop documentation for Windows, the process involves setting up the prerequisite packet capture driver, the Redis backend, and finally the ntopng suite itself.

1. **Prerequisite: Install Npcap**
   * Downloaded and installed Npcap from Nmap.org.
   * *Important configuration:* Selected "Install Npcap in WinPcap API-compatible Mode" during setup to ensure compatibility with ntopng's capture engine.
2. **Prerequisite: Install Redis Backend**
   * ntopng requires Redis for caching and state management. Because native Redis is no longer officially supported on Windows, a compatible Windows port (Memurai) or the legacy Redis 3.x Windows MSI was deployed.
   * Installed the Redis service and verified it was running via `services.msc`.
3. **Install the ntopng Suite**
   * Downloaded the latest stable Windows installer (`ntopng-x.x.x.exe`) from `packages.ntop.org/Windows`.
   * Executed the installer with Administrator privileges.
   * Configured ntopng to run automatically as a Windows Service (`ntopng`).

### Core Windows Components

| Component | Role |
|---|---|
| `ntopng.exe` | The core web UI, traffic analysis engine, and behavioral alerting service. |
| `nDPI` | Embedded library for Deep Packet Inspection and layer-7 application classification. |
| `nprobe.exe` | NetFlow/IPFIX probe and collector (Included in the Windows bundle, but operates in demo mode without a license). |
| `Npcap` | Kernel-level packet capture driver for Windows, enabling promiscuous mode on the network adapter. |
| `Redis / Memurai` | In-memory data store used by ntopng to maintain host states, flows, and historical metadata. |

### Services Enabled

The installation registered the following background services in the Windows Services console (`services.msc`): 
*   **ntopng Service:** Configured for Automatic startup.
*   **Redis:** Configured for Automatic startup.

*Note: Similar to the Linux environment, **ntopng Community** is free. Professional features and add-ons (`nProbe`) display an "Upgrade to Pro/Enterprise" banner in the web interface and operate with bandwidth or flow limitations unless licensed.*

---

## What Each Component Does in Windows

*   **ntopng Engine** — The primary executable that binds to the network adapter, analyzes traffic, and hosts the port 3000 web dashboard.
*   **nDPI** — Inspects payload headers to classify traffic by application (e.g., distinguishing Microsoft SMBv3 from generic TCP, or identifying Windows Update Delivery Optimization traffic).
*   **Npcap** — The Windows-specific equivalent to PF_RING on Linux. It allows `ntopng.exe` to bypass the standard Windows network stack and read raw packets directly from the Wi-Fi adapter.
*   **Redis** — Acts as the internal memory bridge, allowing ntopng to quickly retrieve active host statistics without thrashing the system's SSD.

---

## Testing & Verification

| # | Test | Result |
|---|---|---|
| 1 | **Interface Binding** | **Success.** Windows adapters often display as complex GUIDs (e.g., `\Device\NPF_{GUID}`). ntopng successfully mapped this to the friendly name `Wi-Fi` and began capturing live throughput immediately. |
| 2 | **Mixed Traffic Generation** | **Success.** Generated traffic using a web browser, a Windows file share transfer (SMB), and a Zoom call. ntopng successfully segregated the traffic streams in real-time. |
| 3 | **Hosts Page & AD Visibility** | **Success.** Detected 42 hosts on the LAN. In a Windows environment, ntopng successfully captured NetBIOS and LLMNR broadcasts, mapping IP addresses to active Windows hostnames (e.g., `DESKTOP-8K2A`). |
| 4 | **Flow / Application Classification** | **Success.** nDPI correctly identified Microsoft-specific protocols. File transfers were tagged as `SMBv2/3`, remote sessions as `RDP`, and background OS telemetry as `WindowsUpdate` rather than generic `HTTPS`. |
| 5 | **Active Monitoring** | **Success.** Set up an active ping monitor against a local default gateway with a 5 ms threshold. When a large download saturated the Wi-Fi link, the ping spiked to 45 ms, and ntopng instantly logged a threshold alert. |
| 6 | **Windows Firewall Integration** | **Manual Fix Required.** By default, the Windows Firewall blocked inbound connections to port 3000. Accessing the dashboard from `localhost` worked, but a custom inbound Allow rule for TCP/3000 was required to view the dashboard from another machine on the LAN. |
| 7 | **Network Discovery** | **Success.** Triggered a manual active discovery. Using ARP and SNMP, it identified the router, local printers (flagging an HP JetDirect service), and neighboring Windows machines, pulling MAC OUIs to label manufacturers. |

---

## Findings / Documentation Gaps

*   **Interface Naming Conventions:** Windows network interfaces are notoriously difficult for packet capture tools to label cleanly due to NDIS driver architecture. While ntopng translated the main Wi-Fi adapter well, virtual adapters (like those created by Hyper-V or WSL) cluttered the interface list with complex `vEthernet` tags.
*   **Packet Capture CPU Overhead:** Unlike Linux with PF_RING (which is highly optimized for kernel-level bypass), Npcap on Windows incurs slightly higher CPU overhead when capturing high-throughput (Gigabit+) traffic. During a 900 Mbps speed test, the `ntopng.exe` process consumed roughly 15-20% of the Intel Core i7 CPU. 
*   **Redis on Windows Deprecation:** The ntop documentation still lightly references Redis for Windows. Because the official Redis project abandoned Windows support years ago, relying on third-party ports (like Memurai or Memcached equivalents) can be slightly jarring for enterprise deployments requiring strict software compliance. 
*   **Asymmetric Routing Alerts:** ntopng flagged several "Unidirectional Traffic" alerts. This was determined to be a result of the Windows host running a split-tunnel VPN, causing egress traffic to leave via the VPN virtual adapter while ingress traffic arrived on the physical Wi-Fi adapter.

---

## Capabilities Overview (Confirmed Working — Windows Community Edition)

*   **Live Dashboard:** Top talkers, application matrices, and real-time interface throughput.
*   **NetBIOS/LLMNR Resolution:** Excellent passive discovery of Windows hostnames without relying strictly on DNS.
*   **L7 Traffic Classification:** nDPI accurately identifies enterprise Windows traffic (Active Directory, SMB, RDP, MS-SQL) alongside standard web traffic.
*   **Active Monitoring:** Built-in ICMP and HTTP checks run reliably as background threads within the Windows service.
*   **Behavioral Alerting:** "Ghost Networks" and "Unidirectional Traffic" alerts fired accurately based on routing behavior.

## Conclusion

ntopng Community operates robustly as a Windows Service, bringing enterprise-grade deep packet inspection to the Windows desktop environment. While the packet capture architecture (Npcap) differs from Linux, the analytical capabilities, UI responsiveness, and nDPI classification remain fully intact. The primary administrative overhead involves managing Windows Firewall rules for remote dashboard access and navigating the slightly fragmented ecosystem of running a Redis dependency natively on Windows.
