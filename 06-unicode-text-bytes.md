# 06. Unicode, Text vs Bytes

In Java you had `String` (UTF-16 internally), `byte[]`, and a `Charset` to
bridge them. The bridge was easy to skip, and `new String(bytes)` quietly used the platform
default. Python 3 makes the boundary hard and explicit: `str` is a sequence of Unicode code
points, `bytes` is raw octets, and you can never mix them by accident. The recurring problem moves from "did I
pick a charset?" to "did I count characters when I should have counted grapheme clusters or
tokens?", which is the bug that silently corrupts an LLM token budget.

## The idea

There are two worlds and one wall between them. A `str` holds text: an immutable sequence of
Unicode code points (`'café'`, `'你好'`, `'🚀'`). A `bytes` object holds raw binary: an immutable
sequence of integers in `range(256)`. To cross the wall you must encode (`str` to `bytes`) or
decode (`bytes` to `str`), and you must name the codec. UTF-8 is almost always the correct codec.

The wall is the point. Files, sockets, HTTP bodies, database BLOBs, model weights, and
tokenizer vocab files are bytes. Your business logic, your prompts, your regexes, and your `len()`
checks operate on text. Encode and decode is where the two meet, and it is the only place encoding bugs
can live, so Python forces you to be deliberate there instead of letting a platform default decide.

The second, subtler idea is that `len(a_str)` counts code points, not characters as a human sees
them. A flag emoji is two code points; `'é'` may be one code point or two. For an NLP or LLM pipeline
that truncates to a token or character budget, that gap between code points, grapheme clusters, and
tokens is where production breaks.

## From Java

| Java | Python 3.12+ | Note |
|---|---|---|
| `String` (UTF-16, `char` = 16-bit code unit) | `str` (sequence of Unicode code points) | Python iterates code points, not UTF-16 units, so there are no surrogate-pair surprises |
| `char` (a 16-bit code unit, not a code point) | no `char` type; `s[0]` is a 1-char `str` | Java's `char` cannot hold an emoji; a Python index always yields a code point |
| `byte[]` | `bytes` (immutable), `bytearray` (mutable) | each element is an `int` 0–255 |
| `s.getBytes(StandardCharsets.UTF_8)` | `s.encode('utf-8')` | encode is text to bytes |
| `new String(bytes, StandardCharsets.UTF_8)` | `b.decode('utf-8')` | decode is bytes to text |
| `s.getBytes()` (platform default!) | `s.encode()` (UTF-8 default since 3.x, see below) | the platform-default footgun, both languages |
| `Charset` / `CharsetDecoder` | codec name string (`'utf-8'`, `'latin-1'`, …) | 100+ codecs bundled |
| `CharacterCodingException` | `UnicodeEncodeError` / `UnicodeDecodeError` | Python splits the two directions |
| `Normalizer.normalize(s, Form.NFC)` | `unicodedata.normalize('NFC', s)` | same four forms: NFC/NFD/NFKC/NFKD |
| `s.toLowerCase(Locale.ROOT)` for matching | `s.casefold()` | casefold is stronger than `lower()` for caseless matching |
| `s.length()` (UTF-16 code units!) | `len(s)` (code points) | different counts for non-BMP chars |
| `s.codePointCount(...)` | `len(s)` (already code points) | Python gives you code points by default |

**Where it breaks:** A Java developer's deepest assumption, that a `String` is a `String` and length is length, is
wrong twice. First, `String.length()` counts UTF-16 code units, so `"🚀".length()` is `2` in Java but
`len("🚀")` is `1` in Python. Second, neither number is the count a human or a tokenizer cares about.
If you ported a Java `substring(0, 100)` truncation into Python expecting "100 characters," you would
slice a different number of things, and possibly slice through a combining mark or an emoji,
producing mojibake. The mental model that char equals character was never true in Java and is not true in Python;
Python only makes the leak more visible.

## Core mechanics

