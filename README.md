# ansible-anysync

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE.md)
[![Platform](https://img.shields.io/badge/platform-Debian%20%7C%20RHEL-lightgrey)](#prerequisites)

Ansible roles for deploying [any-sync](https://tech.anytype.io/) daemons and their dependencies (MongoDB, Redis, Garage S3). Supports Debian- and RHEL-based Linux distributions.

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
  - [1. Configure inventory](#1-configure-inventory)
  - [2. Generate network keys](#2-generate-network-keys)
  - [3. Configure dependencies](#3-configure-dependencies)
  - [4. Configure roles](#4-configure-roles)
  - [5. Run the playbook](#5-run-the-playbook)
- [Testing](#testing)
- [Contribution](#contribution)

## Prerequisites

**Infrastructure requirements:**

| Component | Count | Notes |
|-----------|-------|-------|
| [any-sync-node](https://github.com/anyproto/any-sync-node) | 3+ | Document sync nodes |
| [any-sync-coordinator](https://github.com/anyproto/any-sync-coordinator) | 1 | Network coordinator, manages spaces and members |
| [any-sync-filenode](https://github.com/anyproto/any-sync-filenode) | 1 | File storage node |
| [any-sync-consensusnode](https://github.com/anyproto/any-sync-consensusnode) | 1 | Consensus for conflict resolution |
| Redis with [Bloom](https://github.com/RedisBloom/RedisBloom) module | 1 | Filenode index |
| MongoDB in Replica Set mode | 1 or 3 | Coordinator and consensusnode state |
| S3 storage | 1 | Object storage for files |

The dependencies are deployed by this playbook as well (roles `mongodb`, `redis`, `garage`):

| Role | Inventory group | Version | Notes |
|------|-----------------|---------|-------|
| `mongodb` | `mongo` | MongoDB 9.0.9 | official repo.mongodb.org packages; replica set is initiated automatically from all hosts of the group |
| `redis` | `redis` | Redis 8.12.2 | official packages.redis.io packages, Bloom module is bundled |
| `garage` | `garage` | [Garage](https://garagehq.deuxfleurs.fr/) 2.3.0 | single-node, static binary; the bucket and access key are created automatically |

To use your own (external) MongoDB, Redis or S3 (AWS S3, GCS, etc.), remove the corresponding group from the inventory and override the connection settings, see [3. Configure dependencies](#3-configure-dependencies).

> [!WARNING]
> MongoDB and Redis are deployed **without authentication** (same as [any-sync-dockercompose](https://github.com/anyproto/any-sync-dockercompose)). Restrict access to their ports (`27017`, `6379` by default) with a firewall or a private network.

**Tooling:**

- Ansible v2.11+
- [any-sync-tools](https://github.com/anyproto/any-sync-tools/blob/main/any-sync-network/README.md) for generating network configuration

## Installation

```bash
git clone https://github.com/anyproto/ansible-anysync.git
```

## Usage

### 1. Configure inventory

Edit `inventory.ini` to match your infrastructure. Example structure:

```ini
[any_sync_node]
any-sync-node1 ansible_host=10.10.0.1
any-sync-node2 ansible_host=10.10.0.2
any-sync-node3 ansible_host=10.10.0.3

[any_sync_filenode]
any-sync-filenode1 ansible_host=10.10.1.1

[any_sync_coordinator]
any-sync-coordinator1 ansible_host=10.10.2.1

[any_sync_consensusnode]
any-sync-consensusnode1 ansible_host=10.10.3.1

[any_sync:children]
any_sync_node
any_sync_filenode
any_sync_coordinator
any_sync_consensusnode

; dependencies: remove a group to use your own (external) service
; MongoDB replica set: 1 or 3 hosts
[mongo]
mongo1 ansible_host=10.10.4.1
mongo2 ansible_host=10.10.4.2
mongo3 ansible_host=10.10.4.3

; Redis with Bloom module: 1 host
[redis]
redis1 ansible_host=10.10.5.1

; Garage (self-hosted S3): 1 host
[garage]
garage1 ansible_host=10.10.6.1
```

Dependencies can share hosts with each other or with any-sync daemons — just put the same host into several groups.

### 2. Generate network keys

Use [any-sync-tools](https://github.com/anyproto/any-sync-tools/blob/main/any-sync-network/README.md) to generate your network configuration, then copy the following values into `group_vars/any_sync.yml`:

- `networkId` — from the generated `client.yml`
- `peerId`, `peerKey`, `signingKey` — for each any-sync-\* node

```yaml
any_sync_config:
  networkId: <your-network-id>

  any-sync-node1:
    peerId: <peerId>
    peerKey: <peerKey>
    signingKey: <signingKey>
    type: tree
    addresses:
      - "{{ hostvars['any-sync-node1'].ansible_host }}:{{ any_sync_node_yamux_port }}"
      - "quic://{{ hostvars['any-sync-node1'].ansible_host }}:{{ any_sync_node_quic_port }}"
  # ... repeat for each node
```

### 3. Configure dependencies

Shared settings of MongoDB, Redis and Garage live in `group_vars/all.yml`. Before the first deploy set the Garage secrets (the `garage` role fails until they are set):

```yaml
garage_access_key: any_sync_access_key
garage_secret_key: <openssl rand -hex 32>   # cannot be changed after the first start of Garage
garage_rpc_secret: <openssl rand -hex 32>
```

Consider encrypting them with [ansible-vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html).

Connection URLs for any-sync daemons are generated from the inventory groups automatically. To use an external service instead, remove its group from the inventory and override the variables in `group_vars/any_sync.yml`:

```yaml
# external MongoDB replica set
any_sync_coordinator_mongo_url: "mongodb://10.0.0.1:27017,10.0.0.2:27017,10.0.0.3:27017/?replicaSet=rs0"
any_sync_consensusnode_mongo_url: "mongodb://10.0.0.1:27017,10.0.0.2:27017,10.0.0.3:27017/?replicaSet=rs0&w=majority"

# external Redis with Bloom module
any_sync_filenode_redis_url: "redis://10.0.0.4:6379?dial_timeout=3&read_timeout=6s"

# external S3 (leave the endpoint empty for AWS S3)
any_sync_filenode_s3_access: <access key>
any_sync_filenode_s3_secret_access: <secret key>
any_sync_filenode_s3_bucket: <bucket>
any_sync_filenode_s3_region: us-east-1
any_sync_filenode_s3_endpoint: ""
```

### 4. Configure roles

Tune each service's settings by editing `defaults/main.yml` inside the corresponding role directory (ports, versions, memory limits and other options).

The latest compatible component versions are published at the [any-sync versions API](https://puppetdoc.anytype.io/api/v1/prod-any-sync-compatible-versions/).

### 5. Run the playbook

```bash
ansible-playbook any-sync.yml -i inventory.ini
```

Dependencies are deployed first. Each play has a tag (`mongodb`, `redis`, `garage`, `coordinator`, `node`, `consensusnode`, `filenode`), e.g. to deploy only the dependencies:

```bash
ansible-playbook any-sync.yml -i inventory.ini --tags mongodb,redis,garage
```

To grow the MongoDB replica set from 1 to 3 hosts, add the hosts to the `[mongo]` group and re-run the playbook: new hosts are added to the existing replica set automatically. Removing members is not automated (use `rs.remove()`).

After the cluster is up, import the `client.yml` file (generated in step 2) into your Anytype client app.

## Testing

The whole stack can be deployed locally into docker containers with systemd (no VMs needed):
3 MongoDB members (2× Ubuntu 24.04, 1× Rocky Linux 9), Redis (Debian 12), Garage and one instance of every any-sync daemon.

Requirements: docker with compose, `ansible-core`, the `community.docker` collection and `curl` ≥ 7.75.

```bash
make -C tests test   # up → prepare → deploy → idempotence → verify
make -C tests down   # remove the containers and their data
```

See [tests/README.md](tests/README.md) for details.

## Contribution

Thank you for your desire to develop Anytype together!

❤️ This project and everyone involved in it is governed by the [Code of Conduct](https://github.com/anyproto/.github/blob/main/docs/CODE_OF_CONDUCT.md).

🧑‍💻 Check out our [contributing guide](https://github.com/anyproto/.github/blob/main/docs/CONTRIBUTING.md) to learn about asking questions, creating issues, or submitting pull requests.

🫢 For security findings, please email [security@anytype.io](mailto:security@anytype.io) and refer to our [security guide](https://github.com/anyproto/.github/blob/main/docs/SECURITY.md) for more information.

🤝 Follow us on [Github](https://github.com/anyproto) and join the [Contributors Community](https://github.com/orgs/anyproto/discussions).

---
Made by Any — a Swiss association 🇨🇭

Licensed under [MIT](./LICENSE.md).
