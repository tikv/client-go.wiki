# Compatibility

Most of `client-go`'s features are compatible with TiKV above v5.0. There are a few features were introduced after 5.0, listed below.

| Feature | Required TiKV version |
| --- | --- |
| [Disk Full Option](https://github.com/tikv/client-go/wiki/TxnKV-Advanced#disk-full-option) | v5.3.0+ |
| [RawBatchPut with TTL](https://github.com/tikv/client-go/wiki/RawKV-Advanced#ttl-time-to-live-support) | v5.3.0+ |

For TiKV cluster under v4.0, we recommend to use client-go v1 instead.
