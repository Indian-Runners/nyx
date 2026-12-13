[Back](README.md)

# NYX in one page: what it connects to

A sheet for someone evaluating the platform. Every row is something the stack **wires today** —
nothing here is a roadmap, and nothing is a full integration list either: the point is that a
component you already run (a device, a database, an identity provider) has a documented way in.
The screenshots come from a production instance.

The four answers, then the detail.

| Question | Short answer |
| --- | --- |
| **Integrations** | REST API, ActiveMQ (OpenWire, STOMP, MQTT), Apache Camel routes, Node-RED, Python lambda workers, file and spreadsheet upload, WebSocket push, Kaoto designer |
| **Databases** | Elasticsearch 9 (documents), PostgreSQL 18 and Microsoft SQL Server (relational applications), Redis (sessions), files on disk (reports, logs, notebooks) |
| **Dashboards and reports** | Kibana, Grafana, Vega / Vega-Lite, JupyterLab, JasperReports, Python and notebook report builders, CSV / XLSX / DOCX / PDF exports, scheduler with mail delivery |
| **Authentication** | Password (optional SMS second factor), Active Directory / LDAP, GitHub, Microsoft Entra ID, Google, plus administrator impersonation |

Where a row says *instance*, it is a choice a deployment makes — the template in this repository does
not ship it. See [what an instance adds](instance.md) for the shape of the difference.

## 1. Integrations

Data enters and leaves through the broker, the API, or both. No component calls another directly:
every asynchronous hop is a queue or a topic ([broker contract](broker-contract.md)).

