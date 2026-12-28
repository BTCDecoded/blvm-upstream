# missing-config-starts-empty

Status: current
Symbols: `UpstreamConfig::load`

## Choice

`UpstreamConfig::load` returns `Default` when the path
does not exist. That default has poll interval 10 seconds,
timeout 5000 ms, and an empty `sources` list. A present
file is read, parsed, and validated. A missing file is
not an error.

## Because

The module binary loads `<data dir>/config.toml` at
setup. A first start often has no file yet. Failing load
would refuse to spawn the module until the operator
writes sources. An empty source list still serves
`sources` as `[]`, and `tip` or `fee_table` then fail as
unknown. Node scalar overrides still apply after this
load. A present file with a bad source still fails
`validate`.

## Rejected

Returning an error when the file is absent. That is the
obvious config load and it blocks a module start with no
sources yet. Creating an empty file on disk would write
into the data dir from `load`. Seeding default public
mempool.space or Esplora URLs would fetch without an
operator allow-list entry.

## Falsify

An `UpstreamConfig::load` body that returns an error when
the path does not exist, or that returns a non-empty
default `sources` list. Untested here: load of a path
that does not exist.

## Anchors

`UpstreamConfig::load` in `src/config.rs`.
`Default` for `UpstreamConfig` sets empty `sources`.
The module binary calls `load` on `config.toml` in
`src/main.rs`, then `apply_scalar_overrides`.
