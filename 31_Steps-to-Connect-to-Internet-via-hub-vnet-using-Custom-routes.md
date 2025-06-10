## Steps to Allow AppVM in Spoke to Access Internet via Hub NAT Gateway


### 1. Create Hub VNet
- **Address space:** `10.0.0.0/24`
- **Subnets:**
  - `NatSubnet` → `10.0.0.0/27`
  - `BastionSubnet` → `10.0.0.32/27`

![31_Connect_Internet_via_hub_ vnet_using_Custom_routes_1](https://github.com/user-attachments/assets/0a12fe15-814d-4c18-8e81-2973d940f6c7)

![31_Connect_Internet_via_hub_ vnet_using_Custom_routes_2](https://github.com/user-attachments/assets/4f0b1027-9e5b-4c90-891b-1ec3c0c04d1b)

---

### 2. Create Spoke VNet
- **Address space:** `10.1.0.0/24`
- **Subnet:** `AppSubnet` → `10.1.0.0/27`

![31_Connect_Internet_via_hub_ vnet_using_Custom_routes_3](https://github.com/user-attachments/assets/0ff7c2a2-fefd-453e-843b-f8048dc1bb8f)

---

### 3. Create NSG for AppSubnet in Spoke
- **Inbound Rules:**
  - Allow from `VirtualNetwork` → Ports: `22`, `443`, `80`
- **Outbound Rules:**
  - Allow to `0.0.0.0/0` → Ports: `443`, `80` (Priority: 100)

---

### 4. Create NSG for NatSubnet in Hub
- **Inbound Rules:**
  - Allow from `VirtualNetwork` → Port: `*` (Priority: 100)
- **Outbound Rules:**
  - Allow to `0.0.0.0/0` → Ports: `443`, `80` (Priority: 100)

---

### 5. Create NAT Gateway
- Associate a new Public IP address.
- Link NAT Gateway to `NatSubnet` in Hub VNet.

---

### 6. Deploy NVA (Linux VM) in Hub's NatSubnet
- Choose Ubuntu or similar.
- NIC: Enable IP forwarding.
- No public IP.
- Assign private IP (e.g., `10.0.0.4`).

---

### 7. Enable IP Forwarding Inside NVA
SSH into NVA and run:
```bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo sed -i 's/#net.ipv4.ip_forward=1/net.ipv4.ip_forward=1/' /etc/sysctl.conf
sudo sysctl -p
```

---

### 8. Configure iptables on NVA
```bash
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
sudo apt install iptables-persistent -y
sudo netfilter-persistent save
```

---

### 9. Deploy BastionVM (Linux VM – Public IP) in Hub's BastionSubnet
- Acts as the Jump server.

---

### 10. Deploy AppVM (Linux VM – No Public IP) in Spoke's AppSubnet

---

### 11. Create VNet Peering: Hub ↔ Spoke
- **Hub to Spoke:**
  - Allow virtual network access: Yes
  - Allow forwarded traffic: Yes
- **Spoke to Hub:**
  - Allow virtual network access: Yes
  - Allow forwarded traffic: Yes

---

### 12. Create Route Table and Associate with AppSubnet (Spoke)
- **Route Name:** `ToNVA`
- **Address prefix:** `0.0.0.0/0`
- **Next hop type:** Virtual Appliance
- **Next hop address:** `10.0.0.4` (private IP of NVA)

---

### 13. Validate End-to-End
- Connect to BastionVM, then SSH into AppVM in Spoke.
- Run:
  ```bash
  curl -4 -v https://www.microsoft.com
  traceroute www.microsoft.com
  ```
- **Expected:** First hop is NVA IP, connection succeeds via NAT Gateway.

---
