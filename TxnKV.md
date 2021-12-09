# Transactional API

The `txnkv` package provides a transactional API against TiKV cluster.

## Creating A Txn Client

Information about a TiKV cluster can be found by the address of PD server. After starting a TiKV cluster successfully, we can use PD's address list to create a client to interact with it. The following code demonstrate the process of creating a txnkv client.

```go
import "github.com/tikv/client-go/v2/tikv"

client, err := tikv.NewTxnClient([]string{"127.0.0.1:2379"})
```

## Closing A Txn Client

When you are done with a client, you need to gracefully close the client to finish pending tasks and terminate all background jobs.

Example:

```go
// ... create a client as described above ...
// ... do something with the client ...
if err := client.Close(); err != nil {
    ... handle error ...
}
```

## Starting A Transaction

When using the transactional API, almost all read and write operations are done within a transaction (or a snapshot). You can use `Begin` to start a transaction.

```go
txn, err := client.Begin(opts...)
if err != nil {
    ... handle error ...
}
... use txn for read and write ...
```

The `Begin` process gets a timestamp from PD as the `StartTS` of the transaction and does some necessary initialization of the transaction object, such as allocating `MemBuffer` for buffering subsequent writes.

`Begin` currently supports two options. `WithTxnScope` is used to specify the scope of the transaction, for more details please refer to [[Transaction Scopes]]. `WithStartTS` is used to specify the `StartTS` of the transaction, this option is usually used to create read-only transactions that read historical versions.

## Committing or Rolling Back A Transaction
