# Upgrading SmartString

Most old code keeps working after an upgrade:

- **If it breaks, it tells you.** Old names phase out over multiple
  releases - IDE strikethrough, then a quietly logged notice with your file
  and line (CMS Builder shows these in the Developer Log), then a clear
  error - always naming the replacement.
- **Everything worth checking is listed here.** Silent behavior changes,
  deprecations, and optional renames, per version, each with a search that
  finds affected code.

Full lists of what changed per release: [CHANGELOG.md](CHANGELOG.md).

---

## v3.0.1

*Follow this section when upgrading from SmartString before v3.0.1
(or CMS Builder before 4.0.0).*

### Messages are plain text

> Exception, warning and deprecation messages are plain text, like PHP's
> own. That includes the `orThrow()` message, which was HTML-encoded before.
> A page that prints a message has to encode it:
>
> ```php
> echo $e->getMessage();                    // before
> echo htmlspecialchars($e->getMessage());  // after
> ```
>
> Fix:
>
> - Search `getMessage()` and encode each one that's printed into a page
> - Search `htmlspecialchars_decode(` and remove any that decoded a message
>   for a log or the command line

### Chains after `->nl2br()`

> `nl2br()` now returns a plain string, so a call chained after it is fatal
> ("Call to a member function ... on string"):
>
> ```php
> $text->nl2br()->maxChars(100);   // fatal: nl2br() returns a string
> $text->maxChars(100)->nl2br();   // correct
> ```
>
> Fix:
>
> - Search `->nl2br(` and make sure each is the last call in its chain
>   (no `->` after it)
>
> Regex: `->nl2br\([^)]*\)->` matches only the calls that need fixing

### Parameter renames (named arguments only)

> Only calls that pass a parameter by name are affected. An old name throws
> an Error:
>
> ```php
> ->percent(2, '-')                 // no parameter name - nothing changes
> ->percent(2, zeroFallback: '-')   // before
> ->percent(2, ifZero: '-')         // after (dropping the name works too)
>
> ->apply(func: strtoupper(...))    // before
> ->map(callback: strtoupper(...))  // after - matches array_map() and SmartArray::map()
>
> ->add(addend: 5)                  // before (same for subtract, multiply, divide)
> ->add(value: 5)                   // after
> ```
>
> Fix:
>
> - Search `zeroFallback:` and replace with `ifZero:`
> - Search `func:` and replace with `callback:` on map/apply calls
> - Search `addend:`, `subtrahend:`, `multiplier:` and `divisor:` and
>   replace each with `value:` on add/subtract/multiply/divide calls
>
> Regex: `zeroFallback:|->(map|apply)\(\s*func:|->(add|subtract|multiply|divide)\(\s*(addend|subtrahend|multiplier|divisor):`

### Silent changes

> - `percent()` and `percentOf()` use your `$numberFormatDecimal` and
> `$numberFormatThousands` settings, like `numberFormat()`
> - A fallback recovers a failed math chain:
> `SmartString::new(null)->add(5)->or(10)->add(5)` returns 15 (was null)
> - `dateFormat()` on a boolean returns null, so a later `or()` fallback shows
> - `textOnly()` turns non-breaking and other Unicode spaces into plain
> spaces, so `or()` fallbacks fire on "empty" WYSIWYG values like
> `<p>&nbsp;</p>`
> - `textOnly()` replaces invalid UTF-8 bytes with �
> - `pregReplace()` passes `""` through unchanged, like null, so a later
> `or()` fallback can show
> - `orDie()` and `or404()` exit with code 1 (was 0)
> - `jsonEncode()` escapes every non-ASCII character as `\uXXXX` (`café`
> becomes `"caf\u00e9"`) - JavaScript gets the same string
> - `int()` caps a float outside int range at `PHP_INT_MAX` or `PHP_INT_MIN`

## v2.7.0

*Follow this section when upgrading from SmartString before v2.7.0
(or CMS Builder before 4.0.0).*

### Parameter renames (named arguments only)

