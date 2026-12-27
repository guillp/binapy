# Usage

## Import

To use BinaPy in a project, import the main class like this:

```python
from binapy import BinaPy
```

`BinaPy` is a subclass of Python's built-in `bytes`, so you can use it anywhere a `bytes` is required.
You may also `.decode()` it to convert it to a `str`,
or use any of the default methods from [`bytes`](https://docs.python.org/3/library/stdtypes.html#bytes) It also provides
a few additional convenience methods, such as `cut_at(*pos)`, `.ascii()`, etc.

## Initialize

To initialize a `BinaPy`:

- from a `bytes`: `bp = BinaPy(b'my raw bytes \x01\xcf'`)
- from a `str`: `bp = BinaPy("my string", encoding='cp1252')`.
    If `encoding` is omitted, it will default to `'utf-8'`.
    That is a different to the `bytes` constructor where encoding is mandatory when you give it a `str` as value.
- from a `bytearray`: `bp = BinaPy(bytearray(b'my bytearray data'))`
- from an `int` array: bp = `BinaPy([109, 121, 32, 105, 110, 116, 32, 97, 114, 114, 97, 121])`
- from an `int`: `bp = BinaPy.from_int(82412341)`.
    You may additionally pass `size`, `order`, and `signed` parameters, with the same semantics as
    [`int.to_bytes((length, byteorder, signed=False)`](https://docs.python.org/3/library/stdtypes.html#int.to_bytes).
    You can do the opposite and convert an BinaPy to an int with `bp.to_int()`.
- with random data, of arbitrary size: `bp = BinaPy.random(32)`.
    The parameter is the size of the generated data, in bytes.
- from a string containing the binary representation of your data: `bp = BinaPy.from_binary_string('101010')`.
    The reverse transformation is available with `bp.to_binary_string()`.

## Encoding / Decoding / Transformations

Use the methods `encode_to()` (or its alias `.to()`) and `decode_from()` to transform a BinaPy value into another,
using an encoding or transformation scheme.
The result value being a BinaPy, you can keep applying those transformations fluently.

For example, to generate a random binary data, hash it with SHA256 then Base64-url encode the result:

```python
bp = BinaPy.random(128).to("sha256").encode_to("b64u")
print(bp)
# b'QTs64tuMZ-TnyYPhjopIryaFPeF26SKKN4y-su2sBYg'
```

To illustrate the `.decode_from()` method, lets Base64-url decode this value and convert it to hex:

```python
print(bp.decode_from("b64u").to("hex"))
# b'413b3ae2db8c67e4e7c983e18e8a48af26853de176e9228a378cbeb2edac0588'
```

A few noteworthy remarks:

- some transformations, such as hashes, are irreversible, so they can only be used with the `encode_to()` method.
- the verb *encode* is not really suitable for hashes.
    That's one of the 2 reasons the `.to()` alias exists.
    The other reason is that it's shorter :)
- there is no `from()` alias to `decode_from()`.
    That's because `from` is a reversed word in Python, so it cannot be used as a method name.
    `from_()` could be used but it makes the code much uglier than `decode_from()`.

## Converting from binary to text or numeric data types

`BinaPy` has a few convenience methods to convert a binary data into:

- a string: you can use `.decode()` as usual, with any Python-supported encoding as parameter.
    However, very often you will want to have a limited set of characters in the result.
    You can check this by using `.ascii()`, `.text()`, `.urlsafe()`, `.alphanumeric()`
- an integer: use `.to_int()`, with optional parameters `byteorder` and `signed` with the same semantics
    as [int.from_bytes](https://docs.python.org/3/library/stdtypes.html#int.from_bytes).
- a binary string: use `.to_binary_string()`.

## Slicing and dicing (Rust-inspired methods)

`BinaPy` provides several methods inspired by Rust's `[u8]` slice API:

- `.chunks(size)`: split into fixed-size chunks, returns `list[BinaPy]`
- `.windows(size)`: sliding window view, returns `list[BinaPy]`
- `.strip_prefix(prefix)` / `.strip_suffix(suffix)`: remove prefix/suffix if present,
    returns `BinaPy | None` (like Rust's `Option`)
- `.reverse()`: return a reversed `BinaPy`
- `.repeat(n)`: return the data repeated `n` times
- `.xor(other)`: byte-wise XOR with another `bytes` of the same length
- `.is_ascii()`: check if all bytes are ASCII (0-127)
- `.utf8()`: decode as UTF-8, raises `UnicodeDecodeError` on invalid data
- `.is_utf8()`: check if the data is valid UTF-8, returns `bool`

```python
bp = BinaPy(b"hello world")
bp.chunks(5)
# [BinaPy(b"hello"), BinaPy(b" worl"), BinaPy(b"d")]
bp.windows(5)
# [BinaPy(b"hello"), BinaPy(b"ello "), BinaPy(b"llo w"), ...]
bp.strip_prefix(b"hello ")
# BinaPy(b"world")
bp.strip_prefix(b"foo")
# None
BinaPy(b"\\x0f\\xf0").xor(b"\\xf0\\x0f")
# BinaPy(b"\\xff\\xff")
```

## Checking data contents

You can check if a BinaPy data conforms with a given extension using the `.check(name)` method.

```python
bp = BinaPy(b"ThisIsData==")
bp.check("b64")
# True
bp.check("hex")
# False
```

You can also check a BinaPy against all extensions using `.check_all()`.
For example, any random 20 bytes could be the result from a SHA1 hash:

```python
bp = BinaPy.random(20)
bp.check_all()
# ['sha1']
```

While a given string with only hex characters could be a hexadecimal string,
it could also be the result of a base64 or a base64url encoding.

```python
bp = BinaPy("abcdef1234567890")
bp.check_all()
# ['b64', 'b64u', 'hex']
# ['b64', 'b64u', 'hex']
```

## Loading and dumping

Dumping and encoding data can be done this way:

```python
BinaPy.serialize_to("json", {"foo": "bar"}).to("b64u")
# b'ewoiZm9vIjogImJhciIKfQ'
```

Loading serialized and encoded data can be done this way:

```python
BinaPy(b"ewoiZm9vIjogImJhciIKfQ").decode_from("b64u").parse_from("json")
# {'foo': 'bar'}
```

## extend

You can implement additional methods for BinaPy.
Methods can implement one or several of the following features:

- an *encoder*: this will transform/encode the current BinaPy into another BinaPy.
    E.g., a base64 encoder will transform arbitrary binary data into a base64 encoded string.
- a *decoder*: this will transform an encoded data back into its initial data.
    E.g., a base64 decoder.
- a *checker*: this will check if a given data conforms to a given format.
    Which means that this data could have been produced with a matching *encoder*
    and can probably be decoded with the matching *decoder*, if available.
- a *parser*: this will parse the current BinaPy data into another format.
    E.g., a JSON parser
- a *serializer*: this will serialize data from another format into a BinaPy.
    E.g, a JSON dumper

Note that the terms *encode* and *decode* are quite loose, because they are applied to compression,
hashing and other transformations that produce or consume binary data.

To implement such a method, use one of the `binapy_<feature>()` decorators.
Each decorator takes the name of the extension as parameter.

```python
from binapy import binapy_encoder


@binapy_encoder("myformat")
def encode_myformat(bp) -> bytes:
    # apply your transformation
    return my_transformation(bp)
```

This `binapy_encoder()` decorator will:

- register this method in BinaPy extension registry,
    so that it can be called with `BinaPy(my_data).encode_to('myformat')`.
- if that methods returns a `bytes` or a `bytesarray`, make sure that it returns a `BinaPy` instead,
    to make sure it is fluent.

Some formats such as *base64* can have all 3 methods implemented.
Others such as hashes only have an encoder and a checker method:

- the encoder does the actual hashing (that is, by definition, irreversible)
- the checker method checks that a given data is the appropriate length for the given hash

Finally, some formats like *gzip* do not have a checker method,
because trying to decode the data is faster and easier than validating it statically.
BinaPy will then try the decode method instead and see if it raises an Exception.

## API Reference

### Constructors

| Method                                                              | Description                                                                                                   |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `BinaPy(value, encoding="utf-8", errors="strict")`                  | Create from `bytes`, `bytearray`, `str`, `int`, or any `SupportsBytes`. Strings are encoded using `encoding`. |
| `BinaPy.from_int(i, *, length=None, byteorder="big", signed=False)` | Create from an integer. Wraps `int.to_bytes()`. If `length` is omitted, uses the minimal length that fits.    |
| `BinaPy.from_binary_string(s, *, byteorder="big", signed=False)`    | Create from a string of `0`s and `1`s. Spaces and tabs are ignored.                                           |
| `BinaPy.random(length)`                                             | Create with `length` cryptographically random bytes.                                                          |
| `BinaPy.random_bits(length)`                                        | Create with `length` random bits. `length` must be a multiple of 8. Same as `random(length // 8)`.            |

```python
BinaPy("hello")  # from str (utf-8 by default)
BinaPy.from_int(0xDEADBEEF)  # b'\xde\xad\xbe\xef'
BinaPy.from_binary_string("01100001")  # b"a"
BinaPy.random(16)  # 16 random bytes
```

### Conversions

| Method                                                            | Description                                                                             |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `bp.to_int(*, byteorder="big", signed=False)`                     | Convert to `int`. Wraps `int.from_bytes()`.                                             |
| `bp.to_binary_string(*, byteorder="big", signed=False, pad=True)` | Convert to a string of `0`s and `1`s. If `pad` is `True`, left-pads to a multiple of 8. |
| `bp.ascii()`                                                      | Decode to `str` as ASCII. Raises `UnicodeDecodeError` if any byte is non-ASCII.         |
| `bp.utf8()`                                                       | Decode to `str` as UTF-8. Raises `UnicodeDecodeError` on invalid UTF-8.                 |
| `bp.char_at(index)`                                               | Return the single character at `index` as a `str`.                                      |

```python
BinaPy(b"\xde\xad\xbe\xef").to_int()  # 3735928559
BinaPy(b"a").to_binary_string()  # "01100001"
BinaPy(b"hello").ascii()  # "hello"
BinaPy("héllo".encode()).utf8()  # "héllo"
BinaPy(b"hello").char_at(0)  # "h"
```

### Validation

| Method                                   | Description                                                                                                  |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `bp.is_ascii()`                          | Return `True` if all bytes are ASCII (0-127).                                                                |
| `bp.is_utf8()`                           | Return `True` if the data is valid UTF-8.                                                                    |
| `bp.re_match(pattern, encoding="ascii")` | Decode and match against regex `pattern`. Returns the decoded `str` on match, raises `ValueError` otherwise. |
| `bp.text(encoding="ascii")`              | Decode and check the result is printable ASCII. Raises `ValueError` otherwise.                               |
| `bp.urlsafe()`                           | Decode and check the result contains only URL-safe chars `[A-Za-z0-9_.\-~]`. Raises `ValueError` otherwise.  |
| `bp.alphanumeric()`                      | Decode and check the result contains only `[a-zA-Z0-9]`. Raises `ValueError` otherwise.                      |

```python
BinaPy(b"hello").is_ascii()  # True
BinaPy(b"\x80").is_ascii()  # False
BinaPy(b"hello").is_utf8()  # True
BinaPy(b"\xff").is_utf8()  # False
BinaPy(b"abc123").alphanumeric()  # "abc123"
BinaPy(b"has space").alphanumeric()  # raises ValueError
```

### Slicing & splitting

| Method                            | Description                                                                                           |
| --------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `bp[index]`                       | Integer index returns `int`. Slice returns `BinaPy`.                                                  |
| `bp.split(sep=None, maxsplit=-1)` | Split on separator `sep`. If `sep` is `None`, split on whitespace. Returns `list[BinaPy]`.            |
| `bp.split_at(*pos)`               | Split at byte offsets `pos`. Returns a `tuple` of `len(pos) + 1` `BinaPy` instances.                  |
| `bp.cut_at(*pos)`                 | Alias for `split_at()`.                                                                               |
| `bp.chunks(size)`                 | Split into non-overlapping chunks of `size` bytes. Last chunk may be smaller. Returns `list[BinaPy]`. |
| `bp.windows(size)`                | Sliding window of `size` bytes. Returns `list[BinaPy]` of `len(bp) - size + 1` windows.               |
| `bp.strip_prefix(prefix)`         | Remove `prefix` if present. Returns `BinaPy` or `None` if prefix not found.                           |
| `bp.strip_suffix(suffix)`         | Remove `suffix` if present. Returns `BinaPy` or `None` if suffix not found.                           |

```python
bp = BinaPy(b"abcdefgh")
bp[0]  # 97 (int)
bp[1:4]  # BinaPy(b"bcd")
bp.split_at(3)  # (BinaPy(b"abc"), BinaPy(b"defgh"))
bp.split_at(2, 5)  # (BinaPy(b"ab"), BinaPy(b"cde"), BinaPy(b"fgh"))
bp.chunks(3)  # [BinaPy(b"abc"), BinaPy(b"def"), BinaPy(b"gh")]
bp.windows(3)  # [BinaPy(b"abc"), BinaPy(b"bcd"), ..., BinaPy(b"fgh")]
bp.strip_prefix(b"abc")  # BinaPy(b"defgh")
bp.strip_prefix(b"xyz")  # None
```

### Transformations

| Method          | Description                                                                                |
| --------------- | ------------------------------------------------------------------------------------------ |
| `bp.reverse()`  | Return a `BinaPy` with bytes in reverse order.                                             |
| `bp.repeat(n)`  | Return a `BinaPy` with the data repeated `n` times.                                        |
| `bp.xor(other)` | Byte-wise XOR with `other`. Both must have the same length. Raises `ValueError` otherwise. |
| `bp + other`    | Concatenate with `other` (bytes). Returns `BinaPy`.                                        |
| `other + bp`    | Right concatenation. Returns `BinaPy`.                                                     |

```python
BinaPy(b"abc").reverse()  # BinaPy(b"cba")
BinaPy(b"ab").repeat(3)  # BinaPy(b"ababab")
BinaPy(b"\x0f\xf0").xor(b"\xf0\x0f")  # BinaPy(b"\xff\xff")
BinaPy(b"foo") + b"bar"  # BinaPy(b"foobar")
```

### Extension system

| Method                                                  | Description                                                                          |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `bp.encode_to(name, *args, **kwargs)`                   | Encode/transform using extension `name`. Returns `BinaPy`.                           |
| `bp.to(name, *args, **kwargs)`                          | Alias for `encode_to()`.                                                             |
| `bp.decode_from(name, *args, **kwargs)`                 | Decode from extension `name`. Returns `BinaPy`.                                      |
| `bp.check(name, *, decode=False, raise_on_error=False)` | Check if data conforms to extension `name`. Returns `bool`.                          |
| `bp.check_all(*, decode=False)`                         | Check against all registered extensions. Returns `list[str]` of matching names.      |
| `bp.parse_from(name, *args, **kwargs)`                  | Parse data using extension `name`. Returns the parsed object (e.g. `dict` for JSON). |
| `BinaPy.serialize_to(name, *args, **kwargs)`            | Serialize an object using extension `name`. Returns `BinaPy`.                        |
| `BinaPy.register_extension(name, feature, func)`        | Register a new extension feature. Used internally by the `binapy_*` decorators.      |

```python
BinaPy(b"hello").to("b64")  # BinaPy(b"aGVsbG8=")
BinaPy(b"aGVsbG8=").decode_from("b64")  # BinaPy(b"hello")
BinaPy(b"aGVsbG8=").check("b64")  # True
BinaPy.serialize_to("json", {"a": 1})  # BinaPy(b'{"a": 1}')
BinaPy(b'{"a": 1}').parse_from("json")  # {"a": 1}
```
