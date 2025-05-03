## Create Resource Group

Create a Resource Group for the Application Gateway.


## Create Virtual Network
Create a Virtual Network for the Application Gateway.


Now we also have to create two Subnets of Vnet



## Create a Public IP Address
Create a Public IP for the Application Gateway.



## Create Application Gateway
Now we have have to create the Application Gateway , Fill the Basic Part.


In the Frontends section, select the Public IP


In the Backends section, Click on Add a Backend Pool


Fill the below details and click on Add


Now we can see the backend pool is Added.


Click on Next, In the Configuration section, we will connect the frontends and backend pools


Click on Add a routing role, Now In Listener section, fill the below details ,


And in Backend Targets section, select the Backend Target and for Backend Settings, click on Add new


Fill the below details in Backend settings,


Now we have added both the Listener and Backend Targets, Click on Add.


Now the Routing rule is added.

Click on Next , Review and Create.



It will take 5 mins to get created, after that we can see the Application Gateway is created,



## Create a Virtual Machine

Create a Virtual Machine for the Application Gateway.


After creating the VM, we need to follow the below steps :

Install and Enable httpd service in VM.
Create an index file (/var/www/html/index.html)
Enable firewalld service in VM.
Add port 80 in firewall.



Select the Backend Pool,


Select the Backend targets and click on save.


Now we will try to open the link - http://48.216.147.254/index.html



