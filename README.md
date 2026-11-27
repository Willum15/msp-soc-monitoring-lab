# msp-soc-monitoring-lab
This Repo is for documentation and updates on my local MSP/SOC monitoring setup.

# Architecture
* Hyper-V - Running Debian
* Docker
* Portainer
    * Grafana
    * Loki
    * Nginx (My Target URL)
    * Node-exporter
    * Prometheus
    * Promtail
    * Uptime-Kuma
 * Discord - Integration with Grafana

# Debian VM | SSH through PuTTy:
<img width="2106" height="1212" alt="image" src="https://github.com/user-attachments/assets/217d82ae-1e3b-409d-9790-8b323cbe3bfe" />

# Portainer Containers:
<img width="1738" height="808" alt="image" src="https://github.com/user-attachments/assets/abd94c67-8709-4c8a-8c60-0afe978ef87a" />

# Uptime-Kuma monitors:
<img width="2121" height="592" alt="image" src="https://github.com/user-attachments/assets/27fb8924-271e-4e3d-af22-ee1e19d0b50e" />

# Healthy Baseline reading on Grafana:
* CPU Usage - 1.8% average
* RAM Usage - 72.4% average
* Root FS (File System) - 53.5%

<img width="2123" height="1141" alt="image" src="https://github.com/user-attachments/assets/dc21a4f9-d9ae-4370-a103-6922281b8afd" />

# Alert Rules inside of Grafana
If CPU Usage reaches 80% or Disk Space goes above 85% an alert will be sent to my Discord Server using my discord bot "SOC-Bot".

<img width="1691" height="587" alt="image" src="https://github.com/user-attachments/assets/c62f6424-ee71-4171-909b-204c2ebf7cf5" />

# Baseline Log Ingestion (Loki + Promtail)

<img width="1707" height="1156" alt="image" src="https://github.com/user-attachments/assets/5eb6a32c-7c44-4a8f-aa2c-d72f271edf0c" />

**Verification:** Querying `{container="nginx-target"}` in Grafana Explore confirms that Promtail is actively scraping Docker container logs and shipping them to Loki.

**End-to-End Flow:** The uniform log volume bars and `HTTP/1.1" 200` entries from `Uptime-Kuma/1.23.17` verify that Uptime Kuma is polling the Nginx target every 20 seconds and receiving healthy responses prior to failure testing.

