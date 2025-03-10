We need to connect OCI Hub instance with Azure Hub Instance

1. Go to OCI --> HUB VCN --> Public Subnet --> Add the below rule in public subnet to allow connection from Azure HUB Bastion Server

![10_OCI_Azure_Interconnect_1](https://github.com/user-attachments/assets/e620033f-d925-4ad1-98fe-7168654979d6)

![10_OCI_Azure_Interconnect_2](https://github.com/user-attachments/assets/6912a580-4d60-4655-ba38-aa204a7e3e5c)

![10_OCI_Azure_Interconnect_3](https://github.com/user-attachments/assets/915d8819-2c27-4166-b89b-d0749f9ea5a7)

![10_OCI_Azure_Interconnect_4](https://github.com/user-attachments/assets/7f561117-bbc2-4f3d-b308-87bc5914d531)


2. Now add the Route rule for Azure Hub in Public Subnet

![10_OCI_Azure_Interconnect_5](https://github.com/user-attachments/assets/366bba9e-32bf-4db6-b49f-ace52b3e4213)

![10_OCI_Azure_Interconnect_6](https://github.com/user-attachments/assets/b769c568-9c79-4297-8f54-437b6fcdf3c4)

![10_OCI_Azure_Interconnect_7](https://github.com/user-attachments/assets/f6027a56-7b30-4b4c-b1f2-8345c98fb0df)

![10_OCI_Azure_Interconnect_8](https://github.com/user-attachments/assets/e5596420-5379-4edc-a297-99ad9f957fff)


3. In Azure, create inbound rule in HUb Bastion server

![10_OCI_Azure_Interconnect_9](https://github.com/user-attachments/assets/2717210d-f06e-4cfa-9382-100c2cd077e8)

![10_OCI_Azure_Interconnect_10](https://github.com/user-attachments/assets/497c0495-cc61-4901-ab6a-9e4e402d51f5)



4. Creating ExpressRoute In Azure

![10_OCI_Azure_Interconnect_14](https://github.com/user-attachments/assets/360593b1-7a27-41c2-9f7a-da4349a1a79a)

![10_OCI_Azure_Interconnect_15](https://github.com/user-attachments/assets/92880212-11f7-4592-902a-8b6aadb3582f)

![10_OCI_Azure_Interconnect_16](https://github.com/user-attachments/assets/cd7fe079-f9f7-419d-845c-0baa69de8ed1)

![10_OCI_Azure_Interconnect_17](https://github.com/user-attachments/assets/095c5607-5ac8-4cef-8f70-1e10b8e9d331)



5. Create FastConnect In OCI


![10_OCI_Azure_Interconnect_11](https://github.com/user-attachments/assets/525d0a9d-a677-4676-9001-e6292b306139)

![10_OCI_Azure_Interconnect_12](https://github.com/user-attachments/assets/cf9d7ffd-be3c-4553-a7fb-442796f34239)

![10_OCI_Azure_Interconnect_13](https://github.com/user-attachments/assets/a347a42a-76fa-45c0-9358-03a0b8decfd7)









