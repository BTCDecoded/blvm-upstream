# esplora-fees-keep-every-nonzero-target

Status: current
Symbols: `parse_esplora_fees`

## Choice

`parse_esplora_fees` keeps every object key that parses
as a `u32` confirmation target other than 0, with a
usable sat/vB rate. It does not filter the map down to
targets 1, 3, and 6. Target 0 is skipped. Non-integer
keys are skipped. Quotes are sorted by target.

## Because

Esplora `/fee-estimates` is already a map from
confirmation target to sat/vB. The mempool.space parser
keeps only three named fields because that API uses
names, not targets. Filtering Esplora to 1, 3, and 6
would drop a published target such as 2. The mock
fixture for the second Esplora source is `{"2":3}`, and
the expected quote is target 2. Target 0 is not a
confirmation target this contract uses.

## Rejected

Keeping only targets 1, 3, and 6, matching
`MEMPOOL_SPACE_TARGETS`. That is the obvious alignment
and it drops Esplora target 2. Keeping target 0 would
publish a quote with no confirmation target. Failing the
whole object when one key is not an integer would drop
usable quotes beside a junk key.

## Falsify

A `parse_esplora_fees` body that drops target 2, or that
keeps target 0. The mock test
`local_mock_feeds_every_kind_and_a_fallback` expects
`[2, 3000]` from the second Esplora source.

## Anchors

`parse_esplora_fees` in `src/source.rs`.
`parse_mempool_space_fees` keeps only three named fields.
The second Esplora fixture in `src/lib.rs` is `{"2":3}`.
