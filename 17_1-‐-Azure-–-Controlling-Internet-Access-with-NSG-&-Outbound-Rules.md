# 🌐 Internet Gateway in Azure

This lab demonstrates how to control outbound internet access from an Azure Virtual Machine (VM) by configuring Network Security Group (NSG) rules. Specifically, it shows how to restrict access to only specific IP addresses, such as a particular Google IP.

---

## 🧱 Scenario: Restricting VM's Internet Access to a Specific IP

By default, when a VM is created in a public subnet with an associated public IP, it has unrestricted outbound internet access. To limit this access to a specific IP address, follow the steps below.

---

### 🔹 Step 1: Review Default Network Settings

- **Virtual Network (VNet)**: A VNet is created with a public subnet.  
- **Virtual Machine (VM)**: A VM is deployed within this subnet.  
- **Network Settings**: By default, the VM can access the internet without restrictions.  

📷 *Refer to Screenshot 1: VNet Configuration*  
![17_Internet_Gateway_Azure_1](https://github.com/user-attachments/assets/f9a3ea1a-96be-4baa-89d7-46d4ce7ef25e)

📷 *Refer to Screenshot 2: VM Deployment*  
![17_Internet_Gateway_Azure_2](https://github.com/user-attachments/assets/d23bb847-3edc-4f0c-987f-05d903da88ca)

📷 *Refer to Screenshot 3: Default Network Settings*  
![17_Internet_Gateway_Azure_3](https://github.com/user-attachments/assets/0ee7a214-b082-41e5-8db8-4f7f6a59887b)

---

### 🔹 Step 2: Test Internet Connectivity

- Open a terminal on the VM.  
- Ping `google.com` to verify internet connectivity.  

```bash
ping google.com
```

📷 *Refer to Screenshot 4: Successful Ping to google.com*  
![17_Internet_Gateway_Azure_4](https://github.com/user-attachments/assets/6ffc3bf0-7475-43c7-b42e-3ff62b1e6836)

---

### 🔹 Step 3: Apply NSG Rules to Restrict Access

Now if we want to allow our VM to access only a **specific IP of Google**, we must overwrite the default outbound route.  

#### 1. Deny Any Default Outbound Rule
This rule blocks all outbound connections.  

📷 *Refer to Screenshot 5: Deny Any Default Outbound Rule*  
![17_Internet_Gateway_Azure_5](https://github.com/user-attachments/assets/727130c5-6e45-436b-9f19-72a9019649a7)

After applying this rule, the VM can no longer ping google.com.  

📷 *Refer to Screenshot 6: Ping Failure after Deny Rule*  
![17_Internet_Gateway_Azure_6](https://github.com/user-attachments/assets/be79813a-3d65-4e71-8e79-6b574662956c)

#### 2. Allow Specific Google IP
Next, add a rule to **allow only the specific Google IP** that you want to permit.  

📷 *Refer to Screenshot 7: Allow Specific IP Rule*  
![17_Internet_Gateway_Azure_7](https://github.com/user-attachments/assets/5d6459ea-9922-428e-9b16-0ac9f92b8982)

Now the VM can successfully ping only that specific Google IP.  

📷 *Refer to Screenshot 8: Successful Ping to Specific IP*  
![17_Internet_Gateway_Azure_8](https://github.com/user-attachments/assets/f321d9ed-0631-4e37-a73c-17cdd55562c2)

---

## 🧱 Scenario 2: Restrict VM Access to Only Personal Laptop

If you want the VM to be accessible only from your personal laptop:  

1. Identify your laptop’s **public IP** (use https://whatismyipaddress.com).  
2. In the VM’s NSG **Inbound Rules**, add a rule with your laptop IP as the **source**.  
3. Deny all other inbound sources to restrict access.  

📷 *Refer to Screenshot 9: Restricting Inbound Access to Laptop Only*  
![17_Internet_Gateway_Azure_9](https://github.com/user-attachments/assets/eb5830c8-9c87-4cae-bb88-23f9c093ff1b)

Now, only your personal laptop can connect to the VM.

---

## ✅ Suggested Wiki Page Title  
**Azure – Internet Access Control using NSG Rules (Outbound & Inbound Scenarios)**