| Integration | Direction | What it is | Where it lives |
| --- | --- | --- | --- |
| REST API | in / out | `/api/v1/…` with a session token: read and write any document, run SQL applications, export, launch reports, execute a lambda. Swagger UI at `/api/doc/` | template (`nyx_rest`) |
| ActiveMQ | in / out | The internal bus. OpenWire `61616`, STOMP `61613` / `61614` (SSL), MQTT `1883` — a JMS client, a STOMP bridge or an MQTT device all land on the same broker | template (`amqc`) |
| Apache Camel routes | in / out | Normalisation and ETL: consume a queue or a topic, reshape, write to any destination. One container per worker, routes in a mounted XML file or in `*.camel.yaml` | template (`camelworker1`) |
| Node-RED | in / out | Flows behind the report pipeline (job state, mail) and user-facing upload screens, at `/nodered/` | template service, route added on an instance |
| Python lambda workers | in / out | One notebook per action, triggered on an interval, a cron expression or a broker message; callable over REST with a short answer | template (`nyx_lambda`) |
| MQTT devices | in | A Mosquitto gateway in front of the broker, per-topic ACL, for field devices and home-automation hubs | instance |
| File and spreadsheet upload | in | An `upload` screen relays the file to a broker destination; an importer worker does the parsing | template screen, optional worker |
| WebSocket push | out | Broker topic → browser, addressed to one login: "report ready", "export ready", module status | template (`nyx_ws_server`) |
| Kaoto | authoring | Visual Apache Camel route designer, in the optional [`kaoto-files`](https://github.com/Indian-Runners/kaoto-files) page (one worker's route file, linked from the console) or as the upstream `/kaoto/` image | optional |
| SMS gateway | out | `AUTH_SMS` topic: the second authentication factor is a message to your SMS provider | instance |
| Prometheus metrics | out | `/metrics` on the API and the workers: counters, latency, errors | template / instance |
| Webhooks | in | Delivery and partner callbacks arrive as broker topics (Onfleet is wired this way) | instance |

Screenshots of that wiring, taken on an instance: the applications themselves are documents —
one row per screen, with the type that renders it (table, Grafana, Kibana, Vega, upload, form,
built-in page) — and the Camel workers report their routes, their state and their counters, each
consumer kind colour-coded. The same monitor in the dark theme is the last image of this page.

![The console, Apps configuration: every screen is a document, with type and order](images/product/apps-configuration.jpg)

*Every screen is a document (`nyx_app`): the type column decides what renders it. Adding a screen is
a row, not a deployment.*

![The Camel monitor: two workers, nine routes, state and exchange counters](images/product/camel-monitor.jpg)

*The Camel monitor: routes reported every 5 s by every worker, `jms` and `timer` consumers
colour-coded, and the age of the last report in its own column.*

The same routes can be written in YAML — the format Kaoto edits — and loaded next to the Spring XML:
one runner, both dialects, the YAML resolving the `<bean>` declared in the XML by name.

A visual designer can sit in front of those files. [`kaoto-files`](https://github.com/Indian-Runners/kaoto-files)
serves a Kaoto page that opens one worker's route file — the file the runner loads, read and written
through a small file API, with no second copy of it — behind the console session and a `kaoto`
privilege; the standalone Kaoto image, `/kaoto/`, is the upstream editor and needs no plumbing. The
console links to the page from the route monitor and from the process details dialog, both landing on
`/kaoto/files/?worker=…&file=…`, and a worker whose routes are still only in Spring XML is described
rather than faked: the page lists the route ids its `camel-context.xml` declares, and offers to create
the YAML file.

![Kaoto: the routes of a worker on a canvas, from the same YAML the runner loads](images/product/kaoto-designer.jpg)

*Kaoto on a worker's routes, read from the mounted `*.camel.yaml` the runner loads — `timer`,
`setBody`, `log`, `jms`, `quartz`, `choice` and `direct` steps — edited without touching the file.*

Node-RED takes what is not worth a Java worker. Here the flow that carries the platform's own life
signs — the module topic, and the route-status topic the monitor above reads — into Elasticsearch.

![Node-RED: the module-info flow, from the broker topics to the Elasticsearch bulk request](images/product/nodered-module-info.jpg)

*Node-RED at `/nodered/`: `NYX_MODULE_INFO` and `ROUTE_STATUS` joined, reshaped and posted to
Elasticsearch — the pipeline behind the module list and the Camel monitor above.*

## 2. Databases

NYX is not a database: it is a metadata-driven front end over the stores you already have, and it
treats them as two families — documents, and rows.

| Store | What it holds | Notes |
| --- | --- | --- |
| **Elasticsearch 9** | Collected documents, the platform's own metadata (screens, privileges, filters, translations, report definitions, accounts), logs, module health, route status | A single node in the template, a real cluster on an instance. Index-lifecycle policies handle retention; per-index access rules (`nyx_indice`) carry privileges and **row-level filters**, and can notify a broker destination on every write |
| **PostgreSQL 18** | Relational applications: a screen is a stored SQL statement, list and detail, with `${FILTER}` injection for the row restriction | One connection per API worker; both engines are written the same way in the console |
| **Microsoft SQL Server** | Same application type, same screens, selected per application (`databaseType: sqlserver`) | Through ODBC Driver 18; generic CRUD is parameterised on both engines |
| **Redis** | Sessions and per-tool cookies, OAuth state, SMS codes, transient state, the Kibana query bodies the console replays for panel exports | Never a system of record |
| **Files on disk** | Generated reports, worker logs, notebooks, certificates | Bind-mounted next to the stack; the report download route is session-checked |

A new SQL application is a configuration document: `databaseType`, `database`, `sql`, `pkey`, the
columns. No code, no release — the same rule as an Elasticsearch screen
([data model](data-model.md)).

## 3. Dashboards and reporting

**Dashboards.** Four ways to read the same data without copying it anywhere:

| Surface | What you get | Where |
| --- | --- | --- |
| Kibana | The full Kibana at `/kibana/`, and a NYX one with the platform's dashboards at `/kibananyx/`; embedded as a console screen with its own time selector | template |
| Grafana | Embedded dashboards at `/grafana/`, following the console's light/dark theme; dashboards kept in step with the configuration | instance |
| Vega / Vega-Lite | A visualisation specification stored as a screen, reading an index or a SQL application directly | template (console) |
| JupyterLab | Notebooks at `/ipython/` against the same Elasticsearch and PostgreSQL — analysis, and the code a lambda worker runs | template (JupyterLab on an instance) |

Operational tooling comes along: a log and file browser (`/logs/`), Cerebro for the cluster,
Redis Commander, container maps and health screens.

![A Grafana dashboard embedded as a console screen: CPU, memory, disk and network](images/product/grafana-monitoring.jpg)

*A Grafana dashboard as a screen — the same rows and gauges an operator already knows, inside the
console's own navigation.*

![A Kibana dashboard embedded as a console screen: memory per container](images/product/kibana-containers.jpg)

*A Kibana dashboard, same idea: the console frames it and passes the session, so no second login.*

**Reporting.** A report is a definition in the platform, not a script in a crontab:

| Piece | What it covers |
| --- | --- |
| Renderers | JasperReports templates (`.jrxml`, on the cluster or on a JDBC datasource), Python scripts, notebooks, Grafana panel exports |
| Outputs | XLSX, DOCX, PDF (any rendered office file is converted by LibreOffice/Gotenberg), CSV for table exports |
| Delivery | Mail per recipient, download from the generated-reports folder, in-browser notification over the WebSocket |
| Scheduling | Periodic definitions (day, week, month, cron) computed by the scheduler; a run can also be triggered from the console with parameters |
| History | Every run is a task document: status, downloads, recipients, error — visible in the console |

Table exports follow the same rule as reports: inline under a row threshold, queued to a worker and
mailed above it, so a 200 000-row export does not hold an HTTP request open.

![The Reports tab: one definition per report, with the formats it produces](images/product/reports-list.jpg)

*Each definition carries the formats it produces — `xlsx`, `docx` + `pdf` — its privilege and its
parameter count. The play button runs it now; the scheduler runs it on its own.*

![The Tasks tab: every run, its duration, its user and its downloads](images/product/reports-tasks.jpg)

*Every run leaves a task: status, duration, parameters, and one pill per file produced. Nothing is a
file dropped in a mailbox without a record.*

## 4. Authentication

The provider says *who you are*; the account document says *what you may open*. No sign-in creates
privileges — an unknown identity is refused, or filed disabled for an administrator to activate.
Full detail, with the environment variables of each provider, in [signing in](authentication.md).

![The sign-in screen: password, then GitHub, Microsoft and Google](images/product/login.jpg)

*The password form, then one button per configured provider — a button appears only when the API can
actually complete that exchange.*

| Method | Switched on by | Notes |
| --- | --- | --- |
| Password | always | 12 characters minimum, no composition rules; 5 attempts per account **and** per IP in 5 minutes, then `429` with `Retry-After`; a provisional password opens the change form and nothing else |
| SMS second factor | `doublePhase` on the account | Five-digit code, 120 s, single use, sent through the `AUTH_SMS` topic |
| Active Directory / LDAP | `AD_SERVER`, `AD_DOMAIN`, `AD_BASE_DN` | Accounts can be filed from directory groups |
| GitHub | `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GITHUB_REDIRECT_URI` | OAuth, single-use state bound to the browser |
| Microsoft Entra ID | `ENTRA_TENANT_ID`, `ENTRA_CLIENT_ID`, `ENTRA_CLIENT_SECRET`, `ENTRA_REDIRECT_URI` | Same exchange, tenant-checked |
| Google | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI` | Same exchange |
| Impersonation | an `admin` account | `admin>user` in the login field, to reproduce what a user sees |

Every way in ends on the same place: a session token in Redis (24 h), one cookie per tool, and an
OpenResty check of that cookie in front of every administrative route. The console shows a provider's
button only when the API reports it configured, so a half-configured provider cannot produce a
sign-in that fails after the redirect.

## 5. Footprint and operations

- **One TLS endpoint.** OpenResty terminates TLS, routes by path, and checks the session cookie
  before proxying anything administrative; a screen is a document, so a new one costs no deployment.
- **Docker Compose, on your host.** On-premise or in your own cloud account. The template runs 26
  services; the reference deployment runs 39 — the difference is cluster size, observability and
  report extras, all listed in [what an instance adds](instance.md).
- **No black box.** Every worker publishes a life sign with its own version, and the containers are
  listed with their image tags, so what runs is what is claimed to run.
- **BSD 2-Clause.** Self-host it, modify it, ship it inside your organisation.

![The module overview: one card per worker, with version, life signs and last start](images/product/modules-overview.jpg)

*One card per worker: version as read from the running code, life signs, message counters, last
life sign and start time. A version that does not move after a deployment is visible here.*

![The container inventory: name, image tag, created, started, status](images/product/docker-containers.jpg)

*The containers, with the image tag that is actually running — the same figure the compose file
pins.*

![The same route monitor in the dark theme](images/product/camel-monitor-dark.jpg)

*The dark theme, on the same screen: the console stores the choice on the account, not in the
browser.*
