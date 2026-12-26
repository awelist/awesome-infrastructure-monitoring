# Awesome Infrastructure Monitoring [![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/brandonhimpfen/awesome-lists)

[![Support Open Work](https://img.shields.io/badge/Support-Open%20Work-0A0A0A?style=flat&logo=github)](https://github.com/brandonhimpfen/support) 
[![GitHub Sponsor](https://srv-cdn.himpfen.io/badges/github/github-flat.svg)](https://github.com/sponsors/brandonhimpfen) 
[![Buy Me a Coffee](https://srv-cdn.himpfen.io/badges/buymeacoffee/buymeacoffee-flat.svg)](https://buymeacoffee.com/brandonhimpfen) 
[![Ko-Fi](https://srv-cdn.himpfen.io/badges/kofi/kofi-flat.svg)](https://ko-fi.com/brandonhimpfen) 
[![PayPal](https://srv-cdn.himpfen.io/badges/paypal/paypal-flat.svg)](https://www.paypal.com/donate/?hosted_button_id=3LLKRXJU44EJJ) <br />
[![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/ListsAwesome) 
[![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists)

> A curated list of resources for infrastructure monitoring, metrics collection engines, open-source observabilities, log management, and system health alert pipelines.

Infrastructure monitoring provides real-time visibility into server telemetry, network health, container states, and cloud services to ensure high availability, fault isolation, and system reliability. This list is intended for Site Reliability Engineers (SREs), DevOps architects, system administrators, and cloud platform engineers.

_Support ongoing maintenance and curation via [GitHub Sponsors](https://github.com/sponsors/brandonhimpfen)._

## Contents

- [Metrics Collection & Time-Series Engines](#metrics-collection--time-series-engines)
- [Visualization & Dashboards](#visualization--dashboards)
- [Log Aggregation & Analysis](#log-aggregation--analysis)
- [Distributed Tracing & APM](#distributed-tracing--apm)
  - [Open Telemetry & Tracing Protocols](#open-telemetry--tracing-protocols)
  - [Alerting & Incident Management](#alerting--incident-management)
- [Related Awesome Lists](#related-awesome-lists)

## Metrics Collection & Time-Series Engines

Open-source time-series databases, telemetry collection agents, and metric scrapers engineered for high-throughput system monitoring.

- [Prometheus](https://github.com/prometheus/prometheus) — Open-source systems monitoring and alerting toolkit featuring a multi-dimensional data model and PromQL querying language.
- [VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) — Fast, cost-effective, and scalable open-source time-series database and monitoring solution.
- [Telegraf](https://github.com/influxdata/telegraf) — Plugin-driven server agent for collecting, processing, aggregating, and writing metrics from system sensors and services.
- [Netdata](https://github.com/netdata/netdata) — High-fidelity, real-time infrastructure monitoring agent providing instant visibility into system metrics and container stats.
- [Upwatchly Metrics Agent](https://github.com/upWatchly/metrics-agent) — Go agent that sends CPU, memory, disk and network metrics from Linux and Windows hosts to Upwatchly.

## Visualization & Dashboards

Visualization engines and dashboard platforms for graphing metrics, tracking service-level objectives (SLOs), and unified monitoring.

- [Grafana](https://github.com/grafana/grafana) — Open-source multi-model observability platform for querying, visualizing, and alerting on metrics, logs, and traces.
- [Kibana](https://github.com/elastic/kibana) — Data visualization and exploration tool built on the Elastic Stack for monitoring logs, metrics, and security telemetry.
- [Apache Superset](https://github.com/apache/superset) — Modern enterprise-ready business intelligence web application capable of visualizing analytical time-series metrics.

## Log Aggregation & Analysis

Centralized logging engines, parsers, and shipping daemons for collecting, indexing, and searching system logs.

- [Fluentbit](https://github.com/fluent/fluent-bit) — Fast, lightweight log processor and forwarder designed to ship logs, metrics, and traces across multi-cloud environments.
- [Vector](https://github.com/vectordotdev/vector) — High-performance observability data pipeline built in Rust for collecting, transforming, and routing logs and metrics.
- [Grafana Loki](https://github.com/grafana/loki) — Horizontally scalable, highly available log aggregation system inspired by Prometheus and designed for cost efficiency.
- [OpenSearch](https://github.com/opensearch-project/OpenSearch) — Community-driven open-source search and analytics suite designed for real-time log ingestion and analysis.

## Distributed Tracing & APM

Tracing backends, application performance monitoring (APM) tools, and OpenTelemetry tools for tracing request pathways across microservices.

### Open Telemetry & Tracing Protocols

- [OpenTelemetry](https://github.com/open-telemetry/opentelemetry-collector) — Vendor-neutral framework and collector for generating, emitting, aggregating, and exporting telemetry data.
- [Jaeger](https://github.com/jaegertracing/jaeger) — CNCF open-source, end-to-end distributed tracing system for monitoring microservices-based architectures.

### Alerting & Incident Management

- [Alertmanager](https://github.com/prometheus/alertmanager) — Handles alerts sent by client applications such as Prometheus server, handling deduplication, grouping, and notification routing.
- [Keep](https://github.com/keephq/keep) — Open-source AIOps and alert management platform connecting alert sources into consolidated incident pipelines.

## Related Awesome Lists

- [Awesome Energy & Smart Grids](https://github.com/brandonhimpfen/awesome-energy-smart-grids) — Smart grid technology, energy management systems, and SCADA monitoring.
- [Awesome Digital Twins for Cities](https://github.com/brandonhimpfen/awesome-digital-twins-cities) — Urban digital twins, 3D city modeling, and smart infrastructure visualization.
- [Awesome Geospatial & GIS](https://github.com/brandonhimpfen/awesome-geospatial-gis) — Geographic information systems tools, spatial processing libraries, and spatial databases.
- [Awesome Open Source](https://github.com/brandonhimpfen/awesome-open-source) — Best practices, licensing standards, and community management frameworks for open projects.

## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/by-sa.svg)](http://creativecommons.org/licenses/by-sa/4.0/)
