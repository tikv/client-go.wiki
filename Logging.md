`client-go` uses `pingcap/log` for logging messages. `pingcap/log` internall adopts `go.uber.org/zap` as the logging framework.

`pingcap/log` provides a set of global methods for configuring loggers. The easiest way is to create a logger with the `InitLogger` function, and then use ReplaceGlobals() to set the logger as a global logger.

`client-go` also supports passing a logger through context. It also exports a handy function `tikv.WithLogContext()` that can be used to set the logger in a context.
