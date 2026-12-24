# eider-json

RFC 8259 JSON for [Eider](https://github.com/klxdev/eider-lang): an arena-based value tree, strict parsing with byte offsets, lines and columns in errors, building documents and writing them. Pure Eider; it needs no capability.

- `json.parse(bytes)` returns a `Doc` or an `Error` (`error_text` formats it); nodes are
  `u32` ids into the arena: `kind`, `as_bool`, `as_int`, `num_text`, `as_str`, `len`, `at`,
  `get`, `field`, `path`.
- `new_doc`, `new_null`, `new_int`, `new_string`, `new_array`, `new_object`, ... build a
  document (children before parents); `write` prints one, `quote` one JSON string (invalid
  UTF-8 becomes U+FFFD, so the output is always valid JSON).
- Numbers keep their exact text; integers that fit in i64 are also values.

- Typed values: JSON is the format for `std/serialization` (eider-lang 0.6). A type that is
  `Serialize` / `Deserialize` goes to JSON with `json.to_bytes(x)` / `json.to_string(x)` and comes
  back with `json.from_bytes(src)` / `json.from_string(s)` (the type to read is the expected
  one). Your records and enums opt in with `@[derive(Serialize, Deserialize)]`;
  `@[serialization(...)]` shapes them for every format and `@[json(...)]` for JSON only:

  ```eider
  import std.serialization
  import json

  @[derive(Serialize, Deserialize), serialization(rename_all = "camelCase")]
  type User = { @[serialization(name = "id")] user_id: u64, display_name: String, @[serialization(default)] score: i32 }

  // let r: Result[User, serialization.Error] = json.from_string(text)
  // json.to_string(user)
  ```

  Write `impl serialization.Serialize for User { ... }` to replace the derived one. The format itself
  is `json.Serializer` and `json.Deserializer` (`json.deserializer(doc, id)` reads part of a
  document that is parsed already).

  `from_bytes` parses within `limits()` (size, depth, string and container limits, no
  repeated keys), rejects members no field takes unless the type says
  `@[json(unknown = "ignore")]`, and names the place of every error (`items[3].qty`).

The module documentation (`//!` at the top of json.ei) has the details and limits.

Used by: eider-lang (eider-doc), eider-http, eider-rpc, eider-openapi, eider-analyzer, eider-profiler.

## Using it

In your package's `eider.toml`:

```toml
[deps.json]
git = "https://github.com/klxdev/eider-json.git"
version = "0.8.1"
# pure: granted nothing (no `uses`)
```

then `eider fetch` and `import json`.

## Developing

```sh
sh scripts/build.sh     # fetch the dependencies, check every module
sh scripts/test.sh      # build, then run tests/*.ei against their .out files
EIDER_TOOLCHAIN=../eider-lang sh scripts/test.sh   # the same, against an eider-lang checkout
```

The scripts use the toolchain [`eider`](https://github.com/klxdev/eider-lang/blob/main/docs/site/tooling/eider.md)
picks: `$EIDER_TOOLCHAIN` (an installed toolchain's directory, or an eider-lang checkout for
unreleased work), else the installed release for `eider.toml`'s `eider = "0.10"` (what
`eider toolchain show` prints here). Install `eider` and the latest toolchain with
eider-lang's `install.sh --toolchain` (from its latest release); without either, the
scripts stop with exit 2 and say so. The toolchain's `VERSION` must have this package's
MAJOR.MINOR (the `eider` field of `eider.toml`), else they stop with exit 2 and say which
release to use. eiderc and eider-pkg run through `eider` (`eider eiderc ...`, `eider eider-pkg
...`, with that toolchain), or directly when `eider` is not on the PATH. It has no dependencies beyond the toolchain's `core` and `std`. eider-lang pins a release of it in its `vendor.lock` and fetches it into `.vendor/json` for its own tools (`scripts/vendor.sh`, which checks the content hash); that copy must stay byte-identical to a tagged release here.

eider-lang's `scripts/verify.sh` builds and tests this repository against its own checkout
when it is next to it (`scripts/check-tools.sh`).

## Versions

`VERSION` and `eider.toml` hold this package's version (semver). Before 1.0 its MAJOR.MINOR
follows the Eider toolchain it goes with (`eider = "0.10"`) and its PATCH is its own;
CHANGELOG.md lists the releases. A release is tagged `v<version>`, which is what
`version = "..."` in a dependent's `eider.toml` resolves to.

## Licence

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
