# HH Local Infra

Local development infrastructure for HungryHub projects, designed to run heavy services on an Ubuntu laptop while project apps run on a Mac.

This repo is intended to be deployed from Portainer using Git repository stacks.

## Architecture

```text
MacBook
  - runs application code locally
  - connects to devbox services
  - opens Portainer / dashboards in browser

Ubuntu laptop: devbox
  - runs Docker + Portainer
  - runs engineering and production-like infrastructure stacks
```

## Stacks

| Stack | Compose file | Purpose |
|---|---|---|
| `hh-engineering-infra` | `stacks/hh-engineering-infra/docker-compose.yml` | Engineering/local staging-like services |
| `hh-production-infra` | `stacks/hh-production-infra/docker-compose.yml` | Production-like local services with separate data |

## Services

Both stacks include:

- Shared Kafka
- Schema Registry
- AKHQ
- Shared OpenSearch
- OpenSearch Dashboards
- ClickHouse
- hh-felidae Redis
- hh-lion Redis
- GrowthBook PostgreSQL
- Tiger PostgreSQL
- MinIO
- MLflow
- TEI

Kafka and OpenSearch are shared inside each environment because both hh-felidae and hh-lion need them.

## Host alias

This repo assumes the Ubuntu laptop is reachable from your Mac as:

```text
devbox
```

On your Mac, add this to `/etc/hosts`:

```text
192.168.1.50 devbox
```

Replace `192.168.1.50` with your Ubuntu laptop manual/static IP.

Test:

```bash
ping devbox
```

## Portainer deployment from repository

In Portainer:

```text
Stacks → Add stack → Git repository
```

Create the engineering stack:

```text
Name: hh-engineering-infra
Repository URL: <your repo URL>
Repository reference: refs/heads/main
Compose path: stacks/hh-engineering-infra/docker-compose.yml
```

Create the production-like stack:

```text
Name: hh-production-infra
Repository URL: <your repo URL>
Repository reference: refs/heads/main
Compose path: stacks/hh-production-infra/docker-compose.yml
```

For Git-based Portainer stacks, edit the compose files in this repository, then redeploy from Portainer.

## Mac app env files

Example env files are in:

```text
env/hh-engineering.env.example
env/hh-production.env.example
```

Copy the relevant values into each project app's `.env`.

## Important Kafka note

Kafka uses `devbox` in `KAFKA_CFG_ADVERTISED_LISTENERS`:

```yaml
KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka:29092,EXTERNAL://devbox:19092
```

This must match a hostname your Mac can resolve. Otherwise, the app may connect to Kafka initially but fail after Kafka returns broker metadata.

## Data isolation

Engineering and production-like stacks use separate:

- container names
- networks
- volumes
- exposed ports

Do not reuse the same Docker volume between environments.

## Useful URLs

Engineering:

```text
AKHQ:                  http://devbox:18088
OpenSearch:            https://devbox:19200
OpenSearch Dashboards: http://devbox:15601
Schema Registry:       http://devbox:18081
ClickHouse HTTP:       http://devbox:18123
MLflow:                http://devbox:15000
MinIO API:             http://devbox:19100
MinIO Console:         http://devbox:19001
TEI:                   http://devbox:18080
```

Production-like:

```text
AKHQ:                  http://devbox:28088
OpenSearch:            https://devbox:29200
OpenSearch Dashboards: http://devbox:25601
Schema Registry:       http://devbox:28081
ClickHouse HTTP:       http://devbox:28123
MLflow:                http://devbox:25000
MinIO API:             http://devbox:29100
MinIO Console:         http://devbox:29001
TEI:                   http://devbox:28080
```

## Common commands

Check containers on Ubuntu:

```bash
docker ps
```

Check logs:

```bash
docker logs -f hh-engineering-kafka
docker logs -f hh-engineering-opensearch
```

Remove a stack from Portainer if you want to reset containers.

To reset data, remove the related Docker volumes carefully from Portainer or the Docker CLI.
