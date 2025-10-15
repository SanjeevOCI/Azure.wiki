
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


## Create a Public IP Address
Create a Public IP for the Application Gateway.

![19_Application_Gateway_Azure_15](https://github.com/user-attachments/assets/eee9e238-eab0-43df-a8df-f350d1b74188)



## Create Application Gateway
Now we have have to create the Application Gateway , Fill the Basic Part.

![19_Application_Gateway_Azure_16](https://github.com/user-attachments/assets/ebeadc63-5a85-4ea4-bbea-c99d5e78beb6)


In the Frontends section, select the Public IP

![19_Application_Gateway_Azure_17](https://github.com/user-attachments/assets/b94a18dd-bc1c-4822-845d-20137f349b6a)


In the Backends section, Click on Add a Backend Pool

![19_Application_Gateway_Azure_18](https://github.com/user-attachments/assets/d300fe69-a960-4fe5-b97f-9da9fbee90c9)


Fill the below details and click on Add

![19_Application_Gateway_Azure_19](https://github.com/user-attachments/assets/ee5cca9c-190d-47ac-901c-de3fe7a5ad61)


Now we can see the backend pool is Added.

![19_Application_Gateway_Azure_20](https://github.com/user-attachments/assets/d6a010e4-333e-4fa8-9f2e-64480d2a0b39)


Click on Next, In the Configuration section, we will connect the frontends and backend pools

![19_Application_Gateway_Azure_21](https://github.com/user-attachments/assets/3be569b4-bf11-4240-9359-2376227e94f3)

Click on Add a routing role, Now In Listener section, fill the below details ,

![19_Application_Gateway_Azure_22](https://github.com/user-attachments/assets/9095c8ae-1d19-41dc-8b0a-50a4942de33c)


And in Backend Targets section, select the Backend Target and for Backend Settings, click on Add new

![19_Application_Gateway_Azure_23](https://github.com/user-attachments/assets/42fcadf4-433d-4168-814f-e8d3fa4d52a9)


Fill the below details in Backend settings,

![19_Application_Gateway_Azure_24](https://github.com/user-attachments/assets/fcd68395-5ce6-47f1-b889-7bf9db8bd45b)


Now we have added both the Listener and Backend Targets, Click on Add.

![19_Application_Gateway_Azure_25](https://github.com/user-attachments/assets/8425cbba-16c2-47c7-aa96-c7d416e9c546)


Now the Routing rule is added.

![19_Application_Gateway_Azure_26](https://github.com/user-attachments/assets/960de451-d95e-42c6-b3e2-300ba5d78548)

Click on Next , Review and Create.

![19_Application_Gateway_Azure_27](https://github.com/user-attachments/assets/ea109034-83f3-46bc-8d48-12d222023164)


It will take 5 mins to get created, after that we can see the Application Gateway is created,

![19_Application_Gateway_Azure_28](https://github.com/user-attachments/assets/46e1f68f-fa2f-448c-b17c-2b9db2a327a5)


## Check the Backend Health of the Application Gateway to ensure it is Healthy

![19_Application_Gateway_Azure_29](https://github.com/user-attachments/assets/0f49f2a0-cc4e-43d8-9fac-9391ad717974)


## Copy the Public IP of Application Gateway - http://52.226.176.40/

![19_Application_Gateway_Azure_30](https://github.com/user-attachments/assets/dc249f31-1a6d-4ba5-8fc0-e75155880d08)


## Try to open the link - http://52.226.176.40/index.html

![19_Application_Gateway_Azure_31](https://github.com/user-attachments/assets/66d2ee65-3cf6-4574-9ee8-55b4de28c7f5)


## ✅ Summary

In this lab, we successfully deployed an **Azure Application Gateway** fronting a backend VM.  
We learned how to:

- Create a **Resource Group**, **VNet**, and separate subnets (frontend & backend)  
- Provision a **VM**, install HTTP service, and configure firewall rules  
- Allocate a **Public IP** and bind it in Application Gateway’s frontend  
- Configure **backend pool**, **HTTP listener**, and **routing rules**  
- Validate the setup: check **backend health**, access via the Application Gateway’s public IP and reach the VM’s index page  

This hands-on walkthrough demonstrates how to set up an L7 load balancer in Azure, enabling scalable, secure delivery of web applications. 🚀




