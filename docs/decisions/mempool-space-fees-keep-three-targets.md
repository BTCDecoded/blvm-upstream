# mempool-space-fees-keep-three-targets

Status: current
Symbols: `parse_mempool_space_fees`; `MEMPOOL_SPACE_TARGETS`

## Choice

`parse_mempool_space_fees` reads only `fastestFee`,
`halfHourFee`, and `hourFee`, and maps them to confirmation
targets 1, 3, and 6. `economyFee` and `minimumFee` are
ignored even when the JSON contains them. A missing or
unusable mapped field is skipped. An empty result is an
error.

## Because

The bitcoind batch asks `estimatesmartfee` for the same
three targets. A mempool.space table with a fourth
`economyFee` row would not line up with that batch or with
the Esplora rows this module already sorts by target.
`economyFee` has no confirmation target in this map.
Inventing one, such as 144, would publish a quote the
other kinds do not emit. The local mock fixture includes
`economyFee` and the expected table still has three rows.

## Rejected

Copying every numeric field from the recommended-fee
object. That is the obvious parse and it adds
`economyFee` with no target. Mapping `economyFee` to a
made-up target would disagree with `BITCOIND_FEE_TARGETS`.
Requiring all three fields would fail a response that
omits one usable quote.

## Falsify

A `parse_mempool_space_fees` body that emits a quote for
`economyFee`, or that maps a field other than the three
names in `MEMPOOL_SPACE_TARGETS`. The mock test
`local_mock_feeds_every_kind_and_a_fallback` expects
targets 1, 3, and 6 only.

## Anchors

`parse_mempool_space_fees` in `src/source.rs`.
`MEMPOOL_SPACE_TARGETS` and `BITCOIND_FEE_TARGETS` in
`src/convert.rs`.
The mempool.space fixture in `src/lib.rs` includes
`economyFee`.
