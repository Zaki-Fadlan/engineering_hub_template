# Hybrid Reference Architecture v1.0

This document maps the 6 layers of our system architecture to ensure a unified understanding across the engineering team.

## 1. Device Layer (Edge)
- **Components:** Sensors, IoT Devices (ESP32, Industrial Controllers)
- **Protocols:** MQTT, Modbus TCP/RTU
- **Function:** Data collection at the source.

## 2. Gateway Layer
- **Components:** Edge Gateways (Raspberry Pi, Industrial PC), router.
- **Function:** Local buffering, protocol conversion, secure transmission to cloud.

## 3. Ingestion Layer
- **Components:** Kafka / RabbitMQ / MQTT Broker.
- **Function:** High-throughput data intake, decoupling producers from consumers.

## 4. Processing Layer
- **Components:** Spark Streaming / Flink / Custom Python Services.
- **Function:** Real-time data transformation, validation, and enrichment.

## 5. Monitoring Layer
- **Components:** Prometheus, Grafana, Alertmanager.
- **Function:** System health tracking, metric collection, alerting.

## 6. Dashboard Layer (Presentation)
- **Components:** Web Application (Next.js / React), Mobile App.
- **Function:** User interface for data visualization and control.
