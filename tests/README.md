# Docker test stand

Deploys the playbook into docker containers that run systemd as PID 1, so the roles work exactly as on
a real server (packages, systemd units, handlers). Ansible connects with the `community.docker.docker`
connection plugin, no ssh is needed.

| Container | Inventory host | IP | OS |
|-----------|----------------|----|----|
| `anysync-test-mongo1` | `mongo1` | 172.30.0.11 | Ubuntu 24.04 |
| `anysync-test-mongo2` | `mongo2` | 172.30.0.12 | Ubuntu 24.04 |
| `anysync-test-mongo3` | `mongo3` | 172.30.0.13 | Rocky Linux 9 |
| `anysync-test-redis1` | `redis1` | 172.30.0.21 | Debian 12 |
| `anysync-test-garage1` | `garage1` | 172.30.0.31 | Ubuntu 24.04 |
| `anysync-test-node1` | `any-sync-node1` | 172.30.0.41 | Ubuntu 24.04 |
| `anysync-test-coordinator1` | `any-sync-coordinator1` | 172.30.0.42 | Ubuntu 24.04 |
| `anysync-test-filenode1` | `any-sync-filenode1` | 172.30.0.43 | Ubuntu 24.04 |
| `anysync-test-consensusnode1` | `any-sync-consensusnode1` | 172.30.0.44 | Ubuntu 24.04 |

The containers use the `anysync-test` network (`172.30.0.0/24`) and need about 1.5 GB of RAM.

## Requirements

- docker with the compose plugin; containers run `--privileged` with the host cgroup namespace (cgroup v2)
- `ansible-core` ≥ 2.15 and `ansible-galaxy collection install community.docker`
- `curl` ≥ 7.75 (S3 check in `verify.yml`)

## Usage

```bash
make -C tests test          # full cycle
make -C tests up            # create/start the containers
make -C tests prepare       # install python3 into them
make -C tests deploy        # run any-sync.yml, e.g. ARGS="--tags redis"
make -C tests idempotence   # re-run, fails if anything changed
make -C tests verify        # functional checks
make -C tests down          # remove the containers and their data
```

Test values (network with a single sync node, Garage secrets, small MongoDB cache) are in `vars.yml`
and are passed as extra vars, so they override `group_vars/`. Do not reuse them outside of the stand.

Containers are created with `restart: unless-stopped`, so the stand survives a reboot of the docker host.
To get a shell: `docker exec -it anysync-test-coordinator1 bash`.
