# Basic RawKV Operations

If you don't need transaction and multi-version support, you can consider using TiKV in the rawkv way, which usually has a faster response time.

**Note: Currently a TiKV cluster can only choose one of the rawkv or txnkv APIs to use. Mixing them will cause unavailability issues due to inconsistent key encoding.**

The simple usage of rawkv can be found in [example usage](https://github.com/tikv/client-go/blob/master/examples/rawkv/rawkv.go).
