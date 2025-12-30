# 🚀 Spring Boot Observability Stack: Prometheus & Grafana

This repository provides a step-by-step guide and boilerplate code for monitoring a **Spring Boot** microservice. It uses **Micrometer** to expose JVM metrics and **Docker** to run a local monitoring stack.

---

## 📂 Project Structure
```text
.
├── monitoring/
│   ├── prometheus.yml       # Configuration for the Prometheus scraper
│   └── docker-compose.yml   # Infrastructure (Prometheus & Grafana)
├── src/                     # Spring Boot Source Code
├── pom.xml                  # Maven Dependencies
└── README.md                # This Documentation

🛠 Step 1: Spring Boot Configuration
1. Add Dependencies
Add these to your pom.xml. The micrometer-registry-prometheus dependency is required to convert Spring metrics into a format Prometheus understands.

XML

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>    
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
2. Configure application.properties
Set up your application name and expose the Prometheus endpoint.

Properties

spring.application.name=prometheusDemo
server.port=8080

# Expose the Prometheus metrics endpoint
management.endpoints.web.exposure.include=health,prometheus

# Add an application label to all metrics for easier filtering in Grafana
management.metrics.tags.application=${spring.application.name}
⚙️ Step 2: Monitoring Setup (Docker)
Create a folder named monitoring and add these two files:

1. monitoring/prometheus.yml
YAML

global:
  scrape_interval: 5s # How often to poll your app

scrape_configs:
  - job_name: 'spring-boot-app'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['host.docker.internal:8080']
2. monitoring/docker-compose.yml
YAML

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
🚀 How to Run
1. Launch the Application
Start your Spring Boot application (ensure it is running on port 8080).

Verify: Visit http://localhost:8080/actuator/prometheus. You should see text-based metrics.

2. Start the Monitoring Stack
Navigate to the monitoring directory and run Docker Compose:

Bash

cd monitoring
docker-compose up -d
3. Setup Grafana Dashboard
Access Grafana: Go to http://localhost:3000 (User: admin, Pass: admin).

Add Data Source: - Go to Connections > Data Sources > Add Prometheus.

URL: http://prometheus:9090.

Click Save & Test.

Import Dashboard:

Click the + icon (top right) > Import.

Enter ID 11378 and click Load.

Select your Prometheus data source and click Import.

📊 Verification
Prometheus: Go to http://localhost:9090/targets. Your app status should be UP.

Grafana: Your dashboard will now show live CPU, Memory, and JVM stats.

🧹 Cleanup
To stop and remove the monitoring containers:

Bash

docker-compose down
(Note: Since this setup does not use persistent volumes, Grafana dashboards will be lost upon container removal.)