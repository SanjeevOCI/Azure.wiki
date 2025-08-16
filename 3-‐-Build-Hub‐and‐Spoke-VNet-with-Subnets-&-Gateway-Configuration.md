## Objective
This lab demonstrates how to design and deploy a **Hub-and-Spoke VNet architecture** in Azure.  
You will:
- Create the **Hub VNet** and **Spoke VNet**  
- Configure **subnets & gateway subnets**  
- Establish routing and peering between hub and spokes  
- Prepare the environment for secure connectivity to on-premises and internet

---

## Architecture Diagram
The Hub-and-Spoke model centralizes shared services (firewalls, gateways, monitoring) in the **Hub**, while individual workloads are deployed in **Spokes**.

![Azure_Hub_and_Spoke_Diagram_1](https://github.com/user-attachments/assets/5c64233c-d2c3-48d5-add5-900605180edd)

---

## Step 1 – Create the Hub VNet and Subnets
1. Navigate to **Virtual Networks** in Azure Portal.  
2. Click **+ Create** and define:
   - **Name**: `Hub-VNet`  
   - **Address Space**: `10.0.0.0/16`  
   - **Region**: same as other resources  

3. Add subnets:
   - **Hub-Subnet**: `10.0.1.0/24`  
   - **GatewaySubnet**: `10.0.255.0/27` (required for VPN Gateway/ExpressRoute Gateway)  

![Create Vnet and Subnets_1](https://github.com/user-attachments/assets/cef9f644-9ce1-448e-b0d9-3a50f3f5eff7)  
![Create Vnet and Subnets_2](https://github.com/user-attachments/assets/efec729b-e4cc-4d7d-b8db-dc5672837d6e)  
![Create Vnet and Subnets_3](https://github.com/user-attachments/assets/1c10dcbc-6a73-47be-9226-3ec23756bca3)  
![Create Vnet and Subnets_4](https://github.com/user-attachments/assets/97e9e7e3-781f-41c3-bab3-2da28a12c5a5)

---

## Step 2 – Create the Spoke VNet and Subnets
1. Again go to **Virtual Networks > + Create**  
2. Define:
   - **Name**: `Spoke1-VNet`  
   - **Address Space**: `10.1.0.0/16`  
3. Add subnets for workloads:
   - **AppSubnet**: `10.1.1.0/24`  
   - (Optional) **DBSubnet**: `10.1.2.0/24`  

![Create Vnet and Subnets_5](https://github.com/user-attachments/assets/fdf3ecb2-216b-4f73-83d0-e5e7f7a96222)  
![Create Vnet and Subnets_6](https://github.com/user-attachments/assets/04b5315d-470b-448d-b320-554d406efcb7)  
![Create Vnet and Subnets_7](https://github.com/user-attachments/assets/0497ec53-472a-4e2c-aa15-660ead6ffce3)  
![Create Vnet and Subnets_8](https://github.com/user-attachments/assets/2dac981c-4831-4fab-ac8f-88a1af519529)

---

## Step 3 – Add Additional Subnets as Needed
You may create extra subnets in the hub for:
- **Azure Firewall** (`10.0.2.0/24`)  
- **Shared Services** (`10.0.3.0/24`)  

And additional subnets in spokes depending on application tiers.

![Create Vnet and Subnets_9](https://github.com/user-attachments/assets/58696aed-2585-4809-8df3-33c36b49856a)  
![Create Vnet and Subnets_10](https://github.com/user-attachments/assets/1154aedc-03f3-4bc5-bdc9-fa42317f3849)  
![Create Vnet and Subnets_11](https://github.com/user-attachments/assets/9f7f9494-05c0-42cc-9b72-b974587c06fa)  
![Create Vnet and Subnets_12](https://github.com/user-attachments/assets/2eac50fb-58a2-40d9-82cb-5a86f1405e21)

---

## Step 4 – Configure Gateway Subnet
The **GatewaySubnet** must always be named `GatewaySubnet`.  
This is mandatory when creating **VPN Gateway** or **ExpressRoute Gateway**.

![Create Vnet and Subnets_13](https://github.com/user-attachments/assets/cd06d4b0-dd0d-4f9b-804d-37e0a726c2db)  
![Create Vnet and Subnets_14](https://github.com/user-attachments/assets/0e74e4ee-426f-4d26-9636-37f96c8a8cd7)  
![Create Vnet and Subnets_15](https://github.com/user-attachments/assets/be43231c-e8c8-4a92-a0db-bc11099c576a)

---

## Step 5 – Review & Deploy VNets
Review configuration and click **Create**.  
Repeat steps for each hub and spoke.

![Create Vnet and Subnets_16](https://github.com/user-attachments/assets/daeaf446-c8c4-47cf-a967-4abd7653d724)  
![Create Vnet and Subnets_17](https://github.com/user-attachments/assets/dab24ac2-70d5-4670-9eb9-c380f075c4e3)  
![Create Vnet and Subnets_18](https://github.com/user-attachments/assets/150f205c-6aa3-4e62-b930-283aed989c61)

---

## Step 6 – Configure VNet Peering (Hub ↔ Spoke)
1. Go to **Hub-VNet > Peerings > + Add**  
   - Peer to **Spoke1-VNet**  
   - Enable **Allow forwarded traffic** and **Use remote gateways** (if hub has VPN Gateway)  
2. In **Spoke1-VNet**, add reverse peering back to **Hub-VNet**.

![Create Vnet and Subnets_19](https://github.com/user-attachments/assets/a4e1b6fc-3bfd-41e9-9d74-660799a89517)  
![Create Vnet and Subnets_20](https://github.com/user-attachments/assets/7925eb2c-b9f2-45e6-b488-fbec2c9be736)  
![Create Vnet and Subnets_21](https://github.com/user-attachments/assets/0348467d-a8a2-40dd-917b-c9d565816102)  
![Create Vnet and Subnets_22](https://github.com/user-attachments/assets/2cd9344a-3fc6-44ad-a85b-7a5c7ac2d65d)

---

## Step 7 – Validate Updated Hub & Spoke Setup
At this point you should see:
- **Hub VNet** with multiple subnets including GatewaySubnet  
- **Spoke VNet(s)** with workload subnets  
- Proper peering connections established  

![Updated Hub & Spoke Diagram](https://github.com/user-attachments/assets/02502768-4d7a-45b8-8723-a550429dd34f)  
![1_Spoke_Vnet_Subnet](https://github.com/user-attachments/assets/8f13dc20-1c51-4aee-b6ac-a116149d0830)  
![Create Vnet and Subnets_29](https://github.com/user-attachments/assets/95b26fac-699a-46c1-96d1-1fb88a35a192)  
![Create Vnet and Subnets_30](https://github.com/user-attachments/assets/168cbca8-a336-4851-b31f-17c447298935)  
![Create Vnet and Subnets_31](https://github.com/user-attachments/assets/328fc690-d8a9-4d92-9e6b-fa59a9b87c86)  
![Create Vnet and Subnets_32](https://github.com/user-attachments/assets/42b18049-87a4-4673-8e31-7b5dea06fdab)

---

## Best Practices
- Keep **Hub VNet** for shared services only (Firewall, VPN/ER Gateways, Azure Bastion).  
- Use **NSGs** and **Azure Firewall** for centralized traffic control.  
- Enable **DDoS Protection** on Hub VNet if hosting internet-facing apps.  
- Use **separate spoke VNets** per workload for isolation.  
- Document address spaces to avoid overlap with on-prem.

---

## Final Outcome
✅ Hub-and-Spoke VNets created  
✅ Subnets and GatewaySubnet configured  
✅ VNet peering between Hub ↔ Spoke established  
✅ Ready for workload deployment and secure hybrid connectivity  

---
