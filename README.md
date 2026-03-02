# Stack externalisée LGTM + OpenTelemetry

Stack cible (open source) :
- Metrics: Prometheus
- Logs: Loki
- Traces: Tempo
- UI: Grafana
- Collecte unifiée: OpenTelemetry Collector

Architecture :

```text
Apps Docker
   ↓
OpenTelemetry Collector
   ↓
-----------------------------
| Prometheus (metrics)      |
| Loki (logs)               |
| Tempo (traces)            |
-----------------------------
           ↓
        Grafana
```

## 1) Prérequis

- Docker + plugin `docker compose`
- Droits de lecture de `/var/lib/docker/containers` et `/var/run/docker.sock` (pour collecte logs/metrics Docker locale)

Note permissions collector :
- Le service `otel-collector` tourne en `user: "0:0"` pour acceder a
  `/var/run/docker.sock` (receiver `docker_stats`) et aux logs Docker host.
- Si Docker Engine impose une API minimale recente, forcer la version client
  du receiver via `OTEL_DOCKER_API_VERSION` (ex: `1.44`).
- Durcissement applique dans le compose :
  - `read_only: true`
  - `cap_drop: ["ALL"]`
  - `security_opt: no-new-privileges:true`
  - `tmpfs: /tmp`
- Si vous ne souhaitez pas de root, retirez `docker_stats` et le mount `docker.sock`
  dans le collector (vous garderez la collecte de logs `filelog`).

## 2) Déploiement DEV

```bash
cd <path-to-app>/logs_trace_monitoring
cp .env.sample .env
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
```

Accès DEV par défaut :
- Grafana: `http://localhost:3000`
- Prometheus: `http://localhost:9090`
- Loki API: `http://localhost:3100`
- Tempo API: `http://localhost:3200`
- OTLP Collector:
  - gRPC `localhost:4317`
  - HTTP `localhost:4318`

Identifiants Grafana (dev) :
- `admin / admin`

## 3) Déploiement PROD

```bash
cd <path-to-app>/logs_trace_monitoring
cp .env.prod.sample .env.prod
# éditer .env.prod (mot de passe Grafana, ports, tags, etc.)
docker compose --env-file .env.prod -f docker-compose.yml -f docker-compose.prod.yml up -d
```

Notes prod :
- Exposer uniquement Grafana + OTLP Collector.
- Garder Prometheus/Loki/Tempo en réseau interne.
- Filtrer par firewall/reverse proxy.

## 4) Vérifications

```bash
docker compose ps
docker compose logs -f --tail 100 otel-collector
docker compose logs -f --tail 100 loki tempo prometheus grafana
```

Vérifications fonctionnelles :
- Prometheus: requête `up`
- Grafana Explore / Loki: requête `{job=~".+"}`
- Grafana Explore / Tempo: recherche de traces

## 5) Raccordement application web

Dans le `.env` de votre application Docker, utilisez les variables OTEL standards.

Exemple (collector externe) :

```env
OTEL_EXPORTER_OTLP_ENDPOINT=http://<IP_OU_DNS_COLLECTOR>:4318
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_TRACES_EXPORTER=otlp
OTEL_METRICS_EXPORTER=otlp
OTEL_LOGS_EXPORTER=otlp
OTEL_RESOURCE_ATTRIBUTES=service.namespace=webapp,deployment.environment=prod
```

Puis redémarrer les services applicatifs :

```bash
cd <path-to-app>/<docker-services>
docker compose up -d <backend-service> <worker-service> <auth-service>
```

## 6) Même VM vs VM distante

- Même VM que l'application :
  - Le Collector lit directement les fichiers Docker (`/var/lib/docker/containers/*/*-json.log`).
  - Les logs stdout/stderr applicatifs sont collectés sans agent supplémentaire.

- VM distante :
  - Le Collector central ne peut pas lire les fichiers Docker d'une autre machine.
  - Pour les logs applicatifs non-OTLP, déployer un agent de logs sur la VM applicative (Collector agent / Fluent Bit / Promtail) puis forward vers cette stack.
  - Traces/metrics/logs OTLP peuvent être envoyés directement au Collector central si l'app est instrumentée.

## 7) Niveau de prod mature (Ops/Observabilité)

Référence d'évaluation datée : `2026-02-26`.

