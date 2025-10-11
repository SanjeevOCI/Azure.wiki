# 3-Tier Architecture – Azure Implementation (Step-by-Step Lab)

**Last updated:** 2025-10-10  
**Estimated time:** 45–60 minutes  
**Platform:** Microsoft Azure Portal (modern UI)  
**Architecture:** Web (Public) → App (Private via NAT) → DB (Private No Internet) + Application Gateway (L7)

---

## 🎯 Objective

Deploy a secure **3-tier network architecture** in **Azure** using:

- Virtual Network (VNet) with 3 subnets (Web / App / DB)  
- NSGs per tier with custom rules  
- Route Tables + NAT Gateway for App subnet outbound  
- Azure Bastion for secure management  
- Application Gateway for public access  
- Validation of tier-to-tier communication

---

## 🧰 Prerequisites

- **Azure Subscription** with permission to create VNets, Subnets, NSGs, NAT, Bastion, VMs, and Application Gateway.  
- You are signed in to the [Azure Portal](https://portal.azure.com).  
- Suggested image folder for screenshots in your GitHub Wiki:  


## images/azure-3tier/



---

## 📚 Table of Contents

1. [Create Resource Group](#1-create-resource-group)  
2. [Create Virtual Network and Subnets](#2-create-virtual-network-and-subnets)  
3. [Create NSGs and Associate with Subnets](#3-create-nsgs-and-associate-with-subnets)  
4. [Create Route Tables and NAT Gateway](#4-create-route-tables-and-nat-gateway)  
5. [Deploy Bastion Host](#5-deploy-bastion-host)  
6. [Deploy Virtual Machines in Each Tier](#6-deploy-virtual-machines-in-each-tier)  
7. [Configure Application Gateway (L7)](#7-configure-application-gateway-l7)  
8. [Validation and Testing](#8-validation-and-testing)  
9. [Cleanup](#9-cleanup)  
10. [Troubleshooting](#10-troubleshooting)  
11. [References](#11-references)

---

## 1. Create Resource Group

1. ☰ → **Resource groups** → **+ Create**  
2. Fill:
 - **Subscription:** select your subscription  
 - **Resource group:** `rg-3tier-demo`  
 - **Region:** `East US` (or preferred region)  
3. Click **Review + Create** → **Create**.

**Expected Result:** Resource group `rg-3tier-demo` created.

![Create Resource Group](images/azure-3tier/01-resource-group.png)

---

## 2. Create Virtual Network and Subnets

1. ☰ → **All services** → **Virtual networks** → **+ Create**  
2. **Basics** tab:
 - Subscription: same as RG  
 - Resource group: `rg-3tier-demo`  
 - Name: `vnet-3tier`  
 - Region: `East US`  
3. **IP Addresses**:
 - Address space: `10.10.0.0/16`  
 - Create 3 subnets:
   - **Web-Subnet:** `10.10.1.0/24`
   - **App-Subnet:** `10.10.2.0/24`
   - **DB-Subnet:** `10.10.3.0/24`
4. Click **Review + Create** → **Create**.

**Expected Result:** A VNet with 3 subnets is provisioned.

![Create VNet](images/azure-3tier/02-vnet-subnets.png)

---

## 3. Create NSGs and Associate with Subnets

For each subnet:

1. ☰ → **All services** → **Network security groups** → **+ Create**  
2. Name examples:
 - `nsg-web`
 - `nsg-app`
 - `nsg-db`
3. Resource group: `rg-3tier-demo`  
4. Region: `East US` → **Review + Create** → **Create**

Then associate:

1. Open each NSG → **Settings → Subnets** → **+ Associate**  
2. Select VNet `vnet-3tier` and the corresponding subnet.

### NSG Rules

- **Web NSG**
- Allow inbound HTTP (80) from Internet  
- Allow inbound HTTPS (443) from Internet  
- Allow inbound Bastion (22) from Azure Bastion

- **App NSG**
- Allow inbound traffic from Web Subnet to App Subnet (e.g., TCP 8080 or custom)  
- Allow Bastion inbound for management

- **DB NSG**
- Allow inbound traffic from App Subnet to DB Subnet (e.g., TCP 3306 / 1433)  
- Deny Internet inbound

**Expected Result:** NSGs created and applied per subnet with proper rules.

![NSG Configuration](images/azure-3tier/03-nsgs.png)

---

## 4. Create Route Tables and NAT Gateway

### Route Tables

1. ☰ → **All services** → **Route tables** → **+ Create**  
 - Name: `rt-app` (for App subnet)  
 - Resource group: `rg-3tier-demo`  
 - Region: `East US` → **Create**

2. Once created → **Routes** → **+ Add**  
 - Route name: `internet-out`  
 - Address prefix: `0.0.0.0/0`  
 - Next hop: **Internet** (through NAT Gateway later)

3. Associate the route table to **App-Subnet**.

---

### NAT Gateway

1. ☰ → **All services** → **NAT gateways** → **+ Create**  
2. Basics:
 - Name: `nat-app`
 - Resource group: `rg-3tier-demo`
 - Region: `East US`
3. Create a **Public IP** if needed, associate it.  
4. In **Subnet**, select **App-Subnet**.  
5. Review + Create → Create.

**Expected Result:** App Subnet now has outbound Internet via NAT Gateway; Web subnet uses public IP via App Gateway; DB has no outbound.

![NAT Gateway](images/azure-3tier/04-nat-gateway.png)

---

## 5. Deploy Bastion Host

1. ☰ → **All services** → **Bastions** → **+ Create**  
2. Basics:
 - Name: `bastion-3tier`
 - Resource group: `rg-3tier-demo`
 - Region: `East US`
3. Select VNet `vnet-3tier`  
4. Create a **Bastion Subnet** automatically (`AzureBastionSubnet`)  
5. Configure Public IP → Create Bastion.

**Expected Result:** Bastion host deployed for secure RDP/SSH without public IPs on VMs.

![Bastion Host](images/azure-3tier/05-bastion.png)

---

## 6. Deploy Virtual Machines in Each Tier

1. ☰ → **All services** → **Virtual machines** → **+ Create**  
2. Deploy 3 VMs:

| Tier | Name           | Subnet       | Public IP | Use Case     |
|------|----------------|-------------|-----------|-------------|
| Web  | `vm-web`       | Web-Subnet  | None      | Frontend / App Gateway backend |
| App  | `vm-app`       | App-Subnet  | None      | Backend services |
| DB   | `vm-db`        | DB-Subnet   | None      | Database server |

- Size: `B1s` or small  
- Image: Ubuntu 20.04 / Windows (as needed)  
- Authentication: SSH key or password  
- Disable Public IP

**Expected Result:** All 3 VMs deployed in correct subnets, reachable via Bastion.

![VM Deployment](images/azure-3tier/06-vms.png)

---

## 7. Configure Application Gateway (L7)

1. ☰ → **All services** → **Application Gateways** → **+ Create**  
2. **Basics**
 - Name: `agw-3tier`
 - Resource group: `rg-3tier-demo`
 - Region: `East US`
 - Tier: **Standard v2**
 - Enable autoscaling if desired

3. **Frontend**
 - Create a **Public IP**

4. **Backend Pools**
 - Add `vm-web` private IP to backend pool

5. **Routing Rules**
 - Listener: HTTP (80)
 - Backend target: Web VM pool
 - Rule type: Basic

6. Review + Create → Create.

**Expected Result:** Application Gateway provisioned with a public IP serving traffic to the Web tier.

![Application Gateway](images/azure-3tier/07-app-gateway.png)

---

## 8. Validation and Testing

- Copy the **Application Gateway Public IP / DNS** → Open in browser → Should reach the **Web VM**'s hosted page (e.g., Apache/NGINX default).  
- Use **Bastion** to connect:
- From Web VM → ping/curl App VM private IP (App tier)
- From App VM → ping/curl DB VM private IP (DB tier)

✅ **Expected Results**:
- Internet → Application Gateway → Web tier works  
- Web → App communication works  
- App → DB communication works  
- DB has no direct Internet access

![Validation](images/azure-3tier/08-validation.png)

---

## 9. Cleanup

1. ☰ → **Resource groups** → Select `rg-3tier-demo`  
2. Click **Delete resource group**  
3. Type the RG name to confirm.

**Expected Result:** All related resources (VNet, NSGs, NAT, Bastion, App Gateway, VMs) are deleted.

![Cleanup](images/azure-3tier/09-cleanup.png)

---

## 10. Troubleshooting

- **NSG Deny**: Ensure Web→App and App→DB rules allow required ports.  
- **Route Table**: Missing default route in App subnet breaks NAT.  
- **DNS Resolution**: Use private IPs or set custom DNS for cross-tier name resolution.  
- **RBAC Delay**: Newly assigned roles may take a few minutes to propagate.  
- **Application Gateway Health Probes**: Ensure Web VM has a running HTTP listener.

---

## 11. References

- [Create a virtual network - Azure Docs](https://learn.microsoft.com/azure/virtual-network/quick-create-portal)  
- [Create and use NSGs](https://learn.microsoft.com/azure/virtual-network/tutorial-filter-network-traffic)  
- [NAT Gateway in Azure](https://learn.microsoft.com/azure/virtual-network/nat-gateway-resource)  
- [Azure Bastion overview](https://learn.microsoft.com/azure/bastion/bastion-overview)  
- [Application Gateway tutorial](https://learn.microsoft.com/azure/application-gateway/quick-create-portal)  
- [Azure route tables](https://learn.microsoft.com/azure/virtual-network/manage-route-table)

---

## 📝 Screenshot Checklist

- Resource Group Creation  
- VNet + Subnets  
- NSGs + Rules  
- NAT Gateway & Route Tables  
- Bastion deployment  
- VM deployment  
- Application Gateway config  
- Validation (browser + tier ping)

---

✅ **Outcome:** You have deployed a fully functional **3-tier network architecture on Azure** using Application Gateway, NAT Gateway, Bastion, and NSGs — mirroring your OCI setup.





