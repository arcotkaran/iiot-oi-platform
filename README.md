# Industrial OI Platform — End-to-End IIoT Data Pipeline

A complete Industrial Operational Intelligence platform built from scratch,
demonstrating the full data journey from edge sensor to live dashboard.

> Built by an automation engineer who works daily with industrial systems —
> cranes, conveyors, PLCs — and wanted to build the data layer on top of
> them. Knowledge from this project was directly applied to deploy a
> TLS-secured MQTT broker in a live container terminal environment.

## Architecture

Everything runs on one machine as a Docker Compose stack. The three machines
are simulated.

```
simulator                  three machines, one reading each per second
    │  MQTT, QoS 1         factory/<machine>/telemetry
    ▼
EMQX :1883
    │
mqtt_kafka_bridge
    ▼
Kafka :9092  ←── Zookeeper
    │                      topic: machine-telemetry
kafka_to_postgres
    ▼
PostgreSQL :5432           public.machine_telemetry
    │
    ├── Airflow, hourly: dbt run, then dbt test
    │       analytics.stg_telemetry, dim_machines, fct_hourly_performance (views)
    │
    ├── Airflow, every 10 minutes: fault finder
    │       rules detect the fault, a local model (Ollama) suggests a cause
    │       public.fault_findings
    ▼
Grafana :3000              live status, trends, fault findings, hourly analytics
Console :8090              small web page for the platform
```

## Tech Stack

| Layer | Tool | Purpose |
|-------|------|---------|
| Edge | Python (paho-mqtt) | Simulates 3 industrial machines publishing MQTT telemetry |
| Transport | EMQX | MQTT broker — receives and fans out telemetry |
| Streaming | Apache Kafka + Zookeeper | Message buffer on disk — readings wait here if the database writer stops |
| Storage | PostgreSQL 15 | Raw telemetry and analytics models |
| Transformation | dbt | SQL views — staging, dimensions, hourly facts — with schema tests on the staging and machine models |
| Orchestration | Apache Airflow 2.9.0 | Hourly DAG: `dbt run` → `dbt test`; fault finder every 10 minutes |
| Fault finding | Python rules + Ollama | Rules detect faults; a local language model suggests a likely cause |
| Visualisation | Grafana | Live dashboards querying PostgreSQL directly |
| Containerisation | Docker Compose | Runs every service, with restart policies |

## Repository Structure

```
iiot-oi-platform/
├── simulator/        ← three simulated industrial machines, with fault scenarios
├── pipeline/         ← Python scripts: MQTT→Kafka bridge and Kafka→PostgreSQL consumer
├── postgres/         ← database schema and sample data
├── dbt/              ← analytics transformations (staging, dimension, fact models)
├── airflow/          ← DAG definitions: hourly dbt run and fault analysis
├── analyzer/         ← rule-based fault finder with local AI explanations
├── console/          ← small web console
├── grafana/          ← dashboard, data source and panel documentation
├── emqx/             ← broker configuration files, not mounted by the Compose stack
├── docs/             ← screenshots and the old Supervisor config
├── demo/             ← interactive showcase site (GitHub Pages)
├── scripts/, tools/  ← screenshot and setup helpers
└── docker-compose.yml
```

The project first ran on two laptops with Supervisor and was later moved into
one Compose stack. Some of the folder READMEs and
the demo page still describe the earlier setup.

## Quick Start

You need Docker with Compose, on Linux or WSL2.

1. Create the settings file. Set your own passwords in it, and set `HOST_UID` to
   the output of `id -u`. Use only letters and digits in `AIRFLOW_DB_PASSWORD`,
   because it becomes part of a connection address.

   ```bash
   cp .env.example .env
   ```

2. Create the data folders.

   ```bash
   mkdir -p data/{grafana,kafka,emqx,zookeeper/data,zookeeper/log}
   ```

   If `id -u` is not 1000, also give three of them to the user inside the
   containers: `sudo chown -R 1000:1000 data/kafka data/zookeeper data/emqx`

3. Start everything, then download the model for the AI explanations. Faults are
   detected and saved without it.

   ```bash
   docker compose up -d --build
   docker compose exec ollama ollama pull llama3.2:3b
   ```

4. Get the Airflow password, log in as `admin` and switch on
   `factory_dbt_hourly`, which starts paused. It rebuilds the analytics views and
   runs the data tests every hour. A first version of the views is created with
   the database.

   ```bash
   docker compose exec airflow cat /opt/airflow/standalone_admin_password.txt
   ```

`fault_analysis` starts by itself. The console and the fault panels show errors
until its first run has finished.

| Service | Address | Login |
|---------|---------|-------|
| Grafana | `localhost:3000` | `GRAFANA_ADMIN_USER` and `GRAFANA_ADMIN_PASSWORD` from `.env` |
| Console | `localhost:8090` | none |
| Airflow | `localhost:8080` | `admin`, password from step 4 |
| EMQX dashboard | `localhost:18083` | `admin`, `EMQX_DASHBOARD_PASSWORD` from `.env` |

## What This Project Demonstrates

**Automation domain knowledge applied to data engineering.** The architecture
mirrors what real industrial data systems look like: MQTT at the edge, a
message broker as the central hub, Kafka for buffering, and a
transformation layer feeding operational dashboards. It's not a tutorial
stack — it's the same pattern used in container terminals and manufacturing
plants.

Specific things worth pointing at:
- **Decoupled streaming** — MQTT → Kafka → PostgreSQL means the simulator can
  keep publishing while the database is down; readings wait in Kafka until the
  writer is back
- **Automated orchestration** — Airflow runs `dbt run` then `dbt test` hourly,
  and marks the run as failed if a data quality test fails
- **Rules detect, AI explains** — fixed rules decide whether there is a fault;
  the language model only adds an explanation, so detection works without it
- **Production debugging** — Kafka dual-listener configuration, WSL2 networking
  constraints, Airflow SQLite locking on WSL2, Docker container DNS resolution
  — real problems found and fixed

## Known Limits

- **Some readings can be lost or repeated.** The bridge misses readings sent while
  it is down, because it has no persistent MQTT session. If Kafka is down, it
  holds readings in memory only and drops them after about two minutes. The
  database writer saves its Kafka position automatically, so the reading being
  written when the database stops is skipped, and a crash can repeat rows. Next
  step: a persistent session, acknowledging a message only after Kafka has it,
  and saving the position only after the insert, with a unique key against
  repeats.
- **Readings are stamped when they are saved, not when they are measured.** After
  a database outage, the waiting readings all show at the catch-up time. Next
  step: store the original timestamp.
- **Failed tests do not hide bad data.** Most Grafana panels read the raw tables,
  and the hourly panel reads a dbt view, which always shows current data. Next
  step for the hourly data: build tables in a staging schema and swap them in
  only when the tests pass.
- **There is no redundancy.** EMQX, Kafka and PostgreSQL each run as a single
  instance on one machine.
- **It is a demo setup.** The machines are simulated, and MQTT and Kafka run
  without TLS.

## Live Demo

[arcotkaran.github.io/iiot-oi-platform](https://arcotkaran.github.io/iiot-oi-platform/) —
interactive walkthrough with animated pipeline simulation.

## Author

**Karan Arcot** — Automation Engineer at Kalmar (Cargotec), specialising in
Industrial Operational Intelligence and data engineering.

[LinkedIn](https://www.linkedin.com/in/karanarcot/) · [GitHub](https://github.com/arcotkaran)

## License

MIT — see `LICENSE` for details.
