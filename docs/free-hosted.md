# Free hosted Redis

Start here if you want a Redis to try right now. Each option below has a free
tier you can keep using: there is no trial that ends. Limits change, so check
the provider's page before you rely on a number. Last checked: December 2026.

## Recommended

These are free with no time limit, and need no card.

| Provider | Engine | Free tier | Watch out for |
| --- | --- | --- | --- |
| [Redis Cloud](https://redis.io/pricing/) | Redis | 30 MB, one database, on AWS, Azure or GCP | The smallest of the three |
| [Upstash](https://upstash.com/docs/redis/overall/pricing) | Redis-compatible, serverless | 250 MB, 500K commands a month, 10 GB bandwidth a month, one database | The monthly command cap. Adding a card moves the database to pay-as-you-go |
| [Aiven for Valkey](https://aiven.io/docs/products/valkey/concepts/valkey-free-tier) | Valkey | One node with 1 CPU and 1 GB RAM (about 512 MB for data), backups included | Aiven may power it off when it sits idle, after a notice. No region choice |

**Which one?**

- **Most room for data:** Aiven for Valkey.
- **Serverless apps** (Vercel, Cloudflare Workers, AWS Lambda): Upstash. It
  also has an HTTP API for runtimes that cannot open TCP connections.
- **Redis from the company that makes it:** Redis Cloud.

## Also free, with a catch

| Provider | Free tier | The catch |
| --- | --- | --- |
| [Railway Free plan](https://docs.railway.com/reference/pricing/free-trial) | $5 of usage a month, up to 0.5 GB RAM, no card | Sleeps after 5–10 minutes idle and wakes on the next connection, keeping its data. Stops when the $5 runs out for the month |
| [Render Free Key Value](https://render.com/docs/free) | One instance per workspace | Kept in memory only: every restart wipes the data, and Render may restart it at any time. Fine for a throwaway cache, not for data you need |

## Sign up and connect

1. Create an account with the provider and make a new database. Pick the
   region closest to where your app runs.
2. Copy the connection URL. It looks like
   `rediss://default:<password>@<host>:<port>`. The double `s` in `rediss`
   means TLS; use it whenever the provider offers it.
3. Test it as [connect.md](connect.md) shows.

Keep the URL secret: anyone with it can read and delete your data. Put it in
your app's environment or secret store, never in code.

## When to move on

Move to a paid plan or [self-host](self-host-docker.md) when you hit the
memory or command limits, need backups you control, or need the database
close to your own servers.