```python
# --- str vs bytes: the hard wall -------------------------------------------
s = 'café'                      # str: 4 code points
b = s.encode('utf-8')          # encode: str -> bytes
print(b)                       # b'caf\xc3\xa9'  -> 'é' is TWO bytes in UTF-8
print(len(s), len(b))          # 4 5  -> code points != bytes
print(s == b)                  # False  -- Python NEVER compares str to bytes as equal
# s + b                        # TypeError: can't concat str to bytes (the wall)

back = b.decode('utf-8')       # decode: bytes -> str
print(back == s)               # True  -- round trip

# bytes items are ints; a slice is still bytes (a Java-dev surprise)
print(b[0])                    # 99   (the int for 'c')
print(b[:1])                   # b'c' (a length-1 bytes, not an int)
```

```python
# --- encode/decode errors and how to cope ----------------------------------
city = 'São Paulo'
city.encode('utf-8')           # b'S\xc3\xa3o Paulo'  -- UTF-8 handles anything
# city.encode('ascii')         # UnicodeEncodeError: 'ascii' can't encode '\xe3'

# errors= controls failure behavior (Java: CodingErrorAction.IGNORE/REPLACE)
print(city.encode('ascii', errors='ignore'))   # b'So Paulo'   <- SILENT data loss
print(city.encode('ascii', errors='replace'))  # b'S?o Paulo'  <- visible loss
print(city.encode('ascii', errors='xmlcharrefreplace'))  # b'S&#227;o Paulo' (lossless)

# Decoding the WRONG codec: either an error, or worse, silent garbage (mojibake)
octets = b'Montr\xe9al'              # 'é' as latin-1 (one byte 0xe9)
print(octets.decode('cp1252'))      # 'Montréal'  (correct here)
print(octets.decode('iso8859_7'))   # 'Montrιal'  GREMLINS, no error raised!
# octets.decode('utf-8')            # UnicodeDecodeError: invalid continuation byte
print(octets.decode('utf-8', errors='replace'))  # 'Montr�al' (U+FFFD)
```

You cannot detect an encoding from bytes; you must be told what it is. Legacy 8-bit codecs
(`latin-1`, `cp1252`) decode any byte stream without error, so guessing wrong gives silent
mojibake rather than an exception. If a stream truly lacks metadata, `chardet` guesses; it does not know.

```python
# --- the encoding-defaults cross-platform trap -----------------------------
# WRONG: relies on the platform/locale default (cp1252 on Windows, UTF-8 on Linux/mac).
# Same code, different bytes on disk depending on the machine. Classic "works on my laptop".
with open('out.txt', 'w') as f:        # no encoding= -> locale-dependent!
    f.write('café')

# RIGHT: always pass encoding= explicitly for text I/O.
with open('out.txt', 'w', encoding='utf-8') as f:
    f.write('café')
with open('out.txt', encoding='utf-8') as f:
    assert f.read() == 'café'

# Python 3.15 will make UTF-8 the default (PEP 686); until then, be explicit.
# Force it everywhere now with the env var or flag:  PYTHONUTF8=1  /  python -X utf8
```

```python
# --- normalization: "café" can be two different strings --------------------
from unicodedata import normalize, name, combining

s1 = 'café'                                   # 'é' as ONE code point (U+00E9)
s2 = 'cafe\N{COMBINING ACUTE ACCENT}'         # 'e' + U+0301 combining accent
print(s1 == s2)                               # False  -- different code points!
print(len(s1), len(s2))                       # 4 5    -- different lengths!

# NFC composes (shortest form, what keyboards produce, W3C-recommended for the web)
# NFD decomposes (base char + separate combining marks)
print(normalize('NFC', s1) == normalize('NFC', s2))   # True
print(len(normalize('NFC', s2)))              # 4   -> composed
print(len(normalize('NFD', s1)))              # 5   -> decomposed

# Compatibility forms (NFKC/NFKD) fold "compatibility" chars — lossy, search/index only
print(normalize('NFKC', 'µ') == normalize('NFKC', 'μ'))   # True (micro sign -> Greek mu)
print(normalize('NFKC', '½'))                 # '1⁄2'   (changes meaning/format -> never store)
print(normalize('NFKC', '４²'))                # '42'    (fullwidth + superscript collapse)
```

