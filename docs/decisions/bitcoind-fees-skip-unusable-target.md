# bitcoind-fees-skip-unusable-target

Status: current
Symbols: `parse_bitcoind_batch`; `BITCOIND_FEE_TARGETS`

## Choice

`parse_bitcoind_batch` asks for `estimatesmartfee` at
targets 1, 3, and 6. A missing row, a non-null `error`,
a missing `result.feerate`, or a failed conversion is
skipped. The source fails only when no usable quote
remains. Height and hash still have to be present.

## Because

Core `estimatesmartfee` can refuse one confirmation
target and still answer another. The mock batch returns
target 3 as `result.errors` with a null top-level
`error` and no `feerate`, and the expected table is
targets 1 and 6 only. Failing the source on that row
would drop a table that still has usable quotes.
`getmempoolinfo` is the liveness check. A fee target is
not.

## Rejected

Failing the whole source when any of the three
`estimatesmartfee` rows is missing or unusable. That is
the obvious match to the `getmempoolinfo` check and it
would reject the mock batch that still quotes 1 and 6.
Requiring all three quotes would do the same. Treating
`result.errors` as a source failure would ignore a
usable feerate on the other targets.

## Falsify

A `parse_bitcoind_batch` body that returns an error when
the target-3 row has no `feerate` and targets 1 and 6
still convert. The mock test
`local_mock_feeds_every_kind_and_a_fallback` expects
core quotes `[1, 2000]` and `[6, 1000]`.

## Anchors

`parse_bitcoind_batch` and `bitcoind_batch` in
`src/source.rs`.
`BITCOIND_FEE_TARGETS` in `src/convert.rs`.
The mock bitcoind batch in `src/lib.rs` has a target-3
row with `errors` and no `feerate`.
