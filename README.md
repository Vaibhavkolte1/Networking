## 🚀 Project 1: Enterprise Network Switching Design & Configuration

### 📌 Project Overview

Designed and implemented an enterprise-level LAN infrastructure using Cisco Packet Tracer, featuring multiple interconnected switches and department-based network segmentation.

The project focuses on Layer 2 switching, VLAN management, network redundancy, loop prevention, and switch port security following enterprise networking practices.

### 🛠️ Technologies & Protocols

- **VLAN:** Created department-based VLANs for logical network segmentation.
- **VTP (VLAN Trunking Protocol):** Configured centralized VLAN management across switches.
- **Access Ports:** Assigned switch ports to specific departmental VLANs.
- **802.1Q Trunking:** Enabled communication between switches using trunk links.
- **STP / RSTP:** Implemented Spanning Tree Protocol to prevent Layer 2 switching loops.
- **LACP EtherChannel:** Bundled multiple physical links into a logical channel for redundancy and increased bandwidth.
- **Port Security:** Implemented Sticky MAC address learning to restrict unauthorized device connections.

### 🔐 Security & Reliability

- Restricted network access using port security.
- Implemented MAC address learning and violation protection.
- Prevented broadcast loops using STP/RSTP.
- Improved link availability through EtherChannel.
- Segmented departments using VLANs to isolate network traffic.

### 📷 Network Topology

![Enterprise Network Switching Topology](https://github.com/user-attachments/assets/3386ddb3-2c85-4c75-9cff-fd7e44967b76)

### 🧪 Verification & Testing

The following Cisco IOS commands were used to verify network configurations:

| Command | Purpose |
|---|---|
| `show vlan brief` | Verify VLAN configuration |
| `show interfaces trunk` | Check trunk links |
| `show vtp status` | Verify VTP configuration |
| `show spanning-tree` | Check STP status |
| `show etherchannel summary` | Verify EtherChannel |
| `show port-security` | Check port security |
| `show mac address-table` | View learned MAC addresses |

### 🎯 Key Learning Outcomes

- Gained practical experience in enterprise Layer 2 network design.
- Understood VLAN segmentation and inter-switch communication.
- Learned redundancy and loop-prevention mechanisms.
- Implemented basic switch-level network security.
- Developed hands-on Cisco IOS configuration and troubleshooting skills.

**Platform:** Cisco Packet Tracer  
**Domain:** Computer Networking | Enterprise LAN | Layer 2 Switching

<img width="1651" height="590" alt="Screenshot 2027-01-01 223706" src="https://github.com/user-attachments/assets/3386ddb3-2c85-4c75-9cff-fd7e44967b76" />
