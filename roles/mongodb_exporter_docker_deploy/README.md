# MongoDB Prometheus exporter docker deploy

Deploys the Percona [`mongodb_exporter`](https://github.com/percona/mongodb_exporter) next to the MongoDB container of each
node, so the Prometheus/Grafana of the Kubernetes cluster can show the health of the replica set: member states, replication
lag, connections against `--maxConns`, operations and latency, the WiredTiger cache, the disk of the data and the size of the
databases.

It is a separate role, called as the last task of the "Deploy Mongo servers" play of `deploy.yml`. It never restarts the
`mongo` container.

```
mongo VM
  mongo container            :27017  <--- local queries, every scrape ---+
  percona-mongodb-exporter   :9216   <--- Prometheus (k8s) scrapes this --+
```

## What it does, on each node, in order

1. Validates the configuration (see the required variable below).
2. Waits for the node to be the primary or a secondary of the replica set. If it is not, the role stops **before**
   touching the MongoDB user.
3. Creates the MongoDB user of the exporter, only when it is missing, has another password or has other roles. It runs on
   the primary (through a replica set connection) and waits for a majority, so the first node creates it and the next ones
   find it ready and skip this step.
4. Writes the `Makefile` and `/nau/ops/mongodb-exporter/credentials.env` (owner `root`, mode `0400`) and starts the exporter
   container.
5. Waits until `http://<node>:9216/metrics` answers with `mongodb_up 1`.

The user has the `clusterMonitor` role and `read` on `local`, what the exporter documents: `serverStatus`,
`replSetGetStatus`, `getDiagnosticData` and `dbStats`, and nothing that writes. Any other role found on the user is removed
(`updateUser` replaces the list).

The scripts run `mongosh` inside the `mongo` container with the script on stdin, as the MongoDB admin user
(`MONGO_ADMIN_USER`, `MONGO_ADMIN_PASSWORD`). No password is in a command line, the logs or `--diff`: the tasks that see one
use `no_log`, and the next task reports a failure without it.

## Required variable

Define it per environment in `secure-nau-data` (`envs/<env>/group_vars/mongo_docker_servers.yml`):

```yaml
mongodb_exporter_password: "<exactly 32 letters and digits>"
```

- One password per environment, because the user is one per replica set. Keep a copy in the NAU password database.
- The role fails, without printing the value, if it is missing, the wrong length or has symbols. The placeholder
  `CHANGE-ME-32-LETTERS-AND-DIGITS-ONLY` fails on purpose: with it, a full Mongo deploy skips the exporter.
- Keep the quotes. Without them YAML reads a value of only digits as a number: the check of the role passes, and
  `createUser` fails later with `wrong type 'double'`.

Generate one with `openssl rand -hex 16`.

## Deploy

A full Mongo deploy deploys the exporter too, as its last step, **when `mongodb_exporter_password` is valid**. Without one
the exporter is skipped with a message and the Mongo deploy goes on:

```bash
ansible-playbook -i nau-data/envs/<env>/hosts.ini deploy.yml --limit mongo_docker_servers -e mongo_deploy=true
```

To deploy only the exporter, add the tag. No MongoDB task runs, so mongod is not restarted. It stays one node at a time
(`serial`), and an explicit run fails on a missing or invalid password instead of skipping. Start with the last node:

```bash
ansible-playbook -i nau-data/envs/<env>/hosts.ini deploy.yml \
  --limit 'mongo_docker_servers[-1]' -e mongo_deploy=true --tags mongodb_exporter
```

Preview what it would change (it connects to the node, reads, and writes nothing):

```bash
ansible-playbook -i nau-data/envs/<env>/hosts.ini deploy.yml \
  --limit 'mongo_docker_servers[-1]' -e mongo_deploy=true --tags mongodb_exporter --check --diff
```

`--tags docker_deploy` runs this whole role too, as a run without tags does. To deploy only MongoDB, add
`--skip-tags mongodb_exporter`.

If the exporter fails during a full Mongo deploy, the play stops on that node, after its MongoDB was deployed, and the
next nodes are not deployed, because the play runs one node at a time. To finish the MongoDB rollout first, deploy the
remaining nodes without the exporter, then fix it and deploy it alone as above:

```bash
ansible-playbook -i nau-data/envs/<env>/hosts.ini deploy.yml \
  --limit '<remaining nodes>' -e mongo_deploy=true --skip-tags mongodb_exporter
```

`<env>` is the folder of `secure-nau-data` (`development`, `staging`, `production`).

Running it again does not restart the exporter, and the user is only touched when it differs. The recap still shows
`changed` for the shell tasks of `ansible-docker-deploy` (as in the other roles), so it does not tell if something drifted.
The container is recreated only when the credentials file or the compose file change, for example on a password rotation.

### Check it

```bash
cd /nau/ops/mongodb-exporter && make healthcheck
```

It checks that the container is `running` (not restarting or exited) and that the exporter can query the MongoDB of its
node (`mongodb_up 1`). The image has no shell, so the metrics are read with `curl` from the host.

```bash
curl -s <node ip>:9216/metrics | grep -E '^mongodb_up|^mongodb_rs_myState|^mongodb_ss_connections\{.*conn_type="current"'
```

## Monitoring with SNMP (Icinga)

When `mongodb_exporter_password` is valid, `group_vars/mongo_docker_servers.yml` adds an `extend` to the snmpd
configuration of the MongoDB nodes, like the other roles do. It prints `OK` when `make healthcheck` passes:

```bash
snmpwalk -v 2c -c <community> <node> 'NET-SNMP-EXTEND-MIB::nsExtendOutputFull."mongodb_exporter_healthcheck"'
```

- It reaches the node with the snmpd step of the Mongo play (no tag). A run with only `--tags mongodb_exporter` does not
  touch snmpd.
- **The Icinga service that reads it has to be created in Icinga**, it is not part of this repository.
- The check is not added to `makefile_healthcheck` on purpose: that list is waited on for up to 25 minutes by the
  maintenance playbooks, so a dead metrics exporter would block the maintenance of the MongoDB nodes.
- `mongodb_exporter_docker_deploy_base_folder` is also defined in `group_vars/mongo_docker_servers.yml`, because
  `snmpd_configs` is evaluated outside the Mongo play too.

## Prometheus and the firewall

This role only exposes the metrics. Prometheus must be told to scrape `<node IP>:9216` (a `ScrapeConfig` in the
`monitoring` global app of `nau-kubernetes-manifests`), and the Kubernetes worker nodes must reach port `9216` of the
MongoDB VMs.

The exporter has no auth or TLS, so it listens only on the address of the node on the network of the Kubernetes workers:
`ansible_additional_ipv4` when the node has one (stage), else `ansible_host` (dev and prod). Set
`mongodb_exporter_listen_ip: ""` to listen on all interfaces. If an environment enables `mongo_docker_servers_firewall_ports`
in `secure-nau-data`, add port `9216` for the Kubernetes workers there, or the scrape stops without any error on the node.

## Rotate the password

Change `mongodb_exporter_password` in `secure-nau-data` and deploy each node as above. The first node updates the user,
every node rewrites its file and recreates its container. Between the first node and the last one the other nodes keep
the old password and report `mongodb_up 0` until their turn, so do it in one go.

That `mongodb_up 0` fires the critical alert `MongoDBDown` after 2 minutes. Before you start, silence it in the
Alertmanager of the cluster with the matchers `alertname="MongoDBDown"` and `environment="<dev|stage|production>"` (the
label of the ScrapeConfig, not the folder of `secure-nau-data`), and expire the silence when `make healthcheck` passes on
every node.

## Collectors

The exporter connects only to its own node (`directConnection=true`), also when it is a secondary, and runs these
collectors on each scrape:

| Collector | What it reads | Series per node (lab) |
|---|---|---|
| `diagnosticdata` | `getDiagnosticData`: `serverStatus` (connections, operations, latency, WiredTiger, locks, memory) and the system metrics of mongod, the free space of `/data/db` included | about 2800 |
| `replicasetstatus` | `replSetGetStatus`: the state, health, optime and ping of every member as this node sees them | about 75 |
| `dbstats` | `dbStats` of each database: data, storage and index size | about 16 per database |
| `fcv` | the feature compatibility version | 1 |

Measured with MongoDB 7.0.25 (the production image) in a three-node replica set: about 3000 series per node, a scrape of
0.15 s, and 18 MiB of memory for the exporter.

Do not add `--collect-all`, `collstats`, `indexstats` or `topmetrics` without measuring them on a copy of the production
data: they add commands or series for every collection on each scrape, and Open edX has many collections.

## Variables

| Variable | Default | What |
|---|---|---|
| `mongodb_exporter_password` | required | 32 letters and digits |
| `mongodb_exporter_user` | `mongodb_exporter` | MongoDB user |
| `mongodb_exporter_roles` | `clusterMonitor` on `admin`, `read` on `local` | roles of the user |
| `mongodb_exporter_docker_image` | `docker.io/percona/mongodb_exporter:0.55.0@sha256:...` | pinned version |
| `mongodb_exporter_docker_container_name` | `percona-mongodb-exporter` | must not start with `mongo`, see Notes |
| `mongodb_exporter_listen_ip` / `_listen_port` | `ansible_additional_ipv4`, else `ansible_host` / `9216` | where it listens |
| `mongodb_exporter_collector_flags` | see Collectors | collectors |
| `mongodb_exporter_admin_username` / `_password` | `MONGO_ADMIN_USER` / `MONGO_ADMIN_PASSWORD` | creates the user |
| `mongodb_exporter_replica_set` | `MONGO_REPL_SET` | the replica set, to find the primary |
| `mongodb_exporter_mem_limit` / `_pids_limit` | `128m` / `64` | container limits |
| `mongodb_exporter_restart_max_retries` | `5` | restarts after a crash, never reset |

## Notes

- **Container name.** It is `percona-mongodb-exporter` and not `mongodb-exporter`, because the memory healthcheck of the
  mongo role (`egrep "^mongo"` in its Makefile) matches containers by that prefix and would also check the exporter.
- **The credentials are in the environment of the container.** The image has no shell to read a file, so docker-compose
  reads `credentials.env` (root only) into `MONGODB_USER` and `MONGODB_PASSWORD`. `docker inspect`, which only root can
  run, shows them.
- **No docker healthcheck on the container.** The deploy helper waits until the `docker ps` status of every container of
  the host is empty or `healthy`, so an `unhealthy` exporter would block the deploys of the other roles.
- **Restart policy: `on-failure:5`, not `always`**, and `stop_signal: SIGKILL`, as in the XtraDB exporter role (see its
  README for the measurements). After 5 crashes it stays `Exited` until the next deploy.
- **Labels.** Most metrics have an `rs_state` label with the state of the node, so a node gets new series when it becomes
  primary or secondary, and `mongodb_up` has a `cluster_role` label only while the exporter can read mongod. The
  ScrapeConfig in `nau-kubernetes-manifests` drops both. Aggregate `by (instance)` in queries anyway, as the dashboard and
  the alerts do.
- **Version.** The exporter is still 0.x and minor versions change metric names. Read its
  [changelog](https://github.com/percona/mongodb_exporter/releases), try it on dev and check the dashboards and alerts before
  changing `mongodb_exporter_docker_image`.

## Remove it

On each node:

```bash
cd /nau/ops/mongodb-exporter && docker-compose down && cd / && rm -rf /nau/ops/mongodb-exporter
```

Then remove the user, on any node (`make mongo-shell` in `/nau/ops/mongo`):

```js
db.getSiblingDB("admin").dropUser("mongodb_exporter", { w: "majority" })
```

and set `mongodb_exporter_password` to the placeholder `CHANGE-ME-32-LETTERS-AND-DIGITS-ONLY` in `secure-nau-data`, so
the next deploy does not bring it back, and run the snmpd step so the `extend` goes away.
