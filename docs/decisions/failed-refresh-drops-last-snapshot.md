# failed-refresh-drops-last-snapshot

Status: current
Symbols: `UpstreamService::refresh`

## Choice

`refresh` builds a new cache from the current poll and
replaces the previous cache. A source that fails this
poll, including after fallback, becomes an unhealthy
snapshot with empty quotes and no tip. The previous
healthy snapshot is not kept. `tip` and `fee_table` then
fail for that source. `sources` reports `healthy` false
and `last_ok_unix` null.

## Because

`ready` serves `tip` and `fee_table` only from a healthy
cached snapshot. Keeping the last good snapshot would
publish a fee table after the source stopped answering.
`last_ok_unix` is the current snapshot's
`fetched_at_unix`, which `failed` leaves unset. A caller
that wants the last good table has to keep its own copy.
Fallback still runs inside `refresh_source` before this
replace, so a working fallback stays healthy.

## Rejected

Keeping the previous healthy snapshot when the new poll
fails. That is the obvious last-ok cache and it would
serve a stale fee table as if the source were still up.
Merging only successful rows into the old cache would
leave a removed source id in the map. Setting `healthy`
true on a failed poll would make `ready` return empty
quotes.

## Falsify

A `refresh` body that leaves a previous healthy snapshot
in the cache after `refresh_source` returns unhealthy.
Untested here: a source that succeeds once and then
fails the next poll.

## Anchors

`UpstreamService::refresh` in `src/service.rs`.
`refresh_source` and `failed` in `src/source.rs`.
`ready` refuses an unhealthy snapshot.
`sources` maps `fetched_at_unix` to `last_ok_unix`.