| Domaine | Cible prod mature | État actuel de cette stack | Niveau |
|---|---|---|---|
| Emission logs applicatifs | `stdout/stderr` + niveaux de log | compatible (si app log vers stdout/stderr) | OK |
| Rotation logs Docker | limite taille/fichiers par conteneur | `DOCKER_LOG_MAX_SIZE` / `DOCKER_LOG_MAX_FILE` en place | OK |
| Stack centralisée | collector unique + LGTM séparé de l'app | stack externalisée en place | OK |
| Granularité source | `service.name`, `service.namespace`, `environment`, `instance` | namespace/env en place, enrichissement fin selon instrumentation app | PARTIEL |
| Rétention explicite | politiques formelles logs/metrics/traces | Prometheus explicite (`PROMETHEUS_RETENTION_TIME`), Tempo à `24h`, Loki sans rétention explicite | PARTIEL |
| Sécurité des flux | TLS/mTLS, auth, secrets hors fichiers clairs | non appliqué par défaut dans ce repo | A FAIRE |
| Alerting | alertes erreur/latence/disponibilité | non configuré | A FAIRE |
| Dashboards RUN | dashboards SRE minimum (RED/USE, erreurs) | datasources provisionnées, dashboards non provisionnés | PARTIEL |
| Runbook exploitation | procédures incident + tests de reprise | documentation de base seulement | PARTIEL |
| Capacité et sauvegarde | sizing + backup/restore validé | non documenté/non testé ici | A FAIRE |

## 8) Plan d'application (priorités)

1. P1: sécuriser la prod
   Configurer reverse-proxy/TLS pour Grafana et OTLP, restreindre réseau, changer mots de passe, externaliser secrets.
2. P1: définir rétention cible
   Fixer les SLA de rétention et appliquer: `PROMETHEUS_RETENTION_TIME`, rétention Loki, rétention Tempo (au-delà de 24h si nécessaire).
3. P1: source fine des logs
   Standardiser `service.name` partout (backend, worker, auth, proxy) et enrichir les logs collectés avec ces attributs.
4. P2: supervision active
   Ajouter alertes (5xx, absence de logs, saturation disque, indisponibilité collector).
5. P2: dashboards opérationnels
   Provisionner dashboards par service.
6. P3: durcissement opérationnel
   Documenter runbooks, tester restauration et scénarios de reprise.

## 9) Validation DEV pas à pas (simulation)

Objectif: vérifier concrètement que chaque brique fonctionne et que les flux
logs/metrics/traces circulent de bout en bout.

### 9.1 Vérifier les services et endpoints

```bash
cd <path-to-app>/logs_trace_monitoring
docker compose ps

curl -fsS "http://localhost:${OTEL_COLLECTOR_HEALTH_PORT:-13133}/" >/dev/null && echo "otel-collector: OK"
curl -fsS "http://localhost:${PROMETHEUS_PORT:-9090}/-/ready" >/dev/null && echo "prometheus: OK"
curl -fsS "http://localhost:${LOKI_PORT:-3100}/ready" >/dev/null && echo "loki: OK"
curl -fsS "http://localhost:${TEMPO_PORT:-3200}/ready" >/dev/null && echo "tempo: OK"
curl -fsS "http://localhost:${GRAFANA_PORT:-3000}/api/health" >/dev/null && echo "grafana: OK"
```

### 9.2 Simulation de logs Docker (stdout/stderr)

Cette simulation valide la collecte `filelog` depuis les fichiers Docker
`/var/lib/docker/containers/*/*-json.log`.

```bash
docker run --rm --name app-docker-log-sim alpine:3.20 sh -c \
'i=1; while [ "$i" -le 20 ]; do echo "APP_SIM_LOG_DOCKER idx=$i"; i=$((i+1)); sleep 1; done'
```

Vérifier dans Grafana (Explore, datasource Loki) :
```logql
{exporter="OTLP"} | json | line_format "{{.body}}" |= "APP_SIM_LOG_DOCKER"
```

Attendu:
- des lignes `APP_SIM_LOG_DOCKER idx=...`
- timestamp récent

### 9.3 Simulation OTLP (logs, traces, metrics)

Ces tests valident l'entrée OTLP du collector (`4317/4318`) et le routage:
- logs -> Loki
- traces -> Tempo
- metrics -> Prometheus

