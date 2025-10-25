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