```python
# --- caseless matching and removing diacritics -----------------------------
# casefold() is stronger than lower() for matching (handles ß -> ss, µ -> μ)
print('STRASSE'.casefold() == 'Straße'.casefold())   # True

def fold_equal(a: str, b: str) -> bool:
    """Caseless, accent-aware equality — the right comparison for user input."""
    return normalize('NFC', a).casefold() == normalize('NFC', b).casefold()

# Strip diacritics: decompose, drop combining marks, recompose
def shave_marks(txt: str) -> str:
    norm = normalize('NFD', txt)                       # split base + marks
    shaved = ''.join(c for c in norm if not combining(c))
    return normalize('NFC', shaved)

print(shave_marks('açaí café'))   # 'acai cafe'
```

```python
# --- code points vs grapheme clusters vs bytes: the len() trap -------------
rocket = '🚀'
print(len(rocket))                # 1   code point  (Java: "🚀".length() == 2, UTF-16!)
print(len(rocket.encode('utf-8')))# 4   bytes

flag = '🇫🇷'                       # France flag = TWO regional-indicator code points
print(len(flag))                  # 2   code points, but ONE grapheme (one glyph)

family = '👨‍👩‍👧'                  # man + ZWJ + woman + ZWJ + girl
print(len(family))                # 5   code points, ONE grapheme on screen

cafe_nfd = 'café'           # 'café' decomposed
print(len(cafe_nfd))              # 5   code points, 4 graphemes the user sees
```

## In practice: NLP preprocessing before tokenization and embedding

Consider a multilingual RAG service. Users paste text from Word, mobile keyboards, PDFs, and web
pages, so the same word arrives as several different byte and code-point sequences (NFC vs NFD,
smart quotes, fullwidth digits, stray BOM). Two problems follow: dedup and cache keys miss, and the
token-budget math is wrong because you counted characters rather than tokens.

```python
import unicodedata

def clean_for_pipeline(text: str) -> str:
    """Normalize multilingual user text BEFORE tokenization/embedding.

    NFC (not NFKC): canonical, lossless, web-standard. NFKC would mangle '4²'->'42'.
    We do NOT strip diacritics here — that changes meaning for non-English text.
    """
    text = text.replace('﻿', '')          # drop stray BOM (U+FEFF)
    text = unicodedata.normalize('NFC', text)   # canonical, stable cache/dedup keys
    # collapse exotic whitespace (NBSP, thin space) to plain spaces
    text = ''.join(' ' if unicodedata.category(c) == 'Zs' else c for c in text)
    return text.strip()

# Cache/dedup key: casefold + NFC so 'Café' and 'café' map to one entry
def cache_key(text: str) -> str:
    return unicodedata.normalize('NFC', text).casefold()
```

The most damaging bug is truncating a prompt by character count to fit a context window:

```python
# 🚩 WRONG: naive char/byte truncation breaks token-budget logic
prompt = user_text[:4000]          # "4000 chars ≈ tokens"? No. And may cut an emoji in half.

# ✅ RIGHT: count tokens with the model's own tokenizer (ch. 31)
import tiktoken                                  # OpenAI; HF: AutoTokenizer.from_pretrained(...)
enc = tiktoken.get_encoding('cl100k_base')

def truncate_to_tokens(text: str, max_tokens: int) -> str:
    text = unicodedata.normalize('NFC', text)    # stable token counts across NFC/NFD inputs
    ids = enc.encode(text)
    return enc.decode(ids[:max_tokens])          # decode token IDs, never slice code points
```

