# `0.3.0-r3`

- Fork release based on upstream `main` at b86942a (upstream `0.4.0-alpha.2`). The `0.4.0` entries below are upstream's, so this release carries their breaking changes under the fork's `0.3.0-rN` series.
- Published as `biscuit-quote-atestum`; the library keeps the `biscuit_quote` import path.
- The `biscuit-auth` 7.0.0 that the `0.4.0` entry below requires is this fork's `biscuit-auth-atestum` 6.0.0-r3.

# `0.4.0`

- macro parameters are set through `set_lenient` and `set_scope_lenient` instead of the dedicated
  `set_macro_param` and `set_macro_scope_param` methods, which are removed. This requires
  `biscuit-auth` 7.0.0.
- Update to `syn` 3

# `0.3.0`

- [biscuit-datalog 3.3](https://www.biscuitsec.org/blog/biscuit-3-3/) support (#217 and #271)

# `0.2.1`

- support for a `rule` macro

# `0.2.0`

- support for `biscuit`, `block`, `authorizer` macros
- support for `biscuit_merge`, `block_merge`, `authorizer_merge` macros
- support for referencing in-scope variables in macro invocations
- support for a `rule` macro
