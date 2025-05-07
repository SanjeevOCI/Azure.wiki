### Creating a Key Vault
---

From the left-hand menu, select “All Services” then in the “Security” section , select Key Vault and click on Create.

image

Fill in the required details and click on “Review+Create” and Create.

image

We can now see the Key Vault is created,

image

### Create a Key in the Key Vault
---

In the Azure Portal, Go to “Key Vaults” and select the Key Vault.

In the Key Vault settings, select “Keys” and click on “+Generate/Import”.

image

Fill the required details and click on “Create”.

image

We can see the key is created.

image

### Rotate the Key
---

In the Key Vault settings, select “Keys”, and select the key which we want to rotate. Click on “New Version”.

image

Fill the required details and click on “Create”.

image

We can now see the new key is created,

image

### Automate Key Rotation
---

We also have an option to automate this key rotation.

For this we have to go into key we want to rotate and click on “Rotation Policy”.

image

Select the rotation policy and “Enable” auto rotation.

image

Click on Save and then the key will be automatically rotated as per the rotation policy.