The end-to-end reason this matters: one emoji can be 1 code point, 4 UTF-8 bytes, and several tokens.
`'你好'` is 2 code points but 6 UTF-8 bytes. Bill, budget, and rate-limit on tokens; build cache
keys on NFC and casefold; and never assume `len(str)` relates linearly to either bytes or tokens.

## Tiered notes

**Senior developer.** A `str` and a `bytes` object never compare equal and never concatenate. When you hit a
`TypeError` while mixing them, you have found the exact boundary where an `.encode()` or `.decode()` belongs.
Decode at the edge on input, keep `str` through your logic, and encode at the edge on output. This is the
"Unicode sandwich." `errors='ignore'` is almost always a bug, because it deletes data silently. Prefer
`'replace'` (visible) or `'strict'` (loud). For caseless user-facing comparison, use `casefold()` with
`normalize('NFC', ...)`, never bare `lower()`.

**Operations and platform.** The platform-default-encoding trap is a deployment bug: code that
passed on a developer's Mac (UTF-8) corrupts data on a Windows host or a minimal container with a `C`/`POSIX`
locale (ASCII). Set `PYTHONUTF8=1` (or `-X utf8`) and set `LANG`/`LC_ALL` to a UTF-8 locale in your base
image and CI, and still pass `encoding=` explicitly in code as a second line of defence. A BOM written by
a Windows tool (`utf-8-sig`) leaks `﻿` into the first field of your first record; strip it on
ingest. Pin tokenizer and vocab files, since their byte content is part of your model contract.

**Architecture.** Make "all text is UTF-8, normalized NFC at ingest" an explicit boundary contract,
the same way you would standardize timestamps to UTC. Normalization belongs at the
anti-corruption layer on input, applied once and deliberately, not scattered through services. Otherwise two services
will disagree on whether `'café'` equals `'café'`, and your dedup, joins, and cache keys silently
diverge. Choose NFC for storage (lossless, canonical) and reserve NFKC and diacritic-stripping for
a separate search or index field (lossy), never overwriting the original.

**Applied to ML and LLM systems.** The two Unicode mistakes that silently break an LLM service are budgeting on
the wrong unit and using cache keys that do not collapse visually identical strings. A token budget must
count tokens, not `len(str)` or `len(bytes)`: slice the model's token IDs, then decode, so you
never cut through an emoji or combining mark. And your dedup or cache key must be `normalize("NFC",
s).casefold()` so that `'Café'` (NFC), `'café'` (NFD), and `'CAFÉ'` all hit one entry. Use the provider's
tokenizer (Anthropic: `client.messages.count_tokens(...)`; OpenAI: `tiktoken`); never approximate.

```python
import unicodedata

def cache_key(s: str) -> str:
    # Visually identical strings (NFC vs NFD, casing) collapse to ONE key.
    return unicodedata.normalize("NFC", s).casefold()

assert cache_key("Café") == cache_key("café") == cache_key("CAFÉ")  # NFC + casefold

def truncate_to_token_budget(text: str, max_tokens: int, count) -> str:
    """Truncate on a TOKEN boundary, never a code-point/byte boundary.
    `count(s) -> int` wraps your real tokenizer (count_tokens / tiktoken)."""
    text = unicodedata.normalize("NFC", text)   # stable counts across NFC/NFD inputs
    if count(text) <= max_tokens:
        return text
    lo, hi = 0, len(text)                        # binary-search the longest prefix that fits
    while lo < hi:
        mid = (lo + hi + 1) // 2
        if count(text[:mid]) <= max_tokens:
            lo = mid
        else:
            hi = mid - 1
    return text[:lo]

# Stand-in tokenizer (≈ words) so this block runs as-is; swap for the real one in prod.
words = lambda s: len(s.split())
print(truncate_to_token_budget("Café résumé 北京 🚀 over budget", 3, words))  # 'Café résumé 北京'
```

## Senior reflexes

- On any I/O, your first move is to pass `encoding='utf-8'` to `open()`, `subprocess`, `requests`/`httpx`
  decoding, and DB drivers. If you did not name a codec, a default named it for you.
