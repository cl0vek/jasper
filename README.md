# Jasper

A JSON library for Cave, following [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259).
`parse` reads a JSON text strictly into a value tree and reports the kind,
byte offset, line and column of the first fault. The tree can be read,
searched by key, path or JSON Pointer ([RFC 6901](https://www.rfc-editor.org/rfc/rfc6901)),
built, changed, compared, copied and written back compact or indented. A
streaming writer produces JSON without a tree, a pull parser reads it
without one, and a small helper walks JSON Lines.

## Using it

Depend on the package by its source root in your application's
`quarry.manifest`:

```
entry:src/main.cave
dep:jasper=../jasper/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Call the functions by their qualified names (`jasper::parse`). Import a type
only to write its name, such as `use jasper::Document` for a function
parameter or `use jasper::Duplicates` to build a variant. `match` arms on a
`Kind` or an `ErrorKind` need no import.

Jasper uses only `std`. It was developed and tested with
`cave 0.1.0-beta.1 (commit d50b35b9f8dd)`.

## Guide

### Reading a document

A value is named by an `i32` id; the top-level value is id 0. `get` returns
the id of an object member, or -1. Every function accepts -1 (or any other id
that names nothing) and answers "absent", so lookups chain without checks.

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("{\"server\": {\"host\": \"localhost\", \"port\": 8080, \"tls\": true}, \"tags\": [\"a\", \"b\"]}")
    match jasper::parse(&text) {
        Ok(doc) => {
            // By path from any node (0 is the root), with a default.
            print(jasper::i64_or(&doc, 0, "server.port", 80))           // 8080
            print(jasper::bool_or(&doc, 0, "server.tls", false))        // true
            print(jasper::i64_or(&doc, 0, "server.workers", 4))         // 4

            var host: bytes = seq_new()
            let found = jasper::string_or(&doc, 0, "server.host", "0.0.0.0", &mut host)
            print(&host)                                                // localhost

            // Or step by step: ids, kinds and typed reads.
            let server = jasper::get(&doc, 0, "server")
            let port = jasper::get(&doc, server, "port")
            match jasper::kind(&doc, port) {
                Integer => { print("port is an integer") }
                _ => { print("port is something else") }
            }
            match jasper::as_i64(&doc, port) {
                Some(v) => { print(v) }                                 // 8080
                None => { }
            }
            print(jasper::get(&doc, server, "missing"))                 // -1

            // Arrays by index, objects by position.
            let tags = jasper::get(&doc, 0, "tags")
            for i in 0..jasper::array_len(&doc, tags) {
                var tag: bytes = seq_new()
                let copied = jasper::string_copy(&doc, jasper::array_at(&doc, tags, i), &mut tag)
                print(&tag)                                             // a, then b
            }
            for i in 0..jasper::object_len(&doc, server) {
                var key: bytes = seq_new()
                let copied = jasper::object_key_at(&doc, server, i, &mut key)
                print(&key)                                             // host, port, tls
            }
            return 0
        }
        Err(e) => {
            var msg: bytes = seq_new()
            jasper::append_error(&mut msg, e)
            print(&msg)
            return 1
        }
    }
}
```

The `_or` functions return the default both when the path leads nowhere and
when the value there has another type. To tell those apart, look the node up
and ask for its `kind`.

### Paths and JSON Pointer

`get_path` takes object keys separated by dots and `[n]` for an array
element. It cannot name a key that is empty or contains a dot or a bracket.
`pointer` takes an RFC 6901 JSON Pointer, which can name any key: `~1` is a
slash and `~0` a tilde. Both return -1 when nothing is there or the path is
malformed.

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("{\"servers\": [{\"name\": \"a\"}, {\"name\": \"b\"}], \"a/b\": {\"m~n\": 7, \"\": 8}}")
    match jasper::parse(&text) {
        Ok(doc) => {
            print(jasper::string_eq(&doc, jasper::get_path(&doc, "servers[1].name"), "b"))   // true
            print(jasper::string_eq(&doc, jasper::pointer(&doc, "/servers/1/name"), "b"))    // true
            print(jasper::i64_or(&doc, jasper::pointer(&doc, "/a~1b/m~0n"), "", 0))          // 7
            print(jasper::i64_or(&doc, jasper::pointer(&doc, "/a~1b/"), "", 0))              // 8
            print(jasper::pointer(&doc, "/servers/2"))                                       // -1
            print(jasper::pointer(&doc, ""))                                                 // 0

            // Build a pointer from keys that come from data.
            var ptr: bytes = seq_new()
            jasper::pointer_push(&mut ptr, &std::bytes_from_str("a/b"))
            jasper::pointer_push(&mut ptr, &std::bytes_from_str("m~n"))
            print(&ptr)                                                                      // /a~1b/m~0n
            print(jasper::i64_or(&doc, jasper::pointer_from(&doc, 0, &ptr), "", 0))          // 7
            return 0
        }
        Err(e) => { return 1 }
    }
}
```

### Numbers

A number written as an integer that fits an `i64` is an `Integer` and is
exact. Every other number is a `Float`: `as_f64` gives the nearest `f64`,
and the digits of the source are kept, so nothing is lost on the way back
out, and `number_text` hands them to a big-number library unchanged.

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("[42, 1.50, 1e3, 123456789012345678901234567890, -0]")
    match jasper::parse(&text) {
        Ok(doc) => {
            match jasper::as_i64(&doc, jasper::array_at(&doc, 0, 0)) {
                Some(v) => { print(v) }                                 // 42
                None => { }
            }
            match jasper::as_i64(&doc, jasper::array_at(&doc, 0, 2)) {
                Some(v) => { print(v) }
                None => { print("1e3 is a Float") }                     // 1e3 is a Float
            }
            match jasper::as_f64(&doc, jasper::array_at(&doc, 0, 2)) {
                Some(x) => { print(x) }                                 // 1000.0
                None => { }
            }
            var digits: bytes = seq_new()
            let ok = jasper::number_text(&doc, jasper::array_at(&doc, 0, 3), &mut digits)
            print(&digits)                                              // 123456789012345678901234567890

            var out: bytes = seq_new()
            let done = jasper::to_compact(&doc, 0, &mut out)
            print(&out)                // [42,1.50,1e3,123456789012345678901234567890,-0]
            return 0
        }
        Err(e) => { return 1 }
    }
}
```

`as_i64` never converts a `Float`, even a whole one such as `1.0`. A number
too large for a finite `f64` (`1e400`) makes the text an error; one too small
(`1e-400`) is zero.

### Errors and options

`parse` is strict. `parse_with` takes a `ParseOptions`, where each
relaxation is a field that is off by default.

```cave
use jasper::Duplicates

fn main() -> i32 {
    let text = std::bytes_from_str("{\n  // retries\n  \"retries\": 3,\n  \"retries\": 5,\n}")
    match jasper::parse(&text) {
        Ok(doc) => { }
        Err(e) => {
            var msg: bytes = seq_new()
            jasper::append_error(&mut msg, e)
            print(&msg)                              // line 2, column 3: expected a string key
            print(e.offset)                          // 4
        }
    }
    var options = jasper::parse_options()
    options.allow_comments = true
    options.allow_trailing_commas = true
    match jasper::parse_with(&text, &options) {
        Ok(doc) => { print(jasper::i64_or(&doc, 0, "retries", 0)) }     // 5: the last value wins
        Err(e) => { }
    }
    options.duplicate_keys = Duplicates::Reject
    match jasper::parse_with(&text, &options) {
        Ok(doc) => { }
        Err(e) => {
            match e.kind {
                DuplicateKey => { print(e.line) }                        // 4
                _ => { }
            }
        }
    }
    return 0
}
```

| `ParseOptions` field | Default | Effect when changed |
|---|---|---|
| `allow_comments` | `false` | `// ...` to the end of the line and `/* ... */` count as white space |
| `allow_trailing_commas` | `false` | one comma may follow the last element or member |
| `allow_bom` | `false` | a UTF-8 byte order mark at the very start is skipped |
| `replace_lone_surrogates` | `false` | a `\uXXXX` escape for half of a surrogate pair becomes U+FFFD instead of an error |
| `duplicate_keys` | `KeepLast` | `KeepFirst` keeps the first value; `Reject` makes a repeated key an error |
| `max_depth` | `512` | the most containers that may be open at once |
| `max_nodes` | `2147483647` | the most values the text may hold |

The error kinds are `UnexpectedEnd`, `UnexpectedCharacter`,
`TrailingCharacters`, `InvalidLiteral`, `InvalidNumber`, `NumberOutOfRange`,
`UnterminatedString`, `ControlCharacter`, `InvalidEscape`, `LoneSurrogate`,
`InvalidUtf8`, `ExpectedKey`, `ExpectedColon`, `ExpectedCommaOrEnd`,
`TrailingComma`, `UnterminatedComment`, `DuplicateKey`, `TooDeep` and
`TooManyNodes`. `InvalidUtf8` is reported wherever the fault lies at a byte
that does not start well-formed UTF-8, whatever the grammar expected there.

### Building and changing

`set_*` replaces the value of a node, `object_set_*` sets a member (in place
when the key exists, at the end otherwise) and `array_push_*` appends. Each
returns the id of the value it wrote, so containers nest by passing ids on.

```cave
fn main() -> i32 {
    var doc = jasper::new_document()
    let root = jasper::set_object(&mut doc, 0)
    let name = jasper::object_set_str(&mut doc, 0, "name", "jasper")
    let version = jasper::object_set_i64(&mut doc, 0, "version", 1)
    let tags = jasper::object_set_array(&mut doc, 0, "tags")
    let t1 = jasper::array_push_str(&mut doc, tags, "json")
    let t2 = jasper::array_push_str(&mut doc, tags, "parser")
    let limits = jasper::object_set_object(&mut doc, 0, "limits")
    let depth = jasper::object_set_i64(&mut doc, limits, "depth", 512)

    var out: bytes = seq_new()
    let a = jasper::to_compact(&doc, 0, &mut out)
    print(&out)   // {"name":"jasper","version":1,"tags":["json","parser"],"limits":{"depth":512}}

    // Change it: replace, insert, remove.
    let v2 = jasper::object_set_i64(&mut doc, 0, "version", 2)
    let first = jasper::array_insert(&mut doc, tags, 0)
    let s = jasper::set_str(&mut doc, first, "cave")
    let gone = jasper::object_remove(&mut doc, 0, "limits")
    let popped = jasper::array_remove(&mut doc, tags, 2)

    // A key that comes from data: find or add the member, then set it.
    let key = std::bytes_from_str("built-by")
    let member = jasper::object_member(&mut doc, 0, &key)
    let m = jasper::set_bool(&mut doc, member, true)

    out = seq_new()
    let b = jasper::to_pretty(&doc, 0, &mut out)
    print(&out)
    return 0
}
```

The last `print` writes:

```json
{
  "name": "jasper",
  "version": 2,
  "tags": [
    "cave",
    "json"
  ],
  "built-by": true
}
```

A node that is removed or replaced stays in the document, unreachable, until
the document is dropped; its id stays valid. `copy` makes a deep copy of a
value into another document (and so compacts a much-edited one),
`copy_within` does it inside one document, and `equal` compares two values:

```cave
fn main() -> i32 {
    let a_text = std::bytes_from_str("{\"x\": 1, \"list\": [1.0, 2]}")
    let b_text = std::bytes_from_str("{\"list\": [1, 2e0], \"x\": 1.0}")
    match jasper::parse(&a_text) {
        Ok(a) => {
            match jasper::parse(&b_text) {
                Ok(b) => {
                    // Member order is ignored and numbers compare by value.
                    print(jasper::equal(&a, 0, &b, 0))                          // true
                    var c = jasper::new_document()
                    print(jasper::copy(&mut c, 0, &a, jasper::get(&a, 0, "list")))  // true
                    print(jasper::array_len(&c, 0))                             // 2
                    print(jasper::equal(&c, 0, &b, jasper::get(&b, 0, "list"))) // true
                }
                Err(e) => { }
            }
        }
        Err(e) => { }
    }
    return 0
}
```

### Serializing

`to_compact` and `to_pretty` cover the common cases and return `false` on
failure. `serialize` takes a `SerializeOptions` and returns the reason.

```cave
use jasper::NonFinite

fn main() -> i32 {
    let text = std::bytes_from_str("{\"b\": \"</script> caf\\u00e9\", \"a\": [1, 2.50]}")
    match jasper::parse(&text) {
        Ok(parsed) => {
            var doc = parsed
            var options = jasper::pretty_options(4)
            options.sort_keys = true
            options.escape_non_ascii = true
            options.escape_html = true
            var out: bytes = seq_new()
            match jasper::serialize(&doc, 0, &options, &mut out) {
                Ok(done) => { print(&out) }
                Err(e) => { }
            }

            // JSON has no NaN: an error unless told to write null.
            let nan = jasper::object_set_f64(&mut doc, 0, "c", 0.0 / 0.0)
            out = seq_new()
            print(jasper::to_compact(&doc, 0, &mut out))                // false
            var lenient = jasper::compact_options()
            lenient.non_finite = NonFinite::AsNull
            match jasper::serialize(&doc, 0, &lenient, &mut out) {
                Ok(done) => { print(&out) }  // {"b":"</script> café","a":[1,2.50],"c":null}
                Err(e) => { }
            }
            return 0
        }
        Err(e) => { return 1 }
    }
}
```

The first `print` writes:

```json
{
    "a": [
        1,
        2.50
    ],
    "b": "</script> café"
}
```

| `SerializeOptions` field | Default | Effect when changed |
|---|---|---|
| `indent` | `0` | above 0: one element or member per line, indented by that many spaces per level (at most 32) |
| `indent_tabs` | `false` | one element or member per line, indented by one tab per level |
| `sort_keys` | `false` | members are written in the byte order of their keys |
| `escape_non_ascii` | `false` | characters above U+007F are written as `\uXXXX`, as a surrogate pair above U+FFFF |
| `escape_slash` | `false` | `/` is written as `\/` |
| `escape_html` | `false` | `<`, `>`, `&`, U+2028 and U+2029 are written as `\uXXXX` |
| `canonical_numbers` | `false` | a parsed float is written in its shortest round-trip form instead of as its source text |
| `non_finite` | `Fail` | `AsNull` writes NaN and the infinities as `null` instead of failing |

A float set by hand is written as the shortest text that reads back to the
same `f64`: `0.1`, `100.0`, `1e+21`. The output always parses back to a
value `equal` to the one written.

### The streaming writer

A `Writer` holds only the nesting state. Each call appends to the buffer you
pass and never reads it back, so the buffer can be written out and emptied
between calls. A call that would produce malformed JSON appends nothing and
returns `false`, and so does every call after it.

```cave
fn main() -> i32 {
    var w = jasper::writer_new(&jasper::pretty_options(2))
    var out: bytes = seq_new()
    var ok = jasper::begin_object(&mut w, &mut out)
    ok = jasper::key(&mut w, &mut out, "id") && jasper::value_i64(&mut w, &mut out, 17) && ok
    ok = jasper::key(&mut w, &mut out, "name") && jasper::value_str(&mut w, &mut out, "a \"quoted\" name") && ok
    ok = jasper::key(&mut w, &mut out, "scores") && jasper::begin_array(&mut w, &mut out) && ok
    ok = jasper::value_f64(&mut w, &mut out, 9.5) && jasper::value_null(&mut w, &mut out) && ok
    ok = jasper::end_array(&mut w, &mut out) && jasper::end_object(&mut w, &mut out) && ok
    print(ok && jasper::writer_finish(&mut w))      // true
    print(&out)

    // Misuse is refused, not written.
    var bad = jasper::writer_new(&jasper::compact_options())
    var junk: bytes = seq_new()
    let open = jasper::begin_object(&mut bad, &mut junk)
    print(jasper::value_i64(&mut bad, &mut junk, 1))   // false: a key must come first
    match jasper::writer_error(&bad) {
        ValueWithoutKey => { print("value without key") }
        _ => { }
    }
    print(&junk)                                        // {
    return 0
}
```

The first document is:

```json
{
  "id": 17,
  "name": "a \"quoted\" name",
  "scores": [
    9.5,
    null
  ]
}
```

`WriterError` is `None`, or the first of `ValueWithoutKey`,
`KeyNotExpected`, `KeyWithoutValue`, `MismatchedEnd`, `UnbalancedEnd`,
`ValueAfterEnd`, `Incomplete` (from `writer_finish`), `NonFiniteNumber`,
`InvalidUtf8`, `MissingNode` (from `value_tree`) and `OutputTooLarge`. The
writer does not check that the keys of an object are unique.

### The pull parser

`next_token` walks a complete buffer and returns one token per call: a kind
and the span of input it covers. It checks the whole grammar as it goes, so
a text is valid exactly when the walk reaches `End` (`parse` is built on it).
Nothing is allocated per token.

```cave
use jasper::TokenKind

fn is_number(k: TokenKind) -> bool {
    match k {
        Number => { return true }
        _ => { return false }
    }
}

fn is_last(k: TokenKind) -> bool {
    match k {
        End => { return true }
        Error => { return true }
        _ => { return false }
    }
}

// Add up every number in a document without building a tree.
fn main() -> i32 {
    let input = std::bytes_from_str("{\"a\": [1, 2.5, {\"b\": 3}], \"c\": 4}")
    var r = jasper::reader_new(&jasper::parse_options())
    var total = 0.0
    while true {
        let t = jasper::next_token(&mut r, &input)
        if is_last(t.kind) {
            break
        }
        if is_number(t.kind) {
            match jasper::token_f64(&input, t) {
                Some(x) => { total += x }
                None => { }
            }
        }
    }
    print(total)                                        // 10.5
    match jasper::reader_error(&r) {
        Some(e) => { print("invalid") }
        None => { print("valid") }                      // valid
    }
    return 0
}
```

A `Key` or `String` token covers the quoted text; `token_string` decodes it.
`token_i64` and `token_f64` read a `Number` token. The reader reports every
key, so duplicate keys are the caller's business, and it does not check that
a number fits an `f64`.

### JSON Lines

```cave
fn main() -> i32 {
    let input = std::bytes_from_str("{\"n\": 1}\n{\"n\": 2}\n\n{\"n\": oops}\n{\"n\": 4}")
    var lines = jasper::lines_new()
    var sum: i64 = 0
    while jasper::next_line(&mut lines, &input) {
        match jasper::parse(input[lines.start:lines.end]) {
            Ok(doc) => { sum += jasper::i64_or(&doc, 0, "n", 0) }
            Err(e) => { print(lines.line) }             // 4
        }
    }
    print(sum)                                          // 7
    return 0
}
```

To write JSON Lines, serialize each record compact and push a newline, or
use one `Writer` and call `writer_reset` between records.

## API

Types: `Document`, `Node` (internal), `Kind` (`Missing`, `Null`, `Bool`,
`Integer`, `Float`, `String`, `Array`, `Object`), `ParseError` (`kind`,
`offset`, `line`, `column`), `ErrorKind`, `ParseOptions`, `Duplicates`,
`SerializeOptions`, `NonFinite`, `SerializeError` (`MissingNode`,
`NonFiniteNumber`, `OutputTooLarge`), `Writer`, `WriterError`, `Reader`,
`Token` (`kind`, `start`, `end`, `plain`), `TokenKind` (`BeginObject`,
`EndObject`, `BeginArray`, `EndArray`, `Key`, `String`, `Number`, `True`,
`False`, `Null`, `End`, `Error`) and `Lines` (`start`, `end`, `line`).

### Parsing

| Function | What it does |
|---|---|
| `parse(input: &[u8]) -> Result<Document, ParseError>` | Parses one JSON text strictly |
| `parse_with(input: &[u8], options: &ParseOptions) -> Result<Document, ParseError>` | Parses with the given relaxations and limits |
| `parse_options() -> ParseOptions` | The strict defaults |
| `append_error(out: &mut bytes, e: ParseError)` | Appends `line L, column C: reason` |

### Reading

| Function | What it does |
|---|---|
| `kind(doc: &Document, id: i32) -> Kind` | The kind of a node, `Missing` for no node |
| `is_null(doc: &Document, id: i32) -> bool` | Whether the node is `null` |
| `as_bool(doc: &Document, id: i32) -> Option<bool>` | The value of a `Bool` |
| `as_i64(doc: &Document, id: i32) -> Option<i64>` | The value of an `Integer` |
| `as_f64(doc: &Document, id: i32) -> Option<f64>` | The value of a `Float` or `Integer` as an `f64` |
| `number_text(doc: &Document, id: i32, out: &mut bytes) -> bool` | Appends a number's source digits |
| `string_len(doc: &Document, id: i32) -> i32` | The byte length of a `String`, or -1 |
| `string_copy(doc: &Document, id: i32, out: &mut bytes) -> bool` | Appends a `String`'s value |
| `string_eq(doc: &Document, id: i32, text: &str) -> bool` | Whether a `String` equals `text` |
| `array_len(doc: &Document, id: i32) -> i32` | The number of elements, 0 for a non-array |
| `array_at(doc: &Document, id: i32, i: i32) -> i32` | The id of element `i`, or -1 |
| `object_len(doc: &Document, id: i32) -> i32` | The number of members, 0 for a non-object |
| `object_key_at(doc: &Document, id: i32, i: i32, out: &mut bytes) -> bool` | Appends the key of member `i` |
| `object_value_at(doc: &Document, id: i32, i: i32) -> i32` | The id of the value of member `i`, or -1 |
| `get(doc: &Document, object: i32, key: &str) -> i32` | The id of the member named `key`, or -1 |
| `get_bytes(doc: &Document, object: i32, key: &[u8]) -> i32` | `get` with the key as bytes |
| `get_path(doc: &Document, path: &str) -> i32` | The node at `a.b[2].c` from the root, or -1 |
| `get_path_from(doc: &Document, from: i32, path: &str) -> i32` | `get_path` from node `from` |
| `pointer(doc: &Document, pointer: &str) -> i32` | The node at a JSON Pointer from the root, or -1 |
| `pointer_from(doc: &Document, from: i32, pointer: &[u8]) -> i32` | `pointer` as bytes, from node `from` |
| `pointer_push(out: &mut bytes, token: &[u8])` | Appends `/token`, escaped, to a pointer |
| `i64_or(doc: &Document, from: i32, path: &str, default: i64) -> i64` | The `Integer` at a path, or the default |
| `f64_or(doc: &Document, from: i32, path: &str, default: f64) -> f64` | The number at a path, or the default |
| `bool_or(doc: &Document, from: i32, path: &str, default: bool) -> bool` | The `Bool` at a path, or the default |
| `string_or(doc: &Document, from: i32, path: &str, default: &str, out: &mut bytes) -> bool` | Appends the `String` at a path, or the default |
| `equal(a: &Document, ida: i32, b: &Document, idb: i32) -> bool` | Whether two values are the same JSON value |
| `node_count(doc: &Document) -> i32` | The number of nodes held, reachable or not |
| `memory_used(doc: &Document) -> i64` | The bytes the document's contents occupy |

### Building and changing

| Function | What it does |
|---|---|
| `new_document() -> Document` | A document whose root is `null` |
| `set_null(doc: &mut Document, id: i32) -> bool` | Makes a node `null` |
| `set_bool(doc: &mut Document, id: i32, value: bool) -> bool` | Makes a node a boolean |
| `set_i64(doc: &mut Document, id: i32, value: i64) -> bool` | Makes a node an integer |
| `set_f64(doc: &mut Document, id: i32, value: f64) -> bool` | Makes a node a float |
| `set_str(doc: &mut Document, id: i32, value: &str) -> bool` | Makes a node a string |
| `set_string(doc: &mut Document, id: i32, value: &[u8]) -> bool` | Makes a node a string from bytes, checking UTF-8 |
| `set_array(doc: &mut Document, id: i32) -> bool` | Makes a node an empty array |
| `set_object(doc: &mut Document, id: i32) -> bool` | Makes a node an empty object |
| `object_member(doc: &mut Document, object: i32, key: &[u8]) -> i32` | The id of member `key`, added as `null` if absent |
| `object_set_null(doc: &mut Document, object: i32, key: &str) -> i32` | Sets a member to `null` |
| `object_set_bool(doc: &mut Document, object: i32, key: &str, value: bool) -> i32` | Sets a member to a boolean |
| `object_set_i64(doc: &mut Document, object: i32, key: &str, value: i64) -> i32` | Sets a member to an integer |
| `object_set_f64(doc: &mut Document, object: i32, key: &str, value: f64) -> i32` | Sets a member to a float |
| `object_set_str(doc: &mut Document, object: i32, key: &str, value: &str) -> i32` | Sets a member to a string |
| `object_set_array(doc: &mut Document, object: i32, key: &str) -> i32` | Sets a member to a new empty array |
| `object_set_object(doc: &mut Document, object: i32, key: &str) -> i32` | Sets a member to a new empty object |
| `object_remove(doc: &mut Document, object: i32, key: &str) -> bool` | Removes the member named `key` |
| `object_remove_at(doc: &mut Document, object: i32, i: i32) -> bool` | Removes member `i` |
| `array_push_null(doc: &mut Document, array: i32) -> i32` | Appends `null` |
| `array_push_bool(doc: &mut Document, array: i32, value: bool) -> i32` | Appends a boolean |
| `array_push_i64(doc: &mut Document, array: i32, value: i64) -> i32` | Appends an integer |
| `array_push_f64(doc: &mut Document, array: i32, value: f64) -> i32` | Appends a float |
| `array_push_str(doc: &mut Document, array: i32, value: &str) -> i32` | Appends a string |
| `array_push_array(doc: &mut Document, array: i32) -> i32` | Appends a new empty array |
| `array_push_object(doc: &mut Document, array: i32) -> i32` | Appends a new empty object |
| `array_insert(doc: &mut Document, array: i32, i: i32) -> i32` | Inserts a `null` element at position `i` |
| `array_remove(doc: &mut Document, array: i32, i: i32) -> bool` | Removes element `i` |
| `copy(dst: &mut Document, dst_id: i32, src: &Document, src_id: i32) -> bool` | Replaces a node with a deep copy from another document |
| `copy_within(doc: &mut Document, dst_id: i32, src_id: i32) -> bool` | The same inside one document |

The functions that return an id return -1 on failure, and those that return
`bool` return `false`: the target is not a node of the right kind, an index
is out of range, bytes are not valid UTF-8, or the document is full.

### Serializing

| Function | What it does |
|---|---|
| `serialize(doc: &Document, id: i32, options: &SerializeOptions, out: &mut bytes) -> Result<bool, SerializeError>` | Appends a value as JSON text |
| `to_compact(doc: &Document, id: i32, out: &mut bytes) -> bool` | Appends a value on one line |
| `to_pretty(doc: &Document, id: i32, out: &mut bytes) -> bool` | Appends a value indented by two spaces |
| `compact_options() -> SerializeOptions` | Options for compact output |
| `pretty_options(indent: i32) -> SerializeOptions` | Options for indented output |

### Streaming writer

| Function | What it does |
|---|---|
| `writer_new(options: &SerializeOptions) -> Writer` | A writer that has written nothing |
| `begin_object(w: &mut Writer, out: &mut bytes) -> bool` | Starts an object |
| `end_object(w: &mut Writer, out: &mut bytes) -> bool` | Ends the innermost object |
| `begin_array(w: &mut Writer, out: &mut bytes) -> bool` | Starts an array |
| `end_array(w: &mut Writer, out: &mut bytes) -> bool` | Ends the innermost array |
| `key(w: &mut Writer, out: &mut bytes, name: &str) -> bool` | Writes a member key |
| `key_bytes(w: &mut Writer, out: &mut bytes, name: &[u8]) -> bool` | Writes a member key from bytes, checking UTF-8 |
| `value_null(w: &mut Writer, out: &mut bytes) -> bool` | Writes `null` |
| `value_bool(w: &mut Writer, out: &mut bytes, value: bool) -> bool` | Writes `true` or `false` |
| `value_i64(w: &mut Writer, out: &mut bytes, value: i64) -> bool` | Writes an integer |
| `value_f64(w: &mut Writer, out: &mut bytes, value: f64) -> bool` | Writes a float in shortest round-trip form |
| `value_str(w: &mut Writer, out: &mut bytes, value: &str) -> bool` | Writes a string |
| `value_string(w: &mut Writer, out: &mut bytes, value: &[u8]) -> bool` | Writes a string from bytes, checking UTF-8 |
| `value_tree(w: &mut Writer, out: &mut bytes, doc: &Document, id: i32) -> bool` | Writes a value of a document |
| `writer_finish(w: &mut Writer) -> bool` | Whether exactly one complete value was written |
| `writer_reset(w: &mut Writer)` | Back to the start, for another value |
| `writer_error(w: &Writer) -> WriterError` | The first misuse or failure, or `None` |
| `writer_failed(w: &Writer) -> bool` | Whether the writer has failed |
| `writer_depth(w: &Writer) -> i32` | The number of open containers |

### Pull parser and JSON Lines

| Function | What it does |
|---|---|
| `reader_new(options: &ParseOptions) -> Reader` | A reader at the start of an input |
| `next_token(r: &mut Reader, input: &[u8]) -> Token` | The next token; `End` after the value, `Error` at a fault |
| `reader_error(r: &Reader) -> Option<ParseError>` | The error that stopped the reader |
| `reader_depth(r: &Reader) -> i32` | The number of open containers |
| `token_string(input: &[u8], t: Token, out: &mut bytes) -> bool` | Appends the decoded value of a `Key` or `String` token |
| `token_i64(input: &[u8], t: Token) -> Option<i64>` | The value of an integer `Number` token |
| `token_f64(input: &[u8], t: Token) -> Option<f64>` | The value of a `Number` token |
| `lines_new() -> Lines` | A cursor at the start of a JSON Lines buffer |
| `next_line(l: &mut Lines, input: &[u8]) -> bool` | Moves to the next non-blank line |

## What is accepted

Exactly the grammar of RFC 8259, with these choices where it leaves room:

- **Encoding.** The input must be UTF-8 without a byte order mark. Overlong
  forms, encoded surrogates and values above U+10FFFF are `InvalidUtf8`.
- **Strings.** Raw control characters (below U+0020) are errors. `\u0000`
  is accepted and stored as a zero byte. An escaped surrogate pair becomes
  one character. Half a pair is `LoneSurrogate` (or U+FFFD on request), so a
  string in a document is always valid UTF-8.
- **Numbers.** As described under [Numbers](#numbers). `-0` is a `Float`,
  so the sign survives.
- **Duplicate keys.** Accepted; the last value wins and takes the place of
  the first appearance, as in most parsers. `KeepFirst` and `Reject` are
  options. The values that lose are still checked like any other.
- **Depth.** 512 nested containers by default. Nothing in Jasper recurses,
  so `max_depth` can be raised as far as memory allows.
- **Top level.** Any value, not only an object or array. The empty input
  and white space alone are `UnexpectedEnd`.

The test suite has 318 cases modelled on Nicolas Seriot's
[JSONTestSuite](https://github.com/nst/JSONTestSuite) and named after its
files (they were rewritten for these tests, not copied from that suite's
files): the `y_` texts are accepted and the `n_` texts rejected. Of the
`i_` texts, Jasper accepts
numbers that underflow (as zero), integers beyond `i64` (as floats with
their digits kept) and 500 nested arrays; it rejects numbers that overflow
an `f64`, lone surrogate escapes, every form of invalid UTF-8, UTF-16
input, and a byte order mark.

## Performance and memory

Measured on one x86-64 machine with a `--release` build, on generated
50 MB files:

| Input (50 MB) | Values | `parse` | `to_compact` | Document size | Peak process memory |
|---|---|---|---|---|---|
| Array of records (strings, numbers, nested objects and arrays) | 4.66 million | 1.2 s | 0.4 s | 105 MB | 153 MB |
| Array of numbers, 70% of them floats | 4.76 million | 1.2 s | 0.3 s | 112 MB | 177 MB |
| `[[],[],...]` | 16.7 million | 2.7 s | | 267 MB | 375 MB |
| `[1,1,...]` | 25 million | 3.7 s | | 400 MB | 537 MB |

Peak process memory includes the 50 MB input buffer and the spare capacity
of the document's buffers. The pull parser alone walks the first file in
0.6 s with no memory beyond the input.

A document costs 12 bytes per value, plus 4 bytes per array element or
8 bytes per object member, plus 8 bytes per non-empty container, plus the
bytes of its strings, keys and float texts (a key that repeats from object
to object is usually stored once). For ordinary data that is about twice
the size of the text. The worst case is a text made of one-byte values,
which costs 16 bytes per value: eight times the text, before spare
capacity. Use `max_nodes` to bound it, or the pull parser to avoid it.

## Limits

- Inputs, outputs and documents are limited to what an `i32` can index:
  `serialize` and the writer fail with `OutputTooLarge` rather than pass
  2 GiB, and the building functions fail rather than pass 2^30 nodes.
- Object lookup uses an FNV-1a hash index for objects with more than 8
  members. The hash is not keyed, so a text built to collide can make
  parsing and lookups in one object quadratic in its member count. `get`
  on a smaller object compares up to 8 keys.
- `as_f64` on a parsed `Float` converts its text on every call (about 0.1
  microseconds for a number of ordinary length).
- A float set by hand, and any float under `canonical_numbers`, is formatted
  by `std::append_f64`, which took about 15 microseconds per number where
  this was measured. Parsed floats are written from their kept text and do
  not pay this.
- `object_remove`, `object_remove_at`, `array_remove` and `array_insert`
  are linear in the size of the container.
- Removed and replaced nodes are not reclaimed, and a container that
  outgrows its place leaves its old entries behind. `copy` into a new
  document compacts.
- `get_path` cannot name keys that are empty or contain `.` or `[`; use
  `pointer` or `get`. The URI fragment form of JSON Pointer (`#/a`) is not
  decoded.
- The pull parser needs the whole input in one buffer; there is no
  incremental feeding.
- No JSON Schema, JSON Patch or JSONPath.

## Examples

- `examples/jq-lite`: `jq-lite [--compact] FILE [POINTER]` prints the value
  at a JSON Pointer.
- `examples/jsonfmt`: `jsonfmt [--compact | --tabs] [--sort-keys] [--ascii]
  [--relaxed]` validates and reformats standard input, reporting the line
  and column of a fault.

```sh
quarry build --compiler /path/to/cave --manifest examples/jq-lite/quarry.manifest
examples/jq-lite/quarry-out package.json /dependencies
```

## Tests

```sh
cave test tests/jasper_test.cave --dep jasper=src
```

The tests cover every public function and every error kind, the examples of
RFC 6901 section 5, the JSONTestSuite-style cases described above, and
truncation, byte substitution, deletion and duplication over documents that
use every construct.
