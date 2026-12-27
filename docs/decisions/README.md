# Decisions

| Slug | Choice | Symbols |
|------|--------|---------|
| mempool-space-fees-keep-three-targets | mempool.space fees keep targets 1, 3, and 6 and ignore `economyFee` | `parse_mempool_space_fees`, `MEMPOOL_SPACE_TARGETS` |
| bitcoind-batch-requires-getmempoolinfo | The bitcoind batch requires a successful `getmempoolinfo` and does not store the result | `parse_bitcoind_batch`, `bitcoind_batch` |
| tip-body-trims-quotes | Tip height and hash strip surrounding quotes before parse | `parse_height`, `parse_hash` |
| missing-config-starts-empty | A missing `config.toml` loads empty sources instead of failing | `UpstreamConfig::load` |
| esplora-fees-keep-every-nonzero-target | Esplora fees keep every non-zero confirmation target | `parse_esplora_fees` |
| failed-refresh-drops-last-snapshot | A failed poll replaces the last healthy snapshot | `UpstreamService::refresh` |
| bitcoind-fees-skip-unusable-target | A missing or unusable `estimatesmartfee` target is skipped; the source fails only when no quote remains | `parse_bitcoind_batch`, `BITCOIND_FEE_TARGETS` |
