# Learning-Catalogue
Central learning catalogue for NAE team. Everyone can contribute.
# 📘 **Learning & Training Catalogue**

Central repository for all NAE team learning topics.  
Everyone is encouraged to add, update, and contribute.

***

## **1. Networking Fundamentals**

### **Topics**

*   OSI vs TCP/IP (focus on L2 & L3)
*   Ethernet frames vs IP packets
*   MAC address vs IP address
*   Broadcast, multicast, unicast
*   ARP (how IP → MAC mapping works)

### **Outcome**

*   Understand L2/L3 networking basics
*   Learn packet flow fundamentals

***

## **2. Subnetting (Non‑Negotiable Skill)**

### **Topics**

*   Subnet mask meaning
*   /24, /25, /26 etc.
*   Number of hosts per subnet
*   Network ID & broadcast IP
*   Designing VLAN subnets
*   Avoiding IP overlap
*   Planning for growth

### **Outcome**

*   Ability to design IP addressing plans effectively


***

## **3. IP Addressing Basics**

### **Topics**

*   IPv4 structure (network + host)
*   Private vs public IP
*   Default gateway
*   CIDR notation
*   Assign IP to SVI
*   Assign management IP to switch
*   Ping & traceroute testing


***

## **4. Switching Basics**

### **Topics**

*   What a switch does at Layer 2
*   MAC address table (CAM table)
*   Learning, flooding, forwarding
*   Broadcast domains vs collision domains
*   Understanding forwarding behavior

### **Outcome**

*   Able to verify MAC learning
*   Identify L2 issues quickly

***

## **5. VLAN**

### **Topics**

*   Why VLANs exist
*   VLAN as logical broadcast domains
*   Access vs Trunk ports
*   Native VLAN
*   802.1Q tagging
*   VLAN hopping (intro security)

### **Outcome**

*   Correct network segmentation
*   Avoiding VLAN misconfigurations


***

## **6. Inter‑VLAN Routing (Basic L3 Awareness)**

### **Topics**

*   Why VLANs cannot communicate by default
*   SVI (Switched Virtual Interface)
*   Role of the default gateway
*   L3 switch default inter‑VLAN routing and how to disable it

### **Outcome**

*   Able to configure SVIs
*   Understand gateway placement
*   Enable communication between VLANs

***

## **7. Spanning Tree Protocol (STP)**

### **Topics**

*   Why loops are dangerous
*   Broadcast storms
*   Root bridge election
*   STP states (Blocking → Forwarding)
*   Port roles (Root, Designated, Alternate)
*   STP Variants: RSTP, PVST, MSTP

### **Outcome**

*   Prevent L2 loops
*   Correct root bridge placement
*   Troubleshoot STP outages

***

## **8. Switch Management Basics**

### **Topics**

*   Management VLAN
*   SSH vs Telnet
*   Password & AAA basics
*   NTP, Syslog (intro)

### **Outcome**

*   Secure switch access
*   Enable monitoring & logging

***

## **9. Troubleshooting Fundamentals**

### **Topics**

*   L1: Cable, port up/down
*   L2: VLAN, STP, MAC table
*   L3: IP, subnet, gateway
*   Commands:
    *   `show interface status`
    *   `show vlan`
    *   `show spanning-tree`
    *   `show ip route`
    *   `ping`, `traceroute`

### **Outcome**

*   Structured troubleshooting
*   Identify root cause across L1/L2/L3
*   Resolve common switch issues independently

***

## **10. Minimum Readiness Checklist (Before Production Access)**

You must be able to:

*   Explain VLAN & STP
*   Design IP addressing & subnet plans
*   Configure access/trunk ports
*   Troubleshoot L2/L3 basics
*   Understand blast radius of mistakes

***


