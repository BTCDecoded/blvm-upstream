# bitcoind-batch-requires-getmempoolinfo

Status: current
Symbols: `parse_bitcoind_batch`; `bitcoind_batch`

## Choice

`bitcoind_batch` includes `getmempoolinfo`.
`parse_bitcoind_batch` fails the whole source when that
row is missing or its `error` is not null. The mempool
result itself is not copied into the snapshot. Fee
quotes, height, and hash still come from the other rows.

## Because

`estimatesmartfee` can return a feerate while the node
has no mempool, or while that RPC is disabled. Requiring
`getmempoolinfo` to succeed treats that node as unhealthy
instead of publishing a fee table from a source that
cannot see unconfirmed transactions. The snapshot has no
mempool-size field, so a successful result is only a
liveness check. Dropping the call would mark the source
healthy from fee and tip rows alone.

## Rejected

Omitting `getmempoolinfo` because the snapshot does not
store mempool size. That is the obvious cleanup and it
would accept a bitcoind that cannot answer that RPC.
Storing the mempool size would add a field the
`blvm.upstream.v1` methods do not return. Skipping the
error check and only requiring the row to exist would
accept an error object as success.

## Falsify

A `parse_bitcoind_batch` body that returns a snapshot
when the `mempool` row is missing or carries a non-null
error. Untested here: a batch whose fee and tip rows
succeed and whose `getmempoolinfo` row is an error.

## Anchors

`bitcoind_batch` and `parse_bitcoind_batch` in
`src/source.rs`.
`fetch_bitcoind` posts that batch.
`SourceSnapshot` has no mempool-size field.
The mock bitcoind batch in `src/lib.rs` includes a
`mempool` row.
