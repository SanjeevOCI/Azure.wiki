# Install Application in Bastion Server & Validate Connectivity (Azure)

This lab demonstrates how to set up a Bastion server in Azure, install an application (Apache HTTPD), configure firewall rules, and validate connectivity through an Application Gateway.

---

## 1. Create Resource Group
Create a Resource Group for the Application Gateway.

![Resource Group Creation](https://github.com/user-attachments/assets/b444a87b-b4ec-4652-8c4b-d3abf12500df)

---

## 2. Create Virtual Network
Create a Virtual Network (VNet) for the Application Gateway.  
Also create **two subnets** inside the VNet — one for the Application Gateway and one for backend servers.

![Virtual Network & Subnets](https://github.com/user-attachments/assets/8b7ab1ac-ae52-4c8c-90e2-c2d40f6c148e)

---

## 3. Create Virtual Machine
Deploy a Virtual Machine inside the backend subnet. This VM will host the application.

![Virtual Machine Creation](https://github.com/user-attachments/assets/68138ff9-0e23-438c-9331-c3a343d73a67)

---

## 4. Configure VM for Application
After creating the VM, follow these steps to install and configure Apache HTTPD and firewall rules:

1. **Install and enable HTTPD service**
   ```bash
   sudo yum install httpd -y    # for RHEL/CentOS
   sudo systemctl enable httpd
   sudo systemctl start httpd
   ```

2. **Create index file**
   ```bash
   echo "Welcome to Azure Bastion App Server" | sudo tee /var/www/html/index.html
   ```

3. **Install and configure firewalld**
   ```bash
   sudo apt install firewalld -y
   sudo systemctl enable firewalld
   sudo systemctl start firewalld
   firewall-cmd --state
   firewall-cmd --permanent --add-port=80/tcp
   firewall-cmd --reload
   firewall-cmd --list-ports
   ```

4. **Verify service and firewall configuration**

---

## 5. Screenshots of Configuration
Below are screenshots illustrating the steps performed inside the VM:

- Installing HTTPD and creating index file  
  ![Install HTTPD](https://github.com/user-attachments/assets/85cb7f88-88fb-4b32-939d-d8995baa4dba)  
  ![Index File](https://github.com/user-attachments/assets/e2f3b4cf-a00f-4361-947e-1d5b5c229d01)

- Enabling and starting firewalld  
  ![Enable Firewalld](https://github.com/user-attachments/assets/720ec100-2abe-4225-8331-5b9373877ee9)  
  ![Firewall Active](https://github.com/user-attachments/assets/a73410ae-57f7-481e-9e61-a2d79a9bdb5a)

- Adding firewall port rules  
  ![Add Port 80](https://github.com/user-attachments/assets/44184820-dfcf-4db7-9bd4-506c2ac1d663)  
  ![Firewall Reload](https://github.com/user-attachments/assets/1a8aee7f-80f8-4c1a-bef8-201c42db3336)  
  ![Firewall Port Verification](https://github.com/user-attachments/assets/f467c5d6-296c-4550-a9a0-68cf62602f33)

- Final verification of connectivity  
  ![Final Check 1](https://github.com/user-attachments/assets/54309d77-f8cd-46e4-8bde-4f7d22a58851)  
  ![Final Check 2](https://github.com/user-attachments/assets/5cee2de0-940c-49c3-aafa-366fe9e2088a)  
  ![Final Validation](https://github.com/user-attachments/assets/4e75e11e-5a47-409e-a01f-8a9e8bfb677f)

---

## ✅ Summary
- Created Resource Group, VNet, Subnets, and VM  
- Installed Apache HTTPD on Bastion server  
- Configured firewall rules to allow port 80  
- Validated application connectivity successfully  

---
