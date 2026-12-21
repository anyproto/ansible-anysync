Role for deploying a single [Redis](https://redis.io/) server with the [Bloom](https://github.com/RedisBloom/RedisBloom) module, used by any-sync-filenode.

Redis Open Source 8+ is installed from the official `packages.redis.io` repository; the Bloom module (`redisbloom.so`) is shipped in the package and loaded via `loadmodule`.

Authentication is **not** enabled: restrict access to `redis_port` with a firewall or private network.
