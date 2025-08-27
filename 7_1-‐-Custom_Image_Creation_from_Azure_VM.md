# Creating an Image from an Azure VM

Before creating an image, **ensure that the Virtual Machine (VM) is in a stopped (deallocated) state**. Azure does not allow image creation from a running VM.

---

## Steps to Create the Image

### 1. Stop the VM
1. Navigate to the **Azure Portal**.
2. Go to **Virtual Machines** and select the target VM.
3. Click **Stop** to deallocate the VM resources.

![Stop VM](https://github.com/user-attachments/assets/cc6a3833-8e90-46b5-b1f7-3df898cf5746)

---

### 2. Navigate to Capture Option
1. From the VM overview page, go to the **Settings** section in the left panel.
2. Click on **Capture** to start the image creation process.

![Navigate to Capture](https://github.com/user-attachments/assets/196fd900-a448-434f-910e-f4cd004cbc12)

---

### 3. Configure Image Details
1. **Resource Group:** Select the resource group where the image will be stored.  
2. **Image Name:** Provide a unique and meaningful name for the image.  
3. **Region:** Ensure it matches your VM’s region.  
4. **OS State:** Select **Generalized** or **Specialized**:
   - **Generalized**: If you ran `sysprep` to remove machine-specific info.
   - **Specialized**: To keep existing settings and accounts.  
5. **Tags (Optional):** Add relevant tags for easier identification.

![Configure Image Details](https://github.com/user-attachments/assets/de0986b2-079f-4336-8680-b9e968848ce9)

---

### 4. Review and Create
1. Review your selections in the **Review + Create** tab.  
2. Click **Create** to start the image capture process.  
3. Once completed, the image will be available under **Images** in the selected resource group.

![Review and Create](https://github.com/user-attachments/assets/2b9df5aa-95f3-4e8d-8d34-794dd906f784)

---

### 5. Deploy a VM from the Captured Image
1. Go to **Images** in your resource group.  
2. Select the newly created image.  
3. Click **+ Create VM** to launch a new VM using the captured image.  
4. Configure size, networking, and other details as required.  
5. Deploy the VM.

![Deploy from Image](https://github.com/user-attachments/assets/e4ac5409-8abd-47b2-8ee8-3af0bd53f547)

---

### 6. Verify the New VM
Once deployed, ensure the VM boots correctly and verify configurations.

![Verify VM](https://github.com/user-attachments/assets/0589758a-457d-44e5-90bd-b083af017e76)

---

## Notes
- Ensure you have the necessary permissions to create and manage images.  
- Captured images incur storage costs. Delete unused images to optimize costs.  
- If you want to retain the public IP and networking configuration, reserve those resources separately.  
