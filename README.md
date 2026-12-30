# kbot-monitoring

Local monitoring stack for the bot, run with docker-compose:

| Component | Role | Port |
|---|---|---|
| OpenTelemetry Collector | receives metrics from the bot (OTLP), exports to Prometheus | 4317 |
| Prometheus | metrics storage | 9090 |
| Fluent Bit | collects container logs, ships to Loki | 3001 |
| Grafana Loki | log storage | 3100 |
| Grafana | dashboards | 3002 |

## Run
```
cp .env.example .env     # put your TELE_TOKEN into .env
docker compose up -d
```
Open Grafana at http://localhost:3002 (anonymous admin) and the **Kbot Overview** dashboard
(Prometheus `up` targets + container logs from Loki). Send messages to the bot to generate metrics and logs.

Stop: `docker compose down`.

## Demo
![Grafana dashboard](docs/grafana-dashboard.png)
