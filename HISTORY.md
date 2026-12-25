# History

<!-- version list -->

## v1.0.0 (2026-12-25)

### Bug Fixes

- Upgrade mkdocstrings stack for mkdocs-autorefs 1.4 compatibility
  ([`71f77ad`](https://github.com/guillp/binapy/commit/71f77ada39a785a2ea6af2c229e7d480eebc28ef))

### Chores

- **deps-dev**: Bump mkdocs from 1.6.0 to 1.6.1
  ([`98bd655`](https://github.com/guillp/binapy/commit/98bd65536dd6d94a06edda9867b85b642395bf54))

- **deps-dev**: Bump mkdocs-autorefs from 1.3.1 to 1.4.5
  ([`b76e785`](https://github.com/guillp/binapy/commit/b76e785490e5f0920b6d6ab9f2bb7de358562d7e))

- **deps-dev**: Bump ruff from 0.17.6 to 0.17.7
  ([`32544a8`](https://github.com/guillp/binapy/commit/32544a805137886d52c7dee681c8938605bac63b))

### Continuous Integration

- Automate releases with semantic-release
  ([`864256b`](https://github.com/guillp/binapy/commit/864256b6f98c19399cd193fe4d0f6818e22654e0))

- **deps**: Bump astral-sh/setup-uv from 5.4.2 to 10.4.2
  ([`06b8751`](https://github.com/guillp/binapy/commit/06b875106526e1656344c6e2d48c3a9c94f5e73d))

### Documentation

- Update AUTHORS.md [skip ci]
  ([`5b5b82b`](https://github.com/guillp/binapy/commit/5b5b82bc7bf3fea9cb88887c37558dd753213c49))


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
