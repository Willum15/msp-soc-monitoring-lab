# msp-soc-monitoring-lab

## Project Overview
This project demonstrates the deployment and validation of a self-hosted monitoring and logging platform using Docker containers hosted on Debian. The environment includes centralized logging, real-time monitoring, automated alerting, and incident testing to emulate common operational scenarios.

## Key Skills Demonstrated
* Monitoring and observability
* Log aggregation and analysis
* Incident detection and response
* Infrastructure troubleshooting
* Linux administration
* Docker container management
* Alerting and notifications
* Technical documentation

## Technology Stack
* **Hyper-V** - Virtualisation Platform
* **Debian OS** - Operating System
* **Docker** - Container Hosting
* **Portainer** - Container Management
    * **Grafana** - Monitoring dashboards and alerting
    * **Loki** - Log aggregation
    * **Nginx** - Test workload/target URL
    * **Prometheus** - Metrics Collection
    * **Promtail** - Log shipping
    * **Uptime-Kuma** - Availability Monitoring
 * **Discord** - Alert notifications

## Screenshots
### Debian VM | SSH through PuTTy:
<img width="2106" height="1212" alt="image" src="https://github.com/user-attachments/assets/217d82ae-1e3b-409d-9790-8b323cbe3bfe" />

### Portainer Containers:
<img width="1738" height="808" alt="image" src="https://github.com/user-attachments/assets/abd94c67-8709-4c8a-8c60-0afe978ef87a" />

### Uptime-Kuma monitors:
<img width="2121" height="592" alt="image" src="https://github.com/user-attachments/assets/27fb8924-271e-4e3d-af22-ee1e19d0b50e" />

### Healthy Baseline reading on Grafana:
* CPU Usage - 1.8% average
* RAM Usage - 72.4% average
* Root FS (File System) - 53.5%

<img width="2123" height="1141" alt="image" src="https://github.com/user-attachments/assets/dc21a4f9-d9ae-4370-a103-6922281b8afd" />

### Alert Rules inside of Grafana:
If CPU Usage reaches 80% or Disk Usage goes above 85% an alert will be sent to my Discord Server using my discord bot "SOC-Bot".

<img width="1691" height="587" alt="image" src="https://github.com/user-attachments/assets/c62f6424-ee71-4171-909b-204c2ebf7cf5" />

### Baseline Log Ingestion (Loki + Promtail):
<img width="1707" height="1156" alt="image" src="https://github.com/user-attachments/assets/5eb6a32c-7c44-4a8f-aa2c-d72f271edf0c" />

**Verification:** Querying `{container="nginx-target"}` in Grafana Explore confirms that Promtail is actively scraping Docker container logs and shipping them to Loki.

**End-to-End Flow:** The uniform log volume bars and `HTTP/1.1" 200` entries from `Uptime-Kuma/1.23.17` verify that Uptime Kuma is polling the Nginx target every 20 seconds and receiving healthy responses prior to failure testing.


## Failure Scenarios

### Stop Nginx Service
After running `docker stop nginx-target` through my PuTTY SSH session, the container was stopped and Uptime-Kuma detected that it was unreachable after the first 20 second interval.

<img width="398" height="63" alt="image" src="https://github.com/user-attachments/assets/d397af40-6bdd-4a08-871a-f6d556f1263b" />
<br><br>
<img width="1424" height="1137" alt="image" src="https://github.com/user-attachments/assets/b9117838-d556-4b69-98cc-de9bcc28e26a" />

#### Logs Captured
The image below shows the logs captured through Grafana and Loki integration to `nginx-target.`

<img width="1000" height="705" alt="image" src="https://github.com/user-attachments/assets/8237eee3-5d05-4877-8785-a4d1929e9198" />

#### Resolution
Using `Docker start nginx-target` spins up the container again. After the first 20 second interval, Uptime-Kuma has detected a reconnection and now shows "Up".

<img width="2013" height="1042" alt="image" src="https://github.com/user-attachments/assets/59c0198c-b791-4d3f-943f-170564cccc59" />


### CPU Usage
Running `for i in {1..5}; do yes > /dev/null & done` through my SSH session in PuTTy runs 5 CPU Workers which forces a CPU Usage increase. This will push my CPU Usage above the alert threshold of 80% and notify me through Webhook to a discord server.

#### 60-90 Seconds after running:
* CPU Usage rising - 17.5%
* System Load rising - 77.5%

<img width="843" height="616" alt="image" src="https://github.com/user-attachments/assets/1601df8d-8cbc-4c3a-9eeb-253ff27e2762" />

#### Unexpected result and workaround:

After a few minutes of watching CPU Usage after running 5 CPU workers I found that the CPU Usage was not rising as much as I expected.

The way I forced CPU Usage to rise was to Add 2 more workers using `yes > /dev/null & yes > /dev/null &`. This pushes my vCPUs to the limit as 7 Workers are fighting over 6 vCPUs.

