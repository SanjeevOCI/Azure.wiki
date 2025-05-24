Certainly! Here’s a **step-by-step guide to send data from an Azure VM to Azure Blob Storage** (an alternative to using Storage Gateway/SGW):

---

### **1. Create an Azure Storage Account and Blob Container**

1. **Go to Azure Portal** > **Storage accounts** > **Create**.
2. Fill in the required details (resource group, name, region, etc.).

![30_Send-data-to-blob-storage-from-instance_1](https://github.com/user-attachments/assets/b9016c21-5e63-497e-bca8-6e0cb19e9e85)

3. Once created, open the storage account.
4. Under **Data storage**, select **Containers**.
5. Click **+ Container**, give it a name (e.g., `mycontainer`), and set access level (private is recommended).

![30_Send-data-to-blob-storage-from-instance_2](https://github.com/user-attachments/assets/99a7ca5a-d059-4716-a87c-e57be698b3a4)
![30_Send-data-to-blob-storage-from-instance_3](https://github.com/user-attachments/assets/f9da81f3-dd86-4d8f-ad0c-add77d458617)
![30_Send-data-to-blob-storage-from-instance_4](https://github.com/user-attachments/assets/759eedac-88f0-42ac-a57e-32c6e2e2d113)


---

### **2. Get Storage Account Access Key or SAS Token**

1. In the storage account, go to **Access keys** (for key) or **Shared access signature** (for SAS).
2. Copy the **key** or generate and copy a **SAS token**.

---

### **3. Install Azure CLI or AzCopy on the VM**

**Option A: Using AzCopy (Recommended for file transfers)**
- Download and install AzCopy on your VM:  
  [AzCopy Download](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10#download-azcopy)
- Extract and add AzCopy to your system PATH.

**Option B: Using Azure CLI**
- Install Azure CLI if not already present:  
  [Azure CLI Install](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)

---

### **4. Upload Data from VM to Blob Storage**

#### **A. Using AzCopy**

**Command Example (using Access Key):**
```bash
azcopy copy "/path/to/local/file.txt" "https://<storageaccount>.blob.core.windows.net/<container>/<blobname>?<SAS_token>" --recursive=false
```
- Replace `<storageaccount>`, `<container>`, `<blobname>`, and `<SAS_token>` with your values.

**Command Example (using Account Key):**
```bash
azcopy copy "/path/to/local/file.txt" "https://<storageaccount>.blob.core.windows.net/<container>/<blobname>" --account-key "<your_account_key>"
```

#### **B. Using Azure CLI**

**Login (if using Azure AD):**
```bash
az login
```

**Upload File:**
```bash
az storage blob upload \
  --account-name <storageaccount> \
  --container-name <container> \
  --name <blobname> \
  --file /path/to/local/file.txt \
  --account-key <your_account_key>
```

---

### **5. Verify Upload**

- Go to the Azure Portal > Storage Account > Container.
- Confirm your file appears in the blob container.

---

### **Summary Table**

| Step | Action                                   | Tool/Command Example                                                                 |
|------|------------------------------------------|--------------------------------------------------------------------------------------|
| 1    | Create Storage Account & Container       | Azure Portal                                                                         |
| 2    | Get Access Key or SAS Token              | Azure Portal                                                                         |
| 3    | Install AzCopy or Azure CLI on VM        | Download from Microsoft                                                              |
| 4    | Upload Data                              | `azcopy copy ...` or `az storage blob upload ...`                                    |
| 5    | Verify Upload                            | Azure Portal                                                                         |

---

**This method is a direct, secure, and efficient alternative to Storage Gateway for sending data from a VM to Azure Blob Storage.**

