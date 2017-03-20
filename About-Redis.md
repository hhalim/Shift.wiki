## Redis
[Redis](https://redis.io/) is an open source (BSD licensed), in-memory data structure store, used as a database, cache and message broker. 

If you're new to Redis, there are few things to pay attention to:
- Single threaded, mostly.
- No indexing, join, views, etc.
- Sorting must be done manually using [sorted set](https://redis.io/topics/data-types). Shift has no built in sorting other than sort by job ID.
- Some commands can have a huge hit on performance. Don't use `KEYS` in running production server.
- Run in trusted server only, Redis has basic authentication and not much else.
- Read the article on potential latency problems [here](https://redis.io/topics/latency).