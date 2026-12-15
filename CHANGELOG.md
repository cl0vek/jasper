# Changelog

## 0.1.0

First release.

- `parse` and `parse_with`: strict RFC 8259 parsing into an arena document,
  with typed errors carrying kind, byte offset, line and column. Options for
  comments, trailing commas, a byte order mark, lone surrogate replacement,
  duplicate-key policy, depth and node limits.
- Numbers: `i64`-exact integers, correctly rounded floats, and the source
  digits of every number kept for `number_text` and for output.
- Reading by id, key, dotted path and JSON Pointer (RFC 6901), with
  `*_or` readers that take a default.
- Building and editing: `set_*`, `object_set_*`, `array_push_*`, insert,
  remove, deep `copy` between documents, and `equal`.
- `serialize` with compact and indented output, sorted keys, optional
  escaping of non-ASCII, `/` and HTML characters, and a policy for NaN and
  the infinities.
- A streaming `Writer` that refuses misuse, a pull parser (`next_token`) and
  a JSON Lines cursor (`next_line`).
- Examples: `jq-lite` and `jsonfmt`.
