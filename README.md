Nau playbooks
=============

This repository holds the specific playbooks required to manage the Open edX installation at NAU.

## Clone the required repositories
This repository uses another different repository.

The `secure-nau-data` repository is the private NAU repository where the keys and passwords are stored,
on per environment.

Commands to clone the dependencies:
```bash
git clone -b master git@github.com:fccn/secure-nau-data.git nau-data
git clone -b master git@github.com:fccn/nau_playbooks.git nau_playbooks
```

## Install Python 3.11

Because of the old version of Open edX that we use on NAU, we need to use the older Python 3.11 version.

Double check that you are using the Python 3.11 version, with:

```bash
python --version
```

To install the `pip` on the older Python version 3.11, run:

```bash
wget https://bootstrap.pypa.io/get-pip.py
python3.11 get-pip.py
```

## uv

```bash
uv venv --seed venv -p python3.11
```

## Installing OS packages
Some python pip dependencies or some ansible modules also require some operating system packages.
```bash
sudo apt install -y build-essential software-properties-common python3-software-properties curl git libxml2-dev libxslt1-dev libfreetype6-dev python3-pip python3-apt python3-dev tree libmysqlclient-dev libssl-dev libffi-dev python3-minimal
```

## Initializing Python Virtual Environment and Install dependencies

```bash
python3.11 -m venv venv
source venv/bin/activate

pip install -r requirements.txt
ansible-galaxy install -p vendor/roles -r requirements.yml
```

## Run an ansible playbook

To run an ansible playbook, like for example the `deploy.yml` playbook, use a similar command:
```bash
ansible-playbook -i nau-data/envs/<env>/hosts.ini deploy.yml --limit XPTO
```

## Run the IdP proxy playbook

The IdP proxy (Shibboleth IdP 3.4.4 on CentOS 7) is deployed by `idp.yml`, not `deploy.yml`, with
Ansible 2.10 in its own virtual environment (`venv-idp`). The Ansible of `requirements.txt` cannot
manage the IdP hosts' Python 2, which the roles need. `run-ansible-idp-playbook` creates that
environment and runs the playbook:
```bash
./run-ansible-idp-playbook <env> idp.yml --check
./run-ansible-idp-playbook <env> idp.yml
```

Each run reinstalls Tomcat and the IdP and restarts Tomcat several times, so logins in progress fail:
deploy at a quiet hour. In `--check` mode the play stops at the IdP reinstall, because the files it
would create do not exist yet; that is expected. Do not use `--diff`: it prints secrets from
`idp-custom.properties`.

Each run also deletes `/opt/shibboleth-idp` and `/opt/tomcat`, and with them the IdP and Tomcat logs
(`/opt/shibboleth-idp/logs`, `/opt/tomcat/logs`). Back them up on the host before a real run if they
may be needed later, for example for a security investigation:
```bash
ssh <idp-host> 'sudo tar -czf /root/idp-logs-$(date +%Y%m%d-%H%M%S).tgz -C / opt/shibboleth-idp/logs opt/tomcat/logs'
```

The wrapper reinstalls all roles at the versions pinned in `requirements.yml`, replacing any role
installed by hand in `vendor/roles`. To deploy another version of the IdP role, install it by hand
and run with `SKIP_ROLES_INSTALL=1`, which keeps the roles in `vendor/roles`:
```bash
SKIP_ROLES_INSTALL=1 ./run-ansible-idp-playbook <env> idp.yml
```
Before the play starts, the wrapper prints the IdP role version it is about to deploy: check it. It
stops if a role installed by hand as a git clone has uncommitted or untracked changes, so the printed
commit is exactly what is deployed.

The play restarts Tomcat at the end even when a task fails (`force_handlers`), possibly on a
half-written configuration. After a failed run, check the IdP before leaving it: on the host,
`curl -sk -o /dev/null -w '%{http_code}' https://127.0.0.1/idp/status` must give `200`, and one
login must work.

`deploy.yml` no longer deploys the IdP proxy: it fails when it targets only the IdP proxy hosts, or
uses `--tags idp`. Runs that also target other hosts (`--limit idpproxy_servers,balancer_servers`) or
use only `--tags always` pass, and don't deploy the IdP either. The Jenkins deploy jobs run
`deploy.yml`, so IdP deploys are manual.

## Run the firewall playbook

`firewall.yml` (re)applies the iptables firewall configuration, independent of `deploy.yml`. It
targets zero hosts unless `firewall_target` is passed:
```bash
ansible-playbook -i nau-data/envs/<env>/hosts.ini firewall.yml -e firewall_target=balancer_servers --check --diff
```

All firewall logic and configuration conventions are documented in `firewall.yml` itself — see its
header comment. Per-service ports/access rules are defined in `secure-nau-data`, so tightening or
adding access never requires a change here.

## Using --check and --diff (Dry Run Mode)

When working with Ansible playbooks, it's a good practice to preview changes before applying them to your systems.
Two flags are particularly useful for this:

### --check flag
The `--check` flag runs the playbook in "dry-run" mode. It simulates the execution without actually making any changes to the target systems.
This allows you to see what tasks would be executed and catch potential errors before they happen.

```bash
ansible-playbook -i nau-data/envs/<env>/hosts.ini deploy.yml --limit XPTO --check
```

### --diff flag
The `--diff` flag shows the differences that would be made to files. When combined with `--check`, it displays what changes would occur without applying them.
This is particularly useful for tasks that modify configuration files, as you can see the exact line-by-line differences.

```bash
ansible-playbook -i nau-data/envs/<env>/hosts.ini deploy.yml --limit XPTO --diff
```

### Using both together (recommended for beginners)
For safety, always use both flags together when testing a playbook for the first time:

```bash
ansible-playbook -i nau-data/envs/<env>/hosts.ini deploy.yml --limit XPTO --check --diff
```

This combination will:
- Show you exactly what tasks would run
- Display file changes side-by-side
- Make no actual modifications to your systems

Once you're confident the changes are correct, run the playbook without these flags to apply the changes.

