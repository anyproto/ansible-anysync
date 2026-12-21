Role for deploying a [MongoDB](https://www.mongodb.com/) replica set used by any-sync-coordinator and any-sync-consensusnode.

- installs `mongodb-org-server` and `mongodb-mongosh` from the official MongoDB repository (Debian/Ubuntu/RHEL);
- configures `/etc/mongod.conf` with replication enabled;
- initiates the replica set from all hosts of the `mongodb_inventory_group` inventory group (default: `mongo`);
- on subsequent runs adds hosts that were added to the inventory group to the existing replica set.

Removing members from the replica set is not automated — use `rs.remove()` manually.

Authentication is **not** enabled: restrict access to `mongodb_port` with a firewall or private network.
