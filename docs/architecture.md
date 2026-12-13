[Back](README.md)

# Architecture

## Runtime shape

Everything is behind one TLS endpoint. nginx (OpenResty) terminates TLS, routes by path, and
checks the per-tool session cookie against Redis before proxying anything administrative.

```mermaid
flowchart LR
    clients["Web browser"]
    nginx["OpenResty (nginx)<br/>TLS · routing · Redis cookie check"]
    app["nyx_ui (Vue)<br/>nyx_rest (gunicorn)<br/>workers (Python)"]
    pg[(PostgreSQL 18)]
    redis[(Redis)]
    amq[(ActiveMQ)]
    es[(Elasticsearch 9 · single node)]
    obs["Kibana · Cerebro<br/>Logstash · ILM<br/>ElastAlert · nyx_logs"]

    clients --> nginx --> app
    app --> pg
    app --> redis
    app --> amq
    app --> es
    es --> obs
```

The API and the workers never talk to each other directly: every asynchronous interaction goes
through ActiveMQ (see [broker contract](broker-contract.md)).

## Services

Image tags live in `nyx/docker-compose/docker-compose.yml` — that file is the single source of
truth, and this table deliberately repeats **no version number**: the ones it used to carry had
drifted two major versions behind the file they described. Every service of the compose file is
listed below, in the order a request meets them.