Logs OTLP:
```bash
docker run --rm --network "${OBS_NETWORK_NAME:-lgtm_observability}" \
  ghcr.io/open-telemetry/opentelemetry-collector-contrib/telemetrygen:latest \
  logs --otlp-endpoint otel-collector:4317 --otlp-insecure \
  --service webapp-telemetrygen --body "APP_SIM_OTLP_LOG" --duration 20s --rate 5
```

Traces OTLP:
```bash
docker run --rm --network "${OBS_NETWORK_NAME:-lgtm_observability}" \
  ghcr.io/open-telemetry/opentelemetry-collector-contrib/telemetrygen:latest \
  traces --otlp-endpoint otel-collector:4317 --otlp-insecure \
  --service webapp-telemetrygen --duration 20s --rate 5
```

Metrics OTLP:
```bash
docker run --rm --network "${OBS_NETWORK_NAME:-lgtm_observability}" \
  ghcr.io/open-telemetry/opentelemetry-collector-contrib/telemetrygen:latest \
  metrics --otlp-endpoint otel-collector:4317 --otlp-insecure \
  --service webapp-telemetrygen --duration 20s --rate 5
```

### 9.4 Ce qu'on doit voir dans chaque outil

Collector (`docker compose logs -f otel-collector`):
- pas d'erreur d'export vers Loki/Tempo/Prometheus
- activité sur les pipelines `logs`, `traces`, `metrics`

Loki (Grafana Explore):
- requête Docker:
  - `{exporter="OTLP"} | json | line_format "{{.body}}" |= "APP_SIM_LOG_DOCKER"`
- requête OTLP logs:
  - `{exporter="OTLP"} | json | line_format "{{.body}}" |= "APP_SIM_OTLP_LOG"`

Labels Loki utiles (logs Docker) :
- `exporter`
- `deployment_environment`
- `service_namespace`
- `stream`
- `container_id`

Exemples de requêtes par label :
```logql
{container_id="49f771b5af0863eb25de19c47788f14bf0da5dbeadeb8a84047029f6f824cb69"} | json | line_format "{{.body}}"
```
```logql
{stream="stderr"} | json | line_format "{{.body}}" |= "ERROR"
```

Trouver rapidement le `container_id` d'un conteneur Docker :
```bash
docker ps --no-trunc --format '{{.ID}} {{.Names}}'
```

Tempo (Grafana Explore -> Tempo):
- service `webapp-telemetrygen` visible dans la recherche
- traces récemment générées affichables

Prometheus:
- requête de santé:
  - `up`
- requêtes collector (doivent monter après simulation):
  - `sum(rate(otelcol_receiver_accepted_log_records[1m]))`
  - `sum(rate(otelcol_receiver_accepted_spans[1m]))`
  - `sum(rate(otelcol_receiver_accepted_metric_points[1m]))`

Grafana:
- datasources `Prometheus`, `Loki`, `Tempo` en status "OK"
- navigation Explore fonctionnelle sur les 3 datasources

### 9.5 Diagnostic rapide si rien n'apparait

1. Vérifier le réseau utilisé par `telemetrygen`:
   `docker network ls | grep "${OBS_NETWORK_NAME:-lgtm_observability}"`
2. Vérifier le collector:
   `docker compose logs --tail 200 otel-collector`
3. Vérifier les targets Prometheus:
   `http://localhost:${PROMETHEUS_PORT:-9090}/targets`
4. Vérifier que le test tourne sur la même machine Docker pour la collecte `filelog`.
5. Si une requête Loki du type `{job=~".+"}` ne retourne rien:
   - utiliser `{exporter="OTLP"}` comme sélecteur de base
   - parser le message:
     `{exporter="OTLP"} | json | line_format "{{.body}}"`
6. Si le collector affiche `client version 1.25 is too old`:
   - vérifier `OTEL_DOCKER_API_VERSION=1.44` dans `.env` (ou `.env.prod`)
   - recréer le collector en dev:
     `docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --force-recreate otel-collector`
   - recréer le collector en prod:
     `docker compose --env-file .env.prod -f docker-compose.yml -f docker-compose.prod.yml up -d --force-recreate otel-collector`
   - recontrôler:
     `docker compose logs --tail 200 otel-collector`
