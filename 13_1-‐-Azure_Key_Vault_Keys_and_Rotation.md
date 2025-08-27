# 13 ‐ Azure_Key_Vault_Keys_and_Rotation

This guide walks through creating an **Azure Key Vault**, generating a **Key**, handling **RBAC permission issues**, and setting up **manual and automated key rotation**.

---

## 1) Create a Key Vault

From the Azure Portal, go to **All services → Security → Key vaults → Create**.

![Create Key Vault – Start](https://github.com/user-attachments/assets/e1fdcb83-13f3-485d-b6ab-085ab63d488e)

Fill in the required details (Subscription, Resource group, Vault name, Region), then click **Review + create → Create**.

![Create Key Vault – Basics](https://github.com/user-attachments/assets/f59f9fa9-4d0e-4b72-bb27-efdfdf3be0ec)

Once deployment completes, the Key Vault is ready.

![Key Vault Created](https://github.com/user-attachments/assets/021b9be1-8b0d-495c-92d3-d7070e6abdd9)

---

## 2) Generate/Import a Key

Navigate to **Key vaults → <your vault> → Keys → + Generate/Import**.

![Keys – Generate/Import](https://github.com/user-attachments/assets/7c4c7ecd-063b-4dbe-80a2-047f27e1694c)

### If you see an RBAC error
> *“The operation is not allowed by RBAC…”* — Your user/service principal lacks Key Vault permissions.

**Step A:** Check access model under **Access configuration** (Azure RBAC vs Vault access policy).

![Access Configuration – Model](https://github.com/user-attachments/assets/4ea42ea9-c3a3-497e-b266-43162f9a3be4)

**Step B:** If using **Azure RBAC**, assign a role (e.g., **Key Vault Administrator** for full access, or **Key Vault Crypto Officer** for keys).

Go to **Access control (IAM) → + Add → Add role assignment → Key Vault Administrator → Select member → Review + assign**.

![IAM – Add Role Assignment](https://github.com/user-attachments/assets/d3025bfe-5f15-4280-9e90-42721a5e998e)

![IAM – Role Assigned](https://github.com/user-attachments/assets/9b690f17-478b-4921-ab46-764e03e1a71f)

> **Note:** RBAC changes can take **5–10 minutes** to propagate.

**Step C:** Retry **Keys → + Generate/Import**. Fill in key details (name, type, size, operations) → **Create**.

![Generate Key – Form](https://github.com/user-attachments/assets/31be0914-4c64-465a-8e02-518f3f38846b)

![Key Created – Version](https://github.com/user-attachments/assets/74114217-2ee8-4491-84c6-d9ebbe4c7e34)

You should now see the key listed.

![Key Listed](https://github.com/user-attachments/assets/386daca9-fff7-47e8-b2b0-db73a18bfdb9)

---

## 3) Manually Rotate a Key (New Version)

Go to **Keys → <your key> → New version**.

![Key – New Version](https://github.com/user-attachments/assets/c7360c1f-073e-451f-a21c-33cecfafa7d7)

Provide rotation parameters (algorithm/size as needed) → **Create**.

![Create New Version](https://github.com/user-attachments/assets/cf99a575-ec19-4d3e-b1af-ca038067d70c)

The new version appears in the key’s versions list.

![New Version Visible](https://github.com/user-attachments/assets/12ddfa56-72bc-4b69-b81b-13f9d1ab6375)

---

## 4) Automate Key Rotation (Rotation Policy)

Open the key → **Rotation policy**.

![Open Rotation Policy](https://github.com/user-attachments/assets/b6244b25-17c7-4e41-987c-4b660d5e8207)

Enable auto-rotation and set the rotation/expiry rules (e.g., rotate every N days, set expiry).

![Enable Auto Rotation](https://github.com/user-attachments/assets/a088a653-0d19-447b-927e-53b921a23090)

Click **Save** to apply the policy.

![Rotation Policy Saved](https://github.com/user-attachments/assets/8b4194a0-75e9-421a-9d67-4d6585086ca3)

---

## Notes & Best Practices

- **Access model:** Prefer **Azure RBAC** for centralized control; use **Vault access policy** only when needed for legacy scenarios.
- **Least privilege:** Assign the smallest role needed (e.g., Crypto Officer for key-only operations).
- **Propagation delay:** Allow **5–10 minutes** after new RBAC assignments.
- **Rotation:** Enforce rotation via policy; ensure downstream apps can discover **latest key version**.
- **Backups:** Export key backups (where permitted) and secure storage of secrets separately.
