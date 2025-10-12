# OCI–Azure Interconnect: End-to-End Private Connectivity

## 🧭 Objective
Establish a **private, high-speed connection between OCI and Azure** using OCI FastConnect and Azure ExpressRoute.

## 📋 Prerequisites
- OCI tenancy with permissions to create DRG, FastConnect, and Virtual Circuits.
- Azure subscription with permissions for ExpressRoute setup.
- Existing VCN (OCI) and VNet (Azure) with non-overlapping CIDRs.
- Admin access to both portals.


---

![FastConnect to ExpressRoute_1](https://github.com/user-attachments/assets/7549fdf9-7168-4454-b797-734d2cf5620c)

![FastConnect to ExpressRoute_2](https://github.com/user-attachments/assets/c21cdf7c-ea3e-4456-975c-dfaad49eb685)

![FastConnect to ExpressRoute_3](https://github.com/user-attachments/assets/fe3919a5-8487-4f34-94a2-a22a568ede18)

![FastConnect to ExpressRoute_4](https://github.com/user-attachments/assets/349f5716-758c-4513-b5cc-f987e0ed51c8)

![FastConnect to ExpressRoute_5](https://github.com/user-attachments/assets/1d46cbcc-7553-468e-86e1-27ecda3ef314)

![FastConnect to ExpressRoute_6](https://github.com/user-attachments/assets/305c1746-c41d-4c59-bee2-81f0fe862102)

![FastConnect to ExpressRoute_7](https://github.com/user-attachments/assets/0379fd7e-f567-43aa-bfcf-4002b2afb873)

![FastConnect to ExpressRoute_8](https://github.com/user-attachments/assets/b2736476-e508-43e8-926d-1f80b74d49f0)

![FastConnect to ExpressRoute_9](https://github.com/user-attachments/assets/b753d65f-f438-45fd-a0f8-923a66bf8d91)

![FastConnect to ExpressRoute_10](https://github.com/user-attachments/assets/af6b20cb-5dc2-4035-896b-9fa4351088ee)

![FastConnect to ExpressRoute_11](https://github.com/user-attachments/assets/39a46e67-3278-4c71-8580-e4b370fc5750)

![FastConnect to ExpressRoute_12](https://github.com/user-attachments/assets/d2ad29b9-ecd7-4ec3-916b-835929246e9a)

![FastConnect to ExpressRoute_13](https://github.com/user-attachments/assets/be3da265-9b73-4a39-a0b0-404c0b5afe54)

![FastConnect to ExpressRoute_14](https://github.com/user-attachments/assets/d596332d-423c-4947-92b4-01c9e9b0efe6)

![FastConnect to ExpressRoute_15](https://github.com/user-attachments/assets/d2d266de-cab1-4f79-a881-71ee2ceb5a00)

![FastConnect to ExpressRoute_16](https://github.com/user-attachments/assets/d7056905-1900-4f64-b5f7-0b7355b42640)

![FastConnect to ExpressRoute_17](https://github.com/user-attachments/assets/0becaa7f-c52e-4b19-89ca-39c1c7f3b938)

![FastConnect to ExpressRoute_18](https://github.com/user-attachments/assets/0da4734a-7842-4a67-95a9-279736817cb9)

![FastConnect to ExpressRoute_19](https://github.com/user-attachments/assets/77eb007a-e531-4c0b-95a3-6952a737ed60)

![FastConnect to ExpressRoute_20](https://github.com/user-attachments/assets/6c2f48eb-452f-43f0-b284-64b68bdd27fb)

![FastConnect to ExpressRoute_21](https://github.com/user-attachments/assets/31de14bb-2800-446c-a49f-6d97a877c139)

![FastConnect to ExpressRoute_22](https://github.com/user-attachments/assets/d47f4255-94f3-4f89-9977-552c6e3429b9)

![FastConnect to ExpressRoute_23](https://github.com/user-attachments/assets/22e57dcf-cd5c-4ac0-9302-e48de486979a)

![FastConnect to ExpressRoute_24](https://github.com/user-attachments/assets/7dde127e-0a31-40b6-9a0b-8534eba7e62b)

![FastConnect to ExpressRoute_25](https://github.com/user-attachments/assets/49043690-84c8-4f03-af2d-2eb98c5fdeb4)

![FastConnect to ExpressRoute_26](https://github.com/user-attachments/assets/aa0a04d0-2b69-4867-8ef7-11bca4256605)

![FastConnect to ExpressRoute_27](https://github.com/user-attachments/assets/57b9cc1b-a832-4be7-bb28-762ef753b0c4)

![FastConnect to ExpressRoute_28](https://github.com/user-attachments/assets/22469028-a45b-4440-8d20-53039a750fb3)

![FastConnect to ExpressRoute_29](https://github.com/user-attachments/assets/521b356a-8904-4b02-8989-3858963cd7e2)

![FastConnect to ExpressRoute_30](https://github.com/user-attachments/assets/c2e057bb-fb0d-402b-8a46-55795a9f7888)

![FastConnect to ExpressRoute_31](https://github.com/user-attachments/assets/2f3eb973-fb0f-4728-983c-36947410fae7)

![FastConnect to ExpressRoute_32](https://github.com/user-attachments/assets/cefff6f4-493e-425f-b33b-f2b45506f51f)

![FastConnect to ExpressRoute_33](https://github.com/user-attachments/assets/ceb3a4d1-98fa-41d8-b84b-67377329a7e0)

![FastConnect to ExpressRoute_34](https://github.com/user-attachments/assets/8ea6077b-20c5-41cb-a335-ac980095888d)

![FastConnect to ExpressRoute_35](https://github.com/user-attachments/assets/b47974f7-0654-42d0-8381-4d7b37db142e)

![FastConnect to ExpressRoute_36](https://github.com/user-attachments/assets/297ed2b4-327a-45f8-8240-17e3d01c2547)

![FastConnect to ExpressRoute_37](https://github.com/user-attachments/assets/fbbbde3c-16f6-4397-ba02-166522151aa3)

![FastConnect to ExpressRoute_38](https://github.com/user-attachments/assets/1fd08c36-3bc6-40b9-9716-db03d85e7679)

![FastConnect to ExpressRoute_39](https://github.com/user-attachments/assets/d5f12b79-09b9-49db-b95e-7763e73379f1)

![FastConnect to ExpressRoute_40](https://github.com/user-attachments/assets/cfa6be32-366e-4124-a8b2-7eadf231bd5a)

![FastConnect to ExpressRoute_41](https://github.com/user-attachments/assets/00796d07-bc9a-42d7-8d32-240ec26b0173)

![FastConnect to ExpressRoute_42](https://github.com/user-attachments/assets/13d480ed-dc8f-488c-bc94-6b5cbb9c3146)

![FastConnect to ExpressRoute_43](https://github.com/user-attachments/assets/0ad047ad-7378-4197-9198-bd95eed74863)

![FastConnect to ExpressRoute_44](https://github.com/user-attachments/assets/eac33512-5a4f-475c-b131-feb30c975a97)

![FastConnect to ExpressRoute_45](https://github.com/user-attachments/assets/e7af6bb1-c118-4910-b028-d2661aa0e89b)

![FastConnect to ExpressRoute_46](https://github.com/user-attachments/assets/3e24fed9-0d2f-4b78-b3a1-871315a6cbf1)

![FastConnect to ExpressRoute_47](https://github.com/user-attachments/assets/d9ff01ee-e330-4ed7-9a92-68c986208ad7)

![FastConnect to ExpressRoute_48](https://github.com/user-attachments/assets/ce77fa77-58a1-4388-9270-aed383730361)

![FastConnect to ExpressRoute_49](https://github.com/user-attachments/assets/02603fab-2a70-40dd-bb09-3af6ff09a922)

![FastConnect to ExpressRoute_50](https://github.com/user-attachments/assets/66403017-bb03-43ee-aee2-ffa3debfa2c2)

![FastConnect to ExpressRoute_51](https://github.com/user-attachments/assets/eff6bcbe-95f5-418d-906d-9c1f6aaa8744)

![FastConnect to ExpressRoute_52](https://github.com/user-attachments/assets/1e9b862d-dfca-49d5-a1e3-5a312a8bb19e)

### Validation
- Launch a test **VM in OCI** and **VM in Azure**.  
- SSH or ping between the two private IPs.  
- Use `traceroute` or `tracert` to verify path via FastConnect/ExpressRoute.

![Ping Validation](images/oci-azure-interconnect/08-ping-validation.png)

### Cleanup (Optional)
- Delete Virtual Circuit, DRG, ExpressRoute circuit if this was a lab setup.

---

## 📝 Troubleshooting
- **VCN/VNet CIDR Overlap** → Ensure distinct IP ranges.  
- **Circuit not provisioning** → Check provider selection and authorization key.  
- **Routing issues** → Verify DRG & Route Table entries on both sides.

---

## 📚 References
- [OCI FastConnect Documentation](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/fastconnectpartner.htm)  
- [Azure ExpressRoute Documentation](https://learn.microsoft.com/en-us/azure/expressroute/)  
- [OCI–Azure Interconnect Overview](https://www.oracle.com/cloud/networking/azure-interconnect/)

