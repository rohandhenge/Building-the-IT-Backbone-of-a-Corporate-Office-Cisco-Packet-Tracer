# 🖧 Building the IT Backbone of a Corporate Office | Cisco Packet Tracer

![Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)
![Project](https://img.shields.io/badge/Project-Corporate%20Network-blue)
![Networking](https://img.shields.io/badge/Focus-Networking-green)
![Status](https://img.shields.io/badge/Status-Basic%20LAN%20Completed-brightgreen)

## 📌 Project Overview

This hands-on networking project simulates the IT infrastructure of a corporate office with five departments: HR, Administration, Finance, IT, and Accounts.

The objective is to understand how computers, switches, routers, and shared network devices communicate within an office environment. The project covers physical connections, IP addressing, default gateways, connectivity testing, and packet flow.

![](./cisco%20packet%20tracer/Cisco%20Packet%20Tracer_%20Front.png)

## 🎯 Project Objectives

- Build an office network from scratch.
- Connect five departmental computers and a shared printer.
- Configure static IPv4 addresses and default gateways.
- Understand the roles of routers and switches.
- Verify connectivity using ping.
- Explore packet movement in Cisco Packet Tracer Simulation Mode.

## 🏢 Network Topology

```text
                 Router R1
                192.168.1.1
                     |
                  Switch S1
                     |
     +-------+-------+-------+-------+-------+
     |       |       |       |       |       |
    HR     Admin  Finance    IT   Accounts Printer
```

![](./cisco%20packet%20tracer/Network%20Interface.png)

## 🛠️ Tools and Devices

| Device | Model / Type | Quantity |
|--------|--------------|----------|
| Router | Cisco 1941 | 1 |
| Switch | Cisco 2960 | 1 |
| Desktop | PC | 5 |
| Printer | Network Printer | 1 |
| Cable | Copper Straight-Through | 7 |
| Software | Cisco Packet Tracer | 1 |

## 🌐 IP Addressing Plan

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|--------|---------------|-------------|-----------------|
| Router R1 | 192.168.1.1 | 255.255.255.0 | — |
| HR-PC | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| Admin-PC | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| Finance-PC | 192.168.1.12 | 255.255.255.0 | 192.168.1.1 |
| IT-PC | 192.168.1.13 | 255.255.255.0 | 192.168.1.1 |
| Accounts-PC | 192.168.1.14 | 255.255.255.0 | 192.168.1.1 |
| Network Printer | 192.168.1.20 | 255.255.255.0 | 192.168.1.1 |

**Network:** `192.168.1.0/24`  
**Subnet mask:** `255.255.255.0`  
**Default gateway:** `192.168.1.1`  
**Addressing:** Static IPv4


## 🔌 Physical Connections

| Source | Destination |
|--------|-------------|
| HR-PC | S1 Fa0/1 |
| Admin-PC | S1 Fa0/2 |
| Finance-PC | S1 Fa0/3 |
| IT-PC | S1 Fa0/4 |
| Accounts-PC | S1 Fa0/5 |
| Network Printer | S1 Fa0/6 |
| R1 G0/0 | S1 G0/1 |

## ⚙️ Implementation

1. Placed the router, switch, PCs, and printer in the workspace.
2. Connected all devices using copper straight-through cables.
3. Assigned static IP addresses according to the addressing plan.
4. Configured the router LAN interface and endpoint default gateways.
5. Checked link status and tested connectivity using ping.
6. Explored ICMP packet events in Simulation Mode.

![](./cisco%20packet%20tracer/ports%20assigned.png)

![](./cisco%20packet%20tracer/truck%20configured.png)


![](./cisco%20packet%20tracer/VLAN%20created.png)

## 📦 How Network Traffic Flows

### Scenario: HR-PC communicates with Finance-PC

Both computers are in the same subnet in the basic LAN.

```text
HR-PC (192.168.1.10)
          |
          v
      Switch S1
          |
          v
Finance-PC (192.168.1.12)
          |
          | ICMP Echo Reply
          v
      Switch S1
          |
          v
        HR-PC
```

### Step-by-step packet flow

1. HR-PC checks whether the destination IP is in its local subnet.
2. If the destination MAC address is unknown, HR-PC sends an ARP request.
3. The switch floods the broadcast within the local VLAN.
4. Finance-PC replies with its MAC address.
5. HR-PC sends an ICMP Echo Request to Finance-PC.
6. The switch forwards the Ethernet frame toward the destination.
7. Finance-PC returns an ICMP Echo Reply.

**Important:** Traffic between these two PCs does not need to pass through the router because they are in the same subnet. The router is the default gateway for traffic destined for other networks.

## 🧪 Connectivity Testing

Example commands from HR-PC:

```bash
ping 192.168.1.1
ping 192.168.1.11
ping 192.168.1.12
ping 192.168.1.13
ping 192.168.1.14
ping 192.168.1.20
```

![](./cisco%20packet%20tracer/HR-PC.png)

![](./cisco%20packet%20tracer/IT-PC.png)

![](./cisco%20packet%20tracer/ACCOUNTS-PC.png)

![](./cisco%20packet%20tracer/ADMIN-PC.png)

![](./cisco%20packet%20tracer/FINANCE-PC.png)


Example successful output:

```text
Reply from 192.168.1.12: bytes=32 time<1ms TTL=128
```

### Simulation Mode

Cisco Packet Tracer Simulation Mode can be used to observe:

- ARP requests and replies.
- ICMP Echo Requests and Echo Replies.
- Packet movement between endpoints and the switch.
- Event details and PDU information.

Use **Capture/Forward** to inspect events one at a time or **Auto Capture/Play** to watch the sequence.

## 🚀 Next Phase: Departmental VLANs

The next phase will separate departments into different logical networks and enable communication through inter-VLAN routing.

| Department | Planned VLAN | Planned Subnet |
|------------|--------------|----------------|
| HR | 10 | 192.168.10.0/24 |
| Admin | 20 | 192.168.20.0/24 |
| Finance | 30 | 192.168.30.0/24 |
| IT | 40 | 192.168.40.0/24 |
| Accounts | 50 | 192.168.50.0/24 |
| Printer | 60 | 192.168.60.0/24 |

Planned topics:

- VLAN creation and access ports.
- 802.1Q trunking.
- Router-on-a-stick inter-VLAN routing.
- Testing communication across departmental subnets.


 ![](./cisco%20packet%20tracer/final%20connectivity%20checked%201.png)

 ![](./cisco%20packet%20tracer/Final%20Connectivity%20checked%202.png)

![](./cisco%20packet%20tracer/final%20verification.png)

![](./cisco%20packet%20tracer/final%20verify%20output%202.png)

 ## Network Security Using ACL

 Step 1 : Extended ACL
 Step 2 : ACL Apply
 Step 3 : ACL Verification
 Step 4 : Go Finance-PC
 Step 5 : Command Prompt: ping 192.168.10.10

 # Output Expected: Reply received.

 ![](./cisco%20packet%20tracer/conncetion%20declined%20finance%20to%20hr.png)

## 🧠 Key Learning Outcomes


- Physical LAN design and device connectivity.
- IPv4 addressing and subnet masks.
- Default gateway functionality.
- Switch forwarding and MAC address learning.
- ARP and ICMP packet flow.
- Basic connectivity troubleshooting.
- Practical use of Cisco Packet Tracer.

## 💼 Real-World Relevance

This project reflects foundational tasks relevant to IT support and service desk roles, including checking physical connections, verifying IP configuration, testing gateway reachability, and identifying local network connectivity issues.

 
## 👨‍💻 Author

**Rohan Dhenge**  
Technical Support | Networking | Cloud Computing

---

⭐ If you found this project useful, consider giving the repository a star.