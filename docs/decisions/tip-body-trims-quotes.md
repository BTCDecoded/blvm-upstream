# tip-body-trims-quotes

Status: current
Symbols: `parse_height`; `parse_hash`

## Choice

`parse_height` and `parse_hash` decode the body as UTF-8,
trim whitespace, then strip surrounding `"` characters
before parse. Height must then be a `u64`. Hash must be
non-empty after that strip. A quoted JSON string and a
plain-text body both succeed.

## Because

mempool.space and Esplora tip endpoints can return a
plain integer or hash, or a JSON string with quotes.
`BrokerHttp` asks for `application/json`, so a quoted
body is a normal reply. Parsing the raw bytes as an
integer would fail on `"100"`. Leaving the quotes on the
hash would publish `"aa"` including the quote marks.
The mock fixture uses unquoted `100` and `aa`, so both
forms have to work.

## Rejected

Requiring a JSON string decode. That is the obvious
`application/json` parse and it rejects a plain-text
`100`. Parsing without stripping quotes would reject a
quoted height. Keeping quotes on the hash would change
the published tip hash.

## Falsify

A `parse_height` body that returns an error for the bytes
`"100"` including the quote characters, or a `parse_hash`
body that keeps those quotes on the returned string.
Untested here: a tip hash body of `"aa"` with quotes.

## Anchors

`parse_height` and `parse_hash` in `src/source.rs`.
`fetch_rest` calls both after the tip GETs.
`BrokerHttp` GET sends `Accept: application/json` in
`src/main.rs`.
The mock tip bodies in `src/lib.rs` are unquoted.
