This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-go-client#readme). The README is the full guide and is always the most current.

## Requirements

- Go 1.21 or later
- A HotKV server

## Install

```bash
go get github.com/hotkv-ltd/hotkv-go-client
```

## Quick start

```go
package main

import (
    "context"
    "fmt"
    "log"
    "time"

    hotkv "github.com/hotkv-ltd/hotkv-go-client"
)

func main() {
    client, err := hotkv.NewClient(&hotkv.Options{
        Addr: "localhost:6379",
    })
    if err != nil {
        log.Fatal(err)
    }
    defer client.Close()

    ctx := context.Background()

    // SET with 60-second expiry
    err = client.Set(ctx, "key", "value", 60*time.Second).Err()
    if err != nil {
        log.Fatal(err)
    }

    // GET
    val, err := client.Get(ctx, "key").Result()
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(val) // "value"
}
```
