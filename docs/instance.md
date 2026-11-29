[Back](README.md)

# What a deployed instance adds

`nyx/docker-compose/docker-compose.yml` is the **template**: what a fresh install gets, and the
file this repository keeps under review. A running instance is a different compose file, kept with
its own data, certificates and secrets, and never published here. The two are not the same shape,
and that is on purpose — this page says how they differ, so that nobody clones the template
expecting the instance, or reads the instance and expects to reproduce it from git.

The numbers below come from an instance running 39 services against the template's 26.

## Services the instance adds

| Family | Services | Why they are not in the template |
| --- | --- | --- |
| Cluster | `elasticsearch2`, `elasticsearch3`, `elasticsearch4` | The template ships a single node and leaves `esnode1`–`esnode3` commented out. A multi-node cluster needs host capacity and a shard plan that depend on the deployment. |
| Observability | `prometheus`, `alertmanager`, `node-exporter`, `cadvisor`, `elasticsearch_exporter`, `grafana`, `grafananyx`, `grafana_db_syncer` | Metrics, alert routing and dashboards are operational choices, not platform requirements. `grafananyx` serves Grafana behind the console's own session check; `grafana_db_syncer` keeps the dashboards in step with the configuration. |
| Report pipeline | `nyx_converter`, `jupylab` | `nyx_converter` (Gotenberg) turns DOCX/ODT into PDF for the converter service of the report pipeline. `jupylab` runs a current JupyterLab in place of the 2019 `anaconda` image. |
| Operations | `matrix_bridge`, `ssh-attacks`, `redis_commander`, `curator_restarter` | Alerts to a chat room, reporting of authentication failures, a Redis inspector, and a timer that re-runs the one-shot `curator`. Tooling, not platform. |
| Applications | `nyx_controls` | Instance-specific control screens. |

## Services the instance replaces or drops

| Template service | On an instance |
| --- | --- |
| `anaconda` | Replaced by `jupylab` (JupyterLab). |
| `logstash`, `elastalertrest` | Not deployed: the ingestion path and the alerting rules of the instance do not use them. |
| `nyx_mobile` | Not deployed, `nyx_mob` is archived. |
| `certgen` | Not used. The instance serves its own certificate pair, issued outside Docker and mounted into `nginx`; `certgen` exists for a first local install, see [`nyx/certs/README.md`](../nyx/certs/README.md). |

## What never lands in this repository

The instance's compose file, its `.env`, its TLS material and its data volumes. What is published
here is the skeleton and the rule that the compose file is the only place image versions live — so
when the template and an instance drift apart, the template stays the record of what a fresh
install gets.
