# no-allow

> Forbid lint suppression attributes without a documented reason: `#[allow(...)]` / `#[expect(...)]`.
> Code: `NO_ALLOW` | `--fix`: unsupported (check only)

## Goal

Suppressions (`allow` / `expect`) hide real problems and decay as code evolves. Prefer removing the suppression by refactoring the code so the lint no longer fires:

- Unused conditional imports -> use `#[cfg(feature = "...")] use ...;` for types used only in swagger macro attributes.
- `dead_code` -> delete dead code, or mark genuinely needed items `pub`.
- Too many function arguments -> group them in a struct / builder.
- Apply the same principle to other lints.

A reasoned suppression is permitted where restructuring would materially harm the
contract, for example an HTTP handler that must accept each request extractor as a
distinct parameter. The suppression must carry a `reason` argument that records why
the lint is unavoidable:

```rust
#[allow(
    clippy::too_many_arguments,
    reason = "Multipart relay uploads combine state, caller identity, the upload \
        budget, a path, the session credential, and the request body"
)]
async fn upload() {}
```

Other attributes are unaffected: `#[cfg(...)]`, `#[derive(...)]`, `#[cfg_attr(..., derive(...))]`, `#[deprecated]`, etc.

## Trigger

Any `#[allow(...)]` or `#[expect(...)]` without a `reason = ...` argument triggers
a diagnostic that includes the suppressed lint name.

```rust
// BAD - Suppressing an unused import without justification
#[allow(unused_imports)]
use crate::data::val::chapter_port::ExportChapterTranslationVal;

// GOOD - Import only when swagger is enabled; the macro attribute uses it in that configuration.
#[cfg(feature = "swagger")]
use crate::data::val::chapter_port::ExportChapterTranslationVal;

// BAD - Suppressing dead code without justification
#[allow(dead_code)]
fn helper() {}

// GOOD - Delete it or make callers actually use it.
```

## Implementation

For each `.rs` file, use tree-sitter to find all `attribute_item` nodes and match
`#\[(allow|expect)\(...\)\]` with a regular expression. Matches without a `reason`
argument report `NO_ALLOW`.

**Not fixable**: `--fix` is a no-op; refactor the code or document the reason manually.
