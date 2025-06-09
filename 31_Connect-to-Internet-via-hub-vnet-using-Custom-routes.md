## **Steps to Connect to Internet via Hub VNet Using Custom Routes**

### **Scenario**
- **Hub VNet**: Contains a NAT Gateway or Azure Firewall for internet access.
- **Spoke VNets**: Do **not** have direct internet access; all outbound traffic must go through the hub.

---

### **Step 1: Deploy Hub and Spoke VNets**

1. **Create Hub VNet** (`10.0.0.0/24`) with a NATSubnet (`10.0.1.0/27`).
2. **Create Spoke VNet** (`10.1.0.0/24`) with a AppSubnet (`10.1.0.0/27`).

---

### **Step 2: Peer Spoke VNet with Hub VNet**

- Set up **VNet peering** between spoke and the hub.
- In peering settings, **enable “Use remote gateway”** on the spoke side and **“Allow gateway transit”** on the hub side.

---

### **Step 3: Deploy NAT Gateway or Azure Firewall in Hub VNet**

- Create a **NAT Gateway** in NATSubnet in the Hub VNet.
- Attach the NAT Gateway to the NATSubnet.

---

### **Step 4: Create a Route Table for Spoke Subnets**

1. Go to **Route tables** > **Create**.
2. Add a route:
   - **Address prefix**: `0.0.0.0/0`
   - **Next hop type**:  
     - If using **Azure Firewall**: `Virtual appliance` and set **Next hop IP** to the firewall’s private IP.
     - If using **NAT Gateway**: Associate the NAT Gateway with the NATSubnet (no need to set next hop in route table; NAT Gateway works by subnet association).

---

### **Step 5: Associate Route Table with Spoke Subnet**

- Associate the custom route table with **spoke subnet**.

---

### **Step 6: Test Connectivity**

- Deploy a VM in a spoke AppSubnet.
- Try to access the internet (e.g., `curl https://www.microsoft.com`).
- The traffic will route through the hub VNet’s NAT Gateway or Firewall.

---

### **Diagram**

```plaintext
[Spoke VNet] --(Peering)--> [Hub VNet] --(NAT Gateway/Firewall)--> [Internet]
      |                           |
[Custom Route Table]         [NAT Gateway/Firewall]
      |                           |
   No direct internet         Outbound internet access
```

---

### **Key Points**
- **Spoke subnets** have a route for `0.0.0.0/0` pointing to the hub (firewall or NAT).
- **No public IPs** on spoke VMs.
- **All outbound traffic** from spokes goes through the hub for internet access.

---

**This setup centralizes and secures internet access for all spokes via the hub VNet using custom routes.**