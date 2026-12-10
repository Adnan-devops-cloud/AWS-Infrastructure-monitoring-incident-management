# Incident Report: High CPU Utilization

* **Incident ID:** INC-2026-001
* **What happened?** CPU utilization on the web server EC2 instance spiked above the 70% threshold (reaching ~99%–100%) and remained elevated for over 5 minutes.
* **Which service was affected?** Amazon EC2 compute instance hosting the Nginx web server (potential latency and degraded response times for incoming HTTP traffic).
* **How was it detected?** Amazon CloudWatch Alarm (`High-CPU-Alarm`) detected `CPUUtilization > 70%` for 1 evaluation period of 5 minutes, transitioned from `OK` to `In alarm`, and sent an automated email notification via Amazon SNS.
* **What caused the problem?** Two runaway background CPU-intensive processes (`yes > /dev/null`) were consuming nearly 100% of available vCPU capacity.
* **What steps did you take?**
  1. Connected to the EC2 instance via SSH / EC2 Instance Connect immediately after receiving the SNS email alert.
  2. Checked the CloudWatch Dashboard (`Junior-Cloud-Engineer-Monitoring`) to confirm the duration and severity of the CPU spike.
  3. Inspected active processes on the server using `top` to identify the exact processes consuming CPU resources.
* **How did you resolve it?** Terminated the runaway CPU-consuming processes using `killall yes`.
* **How did you verify recovery?** Verified via `top` that CPU utilization returned to normal baseline (~1%–5%), and confirmed in the AWS CloudWatch Console that `High-CPU-Alarm` transitioned back to the `OK` state.
* **How can you prevent it in the future?**
  * Configure an Auto Scaling Group (ASG) with target-tracking CPU scaling policies to automatically add instances during legitimate traffic surges.
  * Enforce process-level CPU limits (`ulimit` or systemd `CPUQuota`) to prevent runaway scripts from starving critical web services.
