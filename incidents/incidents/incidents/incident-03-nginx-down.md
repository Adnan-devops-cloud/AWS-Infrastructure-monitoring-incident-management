# Incident Report: Nginx Service Failure

* **Incident ID:** INC-2026-003
* **What happened?** The Nginx web server service stopped unexpectedly, resulting in 0 active `nginx` processes and complete web service unavailability.
* **Which service was affected?** Nginx web server application running on the EC2 instance (external HTTP requests could not be served).
* **How was it detected?** The CloudWatch Agent's `procstat` plugin reported `procstat_pid_count = 0` for `exe: nginx`. `Nginx-Process-Down` detected `< 1` running process for 2 consecutive 1-minute datapoints, entered `In alarm`, and sent an immediate SNS email alert.
* **What caused the problem?** The `nginx.service` systemd unit stopped (`inactive (dead)`), terminating both the Nginx master and worker processes.
* **What steps did you take?**
  1. Connected to the EC2 instance immediately upon receiving the `Nginx-Process-Down` SNS alert.
  2. Checked the service status using `systemctl status nginx` and confirmed it was `inactive (dead)`.
  3. Reviewed `/ec2/nginx/error` in CloudWatch Log Groups to check for configuration or port-binding errors before restarting.
* **How did you resolve it?** Restarted the web server using `systemctl start nginx` and ensured the service was enabled to start on boot.
* **How did you verify recovery?** Ran `systemctl status nginx` to confirm `active (running)` with active master and worker PIDs, tested HTTP connectivity, and confirmed `Nginx-Process-Down` returned to `OK` in CloudWatch.
* **How can you prevent it in the future?**
  * Configure systemd auto-restart policies (`Restart=always` and `RestartSec=5s`) in the `nginx.service` unit file so the OS automatically recovers crashed processes.
  * Place the EC2 instance behind an Application Load Balancer (ALB) with HTTP health checks to automatically route traffic away from unhealthy instances.
