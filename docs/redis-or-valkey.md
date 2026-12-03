# Redis or Valkey?

Both speak the same protocol, so the same clients, commands and tools work
with either. The difference is mostly the license and who builds it.

| | Redis 8 | Valkey 9 |
| --- | --- | --- |
| Made by | Redis Ltd | The Valkey community, under the Linux Foundation |
| License | Your choice of AGPLv3, RSALv2 or SSPLv1 | BSD 3-Clause |
| Built-in extras | Search, JSON, time series and probabilistic types, in one image | Core data types; extra features ship as separate modules |
| Docker image | [`redis:8`](https://hub.docker.com/_/redis) | [`valkey/valkey:9`](https://hub.docker.com/r/valkey/valkey) |

**Pick Redis 8** when you want search, JSON or time series without extra
setup, and one of its licenses fits you. AGPLv3's extra duties apply mainly
when you change Redis itself and offer it to others over a network; if that is
your case, check the license terms properly.

**Pick Valkey 9** when you want a plain BSD license, or your platform already
offers it (Aiven, Coolify's default, many cloud providers).

You can switch later, but plan it as a data migration: newer Redis snapshot
files do not always load in Valkey. Test with a copy of your data first.