- A `TypeError: can't concat str to bytes` means you are straddling the wall. Insert the
  `encode` or `decode` and decide which side this code lives on.
- A `UnicodeDecodeError` on read means the wrong codec, or genuinely binary data. Do not reach for
  `errors='ignore'`; find the real encoding (you must be told it) or use `'replace'` to see the damage.
- When user text fails to match or dedup misses, apply `normalize('NFC', ...)` then `casefold()`. The
  two strings look identical because they are different code-point sequences for the same glyph.
- When counting characters for a budget, if it is for an LLM count tokens with the model's
  tokenizer (ch. 31); if it is for display width, count graphemes (the `regex` or `grapheme` library), not
  `len(str)`.
- When truncating text, slice token IDs then decode, or slice on grapheme boundaries. Never use raw
  `str[:n]`, which can split an emoji or combining mark into mojibake.

## Anti-patterns and gotchas

- Omitting `encoding=` on `open()`. This relies on the platform or locale default, giving different bytes on
  Windows versus Linux and corruption in `C`-locale containers. Always pass it. (Fluent Python: "code that
  runs on multiple machines should never depend on encoding defaults.")
- Using `errors='ignore'`. This silently deletes unencodable characters, causing data loss with no signal. Use
  `'replace'` or `'strict'`. The same applies to `.decode(..., errors='ignore')`.
- Assuming `len(str)` equals characters equals bytes equals tokens. All four differ. `len('🚀')==1`,
  but it is 4 bytes and one to two tokens; `len('🇫🇷')==2` but it is one grapheme. Token-budget code built on `len()` is wrong.
- Comparing or storing un-normalized text. `'café' (NFC) != 'café' (NFD)` although they are identical on
  screen, which breaks `==`, dedup, joins, cache keys, and DB unique constraints. Normalize to NFC at ingest.
- Using NFKC (or diacritic-stripping) for storage. It is lossy: `'4²'` becomes `'42'`, `'½'` becomes `'1⁄2'`,
  and `'café'` becomes `'cafe'`. This is fine for a search field but unacceptable as the canonical value.
- Slicing `bytes` while expecting characters. A UTF-8 multibyte character split mid-sequence will not decode.
  And `b[0]` is an `int`, not `b'c'`, a habit carried over from Java `byte[]` that causes trouble.
- Guessing encoding silently. `latin-1` and `cp1252` decode anything without error, producing mojibake
  rather than exceptions. You must be told the encoding; do not assume.

## Practice

1. **Mojibake hunt.** Take `text = 'café résumé 北京 🚀'`. Encode it to UTF-8, then `.decode('cp1252')`
   and `.decode('latin-1')`. Show that no exception is raised and the result is garbage. Then write a
   `safe_decode(b)` that tries UTF-8 first and falls back to `cp1252` on `UnicodeDecodeError` (the
   "Leo's hack" from Fluent Python). Explain why detection is impossible without metadata.

2. **Dedup that actually works.** Build a `dedup(texts: list[str]) -> list[str]` for a multilingual
   corpus where `'Café'`, `'café'`, and `'café'` must collapse to one entry, but `'cafe'`
   (no accent) must not. Use `normalize('NFC', ...)` and `casefold()` for the key while preserving
   the first-seen original. Add a test proving that `'Straße'` and `'STRASSE'` dedup together.

3. **Honest truncation for a token budget.** Given a 6 000-character multilingual prompt and a
   2 000-token limit, write `fit_to_budget(text, max_tokens)` using a real tokenizer
   (`tiktoken` or HF `AutoTokenizer`, ch. 31). Compare its output length against a naive
   `text[:2000]`. Construct an input containing `'👨‍👩‍👧'` and `'café'` (NFD) where naive
   character-slicing splits a grapheme or combining mark, and show that your token-based version does not.

Next: [07. References, Mutability, Copies and GC](07-references-mutability-gc.md)
