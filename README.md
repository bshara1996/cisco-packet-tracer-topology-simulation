# 🖧 A Network Topology designed using Cisco Packet Tracer

This repository contains a Cisco Packet Tracer network simulation project. The network topology connects multiple virtual branch locations (Barcelona, Cairo, Haifa, London, and Roma) using the EIGRP routing protocol.

<img src="./network-screenshot.png" alt="network-screenshot" width="450">

## ✨ Features

- **Dynamic Routing**: Uses EIGRP for routing between different locations.
- **Inter-VLAN Routing**: Implements "Router-on-a-Stick" configuration with 802.1Q encapsulation (e.g., on the London router for VLANs 100 and 200).
- **Topology Span**: Includes routers configured for Barcelona, Cairo, Haifa, London, and Roma.
- **Custom Bandwidths**: Interfaces are configured with custom bandwidth settings to simulate realistic WAN link scenarios.

## 📂 Repository Contents

- `FastNetWork.pkt`: The main Cisco Packet Tracer simulation file containing the full network topology.
- `Documentation.xlsx`: Excel documentation containing details such as IP addressing schemes, subnets, and VLAN configurations.
- `router_startup_configs/`: Directory containing the exported startup configuration text files for each individual router (Barcelona, Cairo, Haifa, London, Roma).
- `Switch London_startup-config.txt`: The startup configuration file for the London switch.

## 🛠️ Prerequisites

- To open and interact with the `.pkt` file, you will need to have [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) installed on your system.
- To view the documentation, you will need Microsoft Excel or a compatible spreadsheet application.

## 🚀 How to Use

1. Clone or download this repository to your local machine.
2. Open the `FastNetWork.pkt` file using Cisco Packet Tracer.
3. You can review the individual device configurations directly by reading the provided `.txt` files without needing to open the simulator.
4. Refer to `Documentation.xlsx` for a high-level overview of the IP addressing and network layout.

## 🔗 DNS Links

- `www.fastnetwork.com`
- `www.fastnetwork.net`
- `www.fastnetwork.uk`
- `www.fastnetwork.co.il`

---

_Packet delivered. Network alive. "Where every packet finds its way."_ ⚡🌐
