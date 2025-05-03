## Scenario 1 : Reaching to any specific IP of Google

By default Azure Internet Gateway gets attached to VM, when we create a VM on a public subnet.

So if we want to allow any specific IP to access internet, we can follow the below steps.

VNet
We have a VNet created on a Public Subnet

![17_Internet_Gateway_Azure_1](https://github.com/user-attachments/assets/f9a3ea1a-96be-4baa-89d7-46d4ce7ef25e)

Virtual Machine
![17_Internet_Gateway_Azure_2](https://github.com/user-attachments/assets/d23bb847-3edc-4f0c-987f-05d903da88ca)

Network Settings
Below are the default network settings
![17_Internet_Gateway_Azure_3](https://github.com/user-attachments/assets/0ee7a214-b082-41e5-8db8-4f7f6a59887b)

We can see we are able to ping all the IP’s of google.com
![17_Internet_Gateway_Azure_4](https://github.com/user-attachments/assets/6ffc3bf0-7475-43c7-b42e-3ff62b1e6836)


Now if we want to allow our VM to access any specific IP of google, we have to overwrite this default route, for that we have to add below port rules in the VM’s Network Settings

1. Firstly we have to Deny Any Default Outbound rule, which will overwrite the default route

![17_Internet_Gateway_Azure_5](https://github.com/user-attachments/assets/727130c5-6e45-436b-9f19-72a9019649a7)

After adding this rule, we can see that now we are not able to ping google.com

![17_Internet_Gateway_Azure_6](https://github.com/user-attachments/assets/be79813a-3d65-4e71-8e79-6b574662956c)


2. Now we have to allow this specific IP of google from which we want the access to internet, add below rule.

![17_Internet_Gateway_Azure_7](https://github.com/user-attachments/assets/5d6459ea-9922-428e-9b16-0ac9f92b8982)


We have added the specific IP of google into the rule and now we can see we able to ping that specific IP

![17_Internet_Gateway_Azure_8](https://github.com/user-attachments/assets/f321d9ed-0631-4e37-a73c-17cdd55562c2)


## Scenario 2: Reaching to VM from Personal Laptop Only

For connecting to the VM from only our personal laptop , then we have to add a rule and give the source to our IP only.

Now we can only connect to VM through our personal laptop only.

![17_Internet_Gateway_Azure_9](https://github.com/user-attachments/assets/eb5830c8-9c87-4cae-bb88-23f9c093ff1b)







