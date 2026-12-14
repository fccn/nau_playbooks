# Redis Prometheus exporter docker deploy

Deploys the [`redis_exporter`](https://github.com/oliver006/redis_exporter) next to the Redis container of each node, so
the Prometheus/Grafana of the Kubernetes cluster can show the health and load of Redis: memory and evictions, main-thread
CPU and event loop, clients, snapshots and AOF, the commands, and the length of the Celery queues.

It is a separate role, called as the last task of the "Deploy Redis docker servers" play of `deploy.yml`, after the
keepalived priority is restored. It never restarts the `redis` container and never touches keepalived.

```
redis VM
  redis container   :6381  <--- local queries, every scrape ---+
  kv-exporter       :9121  <--- Prometheus (k8s) scrapes this --+
```

## What it does, on each node, in order

1. Validates the configuration (the password is set, the container name does not contain `redis`, the keys).
2. Creates `/nau/ops/redis-exporter` (`0755`, so that snmpd can run the healthcheck) and writes `password.json` there
   (owner `59000`, the user of the image, mode `0400`).
3. Writes the `Makefile` and the `docker-compose.yml` and starts the container.
4. Waits until `http://<node>:9121/metrics` answers with `redis_up 1`.

There is no Redis user to create: the exporter uses the ACL user of the applications, `nau_redis`, with `REDIS_PASSWORD`
(already defined per environment in `secure-nau-data`), because the `default` user is disabled in every environment. A
read-only user (the minimal ACL is in the "Authenticating with Redis" section of the redis_exporter README) needs a new
`user` line in `redis.conf.j2`, which restarts Redis and moves the VIP: do it together with the other `redis.conf` changes
of nau-technical#1168, after the December peak.

## Container name

The container is `kv-exporter`, not `redis-exporter`. The Makefile of the `redis_docker_deploy` role finds the Redis
container with `docker ps --filter "name=redis"`, which matches any container whose name contains `redis`, and its memory
check uses `egrep "^redis"`. keepalived runs that healthcheck (`make silent-healthcheck`) every 10 seconds on each node. With
a second container that matches, `docker exec` gets two container IDs, the PING check fails, and the VIP moves to the other
node (tested: `make silent-healthcheck` fails with a container named `redis-exporter` and passes again once it is removed).
The role refuses a container name that contains `redis`.

## Enable it per environment

Set it in `secure-nau-data`, `envs/<env>/group_vars/redis_docker_servers.yml`:

```yaml
redis_exporter_enabled: true
```

- Without it (or `false`), a full Redis deploy does not deploy the exporter, and the snmpd step does not add its `extend`.
- `--tags redis_exporter` deploys it anyway, on purpose. Without the flag the snmpd step does not monitor it, so set the
  flag once it is deployed.
- Do not set a default for it in this repository's `group_vars`: those win over `secure-nau-data`, so a default there would
  hide the per-environment value. The playbook reads it as `redis_exporter_enabled | default(false)`
  (`redis_exporter_configured`).

## Deploy

Only the exporter, the backup node first. With `--tags redis_exporter` the play runs only this role: no keepalived task (the
VIP stays where it is), no docker install, no snmpd and no Redis task, so it can run at any time:

```bash
ansible-playbook -i nau-data/envs/<env>/hosts.ini deploy.yml \
  --limit 'redis_docker_servers[-1]' -e redis_deploy=true --tags redis_exporter
ansible-playbook -i nau-data/envs/<env>/hosts.ini deploy.yml \
  --limit 'redis_docker_servers[0]' -e redis_deploy=true --tags redis_exporter
```

Preview what it would change (it connects to the node, reads, and writes nothing):

```bash
ansible-playbook -i nau-data/envs/<env>/hosts.ini deploy.yml \
  --limit 'redis_docker_servers[-1]' -e redis_deploy=true --tags redis_exporter --check --diff
```

A full Redis deploy (`-e redis_deploy=true`, no tag) also deploys the exporter, last, where `redis_exporter_enabled` is
true. `--tags docker_deploy` runs this role too, as it does for the Redis role. To deploy Redis without the exporter, add
`--skip-tags redis_exporter`.

`<env>` is the folder of `secure-nau-data` (`development`, `staging`, `production`).

Running it again does not restart the exporter. The recap still shows `changed` for the shell tasks of
`ansible-docker-deploy` (as in the other roles), so it does not tell if something drifted. The container is recreated only
when the password file or the compose file change, for example when `REDIS_PASSWORD` is rotated: deploy the exporter after
Redis has the new password, until then it reports `redis_up 0`. The exporter reads the password file only when it starts,
so the compose file has the time of the last change of that file as a label: a deploy that stopped after writing the file
and before recreating the container is completed by the next one (tested).

### Check it

```bash
cd /nau/ops/redis-exporter && make healthcheck
```

It checks that the container is `running` (not restarting or exited) and that the exporter can query the Redis of its node
(`redis_up 1`). The image has no shell, so the metrics are read with `curl` from the host.

```bash
curl -s <node ip>:9121/metrics | grep -E '^redis_up |^redis_connected_clients |^redis_memory_used_bytes |^redis_key_size'
```

## Monitoring with SNMP (Icinga)

When `redis_exporter_enabled` is true, `group_vars/redis_docker_servers.yml` adds an `extend` to the snmpd configuration
of the Redis nodes, like the other roles do. It prints `OK` when `make healthcheck` passes:

```bash
snmpwalk -v 2c -c <community> <node> 'NET-SNMP-EXTEND-MIB::nsExtendOutputFull."redis_exporter_healthcheck"'
```

- It reaches the node with the snmpd step of the Redis play, which runs with `-e redis_deploy=true` and no tag or with
  `--tags snmpd`. A run with only `--tags redis_exporter` does not touch snmpd.
- **The Icinga service that reads it has to be created in Icinga**, it is not part of this repository.
- The check is not added to `makefile_healthcheck` on purpose: that list is waited on for up to 25 minutes by the
  maintenance playbooks, so a dead metrics exporter would block the maintenance of the Redis nodes.
- `redis_exporter_docker_deploy_base_folder` is also defined in `group_vars/redis_docker_servers.yml`, because
  `snmpd_configs` is evaluated outside the Redis play too.

## Prometheus and the firewall

This role only exposes the metrics. Prometheus must be told to scrape `<node IP>:9121` (a `ScrapeConfig` in the
`monitoring` global app of `nau-kubernetes-manifests`), and the Kubernetes worker nodes must reach port `9121` of the
Redis VMs.

The exporter has no auth or TLS, so it listens only on the address of the node on the network of the Kubernetes workers:
`ansible_additional_ipv4` when the node has one (dev and stage), else `ansible_host` (prod). Set
`redis_exporter_listen_ip: ""` to listen on all interfaces. If an environment enables `redis_docker_servers_firewall_ports`
in `secure-nau-data`, add port `9121` for the Kubernetes workers there, or the scrape stops without any error on the node.

## Celery queues

`redis_exporter_check_single_keys` lists the Celery queues (Redis lists) whose length is exported as
`redis_key_size{db, key}`: the six queues of the LMS and CMS workers in db0 (the ones KEDA scales on) and the `gamma` queue of
rgg in db6. Only these keys are read on each scrape (`TYPE`, `LLEN` and `MEMORY USAGE`), there is no `SCAN`. A queue that is
empty (Celery deletes the list) reads 0. Add a queue there when a worker gets a new one.

## Variables

| Variable | Default | What |
|---|---|---|
| `redis_exporter_enabled` | not set (`false`) | set it in `secure-nau-data`, see above |
| `redis_exporter_docker_image` | `docker.io/oliver006/redis_exporter:v1.99.0@sha256:...` | pinned version |
| `redis_exporter_docker_container_name` | `kv-exporter` | must not contain `redis`, see above |
| `redis_exporter_redis_addr` | `redis://127.0.0.1:{{ redis_docker_port }}` | the Redis of the node |
| `redis_exporter_redis_user` / `_password` | `nau_redis` / `REDIS_PASSWORD` | ACL user of the applications |
| `redis_exporter_listen_ip` / `_listen_port` | `ansible_additional_ipv4`, else `ansible_host` / `9121` | where it listens |
| `redis_exporter_check_single_keys` | the Celery queues | `db<N>=<key>`, lengths only |
| `redis_exporter_mem_limit` / `_pids_limit` | `128m` / `64` | container limits (it uses about 10 MiB) |
| `redis_exporter_restart_max_retries` | `5` | restarts after a crash, never reset |
| `redis_exporter_uid` / `_gid` | `59000` | user of the container and owner of the password file |

## Notes

- **The password is only in `password.json`**, readable by the container user, never in the compose file, a command line,
  the logs or `--diff`. The exporter looks it up by `redis://<user>@<host>:<port>`, so the role writes that key.
- **Only `/metrics` is served** (`--disable-scrape-endpoint`). The `/scrape` endpoint of the exporter takes the target and
  the key patterns from the URL, so anyone who reaches the port could make it scan the keyspace with the credentials of the
  applications.
- **No docker healthcheck on the container.** The deploy helper waits until the `docker ps` status of every container of
  the host is empty or `healthy`, so an `unhealthy` exporter would block the deploys of the other roles.
- **Restart policy: `on-failure:5`, not `always`**, and `stop_signal: SIGKILL`, as in the XtraDB exporter role (see its
  README for the measurements). After 5 crashes it stays `Exited` until the next deploy. Tested: with an unreadable password
  file the exporter exited 5 times and stayed down, `make healthcheck` of the exporter failed, the Redis healthcheck kept
  passing, and re-running the role brought the exporter back.
- **Cost on Redis.** Each scrape (every 30 s) runs `INFO ALL`, `CONFIG GET`, `SLOWLOG`, `LATENCY` and the key checks: a few
  cheap commands next to the thousands per second of the applications.
- **Version.** Read the [changelog](https://github.com/oliver006/redis_exporter/releases) before changing
  `redis_exporter_docker_image`, try it on dev and check the dashboards and alerts.

## Remove it

Set `redis_exporter_enabled: false` (or remove it) for the environment in `secure-nau-data`, so the next deploy does not
bring it back, and run the snmpd step (`--tags snmpd`) so the `extend` goes away. Then, on each node:

```bash
cd /nau/ops/redis-exporter && docker-compose down && cd / && rm -rf /nau/ops/redis-exporter
```
