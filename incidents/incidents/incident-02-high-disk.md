# Incident Report: High Disk Utilization

* **Incident ID:** INC-2026-002
* **What happened?** Root filesystem (`/`) disk utilization exceeded the 80% threshold, reaching 88% capacity (`5.8 GB` used out of `6.7 GB`, leaving `862 MB` available).
* **Which service was affected?** Amazon EC2 root EBS volume (`/`) and hosted application logging/runtime operations (risk of write failures and OS instability if disk reached 100%).
* **How was it detected?** The Amazon CloudWatch Agent collected `disk_used_percent` metrics for `/` under the `CWAgent` namespace. `High-Disk-Alarm` breached the `> 80%` threshold over 5 minutes and triggered an automated email alert via Amazon SNS.
* **What caused the problem?** A large temporary file (`/root/disk_test.img`, `3.2 GB`) consumed the majority of available storage on the root partition.
* **What steps did you take?**
  1. Connected to the EC2 instance via SSH after receiving the `High-Disk-Alarm` SNS email.
  2. Ran `df -h /` to confirm that the root filesystem (`/dev/root`) was at 88% capacity.
  3. Audited large files on the filesystem to locate the unexpected storage usage (`/root/disk_test.img`).
* **How did you resolve it?** Deleted the unnecessary `3.2 GB` file using `rm -f /root/disk_test.img`.
* **How did you verify recovery?** Ran `df -h /` to confirm disk usage dropped back to `39%` (`4.1 GB` free), and verified in CloudWatch that `High-Disk-Alarm` returned to the `OK` state.
* **How can you prevent it in the future?**
  * Configure `logrotate` for Nginx and system logs to automatically compress and purge old log files.
  * Stream logs directly to CloudWatch Logs and archive older data to Amazon S3, along with automated disk-cleanup cron jobs.
