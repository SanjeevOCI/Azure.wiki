# 🧭 Step 0: Define Source and Destination

## **Step 0.1 – What is the source OCI architecture?**

We are migrating an existing **3-Tier architecture** from **Oracle Cloud Infrastructure (OCI)** to Azure.

👉 Refer to the original OCI Lab for details:  
🔗 [OCI 3-Tier Architecture Lab](https://github.com/SanjeevOCI/Ocidocs/wiki/60-%E2%80%90-3-Tier-Architecture)

**Source OCI design includes:**
- **Spoke VCN:** `10.1.0.0/16`  
- **Web Subnet:** `10.1.1.0/24` — attached to Internet Gateway  
- **App Subnet:** `10.1.2.0/24` — private  
- **DB Subnet:** `10.1.3.0/24` — private (database tier)  

This serves as the reference point for our migration to Azure.

---

## **Step 0.2 – What is the destination Azure architecture?**

Our **target architecture on Azure** mirrors the OCI 3-Tier layout with some Azure-specific differences (like a dedicated Application Gateway subnet):

- **Spoke VNet:** `172.16.0.0/16`  
- **Web Subnet:** `172.16.1.0/24` — initially hosts WebVM (optional)  
- **App Subnet:** `172.16.2.0/24` — private AppVM  
- **DB Subnet:** `172.16.3.0/24` — delegated subnet for Oracle Autonomous DB private endpoint  
- **AppGatewaySubnet:** `172.16.10.0/24` — dedicated subnet for Application Gateway (required by Azure)

**Traffic Flow:**  
Application Gateway → AppVM (App Subnet) → Autonomous DB (DB Subnet)

---

## **Step 0.3 – What is your mind map of services?**

Before building, visualize the overall solution:

- **Networking:** VNet, Subnets, NSGs, (optional) UDRs  
- **Compute:** WebVM (optional), AppVM (from Managed Image)  
- **Ingress:** Application Gateway (L7 public ingress)  
- **Database:** Oracle Autonomous Database (Oracle Database@Azure)  
- **Security:** NSGs, subnet isolation, private endpoints, firewall rules  
- **Management & Access:** Resource Groups, SSH from WebVM, Run Command, Bastion (optional)

This **mind map** clarifies what’s being built and why at each step.

---

## **Step 0.4 – OCI vs Azure Services Mapping**

Maintain a simple **Excel or table** to track service mapping and progress:

| **OCI Service**                 | **Azure Equivalent**                     | **Configured in this Lab?**        |
|----------------------------------|--------------------------------------------|------------------------------------|
| VCN                              | Virtual Network (VNet)                    | ✅ Yes                             |
| Subnets (Web/App/DB)            | Subnets (Web/App/DB)                      | ✅ Yes                             |
| Internet Gateway                 | Public IP + Application Gateway          | ✅ Yes                             |
| Route Table                      | UDR (User Defined Route)                  | ⏳ Optional                        |
| NSG (Network Security Group)    | NSG                                      | ✅ Yes                             |
| Compute Instance (WebVM)        | WebVM                                    | ✅ Yes                             |
| Custom Image / Clone            | Managed Image → AppVM                    | ✅ Yes                             |
| Load Balancer                    | Application Gateway (L7)                 | ✅ Yes                             |
| Autonomous Database             | Oracle Autonomous DB on Azure            | ⏳ Next Step                       |
| Bastion / Jump Host             | Azure Bastion / SSH hop via WebVM       | Optional                          |

⚠️ The **OCI side will typically have more services** initially; the Azure mapping will gradually fill as the lab progresses. This gives a clear **“source vs implemented” snapshot** at any point.


## 🔹 Step 1: Create a Resource Group

1. Navigate to the [Azure Portal](https://portal.azure.com/).
2. Search for **Resource groups** and click **+ Create**.
3. Fill in the required details:
   - **Subscription**: Select your subscription.
   - **Resource Group**: Enter a name (e.g., `3_Tier_RG`).
   - **Region**: Choose a region (e.g., `East US`).
4. Click **Review + Create**, then **Create**.

📷 *Refer to Screenshot: <img width="772" height="224" alt="Azure_3_Tier_RG_1" src="https://github.com/user-attachments/assets/0a3fb1b8-113f-4722-a126-978adfa7cd0b" />


---

## 🔹 Step 2: Create a Virtual Network and Subnets

1. In the Azure Portal, search for **Virtual networks** and click **+ Create**.
2. Fill in the required details:
   - **Name**: Enter a name (e.g., `Spoke_VNet`).
   - **Address space**: Define the address space (e.g., `72.16.0.0/16`).
3. Under **Subnets**, create three subnets:
   - **Spoke_Web_Subnet**: e.g., `172.16.1.0/24`
   - **Spoke_App_Subnet**: e.g., `172.16.2.0/24`
   - **Spoke_DB_Subnet**: e.g., `172.16.3.0/24`
4. Click **Review + Create**, then **Create**.

📷 *Refer to Screenshot: 
<img width="758" height="260" alt="Azure_3_Tier_Vnet_3_Subnets_2" src="https://github.com/user-attachments/assets/7844bf2d-745b-4340-b88f-ded4c1920d4a" />

---

## 🔹 Step 3: Create a Virtual Machine

1. Navigate to **Virtual machines** and click **+ Create**.
2. Fill in the required details:
   - **Name**: Enter a name (e.g., `WebVM`).
   - **Region**: Same as the Resource Group.
   - **Image**: Choose a Linux distribution (e.g., `Oracle Linux 9.5`).
   - **Size**: Select an appropriate size.
   - **Authentication type**: Choose password.
   - **Inbound port rules**: Allow **HTTP (80)** and **SSH (22)**.
3. Under **Networking**, place the VM in the **Spoke_Web_Subnet** of `Spoke_VNet`.
4. Click **Review + Create**, then **Create**.

📷 *Refer to Screenshot: 

<img width="466" height="388" alt="Azure_3_Tier_VM_Creation_3" src="https://github.com/user-attachments/assets/65fbe50c-2aa4-461d-8301-a36dc4759a6b" />

<img width="434" height="322" alt="Azure_3_Tier_VM_Creation_4" src="https://github.com/user-attachments/assets/a0e71394-7af5-4385-ae93-496032507134" />

<img width="410" height="346" alt="Azure_3_Tier_VM_Creation_5" src="https://github.com/user-attachments/assets/57c1ace6-3566-4922-bc3e-cf2915f57c2b" />

<img width="948" height="244" alt="Azure_3_Tier_VM_Creation_6" src="https://github.com/user-attachments/assets/0d649ee5-3a43-4335-9171-b4e3625caca9" />


## After creating the VM, we need to follow the below steps :

1. Login to the VM and sudo to root.
2. Install and Enable httpd service in VM.
3. Create an index file (/var/www/html/index.html)
4. Enable firewalld service in VM.
5. Add port 80 in firewall.

```
dnf install -y httpd
systemctl enable httpd
systemctl start httpd
systemctl status httpd
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
curl http://localhost
netstat -plan| grep -i 80
```

<img width="491" height="101" alt="Azure_3_Tier_VM_login_6" src="https://github.com/user-attachments/assets/8de792db-a97c-47a5-a2ec-47bbacf82503" />

<img width="949" height="473" alt="Azure_3_Tier_VM_httpd_config_7" src="https://github.com/user-attachments/assets/eb7a0633-43ec-4cff-8872-89d21fd55de0" />

<img width="948" height="443" alt="Azure_3_Tier_VM_httpd_config_8" src="https://github.com/user-attachments/assets/839dd630-643e-408c-8a11-c52f33d18d24" />

<img width="482" height="124" alt="Azure_3_Tier_VM_firwall_update_9" src="https://github.com/user-attachments/assets/3958bc53-8c35-4d34-ba56-49b78ace3569" />

<img width="717" height="322" alt="Azure_3_Tier_VM_curl_test_10" src="https://github.com/user-attachments/assets/efe329d0-a014-471a-838a-54771bb8d7e4" />

<img width="691" height="107" alt="Azure_3_Tier_netstat_11" src="https://github.com/user-attachments/assets/6e5153c1-f3d5-49ab-b817-b2846d7b9f02" />

<img width="658" height="400" alt="Azure_3_Tier_Port_12" src="https://github.com/user-attachments/assets/dbf0658f-0ed0-4c7c-87df-0c09ade6ab06" />


## Ensure that index.html is accessible on web

<img width="484" height="122" alt="Azure_3_Tier_index_page_access_13" src="https://github.com/user-attachments/assets/9e537ab0-eb0f-4dff-917d-50207eb19666" />

<img width="359" height="137" alt="Azure_3_Tier_VM_index_html_10_1" src="https://github.com/user-attachments/assets/516a1853-47cd-4ba4-8c05-2e285f248f0c" />

## Using Custom Image of WebVM, Created AppVM in Spoke_App_Subnet with no Public IP.

<img width="815" height="185" alt="Azure_3_Tier_AppVM_using custom image_23_1" src="https://github.com/user-attachments/assets/f17f2cf5-3ff3-4200-86db-060ca598a9ef" />

1. Used WebVM in Spoke_Web_Subnet 172.16.1.0/24 to SSH to AppVM

ssh azureadmin@172.16.2.4

<img width="645" height="310" alt="Azure_3_Tier_AppVM_using custom image_24" src="https://github.com/user-attachments/assets/aab01e5d-4852-4e41-bca8-a11d28c0d0d1" />


2. Updated index.html in /var/www/html to reflect AppVm's Private IP

3. on AppVM, Checked httpd server and did a curl test

systemctl status httpd
curl http://localhost

<img width="837" height="464" alt="Azure_3_Tier_AppVM_index html_25" src="https://github.com/user-attachments/assets/6381f6f5-6e18-499f-b522-e6d3ba840853" />


4. For AppSubnet NSG, created inbound rule to Inbound Allow TCP 80 from AppGatewaySubnet (172.16.10.0/24).

<img width="938" height="227" alt="Azure_3_Tier_Allow_port80_fromAppGatewaySubnet_42" src="https://github.com/user-attachments/assets/9bf83c86-2945-4394-a796-a88bbfbe87ae" />


## Create a Public IP Address
Create a Public IP for the Application Gateway.

<img width="862" height="161" alt="Azure_3_Tier_Public IP Application Gateway_19" src="https://github.com/user-attachments/assets/df9576c8-0269-4c06-9064-3e55eb7d6929" />


## Create Application Gateway

1. Now we have have to create the Application Gateway , Fill the Basic Part.
2. In the Frontends section, select the Public IP
3. In the Backends section, Click on Add a Backend Pool
4. Fill the below details and click on Add
5. Now we can see the backend pool is Added.
6. Click on Next, In the Configuration section, we will connect the frontends and backend pools
7. Click on Add a routing role, Now In Listener section, fill the below details ,
8. And in Backend Targets section, select the Backend Target and for Backend Settings, click on Add new
9. Fill the below details in Backend settings,
10. Now we have added both the Listener and Backend Targets, Click on Add.
11. Now the Routing rule is added.
12. Click on Next , Review and Create.
13. It will take 5 mins to get created, after that we can see the Application Gateway is created,

<img width="473" height="402" alt="Azure_3_Tier_ApplicationGateway_Creation_26" src="https://github.com/user-attachments/assets/a94a97f3-cfea-4f55-aa33-425a29a256b9" />
<BR>
<img width="401" height="401" alt="Azure_3_Tier_ApplicationGateway_Creation_27" src="https://github.com/user-attachments/assets/8b7dfb8a-f3c8-4ed0-814b-e9714078e67c" />
<BR>
<img width="406" height="151" alt="Azure_3_Tier_ApplicationGateway_Creation_28" src="https://github.com/user-attachments/assets/b8afc4b4-10ab-4c80-8da0-2933f558af38" />
<BR>
<img width="286" height="407" alt="Azure_3_Tier_ApplicationGateway_Creation_29" src="https://github.com/user-attachments/assets/8086ae6d-f98b-457a-97d1-5643765551e0" />
<BR>
<img width="478" height="397" alt="Azure_3_Tier_ApplicationGateway_Creation_30" src="https://github.com/user-attachments/assets/86e3a657-69c6-4a72-b1d8-14563c88a15a" />
<BR>
<img width="920" height="245" alt="Azure_3_Tier_ApplicationGateway_Creation_31" src="https://github.com/user-attachments/assets/f7422284-c75b-4a53-9fbd-fb14b3ec8972" />
<BR>
<img width="428" height="368" alt="Azure_3_Tier_ApplicationGateway_Creation_32" src="https://github.com/user-attachments/assets/4510ec29-8410-423c-9b8c-1450af3f982e" />
<BR>
<img width="425" height="347" alt="Azure_3_Tier_ApplicationGateway_Creation_33" src="https://github.com/user-attachments/assets/ed6dc628-7ec9-4d15-929e-172ac53d0392" />
<BR>
<img width="418" height="413" alt="Azure_3_Tier_ApplicationGateway_Creation_34" src="https://github.com/user-attachments/assets/6e547766-ad47-423b-a76e-5c61e76b5d00" />

<img width="423" height="412" alt="Azure_3_Tier_ApplicationGateway_Creation_35" src="https://github.com/user-attachments/assets/8b534ba4-7eaa-4fc6-bc55-27c84add6658" />

<img width="950" height="215" alt="Azure_3_Tier_ApplicationGateway_Creation_36" src="https://github.com/user-attachments/assets/372fb9dc-e609-4969-b8c7-c37bfd5a9e7b" />

<img width="465" height="399" alt="Azure_3_Tier_ApplicationGateway_Creation_37" src="https://github.com/user-attachments/assets/2e6b04e2-e9e7-4236-895b-678ff3590db0" />

<img width="942" height="157" alt="Azure_3_Tier_ApplicationGateway_Creation_38" src="https://github.com/user-attachments/assets/adb319ac-71f3-44b8-948a-eddc8376c01b" />


## Check the Backend Health of the Application Gateway to ensure it is Healthy

<img width="938" height="356" alt="Azure_3_Tier_ApplicationGateway_Creation_39" src="https://github.com/user-attachments/assets/a807883b-8471-4d8e-b1ba-fe0904a63ea3" />


## Copy the Public IP of Application Gateway - http://51.8.197.173

<img width="892" height="204" alt="Azure_3_Tier_ApplicationGateway_Creation_40" src="https://github.com/user-attachments/assets/40ddac0c-72ed-4bff-bf62-3f949e67c432" />


## Try to open the link - http://51.8.197.173/index.html

<img width="340" height="75" alt="Azure_3_Tier_ApplicationGateway_Creation_41" src="https://github.com/user-attachments/assets/862653b5-8886-4d00-84eb-c6128b0d79cf" />


