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