##### Workaround result:
<img width="1632" height="960" alt="image" src="https://github.com/user-attachments/assets/f3d14e1f-ce6b-469d-b091-0ca470eefe6f" />

##### Discord Integration Alert:
<img width="1279" height="881" alt="image" src="https://github.com/user-attachments/assets/92f7c083-ab13-43bf-9d1f-a8ddbd044f3b" />


##### Terminating vCPU Workers:

Running `pkill yes` inside of PuTTy terminates all of the active vCPU Workers.
<img width="476" height="187" alt="image" src="https://github.com/user-attachments/assets/1312d7f4-3af6-49b2-a046-bb5c36f4aa46" />

### Disk Usage

Running `sudo fallocate -l 6G /filltest.img` creates a 6Gb temporary file to emulate an increase in disk usage which puts it above the threshold set of 85%.

#### Expected result:

`sudo fallocate -l 6G /filltest.img` puts the **Disk Space Critical** Alert Rule into "Firing" mode which sends an Alert to Discord.

<img width="1283" height="162" alt="image" src="https://github.com/user-attachments/assets/d9dcebd9-ff73-47ea-85c6-11c34ef78d88" />
<br><br>
<img width="1534" height="694" alt="image" src="https://github.com/user-attachments/assets/04f05950-314e-4cbe-9439-c442606e4757" />
<br><br>

The Disk Usage increase is evident in my **Grafana** dashboard.

<img width="1625" height="972" alt="image" src="https://github.com/user-attachments/assets/e03ee2cb-1f08-43c0-ad4a-be08ddf0e598" />

#### Resolution
In a real world scenario if this happened you would usually increase the size of the disk partition on the server or re-locate/delete files.

In this lab I am going to be deleting the previously created temporary file using `sudo rm -f /filltest.img && df -h /` in my SSH session.

<img width="1214" height="406" alt="image" src="https://github.com/user-attachments/assets/87b6719d-6ab3-4f6d-bb17-084a53b8d0e2" />
<br><br>
<img width="1519" height="688" alt="image" src="https://github.com/user-attachments/assets/a17f5e34-0085-44a6-850f-5dbb7e05f887" />

### Server Outage
In this lab to simulate a server outage I have disabled the virtual switch adapter from within HyperV Manager.

<img width="902" height="859" alt="image" src="https://github.com/user-attachments/assets/eec78097-8f21-4778-85d8-680380ba11b2" />


#### Result
PuTTy disconnects my open SSH Session.
<img width="1175" height="661" alt="image" src="https://github.com/user-attachments/assets/5d0d2892-ee45-4ace-a5f1-9b10a4373d80" />

My containers are no longer reachable through URL.
<img width="680" height="667" alt="image" src="https://github.com/user-attachments/assets/6d6e17b5-89bd-4e76-9c55-865e0897ddc8" />

#### Resolution

Switching the Virtual switch back to **Default Switch** simulates a network coming back online. 

<img width="902" height="859" alt="image" src="https://github.com/user-attachments/assets/36de146e-472a-44a0-8ebf-5707cecc86bf" />

##### Uptime-Kuma 
During the outage, Uptime-Kuma made note of this and logged both monitors as "Down"
<img width="2103" height="1231" alt="image" src="https://github.com/user-attachments/assets/cb330a87-7992-4edb-b206-2b3ddb5544bb" />

##### PuTTy
Once the network come back online and the server was reachable, I was able to open another SSH session through PuTTy.

<img width="985" height="681" alt="image" src="https://github.com/user-attachments/assets/0347f26c-fd85-429d-b869-6b6eeec8b136" />


##### Logs
These logs are taken from the Loki integration inside of Grafana detailing packet loss and unsuccessful pings after the server lost connection.

<img width="1465" height="795" alt="image" src="https://github.com/user-attachments/assets/b2c9e83a-2d35-41c7-a72d-98e82ba72b6a" />


## Lessons Learned
* **Alert Configuration and Validation:** Learned the importance of validating alert routing and escalation paths, ensuring monitoring systems consistently deliver notifications to the correct channels during test scenarios.

* **Monitoring Accuracy:** Improved the reliability of monitoring by validating data sources and alert queries against live system metrics, reducing the risk of false negatives and missed alerts.

* **Performance Testing in Virtual Environments:** Gained practical experience generating and measuring system load within virtualized environments, highlighting how resource scheduling can influence monitoring results and alert thresholds.

* **Capacity Management and Threshold Testing:** Developed a better understanding of filesystem behaviour and resource consumption, enabling more accurate testing of storage-related alerts without impacting service availability.

* **Monitoring Architecture and Resilience:** Identified the limitations of single-node monitoring approaches and reinforced the importance of external validation and independent monitoring sources for critical services.
