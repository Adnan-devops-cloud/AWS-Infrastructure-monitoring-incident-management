# AWS Infrastructure Monitoring & Incident Management

End-to-end observability, alerting, and incident response pipeline built on AWS using **Amazon EC2**, **Amazon CloudWatch Agent**, **CloudWatch Dashboards & Alarms**, and **Amazon SNS**.

---

## Architecture Diagram

```text
+-------------------------------------------------------------------+

|                        AWS Cloud (eu-north-1)                     |
|                                                                   |
|  +-----------------------------+                                  |
|  |   EC2 Instance (Ubuntu)     |                                  |
|  |  +-----------------------+  |      +------------------------+  |
|  |  |   Nginx Web Server    |  |      |   CloudWatch Logs      |  |
|  |  |  - /var/log/nginx/*   |--+----->|  - /ec2/nginx/access   |  |
|  |  +-----------------------+  |      |  - /ec2/nginx/error    |  |
|  |                             |      +------------------------+  |
|  |  +-----------------------+  |                                  |
|  |  |   CloudWatch Agent    |  |      +------------------------+  |
|  |  |  - Memory (mem)       |--+----->|  CloudWatch Metrics    |  |
|  |  |  - Disk (/)           |  |      |  - Namespace: CWAgent  |  |
|  |  |  - Process (nginx)    |  |      |  - Namespace: AWS/EC2  |  |
|  |  +-----------------------+  |      +-----------+------------+  |
|  |  (IAM Role Attached)        |                  |               |
|  +-----------------------------+                  v               |
|                                       +------------------------+  |
|  +-----------------------------+      |  CloudWatch Dashboard  |  |
|  |       Amazon SNS Topic      |<-----|  & 5 Metric Alarms     |  |
|  +--------------+--------------+      +------------------------+  |
|                 |                                                 |
+-----------------|-------------------------------------------------+
                  | Email Notifications
                  v
         [ Cloud Engineer Inbox ]
```

---

## Setup Instructions

1. **IAM Role Configuration:** Create an IAM role for EC2 with `CloudWatchAgentServerPolicy` attached and associate it with the Ubuntu EC2 instance.
2. **Install CloudWatch Agent:**
   ```bash
   wget https://amazonaws.com
   sudo dpkg -i -E ./amazon-cloudwatch-agent.deb
   ```
3. **Configure & Start Agent:** Create `/opt/aws/amazon-cloudwatch-agent/bin/config.json` to collect `mem_used_percent`, `disk_used_percent` (`/`), `procstat` (`nginx`), and Nginx access/error logs, then start the service:
   ```bash
   sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
     -a fetch-config -m ec2 -s \
     -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json
   ```
4. **CloudWatch Dashboard (`Junior-Cloud-Engineer-Monitoring`):** Add widgets for EC2 `CPUUtilization`, `NetworkIn`/`NetworkOut`, `StatusCheckFailed`, and `CWAgent` metrics (`mem_used_percent`, `disk_used_percent`, `procstat_pid_count`).
5. **SNS & Alarms:** Create an SNS topic with an email subscription and configure 5 CloudWatch alarms (`High-CPU-Alarm`, `High-Memory-Alarm`, `High-Disk-Alarm`, `EC2-Status-Check-Failed`, `Nginx-Process-Down`).

---

## Incident Reports
* [Incident 01: High CPU Utilization](incidents/incident-01-high-cpu.md)
* [Incident 02: High Disk Utilization](incidents/incident-02-high-disk.md)
* [Incident 03: Nginx Service Failure](incidents/incident-03-nginx-down.md)

---

## Troubleshooting Documentation
* **Agent `No such file or directory` on config path:** Ensure the `.deb` package is unpacked with `sudo dpkg -i -E ./amazon-cloudwatch-agent.deb` before creating `config.json`.
* **`/tmp` disk full during disk simulation:** On Ubuntu EC2 instances, `/tmp` uses a small RAM-backed `tmpfs`. Write test files to `/root/` or `/var/` to accurately test root volume (`/`) disk usage.
* **EC2 Instance Connect SSH timeout after stop/start:** Verify the instance has a Public IPv4 address, passes `2/2` status checks, and its Security Group allows inbound TCP port `22` (`0.0.0.0/0`).

---

## Cleanup Instructions (Avoid Ongoing Charges)
1. **Terminate EC2 Instance:** Go to **EC2 → Instances → Instance state → Terminate instance**.
2. **Delete CloudWatch Alarms:** Go to **CloudWatch → Alarms → All alarms**, select all 5 alarms, and click **Actions → Delete**.
3. **Delete CloudWatch Dashboard:** Go to **CloudWatch → Dashboards**, select `Junior-Cloud-Engineer-Monitoring`, and click **Delete**.
4. **Delete CloudWatch Log Groups:** Go to **CloudWatch → Logs → Log groups**, delete `/ec2/nginx/access` and `/ec2/nginx/error`.
5. **Delete SNS Topic & Subscription:** Go to **Amazon SNS → Topics**, delete your monitoring topic and confirm subscription removal.
6. **Delete IAM Role (Optional):** Go to **IAM → Roles** and delete your custom EC2 CloudWatch role.
7.
