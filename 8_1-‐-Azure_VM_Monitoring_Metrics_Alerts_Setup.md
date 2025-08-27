# Azure_VM_Monitoring_Metrics_Alerts_Setup

This guide explains how to enable monitoring, view performance metrics, and set up alerts for an Azure VM.

---

## 1. Enable Insights Monitoring

1. Navigate to the VM in the Azure Portal.
2. Select **Monitoring** → **Insights**.
3. Click **Enable**, then click **Configure** in the Monitor Configuration.

![Enable Insights](https://github.com/user-attachments/assets/c474c39a-aec8-45f6-91b9-a85d395cc7b0)

![Configure Monitoring](https://github.com/user-attachments/assets/911e55ca-8812-4ba0-94c7-38e9fb80291c)

---

## 2. View Performance Data

1. Once monitoring is enabled, go to **Monitoring** → **Insights** → **Analyze Data**.
2. Review CPU, memory, disk, and network metrics.

![Analyze Data](https://github.com/user-attachments/assets/6c54173d-060a-4fb6-ba31-7c4cfec1f7b3)

![Performance Details](https://github.com/user-attachments/assets/7743fa45-3945-4081-b1f2-9abad788be55)

---

## 3. View Metrics

1. Go to **Monitoring** → **Metrics**.
2. Select the required metric, resource, and time range.

![View Metrics](https://github.com/user-attachments/assets/cfc9add2-09d4-4df9-9496-e0e36783f649)

---

## 4. Create Alerts

1. In the VM, go to **Monitoring** → **Alerts**.
2. Click **+ Create** → **Alert rule**.

![Open Alerts](https://github.com/user-attachments/assets/f8edc6c9-1687-4df4-8297-173f336e763b)

---

### 4.1 Choose a Signal

1. Select the **Signal Name** for the metric you want to monitor.

![Select Signal](https://github.com/user-attachments/assets/3e53f6d0-577b-4684-a2a5-7732b64cafab)

---

### 4.2 Define the Condition

1. Configure the condition details (threshold, operator, frequency).

![Define Condition](https://github.com/user-attachments/assets/1ded441e-21f5-452b-b50e-27c390e62244)

---

### 4.3 Add Actions

1. Under **Actions**, select or create an Action Group.
2. Add the email addresses or other notification channels where alerts should be sent.

![Actions](https://github.com/user-attachments/assets/442d6ae0-1585-4a8d-850b-e00ed263f96a)

---

### 4.4 Finalize Alert

1. Go to the **Details** tab.
2. Set severity and provide a name/description.
3. Click **Review + Create**, then **Create**.

![Set Details](https://github.com/user-attachments/assets/e5f6598b-9695-4e36-8624-0d215ca183bb)

![Review Alert](https://github.com/user-attachments/assets/2830a79b-02d4-4e3c-9b3a-c114c3a57ab2)

![Alert Created](https://github.com/user-attachments/assets/3e82f3fe-77b5-4f2c-aa84-73e5d8824eb4)

---

## 5. Verify Alerts

When the condition is met, the configured recipients will receive an email alert.

![Email Alert](https://github.com/user-attachments/assets/a2566be2-5f60-4a87-9b6d-fec9055acf92)

---

## Notes
- Ensure your VM has monitoring extensions enabled.
- Alerts can be sent to multiple action groups (email, SMS, webhooks).
- Review and update alert rules periodically to match operational needs.
