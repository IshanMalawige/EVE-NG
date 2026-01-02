# EVE-NG Lab Series

## Lab 02: Router Connectivity Using Management (NAT) Cloud

### Objective

Learn how to connect a Cisco router in EVE-NG to the Management (NAT) Cloud and obtain an IP address using DHCP for external connectivity.

---

### Lab Environment

* Platform: EVE-NG
* Device: Cisco IOS Router (IOS 12.4)
* Interfaces:

  * FastEthernet0/0: Internal LAN (static IP)
  * FastEthernet0/1: Management / Internet access (DHCP)
* Cloud Type: Management (NAT)

---

### Network Topology

```
[ LAN / Switch ] ---- Fa0/0  Router  Fa0/1 ---- [ Management (NAT) Cloud ]
```

---

### Step 1: Interface Planning

| Interface | Purpose               | IP Method |
| --------- | --------------------- | --------- |
| Fa0/0     | LAN Gateway           | Static    |
| Fa0/1     | External / Management | DHCP      |

---

### Step 2: Configure LAN Interface (Static IP)

```bash
Router(config)# interface FastEthernet0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
```

---

### Step 3: Configure DHCP Server for LAN Hosts

```bash
Router(config)# ip dhcp pool LAN_POOL
Router(dhcp-config)# network 192.168.1.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.1.1
```

Note: The router provides DHCP only for LAN devices, not for its own interfaces.

---

### Step 4: Connect Router to Management Cloud

* Add **Management (NAT) Cloud** node in EVE-NG
* Connect it to **FastEthernet0/1** of the router

---

### Step 5: Configure DHCP Client on Management Interface

```bash
Router(config)# interface FastEthernet0/1
Router(config-if)# ip address dhcp
Router(config-if)# no shutdown
```

Wait a few seconds for DHCP negotiation.

---

### Step 6: Verification

Check interface status:

```bash
Router# show ip interface brief
```

Expected output:

```
FastEthernet0/0   192.168.1.1   YES manual up   up
FastEthernet0/1   172.16.x.x    YES DHCP   up   up
```

---

### Common Issues and Fixes

**Interface shows up/up but no IP**

* Ensure the cloud used is **Management (NAT)**
* Confirm `no shutdown` is applied
* Clear DHCP lease if needed:

```bash
clear dhcp lease FastEthernet0/1
```

**DHCP does not work**

* Router cannot assign DHCP to itself
* DHCP server must be external (EVE host)

---

### Key Takeaways

* Router interfaces should use static IPs for LANs
* DHCP is mainly for end devices
* Management Cloud in EVE-NG provides NAT-based DHCP
* One router cannot act as both DHCP server and client on the same subnet

---

### Next Lab

**Lab 03: Internet Access from LAN via NAT in EVE-NG**

* Configure PAT (NAT overload)
* Test connectivity using ping and traceroute

---

*End of Lab 02*
