🔐 Secure Segmented Network (Cisco Packet Tracer)
📌 Overview

This project demonstrates the design and implementation of a segmented network using VLANs, inter-VLAN routing, and Access Control Lists (ACLs) to enforce security policies.

The lab simulates a small enterprise network with Work, Home, and Guest networks.

🧱 Network Architecture

Router (Cisco 1941)

Switch (Cisco 2960)

4 PCs

VLANs:

VLAN 10 – Work

VLAN 20 – Home

VLAN 30 – Guest

⚙️ Configurations
🔹 VLANs

Created VLANs and assigned ports

🔹 Trunking

Configured trunk link using 802.1Q

🔹 Inter-VLAN Routing

Router-on-a-stick setup:

192.168.10.1

192.168.20.1

192.168.30.1

🔐 ACL Security

Blocked Guest network from accessing Work network:

access-list 100 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 100 permit ip any any

Applied to:

interface g0/0.30
ip access-group 100 in
🧪 Testing

✅ Work ↔ Home communication works

✅ Work → Guest allowed

❌ Guest → Work blocked

📸 Screenshots

See /screenshots folder for configuration and testing results.

🧠 Skills Demonstrated

VLAN configuration

Inter-VLAN routing

Network troubleshooting

Access Control Lists (ACLs)

Network segmentation

🚀 Future Improvements

Add DHCP

Introduce firewall (pfSense)

Expand lab with monitoring tools

## 📸 Screenshots

### VLAN Configuration
![VLAN Creation](screenshots/vlan_creation.png)

### Port Assignment
![Port Assignment](screenshots/vlan_port_assignment.png)

### Trunk Configuration
![Trunk](screenshots/trunk_configuration.png)

### Inter-VLAN Routing
![Routing](screenshots/inter_vlan_routing_config.png)

### Connectivity Test
![Ping Test](screenshots/inter_vlan_ping_test.png)

### ACL Security Test
![ACL](screenshots/acl_security_test.png)