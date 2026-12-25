# History

<!-- version list -->
## 0.9.0 (2026-12-22)

- Drop support for Python 3.10 (now requires >=3.11)
- Fix `urlsafe()` regex to match multi-char strings (was single-char only)
- Fix `alphanumeric()` regex to match multi-char strings and include digits
- Fix `__add__` to return `NotImplemented` instead of raising `NotImplementedError`
- Fix `BinaPy.__new__` to accept `bytearray`
- Migrate from Poetry to uv (PEP 621, hatchling build backend)
- Migrate from pre-commit to prek
- Add support for Python 3.13, 3.14 and 3.15

## 0.3.0 (2021-11-15)

- Renaming `serialize_from()` to `serialize_to()` and `parse_to()` to `parse_from()`.

## 0.2.0 (2021-11-10)

- Serialize JSON as compact by default
- `datetime` instances are serialized to epoch timestamps when serializing JSON (but they are not converted back on parsing).
- add `.to_int()` to convert a BinaPy to an int.

## 0.1.0 (2021-07-08)

- First release on PyPI.
