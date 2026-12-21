Role for deploying a single-node [Garage](https://garagehq.deuxfleurs.fr/) (self-hosted S3) used as file storage by any-sync-filenode.

- installs the static `garage` binary from the official release server and a systemd unit;
- runs `garage server --single-node --default-bucket`, which creates the cluster layout, the bucket `garage_bucket`
  and the access key `garage_access_key` / `garage_secret_key` on the first start.

`garage_rpc_secret`, `garage_access_key` and `garage_secret_key` are required. The secret key of an existing
access key cannot be changed by this role: Garage refuses to start if it differs from the stored one.
