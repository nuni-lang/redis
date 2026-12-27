# nuni/redis

Uses [Redis](https://redis.io) and [Valkey](https://valkey.io) from [nuni](https://github.com/nuni-lang/nuni). It is written in nuni alone, without C.

```sh
nuni add github.com/nuni-lang/redis
```

```nuni
module Main exposing (main)

import Console
import Duration
import Env
import Redis exposing (Database)
import Task exposing (Task)


type alias User =
    { name : String, visits : Int }


main : Task String ()
main =
    do
        config <-
            Env.get "REDIS_URL"
                |> Maybe.withDefault "redis://localhost"
                |> Redis.config
                |> Task.fromResult
        Redis.withDatabase config Redis.errorToString (visit >> Task.mapError Redis.errorToString)


visit : Database -> Task Redis.Error ()
visit database =
    do
        user <- Redis.get "user:1" database |> Task.map (Maybe.withDefault { name = "Ada", visits = 0 })
        Redis.setFor (Duration.hours 1) "user:1" { user | visits = user.visits + 1 } database
        Console.print (user.name ++ " was here " ++ String.fromInt user.visits ++ " times")
```

- **A value is any type.** Texts, numbers and `Bytes` are themselves, and lists and records are JSON.
- **`Redis.command`** runs any command there is, and reads its answer as the type that you expect.
- **`Redis.transaction`** runs several with nothing in between.
- **`Redis.listen`** is a stream of what is sent to a channel, and `Redis.publish` sends.
- **All tasks share one connection**, and do not wait for each other's answers. If it breaks, the next command makes another.
- **TLS** with `rediss://`, and the certificate is always checked.

All of it: `nuni doc Redis`.

It needs Redis 6 or later, or any Valkey.

## Tests

`nuni test` runs those that need no server. The others run on a database that they may change:

```sh
REDIS_TEST_URL=redis://localhost/9 nuni test
```