> PHP lets you write a parameter's name right in the call - the `text:`
> part in `->orDie(text: 'Not found')`. If you never do this, skip this
> check. If you do, one parameter name changed, and calls using the old
> name fail with a clear "Unknown named parameter" Error:
>
> ```php
> ->orDie('Not found')              // no parameter name - nothing changes
> ->orDie(message: 'Not found')     // before (same for or404, orThrow)
> ->orDie(text: 'Not found')        // after
> ```
>
> Fix:
>
> - Search `message:` and replace with `text:` on or404/orDie/orThrow calls
>
> Regex: `->(orDie|or404|orThrow)\(\s*message:`

### Silent changes

> - `jsonEncode()` and `json_encode($smartString)` substitute malformed
> UTF-8 bytes with � (U+FFFD) instead of throwing or returning false - one
> corrupt byte no longer breaks the whole page, and code expecting a
> `JsonException` no longer gets one
> - `jsonEncode()` re-escapes invisible Unicode (zero-width chars, bidi
> controls, tag chars) as visible `\uXXXX` escapes - lossless, JavaScript
> sees the identical value

## v2.6.3

*Follow this section when upgrading from SmartString before v2.6.3
(or CMS Builder before 3.83). Requires PHP 8.1+.*

### `<br>` tags encode like any other tag

> `<br>` in method arguments or data now prints as literal text. This is the
> only rendering change - all other output is identical, so these swaps are
> the complete check:

| Before                                  | After                                   |
|-----------------------------------------|-----------------------------------------|
| `->and(",<br>\n")`                      | `->appendHtml(",<br>\n")`               |
| `->andPrefix("<br>Tel: ")`              | `->wrapHtml('<br>Tel: ', '')`           |
| `echo $field` where the data has `<br>` | `echo $field->textToHtml(keepBr: true)` |

> Regex: `->\w+\([^)]*<br` finds `<br` inside method arguments

### Removed settings (only existed v2.1.2 - v2.6.2)

> Both settings are gone, and leftovers fail loudly ("Access to undeclared
> static property") - if your pages load, you're clean.
>
> Fix:
>
> - Search `treatNullAsZero` - remove it; use `->ifNull(0)` before math instead
> - Search `logDeprecations` - remove it; notices always trigger now

### Silent changes

> - `dateFormat()` on the number 0 formats it as a real epoch date
> (1969-12-31 or 1970-01-01 depending on timezone) instead of returning
> null - fields holding 0 print a date instead of the `or()` fallback
> - `numberFormat()`, `percent()`, and `percentOf()` require an int for
> `$decimals` - passing an explicit null now errors instead of acting as 0

## v2.1.2

*Follow this section when upgrading from SmartString before v2.1.2
(or CMS Builder before 3.76).*

### `isZero()` renamed to `ifZero()`

> A typo fix with no alias: `->isZero()` is a fatal "Call to undefined
> method" Error (the message suggests the fix).
>
> Fix:
>
> - Search `->isZero(` and replace with `->ifZero(`

### Silent changes

> - `or()` and `and()` treat only null and `""` as missing - 0 and false now
> come through as real values instead of being replaced. Review `or()`
> fallbacks on fields that can legitimately hold 0 or false; use
> `ifTrue()` or `isEmpty()` where PHP-style emptiness is what you want.
> - `percent()` shows 0 decimal places by default - pass `percent(2)` to
> keep decimals

## v2.0.0

*Follow this section when upgrading from SmartString before v2.0.0
(or CMS Builder before 3.75).*

> No required changes: every v1 method name still works and raises a
> deprecation notice naming its replacement (visible in error handlers like
> CMS Builder's developer log). Renaming is optional cleanup:

| Old name (still works)     | Current name                                                                                                  |
|----------------------------|---------------------------------------------------------------------------------------------------------------|
| `->stripTags()`            | `->textOnly()`                                                                                                |
| `->toString()`             | `->htmlEncode()` or `->string()`                                                                              |
| `->noEncode()`             | `->rawHtml()`                                                                                                 |
| `->jsEncode()`             | `->jsonEncode()` - different output, refactor when convenient; the old name keeps the old behavior until then |
| `SmartString::fromArray()` | `SmartArrayHtml::new()`                                                                                       |

---

*End of upgrade notes. There is nothing older to check: SmartString wasn't
bundled with CMS Builder before v3.72, and v1.x needs only the optional
renames above plus the sections that apply to it higher up.*
