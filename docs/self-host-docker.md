# Self-host with Docker Compose

Runs Redis 8 or Valkey 9 on any machine with Docker: a VPS, a home server or
your laptop. The setup keeps data on disk and requires a password.

## Start

```sh
git clone https://github.com/redisusers/get-redis.git
cd get-redis/compose
cp .env.example .env
```

Set `REDIS_PASSWORD` in `.env` to a long random value, for example the output
of `openssl rand -base64 32`. Then start one engine:

```sh
docker compose --profile redis up -d     # Redis 8
docker compose --profile valkey up -d    # Valkey 9
```

Check it:

```sh
docker compose --profile redis ps    # STATUS should say "healthy"
```

Connect from the same machine with
`redis://default:<password>@127.0.0.1:6379`, as [connect.md](connect.md)
shows.

## What the setup does

[`compose/compose.yaml`](../compose/compose.yaml):

- **Password:** required on every connection (`--requirepass`).
- **Persistence:** append-only file on (`--appendonly yes`), stored in a Docker
  volume, so data survives restarts and upgrades.
- **Port:** published on `127.0.0.1` only, so only this machine can reach it.
- **Updates:** the image tags `redis:8` and `valkey/valkey:9` follow the latest
  release of that major version. Update with
  `docker compose --profile redis pull && docker compose --profile redis up -d`.

## Reach it from other machines

Redis is a common target for internet scanners. Before you open it:

- Prefer keeping it private: run your app on the same machine or Docker
  network, or reach it over a VPN such as Tailscale or WireGuard.
- If you must publish it, change the port line to `"6379:6379"`, use a long
  random password, and allow only your app's IP addresses in your firewall or
  cloud security group. Traffic is not encrypted, so do not send it across the
  internet without a VPN or TLS.

## Back up

The data lives in the `redis-data` or `valkey-data` volume. To take a snapshot
and copy it out:

```sh
docker compose --profile redis exec redis sh -c 'redis-cli -a "$REDIS_PASSWORD" --no-auth-warning save'
docker compose --profile redis cp redis:/data ./backup
```

For Valkey, use `valkey` and `valkey-cli` in place of `redis` and `redis-cli`.

## Stop or remove

```sh
docker compose --profile redis down       # stop, keep data
docker compose --profile redis down -v    # stop and delete the data
```
