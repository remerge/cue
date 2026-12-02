# cue

Contextual logging for Go, used by most remerge Go services and libraries.
It started as a fork of [Bob Ziuchkovski's `cue`](https://github.com/bobziuchkovski/cue), which has not changed since 2016, and is maintained here as a library of its own.

[The original README](https://github.com/bobziuchkovski/cue/blob/master/README.md) still describes the API, with these differences:

- `Logger.EnabledFor(level)` reports whether any collector receives events at that level, so callers can skip building expensive log messages.
- `format.FQDN` runs `hostname -f` and falls back to `$HOSTNAME`, which Nomad sets in containers.
- `collector.Terminal` takes an optional `Writer` (default: stdout).
- `hosted` only provides the Rollbar collector.
- `Recover` logs a panic raised by `Logger.Panic` or `Logger.Panicf` once, not twice.

## Development

```sh
make lint
make test
```
