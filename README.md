# UnicodeNormalization

The Unicode Normalization Forms of
[UAX #15](https://www.unicode.org/reports/tr15/) (NFD, NFC, NFKD and NFKC) for
[Idyll](https://github.com/idyll-org/Idyll). Also includes quick checks,
stream-safe text, and CJK compatibility variants.

This package is a port of Rust's
[`unicode-normalization`](https://github.com/unicode-rs/unicode-normalization)
0.1.25, covering Unicode 17.0.0.

Normalize text before comparing, searching or storing it. `"é"` can be written
as one code point (U+00E9) or as two (`e` followed by U+0301), and the two
spellings only compare equal once both are in the same form.

## AI disclosure

UnicodeNormalization is written with AI coding agents: Anthropic's Claude,
through Claude Code. Most of the code, the tests, the documentation and the
commit messages in this repository were written by an agent, under the direction
of the project's author, who decides the design and what goes in. Read it, and
rely on it, with that in mind.

## Install

In `Idyll.toml`:

```toml
[dependencies]
UnicodeNormalization = { git = "https://github.com/idyll-org/UnicodeNormalization", branch = "main" }
```

## Use

```idris
use UnicodeNormalization (nfc, nfd, nfkc, isNfc)

composed : Bool
composed = nfc "e\U00000301" == "\U000000E9"
-- True

decomposed : Bool
decomposed = nfd "\U000000E9" == "e\U00000301"
-- True

folded : String
folded = nfkc "\U0000FB01ne \U00002460"
-- "fine 1": compatibility forms folded

already : Bool
already = isNfc "e\U00000301"
-- False
```

The strings above write a character as `\U` and eight hex digits; `\u0301` and
`\u{301}` are the same character. Characters come back as a `Vector Char`, and
`compose` gives a `Maybe Char`.

| function | |
|---|---|
| `nfd s`, `nfc s` | canonical decomposition, and decomposition followed by composition |
| `nfkd s`, `nfkc s` | the same with compatibility decomposition, which folds ligatures, circled digits, full-width forms and the like |
| `isNfc s`, `isNfd s`, `isNfkc s`, `isNfkd s` | whether `s` is already in that form |
| `isNfcQuick s` … | `Yes`, `No` or `Maybe`, without normalizing `s` |
| `streamSafe s` | inserts U+034F wherever more than 30 non-starters would otherwise occur in a row (UAX #15's Stream-Safe Text Format) |
| `isNfcStreamSafe s`, `isNfdStreamSafe s` | whether `s` is both normalized and stream-safe (the matching `…Quick` checks also exist) |
| `cjkCompatVariants s` | replaces CJK compatibility ideographs with their standardized variation sequences, which keep them distinct under normalization |
| `canonicalCombiningClass c` | the canonical combining class of a character (0 for a starter) |
| `compose a b` | the primary composite of two characters, if they have one |
| `decomposeCanonical c`, `decomposeCompatible c`, `decomposeCjkCompatVariants c` | a character's full decomposition |
| `isCombiningMark c`, `isPublicAssigned c` | character properties |
| `IsNormalized` | the quick checks' answers: `Yes`, `No` or `Maybe` |
| `unicodeVersion` | `(17, 0, 0)` |

The crate's normalizers are iterators, so they can run on text as it streams
in. These functions take and return whole strings.

## How it's made

- **`src/Tables.idl`** is generated from the crate's public functions, called on
  every code point. It holds combining classes, decompositions, composites,
  quick-check properties and non-starter counts. The generator checks that the
  composites it finds are the crate's entire composition table.
- **`src/Normalize.idl`** translates the crate's algorithms by hand.
- **`src/Cases.idl`** is generated test data:
  - 7,626 strings, 4,011 of them from every tenth line of the official
    `NormalizationTest.txt` and the rest random mixtures of every kind of
    character the algorithms treat differently;
  - 4,704 characters;
  - 3,400 pairs of characters to compose, including every pair of Hangul edge
    cases.

  For each string, `idyll test` checks all six transformations, all six quick
  checks and all six `is…` functions against the crate's own answers.

To regenerate, run `scripts/generate.sh`. It needs a Rust toolchain, and
downloads `NormalizationTest.txt` from unicode.org the first time, and
formats and tests the result with `idyll`. If the
crate's algorithms changed, the generator stops so that `src/Normalize.idl` can
be updated first.

## Licence

Dual-licensed under [Apache-2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT), at your
option, like the crate. See [COPYRIGHT](COPYRIGHT).
