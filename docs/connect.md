# Connect and test

Every Redis, hosted or self-hosted, gives you the same few details: host, port,
username (usually `default`) and password. Most tools take them as one URL:

```text
redis://default:<password>@<host>:<port>     # plain
rediss://default:<password>@<host>:<port>    # TLS
```

## From the command line

With no install, through Docker:

```sh
docker run --rm -it redis:8 redis-cli -u 'rediss://default:<password>@<host>:<port>'
```

Then try a few commands:

```text
> PING
PONG
> SET hello world
OK
> GET hello
"world"
```

If you have `redis-cli` or `valkey-cli` installed, run the same `-u` command
without Docker. Both CLIs work with Redis and Valkey.

## From code

Read the URL from an environment variable, never from code.

Node.js ([node-redis](https://github.com/redis/node-redis)):

```js
import { createClient } from 'redis';

const client = await createClient({ url: process.env.REDIS_URL }).connect();
await client.set('hello', 'world');
console.log(await client.get('hello'));
await client.quit();
```

Python ([redis-py](https://github.com/redis/redis-py)):

```python
import os
import redis

r = redis.from_url(os.environ["REDIS_URL"])
r.set("hello", "world")
print(r.get("hello"))
```

Go ([go-redis](https://github.com/redis/go-redis)):

```go
opt, err := redis.ParseURL(os.Getenv("REDIS_URL"))
if err != nil {
	panic(err)
}
rdb := redis.NewClient(opt)
fmt.Println(rdb.Ping(context.Background()).Val())
```

## Common errors

| Error | Usually means |
| --- | --- |
| `NOAUTH` or `WRONGPASS` | Missing or wrong password |
| Connection reset, or the client hangs | TLS mismatch: try `rediss://` instead of `redis://`, or the other way round |
| Connection refused or timeout | Wrong host or port, or a firewall or IP allow-list blocks you |
| `OOM command not allowed` | The database is full: delete keys, set TTLs, or get more memory |
