# Azure 3-Tier Architecture — App Gateway (Web) + App VM + Database

**File:** `Azure-3-Tier-Architecture-AppGW-Web-App-DB.md`  
**Goal:** Deploy a production-style **3-tier** app on Azure with **Application Gateway (L7) in Web tier**, a **Linux App VM** hosting a simple Flask app in the App tier, and a **database** in the DB tier (choose **Azure Database for PostgreSQL Flexible Server** or **Azure SQL**). Validate end-to-end traffic through App Gateway → App VM → DB.

---

## ✅ Prerequisites

- Azure subscription Owner/Contributor permissions  
- Azure Portal access + Azure CLI installed (optional)  
- Basic understanding of VNets, subnets, NSGs, and PaaS DB services  
- Local SSH key pair (or generate in portal)  
- Replace placeholders like `<rg>`, `<region>`, `<vnetCidr>`, `<appSubnetCidr>`, `<dbSubnetCidr>`, `<appvm-ip>`, `<db-admin>`, `<db-pass>`.

---

## 🗂 Table of Contents

1. [Architecture](#1-architecture)  
2. [Create Resource Group](#2-create-resource-group)  
3. [Networking: VNet & Subnets](#3-networking-vnet--subnets)  
4. [Network Security Groups (NSGs)](#4-network-security-groups-nsgs)  
5. [Create Database (DB Tier)](#5-create-database-db-tier)  
6. [Create App VM (App Tier)](#6-create-app-vm-app-tier)  
7. [Install App & Connect to DB](#7-install-app--connect-to-db)  
8. [Create Application Gateway (Web Tier)](#8-create-application-gateway-web-tier)  
9. [Backend Pool, Health Probe & Rule](#9-backend-pool-health-probe--rule)  
10. [Security Rules Recap](#10-security-rules-recap)  
11. [Validation](#11-validation)  
12. [Cleanup](#12-cleanup)  
13. [Troubleshooting](#13-troubleshooting)  
14. [References](#14-references)

---

## 1) Architecture

**Web Tier:** Azure **Application Gateway** (Public) in **WebSubnet**  
**App Tier:** **Linux VM** (Flask app) in **AppSubnet** (private)  
**DB Tier:** **Azure Database** (Private access recommended) in **DbSubnet**

Client → Public IP (App Gateway) → Backend Pool (App VM:5000) → DB (private)

**Image placeholder:**  
![High-level architecture](images/azure-3tier/01-arch.png)  
*Expected Result:* You understand the target topology and components.

---

## 2) Create Resource Group

**Azure Portal:**  
- Navigate: **☰ → Resource groups → Create**  
- Fill in the required details:
   - **Subscription**: Select your subscription.
   - **Resource Group**: Enter a name (e.g., `3_Tier_RG`).
   - **Region**: Choose a region (e.g., `East US`).
- Click **Review + Create**, then **Create**.

**Image placeholders:**  
<img width="772" height="224" alt="Azure_3_Tier_RG_1" src="https://github.com/user-attachments/assets/35389971-af47-4bb4-bbcf-a9ccb273d104" />

*Expected Result:* Resource group `3_Tier_RG` is created.

---

## 3) Networking: VNet & Subnets

**VNet & three subnets (recommended CIDRs):**
- VNet: `<vnetCidr>` (e.g., `172.16.0.0/16`)
- **Spoke_Web_Subnet:** `172.16.1.0/24` (for App Gateway; must be dedicated)
- **Spoke_App_Subnet:** `172.16.2.0/24`
- **Spoke_DB_Subnet:** `172.16.3.0/24`

**Azure Portal:**  
- **☰ → Virtual networks → Create**  
- Name: `Spoke_VNet` | Address space: `172.16.0.0/16`  
- Add subnets: `Spoke_Web_Subnet` (dedicated to AppGW), `Spoke_App_Subnet`, `Spoke_DB_Subnet` → **Create**

**Image placeholders:**  
<img width="758" height="260" alt="Azure_3_Tier_Vnet_3_Subnets_2" src="https://github.com/user-attachments/assets/17cc0d0b-9024-4878-88eb-dde533bffa8f" />

*Expected Result:* A VNet with 3 subnets is provisioned.

---

## 4) Network Security Groups (NSGs)

Create **three NSGs** and associate with subnets:

- **nsg-web:** allow inbound **80** (HTTP) from Internet to AppGW  
- **nsg-app:** allow inbound **5000** from WebSubnet (AppGW)  
- **nsg-db:** allow **DB port** from AppSubnet only  
  - PostgreSQL: **5432**  
  - Azure SQL: only via **private endpoint**/service-managed

**Azure Portal:**  
- **☰ → Network security groups → Create** x3  
- For each subnet: **VNet → Subnets → Associate NSG**

**Image placeholders:**  
![Create NSG](images/azure-3tier/05-nsg.png)  
![Associate NSG](images/azure-3tier/06-assoc-nsg.png)

*Expected Result:* NSGs created & associated; least-privilege rules added.

---

## 5) Create Database (DB Tier)

Choose one:
### Option A — Azure Database for PostgreSQL Flexible Server
- **☰ → Azure Database for PostgreSQL flexible server → Create**
- Deployment: **Flexible server** | Compute tier: Burstable/General Purpose
- Auth: admin: `<db-admin>` / password: `<db-pass>`
- Networking: **Private access** in **DbSubnet** (recommended)
- **Create**

**Image placeholders:**  
![Create Postgres](images/azure-3tier/07-db-create-postgres.png)  
![DB Networking](images/azure-3tier/08-db-networking.png)

*Expected Result:* Postgres flexible server running in DbSubnet (private).

**Create DB & Table (from App VM later):**
```bash
# Example using psql; install when on VM
# sudo dnf install -y postgresql
# psql "host=<PG_HOST> dbname=postgres user=<db-admin> password=<db-pass> sslmode=require"
CREATE DATABASE appdb;
\c appdb
CREATE TABLE my_table (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  age INT
);
```

Option B — Azure SQL Database (alt)
☰ → SQL databases → Create → Single database

Server: create new | Pricing: Basic/GP

For private connectivity: create Private Endpoint in DbSubnet.

Create table later via sqlcmd/Azure Data Studio.

---

## 6) Create App VM (App Tier)
☰ → Virtual machines → Create → Azure virtual machine

Image: Oracle Linux 8/9 or Ubuntu LTS

VNet: vnet-3tier | Subnet: AppSubnet

NIC: no public IP (private only)

Inbound port rules: None (traffic only via AppGW/NSG)

Create

Image placeholders:

Expected Result: App VM deployed in AppSubnet, private IP only.

---

## 7) Install App & Connect to DB
Connect to App VM (via Bastion or Azure CLI SSH)

☰ → Virtual machines → App VM → Connect → Bastion (recommended)

Install Python & Flask app

bash
Copy code
# On App VM
```
sudo dnf install -y python3-pip || sudo apt-get update && sudo apt-get install -y python3-pip
pip3 install --upgrade pip
pip3 install flask psycopg2-binary  # postgres driver
```

Create simple app /var/www/html/app.py:

```
python
Copy code
from flask import Flask, render_template_string, request
import psycopg2, os

app = Flask(__name__)

DB_HOST = os.getenv("DB_HOST")        # e.g., <pg-flexible-server>.postgres.database.azure.com
DB_NAME = os.getenv("DB_NAME", "appdb")
DB_USER = os.getenv("DB_USER")        # <db-admin>
DB_PASS = os.getenv("DB_PASS")        # <db-pass>

form_html = """
<h2>Insert Name & Age</h2>
<form method="POST" action="/">
  Name: <input name="name" required>
  Age: <input name="age" type="number" required>
  <button type="submit">Submit</button>
</form>
<a href="/view">View Data</a>
"""

view_html = """
<h2>Data in my_table</h2>
<table border="1">
<tr><th>ID</th><th>Name</th><th>Age</th></tr>
{% for r in rows %}
<tr><td>{{r[0]}}</td><td>{{r[1]}}</td><td>{{r[2]}}</td></tr>
{% endfor %}
</table>
<a href="/">Back</a>
"""

def get_conn():
    return psycopg2.connect(
        host=DB_HOST, dbname=DB_NAME, user=DB_USER, password=DB_PASS, sslmode="require"
    )

@app.route("/", methods=["GET", "POST"])
def index():
    msg = ""
    if request.method == "POST":
        name = request.form["name"]
        age = int(request.form["age"])
        with get_conn() as conn:
            with conn.cursor() as cur:
                cur.execute("INSERT INTO my_table (name, age) VALUES (%s, %s)", (name, age))
                conn.commit()
        msg = "Inserted!"
    return render_template_string(form_html + (f"<p>{msg}</p>" if msg else ""))

@app.route("/view")
def view():
    with get_conn() as conn:
        with conn.cursor() as cur:
            cur.execute("SELECT id, name, age FROM my_table ORDER BY id DESC")
            rows = cur.fetchall()
    return render_template_string(view_html, rows=rows)

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
Export connection env vars & run:

bash
Copy code
export DB_HOST="<pg-hostname>"
export DB_USER="<db-admin>"
export DB_PASS="<db-pass>"
export DB_NAME="appdb"
```

```
python3 /var/www/html/app.py
```
Image placeholders:

Expected Result: Flask app listening on 5000 on the App VM.

---

## 8) Create Application Gateway (Web Tier)
☰ → Create a resource → Networking → Application Gateway

Tier: Standard v2/WAF v2 (choose per need)

Frontend IP: Public

Virtual network: vnet-3tier

Subnet: WebSubnet (AppGW requires a dedicated subnet)

Backend pool: add App VM private IP

Health probe: HTTP, port 5000, path / (or /view)

HTTP setting: port 5000, protocol HTTP

Listener: Basic, Port 80, Public

Rule: Basic mapping listener → backend

Image placeholders:


Expected Result: App Gateway deployed with a public IP and a backend referencing the App VM on port 5000.

---

## 9) Backend Pool, Health Probe & Rule
Azure Portal:

App Gateway → Backend pools: ensure App VM IP present

Health probes: HTTP/5000, path /

HTTP settings: 5000, no override host (unless required)

Listeners: Public, port 80

Rules: Route listener → backend pool w/ setting

Image placeholders:


Expected Result: Backend shows Healthy; listener & rule active.

---

## 10) Security Rules Recap
From → To	Protocol	Port	Purpose
Internet → AppGW (Web)	TCP	80	Public HTTP access to App Gateway
AppGW → App VM (App)	TCP	5000	Forward traffic to Flask app
App VM → DB (DbSubnet)	TCP	5432	DB connectivity (PostgreSQL)

Image placeholder:

Expected Result: NSGs allow only the required ports between tiers.

---

## 11) Validation
Get AppGW Public IP:

App Gateway → Frontend public IP address

Open browser:

cpp
Copy code
http://<APPGW_PUBLIC_IP>/
Insert a few records, then click View.
You should see rows fetched from the DB.

Image placeholders:


Expected Result: End-to-end path works: AppGW → App VM → DB.

12) Cleanup
Stop/Deallocate App VM (to save cost)

Delete App Gateway (removes public IP)

Delete DB service

Delete VNet/NSGs if no longer needed

Delete Resource Group <rg> to remove all resources

13) Troubleshooting
AppGW Backend Unhealthy

Check NSG on AppSubnet: allow AppGW Subnet → TCP 5000

Confirm app is running on the App VM: ss -lntp | grep 5000

DB Connection Fails

Verify private access and firewall rules/NSG to DbSubnet

Confirm hostname, username, password, and SSL required

403/Timeout at AppGW

Check listener/HTTP setting mismatch, probe path/status

Ensure backend target is private IP of App VM

Can’t SSH to App VM

Use Bastion or Serial Console, App VM has no public IP by design.

✅ Summary
You built a 3-tier Azure architecture with Application Gateway (L7) in the Web tier, a Linux App VM serving a Flask app in the App tier, and a managed database in the DB tier (PostgreSQL or Azure SQL). You enforced least-privilege NSGs, validated end-to-end traffic, and learned where to probe and fix health & connectivity across tiers.

📚 References
Azure Application Gateway overview

Secure VNet design (subnets/NSGs)

Azure Database for PostgreSQL Flexible Server

Azure SQL private endpoint

Azure Bastion

Image placeholders to replace:

pgsql
Copy code
images/azure-3tier/
  01-arch.png
  02-create-rg.png
  03-vnet.png
  04-subnets.png
  05-nsg.png
  06-assoc-nsg.png
  07-db-create-postgres.png
  08-db-networking.png
  09-create-vm.png
  10-app-run.png
  11-appgw.png
  12-frontend.png
  13-backend.png
  14-probe-rule.png
  15-nsg-rules.png
  16-ui-form.png
  17-ui-view.png
makefile
Copy code
::contentReference[oaicite:0]{index=0}






