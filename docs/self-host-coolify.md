# Self-host with Coolify

[Coolify](https://coolify.io) is a free, self-hosted platform that deploys
apps and databases on your own servers. It can create a Redis in a few clicks,
with a generated password.

## Create the database

1. In your Coolify project, add a new resource and pick **Redis** from the
   database list.
2. Choose the image: **Valkey 9** (`valkey/valkey:9-alpine`, the default) or
   **Redis 8** (`redis:8`). See [Redis or Valkey?](redis-or-valkey.md).
3. Start it. Coolify generates a password for the `default` user.

## Connect

- **From an app on the same Coolify server:** use the internal Redis URL shown
  on the database page. It stays on Coolify's private network and is the safer
  choice.
- **From outside:** set **Public access > Access** to **Public through TCP
  proxy**, then copy the **Redis URL (public)**. Allow only the IP addresses
  that need it in your server's firewall, since the connection is not
  encrypted.

Test it as [connect.md](connect.md) shows.

## Things to know

- **Custom settings:** paste a config into **Custom Redis / Valkey
  configuration**. Coolify adds the password only if your config does not set
  `requirepass` itself.
- **Backups:** Coolify does not run scheduled backups for Redis. Back up the
  data volume yourself if you need the data.

Official docs:
[coolify.io/docs/databases/redis](https://coolify.io/docs/databases/redis).
