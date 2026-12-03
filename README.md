# get-redis

Get a Redis you can use, in two steps:

1. **Try it for free** on a hosted Redis. No server, no install, and most need
   no card.
2. **Run your own** when you outgrow the free tier or want full control: Docker
   Compose, Coolify or Kubernetes, with Redis 8 or Valkey 9.

## Quick start

Pick a free hosted Redis from [docs/free-hosted.md](docs/free-hosted.md), copy
its connection URL, and check it works:

```sh
docker run --rm -it redis:8 redis-cli -u 'rediss://default:<password>@<host>:<port>' ping
```

`PONG` means you're connected. More ways to connect:
[docs/connect.md](docs/connect.md).

Ready to host it yourself? The fastest way is Docker Compose:

```sh
git clone https://github.com/redisusers/get-redis.git
cd get-redis/compose
cp .env.example .env    # then set REDIS_PASSWORD in .env
docker compose --profile redis up -d     # or: --profile valkey
```

## Guides

| Guide | For |
| --- | --- |
| [Free hosted Redis](docs/free-hosted.md) | Trying Redis with nothing to install |
| [Connect and test](docs/connect.md) | Checking any Redis works, from the CLI or code |
| [Self-host with Docker Compose](docs/self-host-docker.md) | One server or your own machine |
| [Self-host with Coolify](docs/self-host-coolify.md) | A one-click Redis on your own Coolify |
| [Self-host on Kubernetes](docs/self-host-kubernetes.md) | A cluster you already run |
| [Redis or Valkey?](docs/redis-or-valkey.md) | Choosing the engine |

## License

[Apache License 2.0](LICENSE). Redis is a registered trademark of Redis Ltd.
This project is a community guide, not affiliated with or endorsed by Redis Ltd.
Valkey is a project of the Linux Foundation.
