# Python Regular Expressions (Regex) — Syntax Guide

## 1. Introduction

Firstly here is a great website for testing and learning regex: [https://regex101.com](https://regex101.com)

Regular expressions (regex) are sequences of characters that define a search pattern. Python supports them with the built-in `re` module. A regex pattern is usually written as a raw string (prefixed with `r`) to avoid conflicts between Python string escapes and regex special characters.

Examples:

- `r"^[0-9.]+$"` — matches a string that contains only digits and dots.
- `r"\d+(\.\d+)?"` — matches an integer or a decimal number.

## 2. Raw Strings: `r"..."`

A raw string tells Python not to process backslash escape sequences. This is important in regex because many patterns use backslashes (`\d`, `\w`, `\s`, etc.).

| Syntax | Meaning | Example |
|---|---|---|
| `r"pattern"` | Raw string — backslashes are literal. | `r"\d+"` → regex digit pattern |
| `"pattern"` | Normal string — backslashes are escape characters. | `"\d+"` must be written as `"\\d+"` |

## 3. Anchors (Position Markers)

Anchors do not match any character; they match a position in the string.

| Symbol | Meaning | Example |
|---|---|---|
| `^` | Start of string (or start of line in `MULTILINE` mode). | `^Hello` matches `"Hello world"` but not `"Say Hello"`. |
| `$` | End of string (or end of line in `MULTILINE` mode). | `world$` matches `"Hello world"` but not `"worldwide"`. |
| `\A` | Absolute start of string (ignores `MULTILINE`). | `\AHello` |
| `\Z` | Absolute end of string (ignores `MULTILINE`). | `world\Z` |
| `\b` | Word boundary (between `\w` and `\W`). | `\bcat\b` matches `"cat"` but not `"catch"`. |
| `\B` | Not a word boundary. | `\Bcat\B` matches `"cat"` inside `"concatenate"`. |

## 4. Character Classes: `[...]`

A character class matches exactly one character from a defined set.

| Syntax | Meaning | Example |
|---|---|---|
| `[abc]` | Matches `a`, `b`, or `c`. | `[aeiou]` → any vowel |
| `[^abc]` | Matches any character except `a`, `b`, or `c`. | `[^0-9]` → any non-digit |
| `[a-z]` | Matches any lowercase letter from `a` through `z`. | `[a-z]+` → one or more lowercase letters |
| `[A-Z]` | Matches any uppercase letter from `A` through `Z`. | `[A-Z]{2}` → exactly two uppercase letters |
| `[0-9]` | Matches any digit from `0` through `9`. | `[0-9]+` → one or more digits |
| `[0-9.]` | Matches a digit or a literal dot. | `^[0-9.]+$` → only digits and dots |
| `[a-zA-Z0-9]` | Matches any alphanumeric character. | `[a-zA-Z0-9_]+` → word characters |

## 5. Predefined / Shorthand Character Classes

Python regex provides shorthand sequences that represent common character sets.

| Symbol | Meaning | Equivalent |
|---|---|---|
| `\d` | Any digit character | `[0-9]` |
| `\D` | Any non-digit character | `[^0-9]` |
| `\w` | Any word character (alphanumeric plus `_`) | `[a-zA-Z0-9_]` |
| `\W` | Any non-word character | `[^a-zA-Z0-9_]` |
| `\s` | Any whitespace (space, tab, newline, etc.) | `[ \t\n\r\f\v]` |
| `\S` | Any non-whitespace character | `[^ \t\n\r\f\v]` |
| `.` | Any character except newline by default | `[^\n]` |

## 6. Quantifiers (How Many Times?)

Quantifiers define how many times the preceding element must occur.

| Symbol | Meaning | Example |
|---|---|---|
| `*` | Zero or more times (greedy) | `ab*c` → `"ac"`, `"abc"`, `"abbc"` |
| `+` | One or more times (greedy) | `ab+c` → `"abc"`, `"abbc"`, but not `"ac"` |
| `?` | Zero or one time (optional) | `colou?r` → `"color"` or `"colour"` |
| `{n}` | Exactly `n` times | `\d{4}` → exactly four digits |
| `{n,}` | At least `n` times | `\d{2,}` → two or more digits |
| `{n,m}` | Between `n` and `m` times, inclusive | `\d{2,4}` → two, three, or four digits |
| `*?` | Zero or more times (lazy/non-greedy) | `<.*?>` → shortest match between tags |
| `+?` | One or more times (lazy/non-greedy) | `\d+?` → as few digits as possible |
| `??` | Zero or one time (lazy) | `colou??r` |
| `{n,m}?` | Between `n` and `m` times (lazy) | `\d{2,4}?` |

**Greedy** quantifiers match as much as possible. **Lazy** quantifiers (with `?`) match as little as possible.

## 7. Groups and Capturing

Parentheses `()` are used to group parts of a pattern and to capture matched text.

| Syntax | Meaning | Example |
|---|---|---|
| `(abc)` | Capturing group — captures the matched text. | `(\d+)` captures digits. |
| `(?:abc)` | Non-capturing group — groups but does not capture. | `(?:\d+\.)+` |
| `(?P<name>...)` | Named capturing group. | `(?P<year>\d{4})-(?P<month>\d{2})` |
| `(?P=name)` | Backreference to a named group. | `(?P<word>\w+)\s+(?P=word)` |
| `\1` | Backreference to group 1 by number. | `(\w+)\s+\1` → repeated word |
| `(a|b)` | Alternation — matches `a` or `b`. | `(cat|dog)` → `"cat"` or `"dog"` |
| `(abc)?` | Optional group. | `(\.\d+)?` → optional decimal part |

For example, in `r"\d+(\.\d+)?"`, the group `(\.\d+)?` makes the decimal part optional. It captures `.5` in `"3.5"` but captures nothing in `"3"`.

## 8. Lookahead and Lookbehind (Zero-Width Assertions)

Lookarounds check for a pattern ahead of or behind the current position without consuming characters.

| Syntax | Type | Example |
|---|---|---|
| `(?=...)` | Positive lookahead — what follows must match. | `\d+(?= dollars)` → `"100"` in `"100 dollars"` |
| `(?!...)` | Negative lookahead — what follows must not match. | `\d+(?! dollars)` → digits not followed by `" dollars"` |
| `(?<=...)` | Positive lookbehind — what precedes must match. | `(?<=\$)\d+` → digits after `"$"` |
| `(?<!...)` | Negative lookbehind — what precedes must not match. | `(?<!\$)\d+` → digits not after `"$"` |

## 9. Special / Escape Characters

Some characters have special meaning in regex. Use a backslash `\` to escape them and match them literally.

| Character | Special meaning | Escaped literal |
|---|---|---|
| `.` | Any character (except newline) | `\.` → literal dot |
| `*` | Zero or more | `\*` → literal asterisk |
| `+` | One or more | `\+` → literal plus |
| `?` | Optional / lazy | `\?` → literal question mark |
| `^` | Start anchor / negation | `\^` → literal caret |
| `$` | End anchor | `\$` → literal dollar sign |
| `{` | Start quantifier | `\{` → literal curly brace |
| `}` | End quantifier | `\}` → literal curly brace |
| `[` | Start character class | `\[` → literal bracket |
| `]` | End character class | `\]` → literal bracket |
| `(` | Start group | `\(` → literal parenthesis |
| `)` | End group | `\)` → literal parenthesis |
| `|` | Alternation | `\|` → literal pipe |
| `\` | Escape character | `\\` → literal backslash |

## 10. Regex Flags (Modifiers)

Flags modify how the regex engine interprets the pattern. They can be passed to `re` functions or embedded inline in the pattern with `(?flag)`.

| Flag | Short | Inline | Effect |
|---|---|---|---|
| `re.IGNORECASE` | `re.I` | `(?i)` | Case-insensitive matching |
| `re.MULTILINE` | `re.M` | `(?m)` | `^` and `$` match the start and end of each line |
| `re.DOTALL` | `re.S` | `(?s)` | `.` matches newline as well |
| `re.VERBOSE` | `re.X` | `(?x)` | Allows whitespace and comments in a pattern |
| `re.ASCII` | `re.A` | `(?a)` | `\w`, `\d`, etc. match ASCII only |
| `re.UNICODE` | `re.U` | `(?u)` | `\w`, `\d`, etc. match Unicode (default in Python 3) |
| `re.LOCALE` | `re.L` | `(?L)` | Locale-dependent matching (deprecated in Python 3) |

## 11. The `re` Module — Key Functions

Import the module with:

```python
import re
```

| Function | Returns | Description |
|---|---|---|
| `re.match(pattern, string)` | Match object or `None` | Matches at the beginning of the string only |
| `re.search(pattern, string)` | Match object or `None` | Searches the entire string for the first match |
| `re.findall(pattern, string)` | List of strings | Returns all non-overlapping matches as a list |
| `re.finditer(pattern, string)` | Iterator of Match objects | Like `findall`, but returns Match objects |
| `re.sub(pattern, repl, string)` | New string | Replaces matches with `repl` |
| `re.subn(pattern, repl, string)` | `(new string, count)` | Like `sub`, but also returns the number of replacements |
| `re.split(pattern, string)` | List of strings | Splits the string at each match |
| `re.compile(pattern)` | Pattern object | Compiles a pattern for reuse (better performance) |
| `re.fullmatch(pattern, string)` | Match object or `None` | Matches if the entire string matches the pattern |
| `re.escape(string)` | Escaped string | Escapes all non-alphanumeric characters |

## 12. Match Object Methods

When a match is found, it returns a Match object with these useful methods and attributes:

| Method / Attribute | Description |
|---|---|
| `.group()` | Returns the entire matched string |
| `.group(n)` | Returns the *n*th captured group |
| `.groups()` | Returns all captured groups as a tuple |
| `.groupdict()` | Returns a dictionary of all named groups |
| `.start()` | Start index of the match in the original string |
| `.end()` | End index of the match |
| `.span()` | Tuple of `(start, end)` |
| `.string` | The original string that was searched |
| `.re` | The compiled regex pattern object |

## 13. Common Real-World Patterns

Common patterns include:

| Use case | Pattern | Notes |
|---|---|---|
| Integer or decimal number | `\d+(\.\d+)?` | Matches `"3"`, `"3.14"`, `"0.5"` |
| Digits and dots only (full) | `^[0-9.]+$` | Full string must only contain digits and dots |
| Email address | `[\w.\-]+@[\w\-]+\.\w{2,}` | Basic email validation |
| URL | `https?://[\w./\-?=&#%]+` | HTTP or HTTPS URL |
| IPv4 address | `(\d{1,3}\.){3}\d{1,3}` | Basic IP pattern |
| Date (YYYY-MM-DD) | `\d{4}-\d{2}-\d{2}` | ISO date format |
| Time (HH:MM) | `\d{2}:\d{2}` | 24-hour time |
| Hex color code | `#[0-9A-Fa-f]{6}` | e.g. `#FF000F` |
| Five-digit code | `\d{5}` | Matches any five-digit code |
| Whitespace-only string | `^\s*$` | Empty or whitespace |
| Non-empty string | `^\S+` | At least one non-whitespace character |
| Word repeated twice | `\b(\w+)\s+\1\b` | e.g. `"the the"` |
| Python variable name | `^[a-zA-Z_]\w*$` | Valid Python identifier |
| Float with sign | `[+-]?\d+(\.\d+)?` | e.g. `-3.14` or `+42` |
| Phone number (intl) | `\+?\d[\d\s\-().]{7,}` | Flexible international format |

## 14. Pattern Breakdowns

### Pattern 1: `r"^[0-9.]+$"`

| Part | Type | Meaning |
|---|---|---|
| `^` | Anchor | Asserts position at the start of the string |
| `[0-9.]` | Character class | Matches any single digit (0–9) or a literal dot (`.`) |
| `+` | Quantifier | The character class must match one or more times |
| `$` | Anchor | Asserts position at the end of the string |

**Result:** The entire string must consist only of digits and dots. `"3.14"` ✓; `"3.14abc"` ✗.

### Pattern 2: `r"\d+(\.\d+)?"`

| Part | Type | Meaning |
|---|---|---|
| `\d+` | Shorthand class + quantifier | One or more digit characters |
| `(` | Group start | Starts a capturing group |
| `\.` | Escaped character | A literal dot (not “any character”) |
| `\d+` | Shorthand class + quantifier | One or more digits after the dot |
| `)` | Group end | Ends the capturing group |
| `?` | Quantifier | Makes the entire group optional (zero or one time) |

**Result:** Matches integers (`"42"`) and decimals (`"3.14"`). The decimal part is optional.

## 15. Writing Readable Patterns with `re.VERBOSE`

`re.VERBOSE` (`re.X`) lets you add whitespace and comments to make complex patterns readable:

```python
import re

pattern = re.compile(r"""
   ^      # Start of string
   [0-9.]+ # One or more digits or dots
   $      # End of string
""", re.VERBOSE)

decimal_pattern = re.compile(r"""
   \d+      # Integer part
   (       # Start optional group
     \.   # Literal dot
     \d+    # Decimal digits
   )?      # End optional group
""", re.VERBOSE)
```

## 16. Quick Reference Summary

| Category | Symbols |
|---|---|
| Anchors | `^` `$` `\A` `\Z` `\b` `\B` |
| Dot | `.` (any character except newline) |
| Character classes | `[abc]` `[^abc]` `[a-z]` `[0-9]` |
| Shorthand classes | `\d` `\D` `\w` `\W` `\s` `\S` |
| Quantifiers (greedy) | `*` `+` `?` `{n}` `{n,}` `{n,m}` |
| Quantifiers (lazy) | `*?` `+?` `??` `{n,m}?` |
| Groups | `()` `(?:)` `(?P<name>)` `(?P=name)` |
| Alternation | `a|b` |
| Lookahead / lookbehind | `(?=)` `(?!...)` `(?<=...)` `(?<!...)` |
| Escape | `\.` `\*` `\+` `\?` etc. |
| Flags | `re.I` `re.M` `re.S` `re.X` `re.A` |