| Service (container) | Image repository | Role |
| --- | --- | --- |
| `nginx` | `openresty/openresty` | TLS, routing, Basic Auth, Redis cookie checks |
| `certgen` | `alpine/openssl` | One-shot: writes the self-signed TLS pair into `nyx/certs/` when there is none (`nginx` waits for it) |
| `nyx_ui` | `snuids/nyx_ui` | Web console, served by a small express server on port 7654 |
| `nyx_logs` | `snuids/nyx_logs` | Log and file browser at `/logs/` |
| `nyx_restapi` | `snuids/nyx_rest` | REST API, gunicorn with 3 workers on port 8000 |
| `nyx_rest_helper` | `snuids/nyx_rest_helper` | Executes the large exports and mails them; built and versioned with the API |
| `nyx_lambda` | `snuids/nyx_lambda` | Runs the notebooks in `notebooks/Lambdas` on interval, message or cron |
| `nyx_reportrunner_1` | `snuids/nyx-reportrunner` | Renders reports (Jasper, Python, notebooks, Grafana exports) |
| `nyx_scheduler` | `snuids/nyx_reportscheduler` | Computes the next runs of the periodic reports |
| `nyx-jasper-creator` | `snuids/nyx-jasper-creator` | Builds report templates and answers the report runner's API |
| `camelworker1` | `snuids/camel4` | Apache Camel ETL routes: Spring XML (`nyx/camelworkers/camelworker1/config.xml`), plus a `routes/` directory of `*.camel.yaml` loaded next to it when one is mounted |
| `amqc` | `snuids/activemq-amqcmonitoring` | ActiveMQ broker + its monitoring console |
| `nyx_ws_server` | `snuids/nyx_ws_server` | ActiveMQ → WebSocket bridge, pushes live module status to the console |
| `nodered` | `nodered/node-red` | Flows, report orchestration, spreadsheet upload UI |
| `postgres` | `postgres` | Relational storage for SQL-backed applications |
| `esnodebal` | `elastic/elasticsearch` | The only Elasticsearch node that runs (`discovery.type: single-node`) |
| `redis` | `redis` | Sessions, per-tool cookies, transient state |
| `kibana` | `elastic/kibana` | Stock Kibana at `/kibana/` |
| `kibananyx` | `elastic/kibana` | Kibana with the NYX dashboards at `/kibananyx/` |
| `cerebro` | `lmenezes/cerebro` | Elasticsearch cluster administration |
| `logstash` | `elastic/logstash` | Log pipeline (TCP 5001 + file inputs) |
| `ilm_bootstrap` | `curlimages/curl` | Writes the index-lifecycle policies and templates, once per `up` (retention itself is the cluster's) |
| `elastalertrest` | `bitsensor/elastalert` | Alerting (rules are not tracked, see below) |
| `monitordocker` | `snuids/nyxmonitordocker` | Container health and infrastructure metrics into Elasticsearch |
| `anaconda` | `snuids/anaconda` | Jupyter at `/ipython/` |
| `nyx_mobile` | `snuids/nyx_mobile` | Mobile front-end at `/mobile/` — **deprecated** (`nyx_mob` archived), not deployed on the current instance |

`esnode1`, `esnode2` and `esnode3` exist as configuration for a multi-node cluster but are
commented out in the compose file. Elasticsearch, Kibana, Logstash and PostgreSQL are pinned
platform versions, not an oversight: upgrading them is a separate operation with a data migration.
See [`operations.md`](operations.md) for the versions currently pinned and how they move, and
[what an instance adds](instance.md) for the services a real deployment runs on top of this file.

## Host ports

Only a few are meant to be reachable from outside the Docker network:

| Port | Service | Notes |
| --- | --- | --- |
| 80, 443 | `nginx` | Redirect and the actual platform |
| 9200 | `nginx` → `esnodebal` | Elasticsearch, protected by Basic Auth; do not expose publicly |
| 5801 | `kibana` | Direct Kibana, bypasses nginx (no cookie check) |
| 5444 → 5432 | `postgres` | Database |
| 61613, 61614, 61616 | `amqc` | STOMP, STOMP over SSL, OpenWire |

The compose file also maps a set of legacy nginx ports (5701, 5702, 8080, 8162, 6601, 9000,
9001, 444, 61619). They come from older deployments; the platform only needs 80 and 443.

## Routes

`nyx/nginx/default.conf` is the routing table. Adding a service means adding both a compose
entry and a `location` block.

| Path | Target | Protection |
| --- | --- | --- |
| `/` | `nyx_ui` | session cookie checked by the UI itself |
| `/api/`, `/swagger.json`, `/swaggerui/` | `nyx_restapi` | token in the request (`?token=`), see [REST API](api.md) |
| `/kibana/`, `/kibananyx/` | `kibana`, `kibananyx` | Lua check of `nyx_kibana` / `nyx_tok` cookie in Redis |
| `/nodered/` | `nodered` | Lua check of `nyx_nodered` cookie, Basic Auth on the socket |
| `/cerebro/` | `cerebro` | Lua check of `nyx_cerebro` cookie |
| `/amqc/` | `amqc` | Lua check of `nyx_amqc` cookie |
| `/ipython/` | `anaconda` | Lua check of `nyx_anaconda` cookie |
| `/logs/` | `nyx_logs` | Lua check of `nyx_logs` cookie |
| `/generatedreports/` | static files | Lua check of the `nyx_reports` cookie in Redis, falling back to `nyx_kibananyx` |
| `/temp/`, `/public/` | static files | none |

`/kibananyx/` has one extra job: it stores the body of every dashboard query in Redis
(`nyx_kib_msearch<token>`) so that `/api/v1/kibana_load` can export the data behind a Kibana
panel.

The Elasticsearch proxy on port 9200 and the Node-RED socket are additionally protected by
`auth_basic` with `/etc/nginx/conf.d/.htpasswd` inside the container. `kibana` on port 5801 is
**not** protected — do not publish it.

## Volumes

Runtime data is bind-mounted next to the repository, so a directory that does not exist yet is
created by Docker as `root`, which then breaks the workers. Create them before the first start
(see [Running locally](../running_locally.md)).

| Host path | Used by | Content |
| --- | --- | --- |
| `nyx/logs` | almost every container | per-service logs, also harvested by Logstash |
| `nyx/generatedreports`, `.../rapi` | report runner, API, rest_helper | generated reports and exports, served at `/generatedreports/` |
| `nyx/backup`, `nyx/config_backup` | Camel worker, backup scripts | working directories for the ETL and the backups |
| `nyx/notebooks` | lambda, anaconda | notebooks, including `notebooks/Lambdas` |
| `nyx/node_red_data` | nodered | flows |
| `nyx/public_www` | nginx | static files at `/public/` |
| `nyx/reportrunner/jasper`, `.../pythondef`, `.../generated` | report runner | report definitions and output |
| `nyx/camelworkers/camelworker1` | camelworker1 | ETL route definition — the Spring context, and the `routes/` directory a designer writes into |

Four volumes use hardcoded absolute host paths and must be adapted to the machine:
`/home/nyx/elkdata/esnodebal/data`, `/home/nyxinstall/nyx/postgresqldata`, and the two
Kibana plugin directories.

## Request flow

1. The console logs in against `/api/v1/cred/login`. The API returns a token and one cookie per
   tool the user's privileges allow.
2. nginx lets the user into `/kibana/`, `/nodered/`, … only if the corresponding Redis key
   (`nyx_<tool>_<token>`) exists.
3. A screen is a document in the `nyx_app` index; the UI renders it with a generic component,
   so adding a screen does not require a UI release (see [data model](data-model.md)).
4. Reads and writes go to `/api/v1/generic_search` / `/api/v1/generic` (Elasticsearch) or
   `/api/v1/pg_search` / `/api/v1/pg_generic` (SQL). The API applies the index-level privileges
   and user filters before returning anything.
5. Exports above the inline threshold, and every report, are handed to the broker and delivered
   later (file, mail, or WebSocket notification). The report pipeline — console, API, Node-RED,
   report runner, Jasper creator, mail — is described step by step in
   [Report generation](report-flow.md).

## Known gaps

- **The Node-RED flows are not tracked.** They live in the `node_red_data` volume and drive the
  report pipeline (task document, mail, spreadsheet upload) — see
  [operations](operations.md#the-node-red-flows). Losing the volume loses the pipeline.
- **`/queue/NYX_REPORT_STEP1` is not in the API's destination allow-list**, so submitting a report
  only works for an `admin` account (see [report flow](report-flow.md#known-gaps)).
- **ElastAlert rules are not tracked.** `elastalertrest` mounts `nyx/elastalert/rules/`,
  `alerts.py` and `elastalert.py`, which are absent from a fresh clone: the container will not
  start until they are provided or the service is commented out.
- `nyx/ELK/esnodebal/data/` contains a few tracked Elasticsearch node-state files even though
  `**/data/nodes/**` is ignored — they predate the ignore rule.
