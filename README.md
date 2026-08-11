# Enterprise Monitoring Stack: Prometheus & Grafana Deployment

## About the Project
This repository contains the architecture documentation and deployment configurations for a robust, containerized monitoring solution. The system is designed to collect, store, and visualize system metrics across multiple remote nodes and GPU servers. 

The deployment strictly follows DevOps best practices, utilizing Docker Compose for orchestration and an Nginx reverse proxy for secure HTTPS access.

## System Architecture
The monitoring stack is composed of the following core components:
* **Prometheus**: Configured on port 9090 to collect and store time-series metrics.
* **Grafana**: Hosted on port 3000 to provide advanced dashboard visualization.
* **Node Exporter**: Deployed on port 9100 across local and remote servers to expose system-level metrics.
* **Nginx Reverse Proxy**: Utilizes an existing Nginx container to route traffic (Ports 80/443) and manage Let's Encrypt SSL certificates for secure access.
* **Network Isolation**: All core containers communicate securely over a dedicated Docker network named `monitoring`.

## Key Features & Capabilities
* **Distributed Scraping**: Configured Prometheus to autonomously scrape metrics from remote Linux instances via Node Exporter.
* **GPU Monitoring**: Integrated DCGM (Data Center GPU Manager) Exporters on port 9400 to track detailed NVIDIA GPU metrics including temperature, utilization, and power consumption.
* **Automated Security**: Implemented SSL/TLS encryption through Nginx with automated certificate renewal mechanisms via Certbot.
* **Proactive Alerting**: Engineered custom Grafana alert rules for critical thresholds, including High Memory Usage (>85%), CPU saturation, and GPU temperature warnings.

## Repository Contents
* `docker-compose.yml`: Container orchestration definitions.
* `prometheus.yml`: Configuration file defining scrape targets and intervals.
* `nginx-server-blocks.conf`: Reverse proxy routing and SSL configurations.

## Proof of Concept
This deployment guide was successfully executed in a production-like environment, enabling real-time infrastructure observability, reducing incident response times through proactive alerting, and providing clear visual insights into hardware performance.
